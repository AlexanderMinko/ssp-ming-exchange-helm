## Piece 2: the Argo Workflows install

> **Moved 29/11/2026:** the WorkflowTemplate and the steps ConfigMap no longer sync with this app. They live in repo `ssp-ming-workflows` and sync through app `argo-workflow-templates` (wave 1). The rest of this walkthrough still holds.
>
> **Java steps since 30/11/2026:** the steps ConfigMap is gone. Each step runs `java -jar /app/toolbox.jar load-run <step>` in image `eks-dev/workflows-toolbox`, which CI pins in `argo-workflow-templates` together with the commit SHA.

**Answer:** Argo CD installs two long-running pods in namespace `argo`. The **workflow controller** turns each submitted workflow into pods, one per step. The **server** hosts the UI and the API that the UI's Submit button calls. The chart's CRDs arrive first, through a PreSync hook. The ServiceAccount `load-run`, which piece 1 gave AWS rights, gets one small Kubernetes permission.

**Java model:** the controller is a `@Scheduled` reconciler, like the operators you already run. It watches `Workflow` objects and drives each one forward a step at a time. The server is a thin REST controller in front of the Kubernetes API, with no business logic. The UI's Submit does what `kubectl create` of a `Workflow` would do.

### Terms

| Term | Meaning |
|---|---|
| `Workflow` | One run. A Kubernetes object the controller drives to `Succeeded`, `Failed` or `Error` |
| `WorkflowTemplate` | A stored, reusable definition with a form (piece 3). Submitting it creates a `Workflow` that references it |
| Executor (`emissary`) | Argo's helper inside each step pod. It wraps your container's command and reports the result |
| `WorkflowTaskResult` | A small object in which the executor writes a step's outputs and exit status for the controller |
| `--namespaced` | A controller and server flag: watch and act only in their own namespace |

### What runs, and what each piece is allowed to do

These rows come from `helm template` of chart 2.0.19 with your values file, which I rendered during Task 4:

| Object | Purpose | Its Kubernetes rights |
|---|---|---|
| Deployment `argo-workflows-workflow-controller` | Watches `Workflow`s, creates step pods | Role in `argo`: pods, workflows, workflowtaskresults (read and delete), leases, events |
| Deployment `argo-workflows-server`, Service `argo-workflows-server:2746` | UI and API | Role in `argo`: workflows and templates (create, read, delete), pod logs |
| ServiceAccount `load-run` | Identity of every step pod | Role `argo-workflows-workflow`: `workflowtaskresults` create and patch, nothing else |
| `crd-install` Job, ServiceAccount and ClusterRole | Installs the CRDs | A ClusterRole, because CRDs are cluster-scoped. Removed after it succeeds |

### How a step pod reports back, link by link

1. **Submit creates a `Workflow`.** You submit `load-run` in the UI. The server creates a `Workflow` object in `argo` that references the template.
2. **The controller creates the step pod.** It sees the new object through its watch, works out that `preflight` is first, and creates a pod: your Alpine container plus Argo's `wait` container. The executor binary is copied in by an init container and wraps your command.
3. **The executor writes the result.** When your script exits, the executor (running as `load-run`) writes a `WorkflowTaskResult` with the exit code and any outputs. That's the one permission `load-run` needs. Without it, the step's result never reaches the controller.
4. **The controller moves on.** It reads the task result and the pod's status, marks `preflight` `Succeeded` in the `Workflow`'s status, and creates the `run` pod. The UI reads that status through the server and draws the graph.

So the controller never talks to your script. It creates pods and reads objects the executor wrote, the same "status fields, not probes" pattern as Argo CD's health checks.

### The settings in `platform/argo-workflows/values.yaml`

