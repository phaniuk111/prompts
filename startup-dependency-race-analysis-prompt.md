# Startup dependency race: analysis prompt

A prompt for an AI coding assistant (for example GitHub Copilot in agent or
workspace mode) to analyse two Spring Boot services on Kubernetes where one
service calls the other at startup, and to recommend a fix for a startup race.

## When to use it

- Service A warms a cache at startup by calling Service B.
- Both are deployed at the same time, Service B is not ready yet, and the
  call fails after its retries are exhausted.
- You want the assistant to read the code and Helm charts, compare the
  options and recommend one, without changing any files.

## How to use it

1. Open the repository root as the workspace so the assistant can read both
   service modules and their Helm charts.
2. Replace the placeholders below with your own values when you run the
   prompt. Do not commit the real values.
3. Paste the prompt and review the findings before applying any change.

| Placeholder | Meaning |
|---|---|
| `<SERVICE_A_MODULE>` | Module or folder name of the calling service |
| `<SERVICE_B_MODULE>` | Module or folder name of the service it depends on |
| `<CACHED_DATA>` | What the cache holds |
| `<UPSTREAM_SYSTEM>` | The system Service B gets the data from |
| `<KEY_FIELD>` | The field the cache is keyed on |
| `<LOG_TEXT>` | A fragment of the error log line |

## Prompt

```text
You are reviewing two Spring Boot 3.5 services deployed on Kubernetes with Helm.
Service A calls Service B. Analyse the code and charts, then recommend the best
fix for the incident below. Do not change any files. This is analysis only.

REPOSITORY
Both services live in this one mono repo. First locate and list:
- Service A, the caller (<SERVICE_A_MODULE>)
- Service B, the dependency (<SERVICE_B_MODULE>)
- the Helm chart(s) and values files for each, per environment
- any shared modules both services use (common client, config, cache or
  retry utilities) and any shared or parent Helm chart or templates
Show the paths you found before starting the analysis.
If any of these cannot be found, say so and stop.

INCIDENT
- Both services were deployed at the same time in a test environment.
  Each runs as a single replica.
- At startup Service A warms a <CACHED_DATA> cache by calling Service B
  (Service B gets the data from <UPSTREAM_SYSTEM>).
- Service B was still starting, so the call failed with:
  reactor.core.Exceptions$RetryExhaustedException: Retries exhausted: 3/3
  (log text includes "<LOG_TEXT>").
- It recovered later when Service A fetched the data lazily for a single key.

CONSTRAINTS
- No deployment ordering in the deploy tool. Helm --wait is not used.
- Both services must remain deployable together.
- Prefer the smallest, lowest-risk change.
- No Kafka. Service A is believed to receive work only over HTTP. Verify this.

WHAT TO FIND (quote file paths and line numbers for every finding)
Service A:
1. Where the cache warm-up is triggered (@PostConstruct, ApplicationReadyEvent,
   ApplicationRunner, scheduler, other) and whether it blocks startup.
2. The client call to Service B: base URL property, WebClient bean, timeouts,
   the exact Retry spec (attempts, backoff, filter) and where the error is logged.
3. The cache: implementation, key (<KEY_FIELD>), TTL or refresh, the lazy-load
   path, whether concurrent misses trigger one call or many, and what happens
   when a lazy fetch fails.
4. Every way Service A receives work (controllers, JMS/MQ listeners, schedulers)
   and who calls it.
5. Actuator and management settings, and any security on actuator endpoints.
6. Helm chart: replicas, deployment strategy, probes (paths and timings),
   initContainers.
Service B:
7. What it does at startup and what makes it slow to become ready.
8. The <CACHED_DATA> endpoint and its behaviour when <UPSTREAM_SYSTEM> is unavailable.
9. Actuator: health groups, whether readiness includes <UPSTREAM_SYSTEM>,
   management port, security.
10. Helm chart: replicas, deployment strategy, probes, graceful shutdown settings.
11. Whether Service B calls Service A (circular dependency).
12. Why it is a singleton, and whether two instances could overlap briefly.
Shared:
13. Whether the Service B client, retry settings or cache logic live in a shared
    module, and which other services would be affected by a change there.

OPTIONS TO EVALUATE (add others if the code suggests them)
A. Init container in Service A's chart that waits for Service B's readiness
   endpoint, with a maximum wait, then starts anyway.
B. ApplicationRunner in Service A that waits for Service B, then warms the cache.
C. A longer, time-based retry on the warm-up call only.
D. Make the warm-up best-effort (WARN) and rely on the lazy load.
E. A background task that retries the warm-up until it succeeds.
F. An external or persistent cache.
G. For Service B-only deployments: RollingUpdate vs Recreate, a wider runtime
   retry, or serving the previous cached value.

JUDGE EACH OPTION AGAINST THESE CASES
- Both deployed together.
- Service A restarts alone.
- Service B redeployed alone.
- Service B down for a long time.
Also consider: effect on Service A's callers, interaction with probes,
whether a real outage is still reported, and size of change.

OUTPUT
1. The paths you located for both modules, the charts and any shared modules.
2. Findings per numbered item, with file paths and line numbers.
3. A table of what is confirmed from code vs what is assumed or not found.
4. Root cause in three sentences or fewer.
5. A comparison table of the options against the four cases.
6. One recommended solution and why, plus what it does not cover.
7. The exact changes needed (code and YAML) as diffs, not applied.
8. A UAT test plan to prove the fix.
9. Open questions for the team.
Do not guess. If something is not in the code, say "not found".
```
