# The Project on GKE

`kubectl` should be connected to a GKE cluster with Gateway API enabled.
Run the commands from this directory.

## Deploy

```bash
kubectl apply -k .
kubectl -n project get gateway the-project-gateway --watch
```

## Verify

Once the gateway has an `ADDRESS` and `PROGRAMMED` is `True`, we can use the following endpoints.

- `http://ADDRESS/` opens the app. Add a todo and reload the page to verify it was saved.
- `http://ADDRESS/api/image` returns the cached image.
- `GET http://ADDRESS/api/todos` returns the todo list as JSON.
- `POST http://ADDRESS/api/todos` creates a todo.
