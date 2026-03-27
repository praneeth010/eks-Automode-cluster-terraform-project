# AWS EKS Terraform Project (Reusable)

## 🚀 Step-by-Step Guide

### 1. Initialize Terraform
```
terraform init
```

### 2. Validate Code
```
terraform validate
```

### 3. Plan Infrastructure
```
terraform plan
```

### 4. Apply Infrastructure
```
terraform apply
```

### 5. Configure kubectl
```
aws eks update-kubeconfig --region ap-south-1 --name eks-auto-cluster
```

### 6. Verify Cluster
```
kubectl get nodes
```

---

## 📦 What This Project Creates

### VPC
- CIDR: 10.0.0.0/16
- Public Subnets (ALB, NAT)
- Private Subnets (Apps, DB)
- Internet Gateway

### EKS
- IAM Role
- EKS Cluster
- Runs in private subnets

---

## 📁 Structure
```
eks-terraform/
│
├── main.tf
├── variables.tf
├── outputs.tf
├── providers.tf
│
└── modules/
    ├── vpc/
    └── eks/
```

---

## 🔥 Next Improvements
- NAT Gateway
- Node Groups / Auto Mode
- ALB Ingress
- Monitoring
"# eks-Automode-cluster-terraform-project" 
