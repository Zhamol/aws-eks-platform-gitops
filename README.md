# AWS EKS Platform GitOps

This repository manages the Kubernetes and GitOps layer for the AWS EKS platform lab.

The AWS infrastructure is managed in a separate Terraform repository:

```text
../aws-eks-platform-terraform
```

## Responsibility

Terraform manages:

* VPC
* EKS cluster
* Managed node groups
* IAM roles and policies
* IRSA roles
* Karpenter AWS prerequisites
* AWS Load Balancer Controller IAM prerequisites
* ECR repositories

This GitOps repository manages:

* Kubernetes platform add-ons
* Helm values
* Karpenter NodePool and EC2NodeClass
* Argo CD
* Application Helm charts
* Environment configuration
* GitHub Actions workflows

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

## Environments

Current environment:

```text
dev
```

Current Kubernetes context:

```text
terraform-lab-dev
```

Staging will be added later.

## Planned Order

1. AWS Load Balancer Controller
2. Karpenter
3. EC2NodeClass and NodePool
4. Argo CD
5. Sample application
6. Ingress
7. Requests and limits
8. Probes
9. PodDisruptionBudget
10. HPA
11. NetworkPolicy
12. GitHub Actions

## Main Design

Terraform creates AWS infrastructure.

Helm installs Kubernetes platform tools.

Argo CD watches Git and applies Kubernetes changes.

GitHub Actions will later build images, scan them, push them to ECR, and update GitOps configuration.

Git should be the source of truth for Kubernetes resources.
