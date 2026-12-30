# Lesson 046 — MATLAB/Octave: Robust telemetry anomaly detection with a trailing MAD baseline

**Domain:** MATLAB, GNU Octave, observability and SRE telemetry analysis  
**Duration:** 30 minutes  
**Level:** Experienced infrastructure / DevOps engineer

## Objective

Detect a synthetic latency spike without allowing the spike itself to contaminate the baseline. Implement a causal, trailing-window median and median absolute deviation (MAD) detector, compare it with a mean/standard-deviation threshold, and discuss alert noise and operational tuning.

**Environment:** GNU Octave Online or GNU Octave 10+; MATLAB R2022b or later also works with the core code below. No toolboxes, files, network access or cloud resources are required. This is a local/synthetic exercise.

## Timed plan

| Time | Activity |
|---:|---|
| 0–4 min | Review signal, baseline and alert semantics |
| 4–10 min | Generate deterministic latency telemetry |
| 10–19 min | Implement causal median/MAD detection |
| 19–24 min | Compare with mean/standard deviation |
| 24–27 min | Tune threshold and inspect edge cases |
| 27–30 min | Self-check and record findings |

## 1. Key operational distinction

A **causal** detector uses only current and past observations. A centred moving window includes future observations and can leak information when replaying historical incidents or alerting in real time.

The **median absolute deviation (MAD)** is the median of absolute distances from the median. It is more resistant to isolated spikes than standard deviation. For approximately normal data, scaled MAD uses 1.4826 × MAD as a robust estimate of standard deviation.

## 2. Create deterministic telemetry

Paste this into a new script named `lesson046.m` and run it:

```matlab
clear; clc;

% Synthetic latency in milliseconds: stable baseline plus one incident spike.
n = 80;
i = 1:n;
noise = 2 * sin(i * 1.7) + 0.7 * cos(i * 0.43);
latency = 100 + noise;
latency(45) = 160;

window = 12;       % prior observations only
minSigma = 3;      % minimum robust scale in ms
multiplier = 3;    % alert sensitivity

baseline = NaN(size(latency));
scale = NaN(size(latency));
upper = NaN(size(latency));
anomaly = false(size(latency));

for k = window + 1:n
    history = latency(k-window:k-1);
    centre = median(history);
    rawMAD = median(abs(history - centre));
    robustSigma = 1.4826 * rawMAD;

    baseline(k) = centre;
    scale(k) = robustSigma;
    upper(k) = centre + max(multiplier * robustSigma, minSigma);
    anomaly(k) = latency(k) > upper(k);
end

fprintf('Anomaly indices: ');
disp(find(anomaly));
fprintf('Latency at detected points (ms): ');
disp(latency(anomaly));
fprintf('Baseline at detected points (ms): ');
disp(baseline(anomaly));
fprintf('Upper threshold at detected points (ms): ');
disp(upper(anomaly));

assert(isequal(find(anomaly), 45), ...
    'Expected exactly one detected anomaly at sample 45.');

fprintf('PASS: exactly one synthetic spike detected.\n');

figure;
plot(i, latency, '-'); hold on;
plot(i, baseline, '--');
plot(i, upper, ':');
plot(i(anomaly), latency(anomaly), 'o');
grid on;
xlabel('Sample');
ylabel('Latency (ms)');
legend('Observed latency', 'Trailing median', ...
       'Upper threshold', 'Detected anomaly', ...
       'Location', 'best');
title('Causal trailing median/MAD anomaly detector');
```

**Expected outcome:** the script reports exactly one anomaly, at sample 45, with latency 160 ms. The plot shows the baseline and upper threshold calculated from prior samples only.

If graphics are unavailable in Octave Online, the numerical assertion and printed output are sufficient.

## 3. Compare with a mean/std detector

Add this block after the first detector:

```matlab
meanUpper = NaN(size(latency));
meanAnomaly = false(size(latency));

for k = window + 1:n
    history = latency(k-window:k-1);
    centre = mean(history);
    sigma = std(history);
    meanUpper(k) = centre + multiplier * sigma;
    meanAnomaly(k) = latency(k) > meanUpper(k);
end

fprintf('Trailing mean/std anomaly indices: ');
disp(find(meanAnomaly));
```

Compare the detected indices and thresholds. The synthetic spike is intentionally large; both methods may detect it. The important difference is how an extreme observation affects later baseline estimates. Do not assume either method is universally superior.

## 4. Tuning exercise

Change one parameter at a time:

- `window = 6` then `window = 24`: observe responsiveness versus stability.
- `multiplier = 2` then `multiplier = 4`: observe sensitivity versus false positives.
- `minSigma = 1` then `minSigma = 8`: observe behaviour when the baseline is nearly constant.

Keep the assertion only for the original settings; after changing parameters, inspect the output rather than expecting the original assertion to hold.

## 5. Production considerations

- Use a trailing window for online alerting; a centred window is suitable only when future samples are available and explicitly intended.
- Tune per service and metric. Latency, CPU, queue depth and transfer throughput have different distributions.
- A zero or tiny MAD needs a floor or a domain-specific minimum deviation; otherwise tiny noise can trigger excessive alerts.
- Handle missing samples, irregular sampling, seasonality and deployment windows explicitly.
- Alert on sustained symptoms or service-level impact where appropriate, not every isolated point.
- Preserve raw telemetry. Anomaly detection is a signal for investigation, not proof of root cause.

## 6. Official references

- GNU Octave 11.1 documentation — [Descriptive Statistics, including median and MAD](https://docs.octave.org/interpreter/Descriptive-Statistics.html).
- MathWorks — [Moving median (`movmedian`)](https://www.mathworks.com/help/matlab/ref/movmedian.html) and [outlier detection with moving methods](https://www.mathworks.com/help/matlab/ref/isoutlier.html).

**Compatibility note:** the lab implements the trailing MAD loop directly, avoiding reliance on differences between MATLAB and Octave moving-window function options. GNU Octave's `mad(x,1)` selects median absolute deviation; its default `mad(x)` is mean absolute deviation.

## 7. Quick self-check

1. Why must an online baseline exclude future samples?
2. What is the difference between MAD and standard deviation?
3. Why multiply MAD by approximately 1.4826?
4. Why is a minimum scale useful when MAD is zero?
5. What happens when the window becomes much larger?
6. Why is an anomaly not automatically a root cause?

## Completion checkpoint

Report:
- [ ] MATLAB or Octave version/environment.
- [ ] Script ran successfully.
- [ ] Exactly sample 45 was detected with the original settings.
- [ ] Mean/std comparison completed.
- [ ] Window and multiplier tuning tested.
- [ ] Six self-check answers.

Do not mark this lesson complete until the learner reports results. No AWS resources, credentials, external data or cloud charges are involved.
