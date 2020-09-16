# Summary

First thing first, we need to (Enable Kubernetes)[https://docs.docker.com/docker-for-windows/#kubernetes] in Docker Desktop for Windows. Once we do that we need to execute the commands:
```kubernetes
kubectl config get-contexts
kubectl config use-context docker-desktop
```