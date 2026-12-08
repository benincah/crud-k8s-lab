# 🐄 Stack Avançada: Rancher + 🔍 EFK

> **Pré-requisito:** Conclua todas as etapas do guia da sua plataforma (etapas 1-9) antes de prosseguir.
> Certifique-se de que a stack base está rodando: `kubectl get pods -n crud-lab` todos Running.

Este guia adiciona à stack existente:
- **Rancher** — Plataforma de gerenciamento Kubernetes (substitui LENS como GUI, com RBAC, certificados TLS, multi-cluster)
- **EFK** (Elasticsearch + Fluentd + Kibana) — Centralização e busca de logs

> 💡 As etapas 10 e 11 do `README_wsl.md` e `README_mac.md` cobrem o mesmo conteúdo com comandos específicos por plataforma. Este documento serve como referência consolidada e conceitual.

---

## O que muda em relação à stack base?

| Componente | Stack Base | Stack Avançada |
|-----------|-----------|---------------|
| GUI K8s | LENS (desktop app) | **Rancher** (web, com RBAC) |
| Logs | `kubectl logs` (manual) | **EFK** (centralizado, pesquisável) |
| Métricas | Prometheus + Grafana | Prometheus + Grafana (mantém) |
| Object Storage | SeaweedFS (S3) | SeaweedFS (mantém) |
| Banco | PostgreSQL | PostgreSQL (mantém) |
| Certificados | Nenhum (HTTP) | **cert-manager** + TLS (HTTPS para Rancher) |

---

## Diferenças por plataforma

| Configuração | WSL (K3s) | Mac (Docker Desktop) |
|-------------|-----------|----------------------|
| Registry | `localhost:5000` | `localhost:5001` |
| Ingress Controller | `traefik` | `nginx` |
| hosts do Kibana | `<IP-DO-WSL> kibana.local` | `127.0.0.1 kibana.local` |
| hosts do Rancher | `<IP-DO-WSL> rancher.local` | `127.0.0.1 rancher.local` |
| Acesso Grafana | NodePort `<IP-WSL>:30300` | port-forward `localhost:3000` |

---

## Etapa A: 🔍 EFK — Centralização de Logs

> 📖 **Leia:** [`roteiro-efk.md`](roteiro-efk.md) — conceitos detalhados de Elasticsearch, Fluentd e Kibana

### O que é EFK?

```
[App logs → stdout] → [Fluentd coleta] → [Elasticsearch armazena] → [Kibana visualiza]
```

### Passo 1: Pull prévio das imagens pesadas

```bash
# ~1GB cada — baixar antes evita timeout do kubelet durante o deploy
docker pull docker.elastic.co/elasticsearch/elasticsearch:8.13.0
docker pull docker.elastic.co/kibana/kibana:8.13.0
```

### Passo 2: Rebuild da app

```bash
cd crud-k8s-lab
mvn clean package -DskipTests
docker build -t crud-k8s-lab:latest .

# WSL:
docker tag crud-k8s-lab:latest localhost:5000/crud-k8s-lab:latest
docker push localhost:5000/crud-k8s-lab:latest

# Mac:
# docker tag crud-k8s-lab:latest localhost:5001/crud-k8s-lab:latest
# docker push localhost:5001/crud-k8s-lab:latest
```

### Passo 3: Deploy do EFK

```bash
# O EFK já está no chart Helm (efk.enabled: true no values.yaml)
helm upgrade crud-lab ./helm/crud-app -n crud-lab
kubectl get pods -n crud-lab -w
```

### Passo 4: Restart da app

```bash
kubectl rollout restart deployment crud-lab-app -n crud-lab
kubectl rollout status deployment crud-lab-app -n crud-lab --timeout=60s
```

### Passo 5: Recriar Fluentd

```bash
# Remove pos_file para evitar reprocessar logs antigos em formato texto
kubectl exec -n crud-lab $(kubectl get pod -n crud-lab -l app=fluentd -o name | head -1) \
  -- rm -f /var/log/fluentd-containers.log.pos
kubectl delete pod -n crud-lab -l app=fluentd
sleep 15
```

### Passo 6: Configurar hostname

```bash
# WSL:
sudo sh -c 'echo "<IP-DO-WSL> kibana.local" >> /etc/hosts'

# Mac:
# sudo sh -c 'echo "127.0.0.1 kibana.local" >> /etc/hosts'
```

### Passo 7: Gerar logs e verificar

```bash
for i in $(seq 1 10); do curl -s http://app-a.local/api/produtos > /dev/null; done
sleep 10
kubectl exec -n crud-lab deploy/elasticsearch -- curl -s http://localhost:9200/_cat/indices
kubectl logs -n crud-lab -l app=fluentd --tail=5
```

### Passo 8: Acessar Kibana

