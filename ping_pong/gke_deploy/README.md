# Ping-pong on GKE

`kubectl` should be connected to GKE cluster

## Deploy

```bash
kubectl apply -f namespace.yaml
kubectl apply -f manifests
kubectl -n exercises get svc pingpong-svc --watch
```

## Verify

Once the service has an `EXTERNAL-IP`, we can open `http://EXTERNAL-IP/pingpong` to increment the counter and view
previous value or `http://EXTERNAL-IP/pingpong/pings` to get amount in plain text.
