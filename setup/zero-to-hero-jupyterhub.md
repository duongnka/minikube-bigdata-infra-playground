### Install JupyterHub

``` bash
helm repo add jupyterhub https://hub.jupyter.org/helm-chart/
helm repo update
```

``` bash 
helm upgrade --cleanup-on-fail \
  --install jupyterhub jupyterhub/jupyterhub \
  --namespace jupyterhub \
  --create-namespace \
  --version=4.3.1 \
  --values jupyterhub/config.yaml
```

### port-forward traffic to the k8s service proxy-public

``` bash
kubectl --namespace=jupyterhub port-forward service/proxy-public 8080:http
```

### Access JupyterHub

``` bash
kubectl --namespace jupyterhub get service proxy-public --output jsonpath='{.status.loadBalancer.ingress[].ip}'
```