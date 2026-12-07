# Contexto do Projeto: crud-k8s-lab

## Objetivo
Projeto de aprendizado prático de Kubernetes. Uma aplicação Java/Spring Boot é deployada progressivamente usando Docker Compose, YAMLs puros e Helm Charts, com observabilidade, logs centralizados e gerenciamento.

## Stack

### Aplicação
- Java 17, Spring Boot 3.2.5, Maven
- Pacote base: `com.lab.crud`
- Estrutura: `controller/`, `model/`, `repository/`, `config/`
- Métricas: Micrometer + Prometheus (endpoint `/actuator/prometheus`)
- Logs: JSON via logstash-logback-encoder (profile `json`)
- Object storage: MinIO SDK 8.5.9 (compatível S3)
- Banco: PostgreSQL via Spring Data JPA

### Infraestrutura
- Registry local Docker: `localhost:5000` (WSL) / `localhost:5001` (Mac)
- Kubernetes: K3s (WSL) / Docker Desktop (Mac)
- Ingress Controller: Traefik (WSL/K3s) / NGINX (Mac/Docker Desktop)
- Helm chart próprio: `helm/crud-app/`
- Namespace principal: `crud-lab`
- Namespace observabilidade: `monitoring`

## Serviços e hostnames

| Serviço | Hostname | Port-forward |
|---------|----------|--------------|
| App (API) | app-a.local, app-b.local, app-c.local | - |
| pgAdmin | pgadmin.local | localhost:5050 |
| SeaweedFS (S3) | minio-console.local | localhost:9000 |
| Kibana | kibana.local | localhost:5601 |
| Grafana | - | localhost:3000 |
| Prometheus | - | localhost:9091 |

## Credenciais padrão
- PostgreSQL: `postgres` / `postgres`, banco `crudlab`
- pgAdmin: `admin@admin.com` / `admin`
- SeaweedFS: `minioadmin` / `minioadmin`, bucket `produtos`
- Grafana: `admin` / `admin`

## Helm release
- Nome da release: `crud-lab`
- Chart: `./helm/crud-app`
- App label gerada: `crud-lab-app`
- Prometheus job: `crud-lab-app`
