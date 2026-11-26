# PeopleHub

A minimal full-stack CRUD application built with **Nuxt 4 (Vue 3), FastAPI, and MySQL 8.4**, deployed to Kubernetes using Helm.

## Architecture

- **Frontend:** Nuxt SPA served by NGINX.
- **Backend:** FastAPI REST API.
- **Database:** MySQL with persistent storage.
- **Kubernetes:** Deployments, StatefulSet, Services, Secret, and Gateway API or Ingress routing.

## Container Images

- `samvel27/peoplehub-frontend:v2`
- `samvel27/peoplehub-backend:v1`

## Helm Installation

**Prerequisites:** Kubernetes, Helm, Gateway API implementation or Ingress controller, and local storage on a worker node.

```bash
helm repo add mycharts https://samvel27.github.io/helm-charts
helm repo update
```

```bash
helm install demo mycharts/app \
  -n app-helm --create-namespace \
  --set mysql.workerHost=YOUR_WORKER_NODE \
  --set mysql.path=/var/lib/app-helm/mysql \
  --set routing.host=YOUR_HOSTNAME \
  --set-string mysql.auth.rootPassword="$(openssl rand -hex 16)" \
  --set-string mysql.auth.password="$(openssl rand -hex 16)"
```

Replace the cluster-specific values before installation. The MySQL storage directory must already exist on the selected node.

For all configuration options, see [Helm chart documentation](charts/app/README.md).

## Helm Management

```bash
helm upgrade demo mycharts/app -n app-helm --reuse-values
helm history demo -n app-helm
helm uninstall demo -n app-helm
```

## API

| Method | Endpoint | Action |
|---|---|---|
| GET | `/api/people` | List people |
| GET | `/api/people/{id}` | Get person |
| POST | `/api/people` | Create person |
| PUT | `/api/people/{id}` | Update person |
| DELETE | `/api/people/{id}` | Delete person |