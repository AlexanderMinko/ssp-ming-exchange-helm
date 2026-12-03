## Piece 4: the step scripts and the SSM flow on the instance

> **Moved 29/11/2026, then rewritten in Java 30/11/2026:** the bash steps below are history (first commit of `ssp-ming-workflows`). The steps are now Java classes in `ssp-ming-workflows/load-run/` (`PreflightStep`, `RunStep`, `CancelStep`, `CollectStep`), run from image `eks-dev/workflows-toolbox`. They keep the behaviour described here. The SSM script stays bash, built by `RemoteScripts`, and the text in "The run, link by link" is its golden test. Line numbers below refer to the old `platform/argo-workflows/manifests/load-run-steps.yaml`.

**Answer:** each step pod is plain Alpine. It installs bash, the AWS CLI, jq, git and curl, then runs one script from the `load-run-steps` ConfigMap. The `run` step never logs into the instance. It hands a shell script to **SSM**, and the SSM Agent on the instance runs it as root. That script switches to `ec2-user`, updates the workflow's own clone, and calls `remote-run.sh`, which wraps your existing `run.sh`.

**Java model:** `send-command` is like submitting a job to a remote executor service and getting a `Future` id back. `get-command-invocation` is `future.isDone()` plus the job's stdout. `cancel-command` is `future.cancel(true)`, which interrupts only the top thread. That's why cancel follows it with a `pkill` for the child processes.

### Terms

| Term | Meaning |
|---|---|
| SSM Agent | A daemon on the instance that keeps an outbound HTTPS connection to AWS and runs commands sent through it. It's why the instance needs no SSH and no inbound port |
| `AWS-RunShellScript` | The AWS-owned SSM document that runs the given lines as a shell script, as root |
| Command / invocation | One `send-command` call / its run on one instance. Each has a status: `InProgress`, `Success`, `Failed`, `Cancelled`, `TimedOut` |
| Process group | Processes started together that can be signalled together. GNU `timeout` signals its whole group |

### The shared library, `lib.sh` (lines 18–163)

Every step sources it. Each function does one job:

| Function | Line | Job |
|---|---|---|
| `validate_form` | 47 | Required fields, whole numbers without leading zeros, `rpsMin`/`rpsMax` together, a plain URL, a safe git ref |
| `pad_window` | 74 | The same window rule as `collect.sh`: whole minutes, at least 60 s |
| `init_state`, `state_get`, `state_put`, `state_drop` | 82–116 | Read and write `reports/load-run-state/<workflow>.env` in the bucket |
| `find_instance` | 117 | The one running instance tagged `eks-dev-load-generator`, or a clear error |
| `send_script` | 132 | `aws ssm send-command` with the script and an execution timeout. Returns the command id |
| `wait_command` | 139 | Polls `get-command-invocation` until a final status. Gives up after 20 failed API calls in a row |

### The run, link by link

1. **The `run` pod reads the state and checks again.** `step-run.sh` (line 206) reads `instanceId` and `baseUrl` from the state file and runs `validate_form` again, because these values are about to reach a shell on the instance.
2. **It builds the remote script.** It contains only validated values. Here's what it generates for ramp 180, steady 600 and a 450–550 range, captured from the fake-`aws` run during Task 5:

   ```bash
   sudo -iu ec2-user bash <<'AS_EC2_USER'
   set -euo pipefail
   clone="$HOME/load-run/ssp-ming-publishers"
   if [ ! -d "$clone/.git" ]; then
     git clone --quiet https://github.com/AlexanderMinko/ssp-ming-publishers.git "$clone"
   fi
   cd "$clone"
   git fetch --quiet origin 'main'
   git reset --quiet --hard FETCH_HEAD
   export RUN_TIMEOUT_SECONDS=1680
   export RUN_LOG="$HOME/load-run/logs/load-run-x7k2p.log"
   export SEED=7
   scripts/remote-run.sh 'http://k8s-edge-shared-1.elb.amazonaws.com' 500 180 600 450 550
   AS_EC2_USER
   ```

