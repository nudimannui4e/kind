```bash
k create ns awx-helm
```
```bash
helm install postgres15 oci://registry-1.docker.io/bitnamicharts/postgresql \
  -n awx-helm \
  --set auth.username=awx \
  --set auth.password=awxpass123 \
  --set auth.database=awx \
  --set image.tag=15
  ```
