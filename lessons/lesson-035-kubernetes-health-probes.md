# Lesson 035 — Kubernetes: Diagnose startup, liveness and readiness probes

**Domain:** Kubernetes operations, application health, service traffic  
**Duration:** 30 minutes  
**Assumptions:** A disposable Kubernetes cluster and a working `kubectl` context. The manifest uses the stable `apps/v1` Deployment API and standard HTTP probe fields. Commands are shown for Windows PowerShell; they also work from Bash with minor file-creation differences.

## Objective

Configure startup, liveness and readiness probes, deliberately create a readiness failure, and verify that Kubernetes removes an unready Pod from Service traffic without restarting its container.

## For Dummies 🧸

Think of a hotel desk:
- **Startup probe:** Has the receptionist finished setting up?
- **Liveness probe:** Is the receptionist still functioning, or are they stuck and need replacing?
- **Readiness probe:** Can the receptionist handle customers right now?

Kubernetes reacts differently:
- A failed **startup** or **liveness** probe eventually causes the container to be restarted.
- A failed **readiness** probe marks the Pod not ready. A Service should stop sending normal traffic to that Pod, but Kubernetes does not restart the container just because readiness failed.

A Pod can therefore be **Running** and still be **not Ready**. That is the behaviour we will reproduce.

## Key terms

- **Pod:** Kubernetes' smallest deployable unit; it runs one or more closely related containers.
- **Probe:** A health check performed by the kubelet, the node agent that manages Pods.
- **Deployment:** A controller that maintains the requested number of application replicas and manages updates.
- **Service:** A stable network endpoint that selects matching Pods and routes traffic to ready backends.
- **EndpointSlice:** Kubernetes' scalable record of the network endpoints associated with a Service.
- **HTTP 404:** The server was reached, but the requested path was not found.

## Timed plan

| Time | Activity |
|---|---|
| 0–5 min | Review probe semantics and failure behaviour |
| 5–12 min | Create an isolated namespace, Deployment and Service |
| 12–20 min | Observe a deliberately failing readiness check |
| 20–25 min | Repair readiness and verify Service endpoints |
| 25–30 min | Interpret results, self-check and clean up |

## 1. Check your environment (2–5 min)

Use a local disposable cluster such as Docker Desktop Kubernetes or Minikube. Do not run this exercise against a production context.

In PowerShell:

```powershell
kubectl config current-context
kubectl get nodes
```

If either command fails, stop here and use the manifest as a review exercise until a local cluster is available. Do not install or change a cluster just to complete this short lesson.

## 2. Create the test workload (5–12 min)

Create an isolated namespace:

```powershell
kubectl create namespace tech-refresher-035
```

Create the manifest:

```powershell
@'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: tech-refresher-035
spec:
  replicas: 1
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: nginx
        image: nginx:1.27-alpine
        ports:
        - containerPort: 80
        startupProbe:
          httpGet:
            path: /
            port: 80
          periodSeconds: 5
          failureThreshold: 12
        livenessProbe:
          httpGet:
            path: /
            port: 80
          periodSeconds: 10
          timeoutSeconds: 2
          failureThreshold: 3
        readinessProbe:
          httpGet:
            path: /readyz
            port: 80
          periodSeconds: 5
          timeoutSeconds: 2
          failureThreshold: 2
---
apiVersion: v1
kind: Service
metadata:
  name: web
  namespace: tech-refresher-035
spec:
  selector:
    app: web
  ports:
  - port: 80
    targetPort: 80
'@ | Set-Content -Encoding ascii .\lesson-035.yaml

kubectl apply -f .\lesson-035.yaml
kubectl rollout status deployment/web -n tech-refresher-035
```

The readiness path `/readyz` is intentionally not provided by the stock nginx image. The startup and liveness checks use `/`, which nginx serves.

## 3. Observe the readiness failure (12–20 min)

Inspect the Pod:

```powershell
kubectl get pods -n tech-refresher-035
```

Expected after the checks have run: the Pod is `Running`, but its READY column is `0/1`. The precise Pod name and timing will vary.

Inspect events and probe details:

```powershell
kubectl describe pod -n tech-refresher-035 -l app=web
```

Look for readiness probe failures with HTTP 404 responses. The container should remain running because its liveness check is succeeding.

Inspect the Service's EndpointSlices:

```powershell
kubectl get endpointslices -n tech-refresher-035
kubectl get endpointslices -n tech-refresher-035 -o yaml
```

Find the endpoint's `conditions.ready` value. It should be `false` while the Pod is not ready. EndpointSlice objects can still contain the Pod address; the important signal is the endpoint readiness condition, not whether the object exists.

## 4. Repair readiness (20–25 min)

Patch the Deployment's Pod template so the readiness check uses the working root path:

```powershell
kubectl patch deployment web -n tech-refresher-035 --type=strategic -p '{"spec":{"template":{"spec":{"containers":[{"name":"nginx","readinessProbe":{"httpGet":{"path":"/","port":80}}}]}}}}'

kubectl rollout status deployment/web -n tech-refresher-035
kubectl get pods -n tech-refresher-035
kubectl get endpointslices -n tech-refresher-035 -o yaml
```

Expected: the replacement Pod becomes `1/1 Running`; the matching EndpointSlice endpoint becomes ready.

**Operational point:** changing the Pod template triggers a Deployment rollout. In a real application, validate the new revision and retain a known-good rollback path. This disposable exercise is not a production deployment.

## 5. Clean up (25–30 min)

Remove the namespace and all resources created inside it:

```powershell
kubectl delete namespace tech-refresher-035
Remove-Item .\lesson-035.yaml
```

Verify cleanup:

```powershell
kubectl get namespace tech-refresher-035
```

A `NotFound` response is expected.

## Quick self-check

1. Why can a Pod show `Running` while showing `0/1 Ready`?  
   **Expected:** The container process is running, but its readiness check is failing.
2. Does a readiness failure restart the container?  
   **Expected:** No. It changes whether the Pod is considered ready for Service traffic.
3. What happens after repeated liveness failures beyond the configured threshold?  
   **Expected:** The kubelet restarts the affected container, subject to the Pod's restart policy.
4. What is the startup probe protecting?  
   **Expected:** Slow-starting applications; liveness and readiness checks are held back until startup succeeds.
5. Why can an overly aggressive liveness probe make an incident worse?  
   **Expected:** Transient load or latency can trigger repeated restarts, further reducing capacity.

## Production / interview relevance

For a `Running` Pod receiving no traffic, investigate readiness conditions and probe events, then verify Service selectors and EndpointSlice readiness. Do not infer application health from the Pod phase alone. Probe thresholds and timeouts should reflect real startup and response characteristics; a liveness endpoint should detect a genuinely unrecoverable process, not merely a temporarily slow dependency.

## Documentation

- [Kubernetes — Liveness, Readiness and Startup Probes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/) — probe types, configuration and failure behaviour.
- [Kubernetes — Configure Liveness, Readiness and Startup Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/) — practical examples and troubleshooting.

## Completion checkpoint

Report:
- Whether the local cluster and namespace were available.
- The Pod status while `/readyz` was failing.
- The readiness failure reason shown by `kubectl describe`.
- The EndpointSlice readiness condition before and after the patch.
- Whether cleanup returned `NotFound`.

The lesson is delivered, not marked complete until the learner reports the results.
