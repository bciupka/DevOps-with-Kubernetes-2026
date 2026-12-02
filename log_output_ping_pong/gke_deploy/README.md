# Log Output and Ping-pong on GKE

`kubectl` should be connected to GKE cluster

## Deploy

```bash
kubectl apply -f namespace.yaml
kubectl apply -f manifests
kubectl -n exercises get ingress log-output-ping-pong-ingress --watch
```

## Verify

Once the ingress has an `ADDRESS`, we can use:

- `http://ADDRESS/` log output
- `http://ADDRESS/pingpong` increments the counter and shows the previous value
- `http://ADDRESS/pingpong/pings` current amount in plain text.
