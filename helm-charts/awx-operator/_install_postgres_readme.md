```bash
helm install postgres15 oci://registry-1.docker.io/bitnamicharts/postgresql \
  -n awx-2 \
  --set auth.username=awx \
  --set auth.password=awxpass123 \
  --set auth.database=awx \
  --set image.tag=15
  ```
