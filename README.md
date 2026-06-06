# GitOps Platform

A production-grade GitOps infrastructure platform for deploying and managing cloud-native workloads using declarative configuration and automated reconciliation.

This repository provides a complete Kubernetes-based platform including high availability networking, ingress management, TLS automation, PostgreSQL clustering, identity management, monitoring, and GitOps-based continuous delivery using Argo CD.

# Overview

This platform is designed around GitOps principles where Git is the single source of truth for infrastructure and application state. All components are deployed and managed declaratively via Argo CD.

Key capabilities include:

High Availability Kubernetes networking
Load balancing using MetalLB
NGINX Ingress Controller
Automated TLS certificate management (cert-manager + Cloudflare DNS)
Secure secret handling using Sealed Secrets
Cloud-native PostgreSQL (CNPG)
Identity and access management with Keycloak
Full observability stack (Prometheus + Grafana)
Network segmentation using Kubernetes Network Policies
GitOps continuous delivery using Argo CD

# Architecture

The platform is organized into modular layers:

1. Infrastructure Layer

Core cluster services and foundational components:

MetalLB for bare-metal load balancing
NGINX Ingress Controller for traffic routing
cert-manager for TLS automation
Sealed Secrets for secure secret storage
kube-prometheus-stack for monitoring and alerting
2. Data Layer

Stateful services and databases:

CloudNativePG (CNPG) PostgreSQL cluster
Secure database credentials stored as Sealed Secrets
3. Identity Layer

Authentication and authorization services:

Keycloak deployment
Realm configuration automation
Ingress + service exposure for SSO
4. Security Layer

Cluster-wide network policies:

Default deny-all policy
Controlled ingress rules
Database access isolation policies
5. GitOps Delivery Layer

Argo CD application definitions:

Infrastructure application (infra-app.yaml)
Database application (db-app.yaml)
Keycloak application (keycloak-app.yaml)
Monitoring application (monitoring-app.yaml)

# Repository Structure
```
gitops-platform/
├── infrastructure/
│   ├── metallb/
│   │   └── metallb.yaml
│   ├── ingress-nginx/
│   │   └── ingress.yaml
│   ├── cert-manager/
│   │   ├── cluster-issuer.yaml
│   │   └── cloudflare-secret.yaml
│   ├── sealed-secrets/
│   │   └── controller.yaml
│   └── monitoring/
│       │   └── kube-prometheus-stack.yaml
│
├── secrets/
│   ├── keycloak-db-sealed.yaml
│   └── keycloak-admin-sealed.yaml
│
├── databases/
│   └── cnpg-cluster.yaml
│
├── keycloak/
│   ├── keycloak.yaml
│   ├── ingress.yaml
│   ├── service.yaml
│   └── realm/
│       ├── configmap.yaml
│       └── job.yaml
│
├── network-policies/
│   ├── deny-all.yaml
│   ├── allow-ingress.yaml
│   └── allow-db.yaml
│
└── argocd-apps/
    ├── infra-app.yaml
    ├── db-app.yaml
    ├── keycloak-app.yaml
    └── monitoring-app.yaml
```

# Security Design
All sensitive data is encrypted using Sealed Secrets
Default deny-all network posture enforced via Network Policies
TLS termination handled via cert-manager and Cloudflare DNS validation
External exposure controlled via NGINX Ingress

# GitOps Workflow
Developers push changes to Git repository
Argo CD detects changes automatically
Desired state is reconciled in the Kubernetes cluster
Infrastructure and applications are continuously synced

# Observability

The platform includes a full monitoring stack:

Prometheus for metrics collection
Grafana for visualization
Alertmanager for notifications
🗄️ Database

PostgreSQL is deployed using CloudNativePG (CNPG):

High availability cluster setup
Automated failover
Persistent storage
Secure secret integration

# Identity Management

Keycloak provides:

Centralized authentication (SSO)
Realm-based configuration
Secure ingress exposure
Automated configuration via Kubernetes jobs

# Requirements
Kubernetes cluster (v1.25+ recommended)
Argo CD installed
kubectl configured
MetalLB-compatible network (for bare metal setups)

# Philosophy

This platform follows:

GitOps-first operations
Immutable infrastructure
Declarative everything
Zero manual cluster changes