| Setting | Effect | Why |
|---|---|---|
| `singleNamespace: true` | `--namespaced` on controller and server. Their main rights are Roles in `argo` | Nothing outside `argo` needs workflows. A smaller blast radius |
| `workflow.serviceAccount` with `create: true`, `name: load-run` | The chart creates the ServiceAccount piece 1's association points at | Keep the name in step with `06-argo-workflows.tf` |
| `workflow.rbac.create: true` | The chart creates the `workflowtaskresults` Role and binds it to `load-run` | The chart's rules match its own Argo version (v4.1.7), so I didn't hand-write them |
| `server.authModes: [server]` | No login. The server acts with its *own* ServiceAccount for everyone | The only way in is `kubectl port-forward`, which needs your cluster credentials. Same reasoning as Argo CD's `server.insecure` |

One correction to my own comment. `values.yaml` says "Roles instead of ClusterRoles", but the chart still renders the aggregate `view`/`edit`/`admin` ClusterRoles and two ClusterRoleBindings for cluster templates. The controller and server stay limited to `argo`. The comment overstates it, and it's in the deferred minors list.

### How Argo CD installs it: a live example of your Sync-hooks lesson

The chart creates its CRDs with a Job, not as plain manifests. The Job and its RBAC carry `helm.sh/hook: pre-install,pre-upgrade` and `hook-delete-policy: before-hook-creation,hook-succeeded`. Argo CD doesn't run Helm. It renders the chart and maps those annotations to its own hooks.

1. **Dry run.** Argo CD dry-runs every manifest. `load-run.yaml` would fail, because the `WorkflowTemplate` kind doesn't exist yet, so it carries `SkipDryRunOnMissingResource=true`.
2. **PreSync.** The `crd-install` ServiceAccount, ClusterRole and binding (weight -10), then the Job (weight -5). Argo CD waits until the Job is `Complete`.
3. **Sync.** The Deployments, Service, Roles, the `load-run` ServiceAccount, the steps ConfigMap and the `WorkflowTemplate`. The CRDs exist now.
4. **Cleanup.** `hook-succeeded` deletes the Job after it succeeds, and `before-hook-creation` deletes a leftover one before the next sync. Those are the delete policies from your earlier question.

### Diagram

```
Argo CD sync of app argo-workflows (namespace argo)
  PreSync:  crd-install Job ──► CRDs (Workflow, WorkflowTemplate, ...)        ← cluster-scoped
  Sync:     controller ── watches ──► Workflow objects ── creates ──► step pods (as load-run)
            server :2746 ◄── port-forward localhost:12746 ◄── your browser (Submit = create Workflow)
            step pod executor ── writes ──► WorkflowTaskResult ── read by ──► controller
```

### A consideration I left at the chart default

The controller and server have no resource requests (`resources: {}`). On your fairly full 4 × `t3.large` nodes they always schedule, but they're BestEffort pods: the kubelet evicts them first under memory pressure, for example during a load run. For a learning cluster that's acceptable, since an evicted controller restarts and continues. Prod would set requests. This is your call: small requests (say 50m / 128Mi each) would make them Burstable.

### Cost

n/a. Everything runs in-cluster on the existing nodes.

### Poke it, after the sync

These are read-only:

```bash
kubectl -n argo get deploy,svc,sa,role,rolebinding
```

Expected: the two Deployments, Service `argo-workflows-server`, ServiceAccount `load-run`, and RoleBinding `argo-workflows-workflow` with subject `load-run`.

```bash
kubectl get crd -o name | grep argoproj.io
```

Expected: `workflows`, `workflowtemplates`, `workflowtaskresults` and the other Argo CRDs. The Argo CD ones (`applications`) show up too.

Two experiments for you to run:

- **Reconciler test:** scale the controller to 0 and submit `load-run`. The workflow sits `Pending` with no pods. Scale it back, and the controller picks it up where it was.
- **Namespace test:** create a tiny `Workflow` in namespace `default`. Nothing happens, because the controller runs with `--namespaced` and never sees it.

You understand the install when you can predict two things. A workflow submitted while the controller is down waits rather than fails. And a step pod without the `workflowtaskresults` permission runs its script fine, but its result never arrives, so the step never completes.

Ready for piece 3, the WorkflowTemplate?
