# Log Output and Ping-pong on GKE

`kubectl` should be connected to GKE cluster with Gateway API enabled

## Deploy

Ensure that any ingress is deleted from the cluster

```bash
kubectl apply -f namespace.yaml
kubectl apply -f manifests
kubectl -n exercises get gateway log-output-ping-pong-gateway --watch
```

## Verify

Once the gateway has an `ADDRESS` and `PROGRAMMED` is `True`, we can use:

- `http://ADDRESS/` log output
- `http://ADDRESS/pingpong` increments the counter and shows the previous value
- `http://ADDRESS/pingpong/pings` current amount in plain text.
