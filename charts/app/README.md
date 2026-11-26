# app

![Version: 0.1.1](https://img.shields.io/badge/Version-0.1.1-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: 1.0.0](https://img.shields.io/badge/AppVersion-1.0.0-informational?style=flat-square)

Helm chart for full-stack application

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| backend.image | string | `"docker.io/samvel27/peoplehub-backend:v1"` | Backend container image |
| backend.replicas | int | `2` | Number of backend replicas |
| frontend.image | string | `"docker.io/samvel27/peoplehub-frontend:v2"` | Frontend container image |
| frontend.replicas | int | `2` | Number of frontend replicas |
| mysql.auth.database | string | `"app"` | Name of the MySQL database |
| mysql.auth.password | string | `""` | MySQL application password (set during installation) |
| mysql.auth.rootPassword | string | `""` | MySQL root password (set during installation) |
| mysql.auth.username | string | `"app"` | MySQL application username |
| mysql.image | string | `"mysql:8.4"` | MySQL container image |
| mysql.path | string | `"/var/lib/app-helm/mysql"` | Local directory for persistent MySQL storage |
| mysql.workerHost | string | `"ip-172-31-33-85"` | Kubernetes node hostname where MySQL data is stored |
| routing.gatewayClass | string | `"nginx"` | GatewayClass used for Gateway API routing |
| routing.host | string | `"app.54.93.207.243.sslip.io"` | Hostname used to access the application |
| routing.ingressClass | string | `"nginx"` | IngressClass used for Ingress routing |
| routing.tls.enabled | bool | `false` | Enable HTTPS/TLS |
| routing.tls.secretName | string | `"app-tls"` | Name of the Kubernetes Secret containing the TLS certificate |
| routing.type | string | `"gateway"` | Routing method: gateway or ingress |

