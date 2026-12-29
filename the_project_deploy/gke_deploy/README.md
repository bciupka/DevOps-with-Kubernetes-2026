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
git push origin --delete branch <name>
kubectl get namespaces
```

## Differences between DBaaS and DIY

Overall, DIY gives us more control over DB system but at the cost of more risks, more technical expertise and some inconveniences.

More detailed pros and cons:

### DBaaS

**Pros**

- easier and quicker startup
- many features available out-of-the-box (require minimal configuration), like HA, backups (on demand, auto, PITR)
- maintenance is largely the vendor’s responsibility
- full separation from an application cluster (lower blast radius)
- in-place major version upgrades available
- easy auto-scaling of a storage
- might be cheaper when we count engineers’ time

**Cons**

- more expensive infrastructure costs
- less control and freedom in choosing specific tooling around DB (also no guarantee for availability of all the DB engines to use)
- it’s harder to migrate to other vendor (vendor lock-in)
- limited extensibility with custom solutions

### DIY

**Pros**

- cheaper infrastructure costs
- full customization of manifests and configs
- freedom of choice for DB engine and all the tooling around
- extensibility available
- easier migration between cliud providers (full declarative approach, w/o some vendor-dependent setting, like storage class)
- flexibility of choosing updates and maintenance dates
- better availability of OS-level control over DB and its dependencies
- infrastructure consistency over application and DB (same tools for monitoring and managing a cluster)
- possibility of using same setup localy
- possibility of building internal DB platform to deploy / maintain etc. (self-made DBaaS)

**Cons**

- more complicated startup and maintenance (also more time-conuming)
- it’s harder to configure auto-scaling of a storage
- backups (scheduling, storage, retention, monitoring, recovery procedures etc.) need to be managed on our own
- greater responsibility for failures
- additional effort when configuring multi-zone HA, auto failover, replication

### Summary

DIY solutions have lower infrastructure costs, especially when we have an existing Kubernetes cluster (with enough available resources). DBaaS require per database instance payments. Those costs are usually higher than DIY infra but they allow to save a lot of engineers’ time. This time is needed not only to start up the instance but also to maintain it in case of failure or just to make changes / updates. So, the final cost might be actually lower with DBaaS.

DBaaS provides bunch of out-of-the-box backup mechanisms. Automated and on-demand backups, configurable retention policies and Point-In-Time-Recovery. These features can be configured with a web console with minimal effort. In DIY approach, we can use logical backups (like `pg_dump`), storage snapshots or physical backups (like `pg_basebackup`). PITR requires additional config (like WAL archiving config). With DIY we can also use some tools like pgBackRest for backup management or CloudNativePg, which can simplify High Availability DB configuration using Kubernetes native mechanisms. In DIY we have also freedom in choosing storage locations (like S3s) but all this flexibility costs us time to configure, maintain and monitor such a setup.
