
### Full Step-by-Step: Deploying MLflow on kind with External RDS PostgreSQL(on AWS)

1. **Create AWS RDS PostgreSQL Instance**
   - Instance: `postgres-mlflow`
   - Endpoint: `postgres-mlflow.cs3uqgsawx71.us-east-1.rds.amazonaws.com:5432`
   - Set **Publicly accessible: Yes**
   - Configured security group to allow inbound PostgreSQL (5432) from your IP (and temporarily 0.0.0.0/0 for testing)

2. **Test Local Connection to RDS**
   ```powershell
   psql -h postgres-mlflow.cs3uqgsawx71.us-east-1.rds.amazonaws.com -p 5432 -U postgres
   ```

3. **Installed kind (Kubernetes IN Docker)**
   - Used Chocolatey: `choco install kind`
   - Verified: `kind version`

4. **Created Local Kubernetes Cluster**
   ```powershell
   kind create cluster --name production-mlflow-setup
   ```

5. **Installed Helm**
   - Used Chocolatey: `choco install kubernetes-helm`
   - Verified: `helm version`

6. **Added Helm Repository and Created Namespace**
   ```powershell
   helm repo add community-charts https://community-charts.github.io/helm-charts
   helm repo update
   kubectl create namespace mlflow
   ```

7. **First Helm Install Attempt (with databaseMigration=true)**
   - Failed with **Init:CrashLoopBackOff** (init container couldn't connect or migrate)

8. **Uninstalled and Reinstalled with Migration Disabled**
   ```powershell
   helm uninstall mlflow -n mlflow

   helm install mlflow community-charts/mlflow --namespace mlflow `
     --set backendPreStore.databaseMigration=false `
     --set backendStore.postgres.enabled=true `
     --set backendStore.postgres.host=postgres-mlflow.cs3uqgsawx71.us-east-1.rds.amazonaws.com `
     --set backendStore.postgres.port=5432 `
     --set backendStore.postgres.database=mlflow `
     --set backendStore.postgres.user=mlflow_user `
     --set backendStore.postgres.password=<userpassword>
   ```

9. **Diagnosed CrashLoopBackOff in Main Container**
   - Checked logs: `kubectl logs <pod> -n mlflow`
   - Found error: `permission denied for schema public` when creating tables

10. **Fixed PostgreSQL Permissions**
    - Connected as superuser (`postgres`)
    - Ran:
      ```sql
      CREATE DATABASE mlflow;  -- if not already done
      \c mlflow
      GRANT USAGE, CREATE ON SCHEMA public TO mlflow_user;
      ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT ALL ON TABLES TO mlflow_user;
      ```

11. **Restarted the Pod**
    ```powershell
    kubectl delete pod <pod-name> -n mlflow
    ```
    - New pod started and reached **1/1 Running**

12. **Exposed and Accessed the MLflow UI**
    - Checked service: `kubectl describe svc mlflow -n mlflow` → Port **80**
    - Port-forwarded:
      ```powershell
      kubectl port-forward svc/mlflow -n mlflow 5000:80
      ```
    - Opened browser: **http://localhost:5000**
    - Saw the MLflow Tracking UI successfully!

### Current Working State
- Local Kubernetes cluster via **kind**
- MLflow deployed via **Helm** (community-charts)
- Backend: **AWS RDS PostgreSQL** (external, production-like)
- UI accessible locally via port-forward

### Next Steps(for future upgrade):
- Configure **artifact storage** (S3 bucket for models/logs)
- Add Ingress for real access (or use cloud K8s like EKS)
