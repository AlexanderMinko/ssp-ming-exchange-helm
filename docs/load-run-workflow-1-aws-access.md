We'll go one piece at a time, in the order a request flows:

1. **AWS access** (Terraform: role and Pod Identity). This message.
2. **Argo Workflows install** (Argo CD app and values).
3. **The WorkflowTemplate** (DAG, exit handler, state file).
4. **The step scripts** (SSM flow on the instance).

## Piece 1: how a workflow pod gets AWS credentials

**Answer:** a pod that runs as ServiceAccount `argo/load-run` gets short-lived credentials for the IAM role `eks-dev-load-run-workflow`. No keys are stored anywhere. The role allows a few exact things: run a shell script on the one tagged load-generator instance, read the ALB's metrics, and write under `reports/` in the bucket.

**Java model:** it works like `DefaultCredentialsProvider` in the AWS SDK picking up an ECS task role. The code asks a local endpoint for credentials and never sees a key. The **association** is the mapping table: "(cluster, namespace, ServiceAccount) → role".

### Terms

| Term | Meaning |
|---|---|
| Pod Identity Agent | An EKS add-on, a DaemonSet with one pod per node, that hands out credentials to pods on its node (`infra/05-addons.tf`) |
| Association | The EKS record that maps namespace + ServiceAccount to an IAM role |
| Trust policy | The part of a role that says *who* may assume it |
| Session tags | Labels EKS attaches to the credentials: cluster, namespace and ServiceAccount |

### The exact chain, link by link

1. **EKS injects two env vars.** When the workflow controller creates a step pod with `serviceAccountName: load-run`, EKS's admission webhook adds `AWS_CONTAINER_CREDENTIALS_FULL_URI` (the agent's address on the node) and `AWS_CONTAINER_AUTHORIZATION_TOKEN_FILE` (a projected ServiceAccount token).
2. **The AWS CLI calls the agent.** In the step, the CLI's credential chain reads those env vars and calls the agent with the token.
3. **The agent asks EKS for credentials.** It calls the EKS Auth API (`AssumeRoleForPodIdentity`) with the token. EKS reads the token's namespace and ServiceAccount, finds the association at `06-argo-workflows.tf:94`, and returns credentials for the role, valid for hours, with session tags.
4. **The trust policy allows it.** It allows the principal `pods.eks.amazonaws.com` both `sts:AssumeRole` and `sts:TagSession` (`01-lb-controller.tf:6-13`, reused at `06-argo-workflows.tf:25`). Without `TagSession`, credentials fail, because Pod Identity always tags the session.
5. **IAM checks every call.** Each later AWS call is checked against the policy at `06-argo-workflows.tf:28`.

Preflight prints the result, so you can see this link work: `AWS identity: arn:aws:sts::<account>:assumed-role/eks-dev-load-run-workflow/...`.

### The one non-obvious policy rule: `SendCommand` is checked twice

IAM authorizes `ssm:SendCommand` against **every resource in the request**: the document *and* each target instance. Both must be allowed, so the policy has two statements:

| Statement | Resource | Effect |
|---|---|---|
| `RunShellScriptDocument` (`:45`) | `document/AWS-RunShellScript` | Only this one document, so no `AWS-RunPowerShellScript` or custom documents |
| `OnlyOnTheLoadGenerator` (`:51-56`) | `instance/*`, if `ssm:resourceTag/Name` = `eks-dev-load-generator` | Only instances carrying that tag |

So a request to run a shell script on any *other* instance fails. The document half is allowed, but the instance half isn't, and IAM needs both.

The other statements:

- **`"*"` statements** (`:37`, `:62`, `:69`): these actions (`DescribeInstances`, `GetCommandInvocation`, `GetMetricData`, …) don't accept resource ARNs at all. A command can only exist if the two statements above allowed it, so following or cancelling it adds no new reach.
- **S3** (`:76-86`): objects only under `reports/*`, and listing only with the prefix `reports/`.

### Why it lives in `platform/`, not `load/`

The association needs the cluster, so it must be created and destroyed with it, like the LBC and ESO associations. The instance and bucket live in `load/`, which outlives cluster destroys. The file never reads the `load/` state. It finds the instance by tag and builds the bucket name from the account id (`:15-19`), so you can rebuild either side alone.

### Alternatives

| Option | How | Why not |
|---|---|---|
| **Pod Identity** (used) | Agent + association | Your locked decision: Pod Identity everywhere for pods |
| IRSA | OIDC provider + role annotation on the ServiceAccount | Older model, and you decided against it |
| Access keys in a Secret | Static keys through ESO | Long-lived secrets, and they need rotation |

### Cost

IAM roles and Pod Identity are free. The SSM `send-command` calls and the CloudWatch reads cost fractions of a cent per run.

### Poke it, after `terraform apply` in `platform/`

These read-only commands show the association and the role:

```bash
aws eks list-pod-identity-associations --cluster-name eks-dev --namespace argo
```

Expected: one association, `serviceAccount` `load-run`.

```bash
aws iam get-role-policy --role-name eks-dev-load-run-workflow --policy-name load-run-workflow --query 'PolicyDocument.Statement[].Sid'
```

Expected: the seven statement names, from `FindLoadGenerator` to `ReportsListing`.

Then a break test, for you to run, since it creates a pod: start a throwaway pod with `serviceAccountName: default` in `argo` and run `aws sts get-caller-identity` in it. It fails with `Unable to locate credentials`, because no association exists for `argo/default`.

You understand Pod Identity when you can predict two things. A pod running as `argo/default` gets no credentials at all. And `send-command` to an untagged instance fails even though the document statement allows it.

Ready for piece 2, the Argo Workflows install, or do you have questions on this one first?
