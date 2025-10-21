### Install the latest minikube stable release on x86-64 Linux using binary download:

``` bash
curl -LO https://github.com/kubernetes/minikube/releases/latest/download/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube && rm minikube-linux-amd64
```

### Start cluster

``` bash
minikube start --cpus 8 --memory 8192
```

### Interact with cluster

``` bash
minikube kubectl -- get po A
# create alias
alias kubectl="minikube kubectl --"
```

### Stop cluster

``` bash
minikube stop           # stop
minikube delete --all   # delete
```
