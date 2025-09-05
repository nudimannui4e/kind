Kind - local mini-kubernetes cluster
====================================

Instalation via brew:
```bash
brew install kind
```
Kind required docker (docker-desktop)

Create cluster
```bash
kind create cluster -f kind-configuration.yaml
```

Switch kubectl context
```bash
kubectl config get-context # kind-kind
kubectl config rename-context kind-kind kind
kubectl config use-context kind
```

Install helm and install cert-manager
```bash
helm install \
  cert-manager oci://quay.io/jetstack/charts/cert-manager \
  --version v1.18.2 \
  --namespace cert-manager \
  --create-namespace \
  --set crds.enabled=true
```

Install nginx-ingress:
```bash
kubectl apply -f infra/nginx/deploy.yaml
```

Install Gitea:
```bash
cd helm-chart/gitea/
kubectl create ns gitea
helm -n gitea install gitea . -f values-kind.yaml
```

Enjoy!
