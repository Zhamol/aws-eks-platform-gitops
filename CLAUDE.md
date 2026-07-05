# CLAUDE.md

## Project Purpose

This repository manages the Kubernetes platform layer and GitOps application delivery for the AWS EKS platform lab.

The related Terraform repository manages AWS infrastructure and IAM:

```text
../aws-eks-platform-terraform
```

This repository manages:

* Kubernetes platform add-ons
* Helm values
* Karpenter Kubernetes resources
* Argo CD configuration
* Application Helm charts
* Environment-specific GitOps configuration
* GitHub Actions workflows

## Current Environment

Primary environment:

```text
dev
```

Current Kubernetes context:

```text
terraform-lab-dev
```

Staging configuration may exist in the repository, but staging must not be deployed or modified unless explicitly requested.

## Responsibility Boundaries

### Terraform repository

Terraform owns:

* VPC and networking
* EKS cluster
* EKS managed node groups
* IAM roles and policies
* IRSA roles
* SQS interruption queue
* AWS infrastructure required by Karpenter
* AWS infrastructure required by AWS Load Balancer Controller
* ECR repositories
* Other AWS-managed infrastructure

### GitOps repository

This repository owns:

* Helm values for Kubernetes add-ons
* Kubernetes namespaces
* Karpenter `EC2NodeClass`
* Karpenter `NodePool`
* Argo CD projects and applications
* Application Helm charts
* Environment-specific application configuration
* Kubernetes workload policies
* GitHub Actions workflows related to application validation and delivery

Do not add AWS infrastructure resources to this repository.

Do not modify the Terraform repository unless Kubernetes work proves that an AWS or IAM dependency is missing.

## Repository Structure

```text
.
├── applications/
│   └── sample-api/
├── charts/
│   └── application/
├── clusters/
│   ├── dev/
│   └── staging/
├── docs/
├── platform/
│   ├── argocd/
│   ├── aws-load-balancer-controller/
│   └── karpenter/
└── .github/
    └── workflows/
```

### Directory responsibilities

`applications/`

* Application-specific GitOps configuration
* Environment-specific application values
* Argo CD application definitions when appropriate

`charts/`

* Reusable internal Helm charts
* Shared deployment standards for platform applications

`clusters/`

* Environment entry points
* Cluster-specific Argo CD configuration
* References to platform and application components

`platform/`

* Kubernetes platform add-ons
* Helm values
* Declarative platform resources
* Component-specific documentation

`docs/`

* Architecture notes
* Operational procedures
* Validation and troubleshooting documentation

`.github/workflows/`

* YAML validation
* Helm linting
* Security scanning
* Image build and push
* GitOps repository update automation

GitLab support must remain until GitHub Actions is fully implemented and verified.

## Required Working Method

Work on only one component at a time.

For each component:

1. Inspect the existing repository files.
2. Inspect the current cluster state.
3. Inspect relevant Terraform outputs or AWS prerequisites.
4. Explain the proposed design.
5. Show the exact files and commands before making changes.
6. Wait for approval before creating, modifying, or applying resources.
7. Validate locally before deployment.
8. Deploy only to dev first.
9. Verify the Kubernetes resources and controller logs.
10. Document the result before moving to the next component.

Do not create all platform components in one change.

Do not apply manifests or install Helm charts before the exact configuration has been reviewed.

## Deployment Order

Use this implementation order:

1. Repository documentation and initial commit
2. AWS Load Balancer Controller
3. Karpenter controller
4. Karpenter `EC2NodeClass`
5. Karpenter `NodePool`
6. Karpenter provisioning validation
7. Argo CD
8. Sample application
9. Application ingress
10. Requests and limits
11. Readiness and liveness probes
12. PodDisruptionBudget
13. HorizontalPodAutoscaler
14. NetworkPolicy
15. GitHub Actions

Do not skip ahead unless explicitly requested.

## Kubernetes Management Standards

Prefer declarative resources committed to Git.

Use Helm for third-party Kubernetes platform add-ons.

Use Argo CD for long-term application and platform reconciliation after Argo CD is installed and validated.

Direct `kubectl apply` may be used only for controlled bootstrap or testing when explicitly approved.

Do not rely on manually created Kubernetes resources that are not represented in Git.

Every workload should eventually define:

* Namespace
* Resource requests
* Resource limits
* Readiness probe
* Liveness probe
* PodDisruptionBudget where appropriate
* HorizontalPodAutoscaler where appropriate
* NetworkPolicy
* Pod and container security settings
* Consistent labels
* Environment-specific values

## Helm Standards

Pin Helm chart versions.

Do not use an unpinned latest chart version.

Store reviewed values files in the relevant component directory.

Use separate values files for environment-specific configuration when required.

Before installation, show:

* Helm repository
* Chart name
* Chart version
* Namespace
* Release name
* Complete values file
* Complete install or upgrade command
* Validation commands
* Rollback command

Prefer:

```bash
helm upgrade --install
```

Use:

```bash
--atomic
--wait
--timeout
```

