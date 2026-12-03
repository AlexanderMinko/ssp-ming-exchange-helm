## Piece 3: the WorkflowTemplate

> **Moved 29/11/2026:** the template is now `ssp-ming-workflows/workflows/load-run/workflow.yaml`. Line numbers below refer to the old `platform/argo-workflows/manifests/load-run.yaml`.
>
> **Java steps since 30/11/2026:** the steps volume is gone. Each step runs the toolbox image with `command: [java, -jar, /app/toolbox.jar]` and `args: [load-run, <step>]`. The form, the DAG, the exit handler, the timeouts and the mutex below are unchanged.

**Answer:** `load-run.yaml` defines the form, the order of steps, and what happens when things go wrong. The main path is two steps, preflight then run. Cleanup and collection sit in an **exit handler**, which Argo runs after every ending except Terminate. Timeouts are layered so the instance always ends the load first. A lock allows only one run at a time.

**Java model:** a method with a `finally` block.

```java
try {
    preflight();
    run();
} finally {
    cancelIfRunning();
    collect();
}
```

The form is the method's parameters. **Stop** is like interrupting the thread: the `try` body ends early, but `finally` still runs. **Terminate** is like `kill -9` on the JVM: no `finally`.

### Terms

| Term | Meaning |
|---|---|
| `spec.arguments.parameters` | The form fields. A field with no `value` is required; `value: ""` makes it optional |
| `entrypoint` | The template Argo starts with (`main`, a DAG) |
| `onExit` | The template Argo runs after `main` ends, whatever the outcome (`exit-handler`, steps) |
| `depends` | A DAG condition, like `preflight.Succeeded` |
| `continueOn` | Lets a steps sequence continue after a step `Failed` (script exited non-zero) or `Error`ed (pod-level problem) |
| `retryStrategy` with `retryPolicy: OnError` | Re-run a step only on `Error` (eviction, image pull), never on a script failure |
| `activeDeadlineSeconds` | A step's time limit. Argo kills the pod when it's reached |

### How a form value reaches a script

This is the security-relevant link:

1. **Submit stores the values.** You type `rps=500` in the form. The server creates a `Workflow` whose `spec.arguments` holds `rps: "500"`.
2. **The controller fills in the env var.** When it creates the `run` pod, it substitutes `{{workflow.parameters.rps}}` into the pod spec's **env var value** (`RPS`), lines 137+. The substitution happens in a data field of the pod spec, not in a command line.
3. **kubelet passes it on.** It sets `RPS=500` in the container's environment.
4. **The script reads it as data.** It reads `$RPS` and validates it before using it.

If someone typed `500; reboot`, step 4 receives exactly that string as data, and `validate_form` rejects it. Nothing ever parses it as shell code. A check in Task 5 enforces this: no `{{` appears in any `command`, `args` or `source`.

### The flow, top to bottom

| Line | Setting | What it does |
|---|---|---|
| 26–27 | `entrypoint: main`, `onExit: exit-handler` | The `try` and the `finally` |
| 28 | `serviceAccountName: load-run` | Every step pod runs as it, so it gets piece 1's AWS rights and piece 2's task-result right |
| 29–31 | `synchronization.mutexes: load-run` | A second submit waits in `Pending` until the first workflow (exit handler included) ends |
| 32–35 | `ttlStrategy` 7 days, `podGC: OnPodSuccess` | Finished workflows disappear after 7 days. Pods of successful steps are deleted at once; failed ones stay so you can read their logs |
| 36–39 | `volumes: load-run-steps` | The ConfigMap with the step scripts, mounted at `/steps` (piece 4) |
| 67–74 | `main` DAG | `preflight`, then `run` only if `preflight.Succeeded` |
| 76–85 | `exit-handler` steps | `cancel-if-running`, then `collect`. `continueOn` with `failed` and `error` both true means collect runs even if cancel broke |

### What happens in each ending