3. **It resets the run state, then sends.** It drops any old `commandId`, `endUtc` and `runFolder` (line 251, because an Argo Retry reuses the workflow name), writes `startUtc`, calls `send-command`, and writes `commandId` at once.
4. **SSM runs the script as root.** The SSM service passes the command to the Agent over the Agent's own outbound connection. The Agent writes the script to a file and runs it with `sh` as root.
5. **The script switches user.** `sudo -iu ec2-user` runs the inner part as `ec2-user`, who owns sbt. It uses the workflow's clone in `~/load-run/`, never your manual `~/ssp-ming-publishers`. `reset --hard` is safe there, because nothing else edits that clone.
6. **`remote-run.sh` wraps `run.sh`.** It checks the arguments a second time, then runs `timeout --kill-after=30 1680 scripts/run.sh …` (`remote-run.sh:92`), writing everything to the log file.
7. **`run.sh` does what it always did.** sbt, Gatling, `profile.txt`, then `aws s3 sync` of the report. That upload uses the **instance's** role, not the workflow's.
8. **It prints two markers last.** `remote-run.sh` prints `REMOTE_RUN_FOLDER=` and `REMOTE_RUN_EXIT=` (lines 106–107). SSM returns only the first ~24,000 characters of a command's output. Hiding sbt's output in the log file keeps those two lines inside what SSM returns.
9. **The `run` pod records the result.** It polls every 30 s. When the command ends, it writes `endUtc`, parses the markers, writes `runFolder`, and exits non-zero if the run failed.

### Who writes what to S3

Two different identities write into the same bucket:

| Writer | Identity | Writes |
|---|---|---|
| `run.sh` on the instance | Instance role (`load/02-iam.tf`, `04-reports.tf`) | `reports/<run-folder>/`: the Gatling report and `profile.txt` |
| Workflow steps | `eks-dev-load-run-workflow` (piece 1) | `reports/<run-folder>/analysis/` or `reports/no-report-<workflow>/analysis/`, plus `reports/load-run-state/<workflow>.env` |

### What dies when you press Stop

This is the part the reviewer pushed hardest on. On the instance, a run is this process tree:

```
sh (SSM Agent, root) → sudo → bash (ec2-user) → remote-run.sh → timeout → run.sh → sbt (JVM) → Gatling
```

The exit handler's `step-cancel.sh` (line 270) does this:

1. **Did the run start and not finish?** It checks for `startUtc` without `endUtc`. Otherwise it does nothing, so a finished run is never touched.
2. **Cancel the command.** `cancel-command`, if a command id was saved. The Agent kills its own shell. But `timeout` moved into a new process group, so the tree below it may survive.
3. **Kill by name, as `ec2-user`.** It sends a second command that runs `pkill` (SIGTERM) on the kill pattern `gatling|sbt-launch|remote-run.sh|scripts/run.sh`, waits 10 s, then sends `pkill -KILL` to anything still matching (line 310). It prints what's left, which should be `nothing left`.

It still kills by name when the command id was never saved, for example when Stop hit in the second between `send-command` and the state write.

### The other two steps

- **Preflight** (line 165): validates, prints the AWS identity, finds the instance, checks SSM shows it `Online`, sends a short `pgrep` command to refuse if a manual run is going, resolves an empty `baseUrl` from the ALB, and writes all of it to the state file.
- **Collect** (line 318): clones the publishers repo at the same `gitRef`, downloads `profile.txt` if a report exists, runs `alb-metrics.sh` over the padded window (line 350) and `collect.sh` against `vmsingle-vm.monitoring:8428`, then uploads the folder. If either script fails, the step fails too, so the UI shows it, but whatever was written still gets uploaded.

### Why plain Alpine and `apk add` on every step

Each step spends a few seconds installing tools. A custom image would remove that, but it needs a registry repo and a build pipeline for one toolbox. The ECR repos and CI exist only for the two apps. For a workflow that runs a few times a week, the seconds don't matter. Prod would build the image.

### Cost

SSM `send-command` for EC2 instances has no per-command charge. You pay for the instance while it runs (the `load/` layer's `c7g.xlarge`, outside this change) and fractions of a cent for S3 and CloudWatch reads.

### Poke it, during the first EKS run

These are read-only:

```bash
aws ssm list-commands --instance-id <instance-id> --max-items 5 --query 'Commands[].[CommandId,Comment,Status]' --output table
```

Expected: the preflight busy check, then `load-run <workflow-name>` `InProgress`.

On the instance, in an SSM session while a run is going, look at the process tree and its process groups:

```bash
ps -u ec2-user -o pid,pgid,cmd --forest
```

Expected: `timeout` with its own PGID, and `run.sh`, sbt and the Gatling JVM in that same group. That's why GNU `timeout` ends all of them at once.

After a Stop, run the same `ps` command. Expected: nothing under `ec2-user`. The full sbt output stays in `~/load-run/logs/<workflow-name>.log`.

You understand the SSM flow when you can predict three things: which processes survive `cancel-command` alone (everything under `timeout`), why the run needs only two marker lines from SSM, and which identity wrote each folder in the bucket.

That covers all four pieces. Next is Task 7 on your side: commit and push, `terraform apply` in `platform/`, let Argo CD sync, and submit the 5 rps smoke run.