when appropriate.

## AWS Load Balancer Controller Standards

The controller must use the existing Terraform-managed IRSA role.

Do not create IAM policies or roles manually unless Terraform is proven to be missing a required dependency.

The Kubernetes service account must be explicitly configured.

Do not expose the AWS account ID or full IAM role ARN in committed documentation.

Use placeholders in documentation, for example:

```text
arn:aws:iam::<AWS_ACCOUNT_ID>:role/<ALB_CONTROLLER_ROLE_NAME>
```

The real ARN may be used only in local commands or generated local values that are not committed, unless the repository design intentionally retrieves it from a secure deployment system.

## Karpenter Standards

Karpenter must use:

* The existing Terraform-managed IRSA role
* The existing interruption queue
* Existing node IAM permissions
* Existing subnet discovery tags
* Existing security group discovery tags

Do not create duplicate AWS prerequisites manually.

Install and validate the Karpenter controller before creating `EC2NodeClass` or `NodePool` resources.

Start with conservative dev configuration.

Do not remove the existing EKS managed node group during initial Karpenter testing.

Karpenter controller pods must continue running on stable managed nodes during initial validation.

Node provisioning tests must use a controlled workload with explicit resource requests.

## Argo CD Standards

Install Argo CD only after AWS Load Balancer Controller and Karpenter are validated.

Start with the dev cluster.

Use declarative Argo CD projects and applications.

Avoid storing repository credentials directly in Git.

Do not enable broad automatic pruning or unrestricted cluster-wide access without reviewing the impact.

Applications should use Git as the source of truth.

## GitHub Actions Standards

GitHub Actions will be added only after the repository structure and Kubernetes deployment flow are proven manually.

Workflows should eventually support:

* YAML validation
* Helm linting
* Helm template validation
* Kubernetes manifest validation
* Security scanning
* Container image build
* Trivy image scanning
* ECR push
* GitOps values update

Use GitHub OIDC for AWS authentication.

Do not store long-lived AWS access keys in GitHub secrets.

Preserve existing GitLab support until GitHub Actions is fully verified.

## Security Rules

Never commit:

* AWS account IDs when avoidable
* Full IAM role ARNs in public documentation
* AWS credentials
* Access keys
* Session tokens
* GitHub tokens
* GitLab tokens
* Kubernetes bearer tokens
* Kubeconfig files
* Private keys
* TLS private keys
* Secrets Manager values
* SSM SecureString values
* Private bucket names
* Sensitive queue URLs
* Database credentials
* Private repository credentials

Use placeholders in documentation:

```text
<AWS_ACCOUNT_ID>
<AWS_REGION>
<EKS_CLUSTER_NAME>
<IAM_ROLE_NAME>
<ECR_REPOSITORY>
<GITHUB_ORG>
<GITHUB_REPOSITORY>
```

Kubernetes Secrets must not contain real secret values in Git.

Prefer external secret-management integration for production-style designs.

## Validation Requirements

Before committing Kubernetes or Helm changes, run the relevant checks.

Examples:

```bash
helm lint
helm template
kubectl apply --dry-run=client
kubectl diff
```

When supported, also use schema validation tools such as:

```bash
kubeconform
```

After deployment, verify:

```bash
kubectl get pods -n <namespace>
kubectl get deployment -n <namespace>
kubectl get serviceaccount -n <namespace>
kubectl describe deployment <name> -n <namespace>
kubectl logs deployment/<name> -n <namespace>
helm status <release> -n <namespace>
```

For cluster-wide resources, inspect the exact diff before applying.

## Safety Rules

Stop immediately if an unexpected cluster-wide change appears.

Examples include:

* Unexpected deletion
* Namespace-wide replacement
* CRD removal
* IAM-related authentication failure
* Existing managed-node disruption
* Large-scale pod eviction
* Unexpected load balancer creation
* Unexpected public exposure
* Changes outside the dev environment

Do not run destructive commands without explicit approval.

Do not use:

```bash
kubectl delete --all
kubectl replace --force
helm uninstall
terraform destroy
git reset --hard
git clean -fd
```

unless the exact impact has been explained and explicitly approved.

## Git Standards

Keep commits focused on one component or logical change.

Use descriptive commit messages, for example:

```text
docs: add repository operating guidelines
feat(alb-controller): add dev Helm values
feat(karpenter): add controller Helm configuration
feat(karpenter): add dev node class and node pool
feat(argocd): add dev bootstrap configuration
```

Review before committing:

```bash
git status
git diff --check
git diff
```

Do not commit local plans, generated credentials, kubeconfig files, temporary manifests, or sensitive output.

## Current Priority

The immediate next steps are:

1. Complete repository documentation.
2. Review all initial files.
3. Create and push the initial commit.
4. Inspect Terraform outputs for the AWS Load Balancer Controller.
5. Inspect the current Kubernetes cluster for any existing controller installation.
6. Propose the exact AWS Load Balancer Controller Helm configuration.
7. Wait for approval before installation.
