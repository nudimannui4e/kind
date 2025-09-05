Kind - local mini-kubernetes cluster
====================================

Instalation via brew:
```bash
brew install kind
```
Kind required docker (docker-desktop)

Create cluster
```bash
kind create cluster
```

Switch kubectl context
```bash
kubectl config get-context # kind-kind
kubectl config rename-context kind-kind kind
kubectl config use-context kind
```

Enjoy!
