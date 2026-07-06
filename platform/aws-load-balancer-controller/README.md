# AWS Load Balancer Controller

This component installs AWS Load Balancer Controller into the EKS cluster.

## Purpose

The controller watches Kubernetes resources such as:

- Ingress
- Service
- TargetGroupBinding

It can create and manage AWS load balancers.

Installing the controller alone does not create an ALB.

An ALB is created later when an application uses an Ingress with:

```yaml
ingressClassName: alb
Helm configuration

Helm chart:

eks/aws-load-balancer-controller

Pinned chart version:

3.4.0

Namespace:

kube-system

Values file:

platform/aws-load-balancer-controller/values-dev.yaml
AWS values

The IAM role ARN and VPC ID are not committed to Git.

They are read from the Terraform repository before installation.

ROLE_ARN=$(terraform -chdir=../aws-eks-platform-terraform/environments/dev \
  output -raw load_balancer_controller_role_arn)

VPC_ID=$(terraform -chdir=../aws-eks-platform-terraform/environments/dev \
  state show module.vpc.aws_vpc.main |
  awk -F'"' '/^[[:space:]]*id[[:space:]]*=/{print $2}')
Install or upgrade
helm upgrade --install aws-load-balancer-controller \
  eks/aws-load-balancer-controller \
  --version 3.4.0 \
  --namespace kube-system \
  -f platform/aws-load-balancer-controller/values-dev.yaml \
  --set-string "serviceAccount.annotations.eks\.amazonaws\.com/role-arn=${ROLE_ARN}" \
  --set-string "vpcId=${VPC_ID}" \
  --wait \
  --timeout 5m
Verify
kubectl get pods -n kube-system | grep load-balancer
helm status aws-load-balancer-controller -n kube-system
kubectl get serviceaccount aws-load-balancer-controller \
  -n kube-system \
  -o yaml

Expected result:

Two controller pods are Running
Helm release is deployed
ServiceAccount contains the IRSA annotation
IngressClass alb exists

After saving, run only:

```bash
cat platform/aws-load-balancer-controller/README.md