| Ending | `main` | `cancel-if-running` | `collect` |
|---|---|---|---|
| Run succeeds | preflight ✓, run ✓ | Sees `endUtc` set, so does nothing | Uploads to `reports/<run-folder>/analysis/` |
| `run.sh` fails | run ✗ (exit non-zero) | Sees `endUtc` set, so does nothing | Uploads the failed run's window |
| Preflight fails (no instance, bad value) | preflight ✗, run never starts | Sees no `startUtc`, so does nothing | Sees no `startUtc`, so skips |
| **Stop** mid-run | Argo ends the `run` pod | Cancels the SSM command, then kills leftovers on the instance | Window ends now. Uploads to `no-report-<workflow>/analysis/` |
| **Terminate** | Argo ends the pod | **Doesn't run** | **Doesn't run** |

After Terminate, the load still stops at remote-run.sh's own timeout on the instance. That's why the UI advice is Stop, not Terminate.

### Why collect is in the exit handler, not the DAG

The spec drew collect as a third DAG step after run. But after **Stop**, Argo starts no new DAG tasks. It ends the running ones and goes straight to the exit handler. Collect as a DAG step would never run for a stopped run, which breaks your "kill, still collect" decision. In the exit handler, it runs for every ending in the table except Terminate.

### Why the state lives in S3, not in Argo outputs

The usual Argo way to pass data is outputs: step A writes a file, and Argo publishes it as a parameter for step B. The executor publishes outputs **when the step ends normally**. A step killed by Stop publishes nothing, and an exit handler that references a missing output fails before its script even starts.

The exit handler needs the run's command id and start time exactly in the Stop case. So each step writes those values to `reports/load-run-state/<workflow>.env` in the bucket **as soon as it has them**: the command id right after `send-command` returns. That way the exit handler finds them however the run ended.

### Layered timeouts, with real numbers

Take ramp 180 s and steady 600 s, so the run should take 780 s (13 min):

| Layer | Who enforces it | Value | Ends |
|---|---|---|---|
| 1 | GNU `timeout` around `run.sh`, on the instance | 780 + 900 = 1,680 s | Gatling and sbt |
| 2 | SSM `executionTimeout` | 780 + 1,800 = 2,580 s | The SSM command |
| 3 | Argo `activeDeadlineSeconds` on `run` (line 130) | 780 + 2,700 = 3,480 s | The `run` pod |

The innermost layer fires first. So in the worst case, the instance stops the load at 28 min, SSM reports it, and the `run` pod still has time to record the result before its own deadline. If the order were reversed, Argo would kill the pod first, and the load would run on with nobody watching.

The other steps get fixed limits: preflight 600 s (line 87, so a hung SSM call can't hold the lock), cancel 600 s, collect 1,800 s.

### Retries: only for pod problems

`cancel-if-running` and `collect` retry up to twice with `retryPolicy: OnError` (lines 174, 200):

- **`Error`** means the pod itself broke: evicted, image pull failed, `apk` mirror down. A retry helps.
- **`Failed`** means the script exited non-zero, for example "VictoriaMetrics unreachable". A retry would just fail again, so it doesn't happen.

### Alternatives considered

| Choice | Alternative | Why this one |
|---|---|---|
| Collect in the exit handler | Collect as a DAG step (the spec's drawing) | A DAG step never runs after Stop |
| State file in S3 | Argo outputs or global outputs | Missing outputs after Stop fail the exit handler |
| Env vars for form values | Templating values into the script | Templating lets a value become code before validation |
| Mutex plus a preflight process check | Mutex only | The mutex can't see a manual run in `tmux` on the instance |

### Cost

n/a beyond piece 1. One small state object per workflow in the bucket.

### Poke it, once it's synced (you submit, since it generates load)

- **Lock:** submit twice. The second shows `Pending` with a "waiting for lock" message until the first ends.
- **Stop:** submit with `steadySeconds=600` and press Stop after the ramp. In the graph, `run` turns red, then `cancel-if-running` and `collect` run. Collect's log prints the `no-report-…` S3 path.
- **Terminate:** do the same with Terminate. The exit handler never appears in the graph.
- **Bad value:** submit `baseUrl=http://x;reboot`. `preflight` fails with "is not a plain http(s) URL", and `run` never starts.

You understand the template when you can predict, for each of the five endings in the table, which steps appear in the UI graph and where the analysis lands.

Ready for piece 4, the step scripts and the SSM flow on the instance?
