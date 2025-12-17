# MLflow Tracking Server on Kubernetes with PostgreSQL Backend


This repository documents the setup and usage of a production-style MLflow Tracking Server deployed locally using Kubernetes (via kind) and backed by an AWS RDS PostgreSQL database.

The goal is to simulate a scalable MLOps environment for experiment tracking, model registry, and run comparisons—perfect for learning production workflows.

Architecture OverviewLocal Kubernetes Cluster: Created with kind (Kubernetes IN Docker)

MLflow Deployment: Via Helm chart (community-charts/mlflow)

Backend Store: External AWS RDS PostgreSQL (for metadata persistence)

Access: Port-forward to view the MLflow UI locally

This matches common production patterns where the tracking server runs in Kubernetes with a managed database backend.

PrerequisitesDocker Desktop (running)

AWS account with RDS PostgreSQL instance (publicly accessible)

Tools installed: kind, kubectl, helm


<img width="1335" height="622" alt="image" src="https://github.com/user-attachments/assets/97977a22-c7b0-41af-bb7d-b9b4fe09e3cc" />

Detailed instruction are at install_kubernetes_postgres_mlflow.md

Usage after install is done:

Open: http://localhost:5000

  Once the server is running, you can log experiments manually via the UI or programmatically (Python SDK).


  <img width="2887" height="510" alt="image" src="https://github.com/user-attachments/assets/7ca98831-f49a-4383-8d6d-44ef09e41f16" />

The experiment logging screen looks like this:
<img width="3767" height="1285" alt="image" src="https://github.com/user-attachments/assets/3a2dcf74-9495-4146-85c1-a1e2e02012f8" />

Comparing Experiment RunsSelect multiple runs to compare metrics, parameters, and artifacts side-by-side.



<img width="1242" height="570" alt="image" src="https://github.com/user-attachments/assets/d7093254-34cf-4c68-b8ab-38ba1fdef032" />
