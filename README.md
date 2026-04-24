# 🚀 Kubernetes Ingress on AWS EKS (Fargate) with AWS Load Balancer Controller

## 📌 Project Overview

This project demonstrates how to expose a Kubernetes application to the internet using **Ingress** on AWS EKS with Fargate, powered by the AWS Load Balancer Controller.

I deployed a sample **2048 game application** and configured an **Application Load Balancer (ALB)** to route external traffic to Kubernetes services using Ingress rules.

---

## 🧩 Architecture

```
User → ALB (Ingress) → Service → Pods (2048 App)
```

### Components:

- **Ingress** → Defines HTTP routing rules
- **AWS Load Balancer Controller** → Creates & manages ALB in AWS
- **Service (NodePort)** → Exposes pods internally
- **Pods** → Runs the 2048 game container

---

## ⚙️ Tech Stack

- Kubernetes (EKS)
- AWS EKS (Fargate)
- AWS Load Balancer Controller
- Ingress (ALB)
- `eksctl`
- `kubectl`
- Docker (public image)

---

## 🏗️ Cluster Configuration

- Region: `ap-south-1`
- Kubernetes Version: `1.34`
- Fargate Profile:
  - `default`
  - `kube-system`

- VPC CIDR: `192.168.0.0/16`
- Public Cluster Endpoint

---

## 🚀 Deployment Steps

### 1. Create EKS Cluster

```bash
eksctl create cluster -f cluster.yaml
```

---

### 2. Install AWS Load Balancer Controller

- Created IAM policy (`iam_policy.json`)
- Attached required permissions
- Deployed controller to cluster

---

### 3. Deploy Application

```bash
kubectl apply -f 2048-full.yaml
```

---

## 📄 Kubernetes Manifests

### 🔹 Namespace + Deployment

- Namespace: `game-2048`
- Replicas: `5`
- Image: `public.ecr.aws/l6m2t8p7/docker-2048:latest`

---

### 🔹 Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: service-2048
  namespace: game-2048
spec:
  type: NodePort
  selector:
    app.kubernetes.io/name: app-2048
  ports:
    - port: 80
      targetPort: 80
```

---

### 🔹 Ingress (ALB)

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ingress-2048
  namespace: game-2048
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
spec:
  ingressClassName: alb
  rules:
    - http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: service-2048
                port:
                  number: 80
```

---

## 🌐 How It Works

1. User sends request to ALB endpoint
2. Ingress rules route traffic
3. ALB forwards request to Kubernetes Service
4. Service routes traffic to one of the Pods
5. User sees the 2048 game in browser

---

## 📸 Output

After deployment, the AWS Load Balancer Controller automatically provisions an **Application Load Balancer**.

Access the application via:

```bash
kubectl get ingress -n game-2048
```

Use the ALB DNS URL in your browser.

---

## 🔐 IAM Policy Note

The IAM policy used in this project is based on AWS documentation and is intentionally broad for learning purposes.

In production environments, permissions should follow the principle of least privilege and be scoped to specific resources.

---

## 📚 Reference

- Tutorial followed: [Abhishek Veeramalla](https://www.youtube.com/watch?v=RRCrY12VY_s)

---
