# Lab 11 — Install Argo CD with Helm

Install **[Argo CD](https://argo-cd.readthedocs.io/)** on the local kind cluster with the official **[argo-cd Helm chart](https://github.com/argoproj/argo-helm/tree/main/charts/argo-cd)**, expose the UI at `http://argocd.test.local`, then sync a first **Application** (the public guestbook example).

## Files

| Path | Purpose |
|------|---------|
| [`values.yaml`](values.yaml) | Helm values — Ingress host, `server.insecure`, Dex / notifications off |
| [`application-guestbook.yml`](application-guestbook.yml) | Argo CD `Application` — Git → namespace `guestbook` |
| [`guestbook-ingress.yml`](guestbook-ingress.yml) | Ingress for the synced guestbook UI |
| [`webapp/`](webapp/) | Helm chart — mongo-express web app + MongoDB + Ingress |
| [`webapp/values.yaml`](webapp/values.yaml) | Default values for the web app chart |
| [`webapp/values-dev.yaml`](webapp/values-dev.yaml) | Development overrides — namespace `webapp-dev` |
| [`webapp/values-staging.yaml`](webapp/values-staging.yaml) | Staging overrides — namespace `webapp-staging` |
| [`webapp/values-prod.yaml`](webapp/values-prod.yaml) | Production overrides — namespace `webapp-prod` |
| [`application-webapp.yml`](application-webapp.yml) | Argo CD `ApplicationSet` — generates one Application per environment |

## What this creates

| Resource | Name | Notes |
|----------|------|-------|
| Namespace | `argocd` | Helm release `argocd` |
| CRDs | `applications`, `applicationsets`, `appprojects` | Installed by the chart |
| Deployment | `argocd-server` | API + UI |
| StatefulSet | `argocd-application-controller` | Reconciles Applications |
| Deployment | `argocd-repo-server` | Clones Git, renders manifests |
| Deployment | `argocd-applicationset-controller` | ApplicationSet controller |
| Deployment | `argocd-redis` | Cache |
| Service + Ingress | `argocd-server` | UI at `http://argocd.test.local` |
| Application | `guestbook` | Tracks `argoproj/argocd-example-apps` path `guestbook` |
| Namespace | `guestbook` | Created on sync (`CreateNamespace=true`) |
| Deployment/Service | `guestbook-ui` | From Git |
| Ingress | `guestbook-ui` | host `guestbook.test.local` |

## Architecture

```mermaid
flowchart LR
  Browser["Browser / curl"]
  IC["ingress-nginx"]
  Ing["Ingress<br/>argocd.test.local"]
  Srv["argocd-server<br/>UI + API"]
  Ctrl["application-controller"]
  Repo["repo-server"]
  Git["Git<br/>example-apps"]
  App["Application<br/>guestbook"]
  GB["guestbook-ui<br/>guestbook.test.local"]

  Browser --> IC --> Ing --> Srv
  Srv --> Ctrl
  Ctrl --> App
  Ctrl --> Repo
  Repo -->|"clone / render"| Git
  Ctrl -->|"sync"| GB
  IC --> GB
```

## How it works

1. Helm installs Argo CD (non-HA) into `argocd`.
2. `server.insecure: true` makes `argocd-server` speak HTTP. nginx Ingress forwards to Service port **80**.
3. You log in as `admin` with the password from Secret `argocd-initial-admin-secret`.
4. The `guestbook` Application watches Git. The controller asks the repo-server for manifests, then applies them to the cluster.
5. With `automated` + `selfHeal`, Git is the source of truth: drift is corrected, deleted Git objects are pruned.

## Prerequisites

Same as lab1:

- kind cluster (`kind-dev`)
- ingress-nginx + MetalLB + `*.test.local` DNS
- **Helm** 3

```bash
helm version
```

## Install

From **repo root**:

```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update

helm upgrade --install argocd argo/argo-cd \
  --namespace argocd --create-namespace \
  --version 10.20.14 \
  -f lab11/values.yaml \
  --wait --timeout 5m
```

Chart **10.20.14** ships Argo CD **v3.6.7**.

Wait until the control plane is ready:

```bash
kubectl -n argocd rollout status deploy/argocd-server --timeout=180s
kubectl -n argocd rollout status deploy/argocd-repo-server --timeout=180s
kubectl -n argocd rollout status deploy/argocd-redis --timeout=120s
kubectl -n argocd rollout status statefulset/argocd-application-controller --timeout=180s
kubectl -n argocd get pods
```

Check Helm + Ingress:

```bash
helm status argocd -n argocd
kubectl -n argocd get deploy,sts,svc,ingress
kubectl -n argocd get ingress argocd-server
```

## Initial admin password

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath='{.data.password}' | base64 -d
echo
```

Username: `admin`

## Access

Open the UI:

```
http://argocd.test.local
```

```bash
curl -I http://argocd.test.local
```

Log in with `admin` and the password from the Secret above.

Optional — CLI (gRPC-Web through Ingress):

```bash
argocd login argocd.test.local --username admin --insecure --grpc-web
argocd app list
```

Port-forward fallback (no Ingress):

```bash
kubectl -n argocd port-forward svc/argocd-server 8080:80
# UI: http://127.0.0.1:8080
```

## First Application (guestbook)

After Argo CD is Ready:

```bash
kubectl apply -f lab11/application-guestbook.yml
kubectl -n argocd get application guestbook
```

Watch sync:

```bash
kubectl -n argocd get application guestbook -w
```

Expect `SYNC STATUS` **Synced** and `HEALTH` **Healthy**. Then:

```bash
kubectl -n guestbook get deploy,svc,pods
kubectl apply -f lab11/guestbook-ingress.yml
```

Open:

```
http://guestbook.test.local
```

```bash
curl -I http://guestbook.test.local
```

In the Argo CD UI, open **guestbook** — you should see `guestbook-ui` Deployment + Service.

### Self-heal demo

```bash
kubectl -n guestbook scale deploy/guestbook-ui --replicas=3
kubectl -n guestbook get deploy guestbook-ui -w
```

Argo CD should scale it back to the Git replica count.

## Helm chart ApplicationSet (web app + MongoDB)

The [`webapp/`](webapp/) directory is a Helm chart that deploys **mongo-express** and **MongoDB** with a persistent volume. The [`application-webapp.yml`](application-webapp.yml) **ApplicationSet** discovers every `lab11/webapp/values-*.yaml` file in Git and generates one Application for each file. Each Application applies its environment values on top of [`webapp/values.yaml`](webapp/values.yaml).

| Environment | Values file | Argo CD Application | Namespace | Web replicas | URL |
|-------------|-------------|---------------------|-----------|--------------|-----|
| Development | [`values-dev.yaml`](webapp/values-dev.yaml) | `webapp-dev` | `webapp-dev` | 2 | http://webapp-dev.test.local |
| Staging | [`values-staging.yaml`](webapp/values-staging.yaml) | `webapp-staging` | `webapp-staging` | 2 | http://webapp-staging.test.local |
| Production | [`values-prod.yaml`](webapp/values-prod.yaml) | `webapp-prod` | `webapp-prod` | 3 | http://webapp-prod.test.local |

Each values file sets `environment` and `namespace`. The ApplicationSet reads these fields to name the Application and choose its destination namespace. The `environment` value must match the file name, for example `environment: dev` in `values-dev.yaml`.

```mermaid
flowchart LR
  Git["Git k8s-labs<br/>lab11/webapp/values-*.yaml"] --> AS["ApplicationSet<br/>webapp-environments"]
  AS --> Dev["webapp-dev"]
  AS --> Staging["webapp-staging"]
  AS --> Prod["webapp-prod"]
  Dev --> DevNS["Namespace webapp-dev<br/>web + MongoDB"]
  Staging --> StagingNS["Namespace webapp-staging<br/>web + MongoDB"]
  Prod --> ProdNS["Namespace webapp-prod<br/>web + MongoDB"]
```

Preview the rendered charts locally:

```bash
for env in dev staging prod; do
  helm lint lab11/webapp -f lab11/webapp/values-$env.yaml
  helm template webapp lab11/webapp --namespace webapp-$env -f lab11/webapp/values-$env.yaml
done
```

Argo CD reads files from Git. Commit and push the `lab11/webapp/` chart to the `main` branch of the repository configured in `application-webapp.yml`. If you use a fork, change both `repoURL` fields in `application-webapp.yml` to your repository.

Then create the ApplicationSet:

```bash
kubectl apply -f lab11/application-webapp.yml
kubectl -n argocd get applicationsets,applications
```

All three generated Applications use manual sync. Open http://argocd.test.local, select **webapp-dev**, **webapp-staging**, or **webapp-prod**, and click **Sync**. Then check their status:

```bash
kubectl -n argocd get applications
for env in dev staging prod; do
  kubectl -n webapp-$env get deploy,svc,pods,pvc,ingress
done
```

Expect **Synced** and **Healthy**, then open the environment URL from the table above.

To change a deployment, edit that environment's values file, for example `web.replicas` in [`webapp/values-dev.yaml`](webapp/values-dev.yaml), and commit and push the change. Argo CD detects the change automatically, or you can request a refresh:

```bash
kubectl -n argocd annotate application webapp-dev argocd.argoproj.io/refresh=normal --overwrite
```

The Application will show **OutOfSync**. Click **Sync** in the Argo CD UI to deploy the change.

To add an environment, copy an existing values file to `values-<environment>.yaml`, set a unique `environment`, `namespace`, and `ingress.host`, then commit and push. Removing an environment values file deletes its generated Application and its resources.

### Migrate from the single webapp Application

If you previously deployed the single `webapp` Application, it remains in the `webapp` namespace after applying the ApplicationSet. The new environments start with separate, empty databases. Back up any data you need, then optionally remove the old deployment:

```bash
kubectl -n argocd delete application webapp --ignore-not-found
kubectl delete namespace webapp --ignore-not-found
```

## Upgrade values

Edit [`values.yaml`](values.yaml), then:

```bash
helm upgrade argocd argo/argo-cd \
  --namespace argocd \
  --version 10.20.14 \
  -f lab11/values.yaml \
  --wait --timeout 5m
```

## Cleanup

Deleting the ApplicationSet also deletes the generated Applications, their MongoDB persistent volumes, and their data.

```bash
kubectl delete -f lab11/application-webapp.yml --ignore-not-found --cascade=foreground
kubectl delete namespace webapp-dev webapp-staging webapp-prod --ignore-not-found
kubectl delete -f lab11/guestbook-ingress.yml --ignore-not-found
kubectl delete -f lab11/application-guestbook.yml --ignore-not-found
kubectl delete namespace guestbook --ignore-not-found

helm uninstall argocd -n argocd
kubectl delete namespace argocd --ignore-not-found
```

The chart keeps CRDs on uninstall (`crds.keep: true`). Remove them only if you are done with Argo CD on this cluster:

```bash
kubectl delete crd applications.argoproj.io applicationsets.argoproj.io appprojects.argoproj.io
```