> Se não tiver `kibana.local` no hosts do Windows/Mac, use port-forward:
> ```bash
> kubectl port-forward -n crud-lab svc/kibana 5602:5601 &
> ```
> Acesse http://localhost:5602

1. Acesse http://kibana.local (ou http://localhost:5602 via port-forward)
2. **Management > Stack Management > Kibana > Data Views**
3. **Create data view** → Name: `crud-app-logs`, Index pattern: `crud-app-logs-*`, Timestamp: `@timestamp`
4. **Save data view to Kibana**
5. **Menu (≡) > Analytics > Discover** → selecione `crud-app-logs`

### Consultas KQL úteis

```
level: "INFO"
logger_name: "com.lab.crud.controller.ProdutoController"
message: "produto"
level: "ERROR" AND message: "produto"
```

---

## Etapa B: 🐄 Rancher — Gerenciamento ☸️ Kubernetes

> 📖 **Leia:** [`roteiro-rancher.md`](roteiro-rancher.md) — conceitos de RBAC, TLS e cert-manager

### Instalar cert-manager

```bash
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.14.5/cert-manager.yaml
kubectl wait --for=condition=ready pod -l app.kubernetes.io/instance=cert-manager -n cert-manager --timeout=120s
kubectl get pods -n cert-manager
```

### Instalar Rancher

```bash
helm repo add rancher-stable https://releases.rancher.com/server-charts/stable
helm repo update

# WSL (K3s usa Traefik):
helm install rancher rancher-stable/rancher \
  -n cattle-system --create-namespace \
  --set hostname=rancher.local \
  --set bootstrapPassword=admin \
  --set ingress.ingressClassName=traefik \
  --set replicas=1

# Mac (Docker Desktop usa nginx):
# helm install rancher rancher-stable/rancher \
#   -n cattle-system --create-namespace \
#   --set hostname=rancher.local \
#   --set bootstrapPassword=admin \
#   --set ingress.ingressClassName=nginx \
#   --set replicas=1

kubectl get pods -n cattle-system -w
```

### Configurar hostname

```bash
# WSL:
sudo sh -c 'echo "<IP-DO-WSL> rancher.local" >> /etc/hosts'

# Mac:
# sudo sh -c 'echo "127.0.0.1 rancher.local" >> /etc/hosts'
```

### Primeiro acesso

> Se não tiver `rancher.local` no hosts do Windows, use port-forward:
> ```bash
> kubectl port-forward -n cattle-system svc/rancher 8443:443 &
> ```
> Acesse https://localhost:8443

1. Acesse https://rancher.local (ou https://localhost:8443) — aceite o certificado autoassinado
2. Password de bootstrap: `admin`
3. Defina nova senha: `adminadminadmin`
4. Aceite a URL do server

### Explorar o Rancher

| Seção | O que fazer |
|-------|-------------|
| **Cluster Management** | Ver cluster `local` |
| **Cluster Explorer** | Visão completa (substitui LENS) |
| **Workloads** | Ver pods, deployments |
| **Apps & Marketplace** | Instalar Helm charts pelo browser |
| **Users & Authentication** | Criar usuários, definir permissões (RBAC) |

---

## Resumo dos serviços

| Serviço | URL via Ingress | Port-forward (Windows) | Credenciais | Protocolo |
|---------|----------------|------------------------|-------------|-----------|
| App-A (API) | http://app-a.local/api/produtos | - | - | HTTP |
| App-B (API) | http://app-b.local/api/produtos | - | - | HTTP |
| App-C (API) | http://app-c.local/api/produtos | - | - | HTTP |
| pgAdmin | http://pgadmin.local | http://localhost:5050 | admin@admin.com / admin | HTTP |
| SeaweedFS (S3) | http://minio-console.local | http://localhost:9001 | minioadmin / minioadmin | HTTP |
| Kibana (logs) | http://kibana.local | http://localhost:5602 | - | HTTP |
| Grafana (métricas) | - | http://localhost:3000 | admin / admin | HTTP |
| Prometheus | - | http://localhost:9090 | - | HTTP |
| Rancher | https://rancher.local | https://localhost:8443 | admin / adminadminadmin | HTTPS |

---

## O que foi alterado nos arquivos do projeto

| Arquivo | Mudança |
|---------|---------|
| `pom.xml` | Dependência `logstash-logback-encoder` |
| `ProdutoController.java` | `log.info(...)` em cada endpoint |
| `src/main/resources/logback-spring.xml` | Config de logs JSON (profile `json`) |
| `helm/crud-app/templates/deployment.yaml` | Variável `SPRING_PROFILES_ACTIVE=json` |
| `helm/crud-app/templates/efk.yaml` | Elasticsearch + Fluentd + Kibana |
| `helm/crud-app/values.yaml` | Bloco `efk` |

> ⚠️ Nada foi removido. Prometheus, Grafana, SeaweedFS e pgAdmin continuam funcionando normalmente.
