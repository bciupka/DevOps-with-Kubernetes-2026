# The Project on GKE

`kubectl` should be connected to a GKE cluster with Gateway API enabled.
Run the commands from this directory.

## Deploy (manual)

```bash
kubectl apply -k .
kubectl -n project get gateway the-project-gateway --watch
```

## Deploy (GH actions)

App is going to be auto-deployed with a push to this repo. GH actions workflow is set up. It may take a few minutes to complete.
It is essential to give the GKE nodes a permission to download images from Google Artifact Repository.
Each branch is automatically deployed to a separate namespace. The main branch uses "project" namespace.

```bash
kubectl -n <namespace> get deployments --watch # gateway can have its public ID from previous rollout
```

## Verify

Once the gateway has an `ADDRESS` and `PROGRAMMED` is `True`, we can use the following endpoints.

- `http://ADDRESS/` opens the app. Add a todo and reload the page to verify it was saved.
- `http://ADDRESS/api/image` returns the cached image.
- `GET http://ADDRESS/api/todos` returns the todo list as JSON.
- `POST http://ADDRESS/api/todos` creates a todo.

## Namespace auto deletion

Deleting a branch automatically triggers a workflow that deletes a corresponding Kubenetes namespace with all its resources.

To verify deletion:

```bash
git push origin --delete <branch-name>
kubectl get namespaces
```

## Backup (Todo DB)

There is an automated backup for Todo Database. It is set as a CronJob that runs daily at midnight UTC.
Backup is stored in a Google Cloud Storage Bucket.

It works only on a main branch (if deployed automatically). Kustomize YAML doesn't include it by default.
It uses Workload Identity Federation to GKE to authenticate without using service account key.

CronJob is secured from overlapping jobs with `concurrencyPolicy` set to `Forbid`.

## Resource requests and limits

Resources requests and limits are set for containers in corresponding YAMLs. These values are set by observing actual usage and historical usage with Metrics Explorer at GCP.

## Logs Explorer

[Logs Explorer screenshot](./logs_explorer_screenshot.png) shows a log from Todo Backend after adding an example Todo.
