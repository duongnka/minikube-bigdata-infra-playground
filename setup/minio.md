### Install MinIO

1. Add helm chart

``` bash
helm repo add minio https://charts.min.io/
helm repo update
```

2. Create a namespace

``` bash
kubectl create namespace minio
```

3. Install MinIO

``` bash
helm install minio minio/minio \
  --namespace minio \
  --set mode=standalone \
  --set replicas=1 \
  --set rootUser=admin,rootPassword=password \
  --set persistence.enabled=false \
  --set resources.requests.memory=512Mi

# For production, you’d want --set persistence.enabled=true
```

4. Check the deployment

``` bash
kubectl get pods -n minio
```

5. Expose the MinIO

``` bash
kubectl port-forward svc/minio -n minio 9000:9000
kubectl port-forward svc/minio-console -n minio 9001:9001
```