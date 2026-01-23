# Final KodeKloud EKS Setup Strategy (2026)

This guide combines the practical, battle-tested KodeKloud workaround with a clean conceptual overview.

If you see `iam:PassRole` or `sts:TagSession` errors, the playground's security policy is blocking EKS **Auto Mode**. The fix is simple: disable Auto Mode and use **Standard** setup with **pre-approved IAM role names**.

---

## Overview

Setting up Amazon EKS requires:

1. Correct IAM roles  
2. Creating the cluster with the right mode and networking  
3. Adding compute capacity (node group)  
4. Verifying everything works

KodeKloud adds one constraint: **you must use specific role names and avoid Auto Mode**.

---

## 1. Create the IAM Roles (Required “Magic” Names)

Create these **manually** in the IAM Console. Do not change the names.

### Cluster Role

**Name:** `eksClusterRole`  
**Trusted Entity:** AWS Service → EKS → EKS - Cluster  
**Permissions:**
- `AmazonEKSClusterPolicy`

### Node Role

**Name:** `AmazonEKSNodeRole`  
**Trusted Entity:** AWS Service → EC2  
**Permissions:**
- `AmazonEKSWorkerNodePolicy`
- `AmazonEC2ContainerRegistryReadOnly`
- `AmazonEKS_CNI_Policy`

These roles allow the cluster and EC2 worker nodes to call AWS services correctly.

---

## 2. Create the Cluster (Disable Auto Mode)

In the EKS Console:

1. **Mode Selection**
   - Select **Standard**  
   - Or explicitly turn **OFF Auto Mode**

   This prevents AWS from trying to create service-linked roles that KodeKloud blocks.

2. **Cluster Service Role**
   - Choose: `eksClusterRole`

3. **Networking**
   - Use the **default VPC**
   - Select **all available subnets**

4. **Create**
   - Wait until status becomes **Active** (10–15 minutes)

---

## 3. Add Compute Capacity (Node Group)

After the cluster is Active:

1. Open your cluster → **Compute** tab  
2. Click **Add node group**

Use:

- **Name:** `my-nodes`
- **Node IAM Role:** `AmazonEKSNodeRole`
- **Subnets:** defaults
- Click through → **Create**

This creates the EC2 worker nodes for Kubernetes.

---

## 4. Verify Using CloudShell

Open **AWS CloudShell** and run:

```bash
# Connect kubectl to your cluster
aws eks update-kubeconfig --region <your-region> --name <your-cluster-name>

# Verify nodes
kubectl get nodes
