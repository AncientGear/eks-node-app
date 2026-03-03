# Node.js Application on EKS with ALB Ingress, ACM, and Cloudflare

This project demonstrates how to deploy a Node.js application on an Amazon EKS cluster, exposed via an Application Load Balancer (ALB) using the AWS Load Balancer Controller. It also covers configuring HTTPS using AWS Certificate Manager (ACM) and managing DNS with Cloudflare.

## Prerequisites

- [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) configured with appropriate permissions.
- [eksctl](https://eksctl.io/introduction/#installation) installed.
- [kubectl](https://kubernetes.io/docs/tasks/tools/) installed.
- [Helm](https://helm.sh/docs/intro/install/) installed (for AWS Load Balancer Controller).
- A domain managed by Cloudflare.

## Setup Instructions

### 1. Create EKS Cluster

Create the EKS cluster with ECR access and ALB ingress access enabled.

```bash
eksctl create cluster --full-ecr-access --alb-ingress-access --region us-east-1 --name my-cluster
```

### 2. Configure IAM OIDC Provider

Associate the IAM OIDC provider with the cluster to enable IAM Roles for Service Accounts (IRSA).

```bash
eksctl utils associate-iam-oidc-provider --region us-east-1 --cluster my-cluster --approve
```

### 3. Setup AWS Load Balancer Controller

#### Create IAM Policy

Download the IAM policy:

```bash
wget https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/main/docs/install/iam_policy.json
```

Create the IAM policy required for the AWS Load Balancer Controller key using the provided `iam-policy.json`.

```bash
aws iam create-policy \
    --policy-name AWSLoadBalancerControllerIAMPolicy \
    --policy-document file://iam-policy.json
```

_Note the ARN returned by this command for the next step._

#### Create IAM Service Account

Create a Kubernetes service account annotated with the IAM role ARN. Replace `YOUR_ARN` with your own ARN.

```bash
eksctl create iamserviceaccount \
  --cluster=my-cluster \
  --namespace=kube-system \
  --name=aws-load-balancer-controller \
  --attach-policy-arn=YOUR_ARN/AWSLoadBalancerControllerIAMPolicy \
  --override-existing-serviceaccounts \
  --region us-east-1 \
  --approve
```

#### Install Controller via Helm

Add the EKS repository and install the controller.

```bash
helm repo add eks https://aws.github.io/eks-charts
helm repo update

helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system \
  --set clusterName=my-cluster \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller
```

### 4. Deploy Application

Deploy the Node.js application deployment and NodePort service.

```bash
kubectl apply -f nginx-nodeport.yaml
```

The `nginx-nodeport.yaml` file contains:
- A Deployment `my-node-app-deployment` pulling the image from ECR.
- A Service `my-node-app-service` exposing port 80 (mapping to container port 3000).

### 5. Configure DNS and HTTPS

1.  **Request ACM Certificate**:
    - Go to AWS Certificate Manager (ACM) in the `us-east-1` region.
    - Request a public certificate for your domain (e.g., `k8s.example.com`).
    - Use DNS validation.
    - Copy the `CNAME` name and value provided by ACM.

2.  **Verify Domain in Cloudflare**:
    - In your Cloudflare dashboard for the domain, add the CNAME record provided by ACM to validate the certificate.
    - Make sure the certificate status in ACM changes to "Issued".

3.  **Update Ingress Manifest**:
    - Update `nginx-ingress.yaml` with your Certificate ARN and Hostname.
    - Current configuration uses ARN: `YOUR_CERTIFICATE_ARN`
    - Host: `k8s.example.com`

4.  **Deploy Ingress**:

    ```bash
    kubectl apply -f nginx-ingress.yaml
    ```

5.  **Final DNS Mapping**:
    - Get the ALB DNS name:
        ```bash
        kubectl get ingress
        ```
    - In Cloudflare, create a CNAME record mapping your host (e.g., `k8s`) to the ALB DNS name (e.g., `k8s-my-node-app-ingress-xxxx.us-east-1.elb.amazonaws.com`).
    - Ensure Cloudflare proxy status is set appropriately (usually "DNS only" for initial testing, or "Proxied" if you want Cloudflare features, but be aware of SSL modes).

## Files Description

- **`nginx-nodeport.yaml`**: Deployment and Service definitions for the Node.js application.
- **`nginx-ingress.yaml`**: Ingress resource defining usage of ALB, SSL termination, and routing rules.
- **`iam-policy.json`**: The IAM policy document defining permissions for the AWS Load Balancer Controller.
