# Lesson 047 — Kubernetes: probes, resource controls and rollout recovery

**Duration:** 30 minutes  
**Domain:** Kubernetes operations, reliability and troubleshooting  
**Version assumptions:** Kubernetes 1.30+ and a compatible kubectl; local kind or Minikube cluster. The workload uses the Kubernetes test image `registry.k8s.io/e2e-test-images/agnhost:2.45`.

## Objective

Deploy a two-replica test workload with startup, readiness and liveness probes plus CPU/memory requests and limits. Reproduce an image-pull failure, identify it from Pod events, and roll back to the known-good Deployment revision.

## Timed plan

| Time | Activity |
|---:|---|
| 0–4 min | Verify local cluster |
| 4–10 min | Apply a Deployment with probes/resources |
| 10–16 min | Inspect Pod readiness and configuration |
| 16–22 min | Introduce and diagnose a bad image rollout |
| 22–26 min | Roll back and verify recovery |
| 26–30 min | Self-check |

## Exercise

Use a disposable local cluster. Do not use a production cluster.

```bash
kind create cluster --name lesson047
kubectl cluster-info
kubectl get nodes
kubectl create namespace lesson047
```

Create `deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-demo
  namespace: lesson047
spec:
  replicas: 2
  revisionHistoryLimit: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: web-demo
  template:
    metadata:
      labels:
        app: web-demo
    spec:
      containers:
        - name: web
          image: registry.k8s.io/e2e-test-images/agnhost:2.45
          args: ["netexec", "--http-port=8080"]
          ports:
            - containerPort: 8080
          resources:
            requests:
              cpu: 100m
              memory: 64Mi
            limits:
              cpu: 500m
              memory: 128Mi
          startupProbe:
            httpGet:
              path: /healthz
              port: 8080
            periodSeconds: 5
            failureThreshold: 12
          readinessProbe:
            httpGet:
              path: /healthz
              port: 8080
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /healthz
              port: 8080
            periodSeconds: 10
            failureThreshold: 3
```

Apply and validate:

```bash
kubectl apply -f deployment.yaml
kubectl rollout status deployment/web-demo -n lesson047 --timeout=120s
kubectl get pods -n lesson047 -o wide
kubectl describe deployment web-demo -n lesson047
```

Expected: two Pods become Ready. If the test image's probe endpoint differs in a future image version, inspect the image documentation and use a verified health endpoint rather than weakening probes blindly.

## Probe distinctions

- **Startup probe:** gives a slow-starting container time to initialise; liveness and readiness checks are held until startup succeeds.
- **Readiness probe:** controls whether the Pod is eligible for Service traffic. A readiness failure does not restart the container.
- **Liveness probe:** repeated failures cause the kubelet to restart the container.

Avoid making liveness depend on every external dependency; a shared database outage can otherwise trigger restart storms.

## Simulate and recover from a bad rollout

Record the current revision, then use a deliberately nonexistent image:

```bash
kubectl rollout history deployment/web-demo -n lesson047
kubectl set image deployment/web-demo web=registry.k8s.io/e2e-test-images/does-not-exist:bad -n lesson047
kubectl rollout status deployment/web-demo -n lesson047 --timeout=45s
kubectl get pods -n lesson047
kubectl get events -n lesson047 --sort-by=.metadata.creationTimestamp
```

Expected diagnosis: `ErrImagePull` or `ImagePullBackOff`. This is an image-pull problem, not a liveness-probe failure.

Rollback:

```bash
kubectl rollout undo deployment/web-demo -n lesson047
kubectl rollout status deployment/web-demo -n lesson047 --timeout=120s
kubectl get pods -n lesson047
```

Expected: the previous working image is restored and both replicas become Ready.

Inspect resource configuration:

```bash
kubectl get deployment web-demo -n lesson047 -o yaml
kubectl describe pod -n lesson047
kubectl top pods -n lesson047
```

`kubectl top` requires Metrics Server; if unavailable, inspect declared requests/limits and Pod status instead. CPU limits can throttle; exceeding a memory limit can result in OOM termination. Requests influence scheduling and are not the same as limits.

## Cleanup

```bash
kubectl delete namespace lesson047
kind delete cluster --name lesson047
```

Only delete the cluster if it was created specifically for this exercise.

## Quick self-check

1. What happens when readiness fails but liveness succeeds?
2. Why does a startup probe delay the other probes?
3. How does `ImagePullBackOff` differ from `CrashLoopBackOff`?
4. What does `maxUnavailable: 0` aim to preserve during a rolling update?
5. How can CPU limits affect latency?
6. Does `kubectl rollout undo` reverse database migrations?
7. Why should liveness checks avoid indiscriminate external dependency checks?

## Completion checkpoint

Report the cluster and kubectl versions, the two-Ready-Pod result, probe/resource inspection, the observed image-pull error, rollback success, and answers to all seven questions. Do not mark the lesson complete until the learner reports results.
