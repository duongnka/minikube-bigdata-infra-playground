## Install spark operator on minikube

### Prerequisites
- Helm >= 3
- Kubernetes >= 1.16

### Installation

1. Add Helm Repo

``` bash
helm repo add spark-operator https://kubeflow.github.io/spark-operator

helm repo update
```

2. Install the chart

``` bash
# create a spark-operator release name on spark-operator namespace
helm install spark-operator spark-operator/spark-operator \
    --namespace spark-operator \
    --create-namespace \
    --set webhook.enable=false

helm status --namespace spark-operator spark-operator
```

3. Running the Examples

``` bash 
kubectl apply -f examples/spark-pi.yaml
kubectl get sparkapplication spark-pi -o=yaml
```