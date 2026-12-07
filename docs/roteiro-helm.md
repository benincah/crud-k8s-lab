# ⎈ Roteiro de Estudo: Helm

## 1. O que é Helm?

**Analogia:** Se os YAMLs do Kubernetes são "documentos avulsos", o Helm é um "pacote instalador" que agrupa tudo, permite configurar parâmetros e gerenciar versões.

**Sem Helm:** Você aplica 5+ arquivos YAML manualmente, e se precisar mudar o nome da imagem, edita em vários lugares.
**Com Helm:** `helm install crud-lab ./helm/crud-app` → tudo é criado de uma vez, parametrizado.

---

## 1.1. O que é um Chart?

Um **chart** é o "pacote" do Helm — um diretório com uma estrutura específica que contém tudo que o Helm precisa para criar recursos no Kubernetes.

Pense assim:

| Analogia | Equivalente Helm |
|----------|------------------|
| Pacote `.deb` / `.rpm` | Chart |
| `apt install nginx` | `helm install meu-nginx stable/nginx` |
| `dpkg -l` (listar instalados) | `helm list` |
| `apt remove nginx` | `helm uninstall meu-nginx` |

Um chart é composto por:
- **`Chart.yaml`** — metadados (nome, versão)
- **`values.yaml`** — parâmetros configuráveis com valores padrão
- **`templates/`** — os YAMLs do Kubernetes com variáveis `{{ }}` no lugar de valores fixos

Quando você executa `helm install`, o Helm combina os templates com os values e envia os YAMLs finais para o Kubernetes.

```
values.yaml  +  templates/*.yaml  =  YAMLs finais  →  kubectl apply (feito pelo Helm)
```

### Tipos de chart:

| Tipo | Descrição | Exemplo no projeto |
|------|-----------|--------------------|
| **Chart próprio** | Você cria e mantém | `helm/crud-app/` |
| **Chart de terceiros** | Criado pela comunidade, instalado via repositório | `kube-prometheus-stack` (Etapa 4) |

---

## 1.2. O que é uma Release?

Uma **release** é uma instância instalada de um chart no cluster. Cada vez que você executa `helm install`, uma nova release é criada.

```bash
helm install crud-lab ./helm/crud-app -n crud-lab
#            ^^^^^^^^  ^^^^^^^^^^^^^  
#            release   chart
```

- `crud-lab` → nome da **release** (você escolhe)
- `./helm/crud-app` → o **chart** (o pacote)

O nome da release é importante porque:
- É usado para referenciar nos comandos seguintes: `helm upgrade crud-lab ...`, `helm uninstall crud-lab ...`
- É injetado nos templates via `{{ .Release.Name }}` — por isso recursos criados pelo chart se chamam `crud-lab-app`, `crud-lab-postgres`, etc.
- Você pode instalar o **mesmo chart** com **nomes de release diferentes** e ter dois ambientes paralelos no mesmo cluster

> 💡 **Release name ≠ Chart name.** No projeto: chart = `crud-app` (pasta `helm/crud-app/`), release = `crud-lab` (nome dado no `helm install`). São coisas diferentes.

---

## 1.3. O que é uma Revisão?

Cada vez que você instala ou atualiza uma release, o Helm cria uma nova **revisão** — um snapshot do estado daquela release naquele momento.

```bash
helm history crud-lab -n crud-lab
# REVISION  STATUS     DESCRIPTION
# 1         superseded install complete       ← helm install
# 2         superseded upgrade complete       ← helm upgrade (mudou replicaCount)
# 3         deployed   upgrade complete       ← helm upgrade (mudou imagem)
```

Revisões são a base do rollback — se a revisão 3 quebrou algo, você volta para a 2:

```bash
helm rollback crud-lab 2 -n crud-lab
```

---

## 1.4. O que é um Repositório?

Um **repositório Helm** é um servidor HTTP que hospeda e indexa charts prontos para download — equivalente ao apt repository do Linux.

```bash
# Adiciona o repositório (registra a URL localmente)
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts

# Atualiza o índice local de charts disponíveis nesse repositório
helm repo update

# Busca charts pelo nome
helm search repo prometheus

# Instala um chart do repositório
helm install monitoring prometheus-community/kube-prometheus-stack
#                         ^^^^^^^^^^^^^^^^^^^^  ^^^^^^^^^^^^^^^^^^^^
#                         nome do repositório   nome do chart
```

Repositórios conhecidos:

| Repositório | URL | Charts notáveis |
|-------------|-----|-----------------|
| `prometheus-community` | prometheus-community.github.io/helm-charts | kube-prometheus-stack |
| `ingress-nginx` | kubernetes.github.io/ingress-nginx | ingress-nginx |
| `rancher-stable` | releases.rancher.com/server-charts/stable | rancher |
| `jetstack` | charts.jetstack.io | cert-manager |

> 💡 Charts de terceiros ficam no repositório remoto. Charts próprios ficam no seu sistema de arquivos local (ex: `./helm/crud-app`) — por isso o caminho começa com `./`.

---

## 2. Estrutura de um Helm Chart

```
helm/crud-app/
├── Chart.yaml              # Metadados do chart (nome, versão)
├── values.yaml             # Valores padrão (configuráveis)
└── templates/              # Templates YAML com variáveis
    ├── deployment.yaml     # App Java (Spring Boot)
    ├── service.yaml        # Service + Ingress da app
    ├── postgres.yaml       # PostgreSQL (Deployment + Secret + Service)
    ├── minio.yaml          # SeaweedFS (ConfigMap + Deployment + Service)
    ├── pgadmin.yaml        # pgAdmin (Deployment + Service)
    ├── netpol.yaml         # NetworkPolicies (app-a, app-b, app-c, postgres, minio)
    ├── efk.yaml            # EFK stack (Elasticsearch + Fluentd + Kibana)
    └── servicemonitor.yaml # ServiceMonitor para Prometheus
```

> 💡 **Por que a infra está dentro do chart?** Porque o `helm install` deve subir tudo que a app precisa para funcionar. Sem o PostgreSQL e SeaweedFS rodando, a app entra em `CrashLoopBackOff`. Incluir tudo no chart garante que um único comando cria o ambiente completo.

---

## 3. Chart.yaml — Identidade do chart

```yaml
apiVersion: v2
name: crud-app                              # Nome do chart
description: CRUD App Helm Chart para aprendizado
version: 0.1.0                              # Versão do CHART (infra)
appVersion: "1.0.0"                         # Versão da APP (código)
```

| Campo | Significado |
|-------|-------------|
| `version` | Versão do chart. Incrementa quando muda templates/values |
| `appVersion` | Versão da aplicação. Incrementa quando muda o código |

---

## 4. values.yaml — Parâmetros configuráveis

Este é o "painel de controle" do chart. Quem instala pode sobrescrever qualquer valor.

```yaml
replicaCount: 1                    # Quantos pods da app

appName: app-a                     # Identificador da instância (app-a | app-b | app-c)

image:
  repository: localhost:5000/crud-k8s-lab    # Imagem Docker — WSL: 5000 | Mac: 5001 (AirPlay ocupa a 5000)
  tag: latest                                 # Tag da imagem
  pullPolicy: Always                          # Sempre puxa a imagem

service:
  type: ClusterIP                  # Tipo do Service
  port: 80                         # Porta exposta

ingress:
  enabled: true                    # Criar Ingress ou não
  host: app-a.local                # Hostname do Ingress

app:
  db:
    host: postgres
    port: 5432
    name: crudlab
    user: postgres
    password: postgres
  minio:
    url: http://minio:9000
    accessKey: minioadmin
    secretKey: minioadmin
    bucket: produtos

postgres:
  enabled: true                    # Subir PostgreSQL junto com a app

minio:
  enabled: true                    # Subir SeaweedFS junto com a app
  ingress:
    enabled: true
    host: minio-console.local

pgadmin:
  enabled: true                    # Subir pgAdmin (cliente visual do banco)
  email: admin@admin.com           # Login do pgAdmin
  password: admin                  # Senha do pgAdmin
  ingress:
    enabled: true
    host: pgadmin.local

serviceMonitor:
  enabled: true                    # ServiceMonitor para Prometheus

efk:
  enabled: true                    # EFK stack (Elasticsearch + Fluentd + Kibana)
  ingress:
    enabled: true
    host: kibana.local

netpol:
  enabled: true                    # NetworkPolicies entre app-a, app-b, app-c
```

### Como sobrescrever valores na instalação:

```bash
# Via --set (um valor)
helm install crud-lab ./helm/crud-app --set replicaCount=3

# Via --set (valor aninhado)
helm install crud-lab ./helm/crud-app --set app.db.password=senhaForte

# Via arquivo de valores customizado
helm install crud-lab ./helm/crud-app -f meus-valores.yaml
```

---

## 5. Templates — YAMLs com variáveis

Os templates usam a sintaxe Go Template `{{ }}` para injetar valores do `values.yaml`.

### deployment.yaml do nosso chart:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}-app              # Ex: "crud-lab-app"
spec:
  replicas: {{ .Values.replicaCount }}       # Vem do values.yaml → 1
  selector:
    matchLabels:
      app: {{ .Release.Name }}-app
  template:
    metadata:
      labels:
        app: {{ .Release.Name }}-app
      annotations:
        prometheus.io/scrape: "true"
        prometheus.io/path: /actuator/prometheus
        prometheus.io/port: "8080"
    spec:
      containers:
        - name: app
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          # Resultado: "localhost:5001/crud-k8s-lab:latest"
          imagePullPolicy: {{ .Values.image.pullPolicy }}
          ports:
            - containerPort: 8080
          env:
            - name: DB_HOST
              value: {{ .Values.app.db.host }}        # → "postgres"
            - name: DB_PORT
              value: "{{ .Values.app.db.port }}"      # → "5432"
            - name: DB_NAME
              value: {{ .Values.app.db.name }}        # → "crudlab"
            - name: DB_USER
              value: {{ .Values.app.db.user }}        # → "postgres"
            - name: DB_PASS
              value: {{ .Values.app.db.password }}    # → "postgres"
            - name: MINIO_URL
              value: {{ .Values.app.minio.url }}
            - name: MINIO_ACCESS_KEY
              value: {{ .Values.app.minio.accessKey }}
            - name: MINIO_SECRET_KEY
              value: {{ .Values.app.minio.secretKey }}
            - name: MINIO_BUCKET
              value: {{ .Values.app.minio.bucket }}
          readinessProbe:
            httpGet:
              path: /actuator/health
              port: 8080
            initialDelaySeconds: 20
          livenessProbe:
            httpGet:
              path: /actuator/health
              port: 8080
            initialDelaySeconds: 30
```

### service.yaml do nosso chart:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: {{ .Release.Name }}-app
spec:
  selector:
    app: {{ .Release.Name }}-app
  ports:
    - port: {{ .Values.service.port }}       # → 80
      targetPort: 8080
---
{{- if .Values.ingress.enabled }}            # Condicional! Só cria se enabled=true
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: {{ .Release.Name }}-app
spec:
  ingressClassName: nginx
  rules:
    - host: {{ .Values.ingress.host }}       # → "app-a.local" (configurado no values.yaml)
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: {{ .Release.Name }}-app
                port:
                  number: {{ .Values.service.port }}
{{- end }}
```

### Templates de infraestrutura (postgres.yaml, minio.yaml, pgadmin.yaml)

A app depende de PostgreSQL e SeaweedFS para funcionar. Sem eles, os pods entram em `CrashLoopBackOff`. Por isso o chart inclui templates para toda a infra.

Cada template usa condicional `{{- if .Values.xxx.enabled }}` — se você setar `postgres.enabled: false` no values.yaml, o PostgreSQL não é criado (ex: quando usar um banco externo/gerenciado).

**postgres.yaml** — cria Secret + Deployment + Service:
```yaml
{{- if .Values.postgres.enabled }}
apiVersion: v1
kind: Secret
metadata:
  name: postgres-secret
stringData:
  POSTGRES_DB: {{ .Values.app.db.name }}
  POSTGRES_USER: {{ .Values.app.db.user }}
  POSTGRES_PASSWORD: {{ .Values.app.db.password }}
---
# Deployment e Service do PostgreSQL
# Imagem: postgres:16-alpine
# Porta: 5432
{{- end }}
```

**minio.yaml** — cria ConfigMap + Deployment + Service:
```yaml
{{- if .Values.minio.enabled }}
# ConfigMap com credenciais S3 (seaweedfs-s3-config)
# Imagem: chrislusf/seaweedfs
# Porta: 9000 (API S3), 9333 (master)
# Credenciais vem de .Values.app.minio.accessKey/secretKey
{{- end }}
```

**pgadmin.yaml** — cria Deployment + Service:
```yaml
{{- if .Values.pgadmin.enabled }}
# Imagem: dpage/pgadmin4
# Porta: 80 (interna) → Service exposto na 5050
# Credenciais vem de .Values.pgadmin.email/password
{{- end }}
```

> 💡 **Acessar no K8s (Docker Desktop):** Use port-forward para acessar pgAdmin e SeaweedFS (S3 API):
> ```bash
> kubectl port-forward -n crud-lab svc/pgadmin 5050:5050 &
> kubectl port-forward -n crud-lab svc/minio 9000:9000 &
> ```
> SeaweedFS não tem console web — use `aws cli` com `--endpoint-url http://localhost:9000` para gerenciar buckets.

---

## 6. Variáveis built-in do Helm

| Variável | Valor | Exemplo |
|----------|-------|---------|
| `{{ .Release.Name }}` | Nome dado no `helm install` | `crud-lab` |
| `{{ .Release.Namespace }}` | Namespace do deploy | `crud-lab` |
| `{{ .Values.xxx }}` | Valor do values.yaml | `{{ .Values.replicaCount }}` → 2 |
| `{{ .Chart.Name }}` | Nome do Chart.yaml | `crud-app` |
| `{{ .Chart.Version }}` | Versão do Chart.yaml | `0.1.0` |

---

## 7. Condicionais e loops

### Condicional (if):

```yaml
{{- if .Values.ingress.enabled }}
# ... cria o Ingress ...
{{- end }}
```

Se `ingress.enabled: false` no values.yaml, o Ingress NÃO é criado.

### Loop (range):

```yaml
env:
{{- range $key, $value := .Values.app.env }}
  - name: {{ $key }}
    value: {{ $value }}
{{- end }}
```

---

## 8. Comandos Helm essenciais

```bash
# ─── INSTALAR ──────────────────────────────────────
helm install <release-name> <chart-path> -n <namespace> --create-namespace
helm install crud-lab ./helm/crud-app -n crud-lab --create-namespace

# ─── LISTAR RELEASES ──────────────────────────────
helm list -n crud-lab

# ─── VER O QUE SERIA GERADO (sem aplicar) ─────────
helm template crud-lab ./helm/crud-app
# Mostra os YAMLs finais com valores substituídos — ótimo para debug!

# ─── VALIDAR CHART ────────────────────────────────
helm lint ./helm/crud-app

# ─── INSTALAR CHARTS DE TERCEIROS ─────────────────
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm search repo prometheus
helm install monitoring prometheus-community/kube-prometheus-stack -n monitoring
```

---

## 9. Comandos de manutenção (referência)

> ⚠️ Esses comandos NÃO são para executar em sequência. Use conforme a situação.

### `helm upgrade` — Quando usar?

Use após modificar `values.yaml` ou qualquer arquivo em `templates/`. Aplica as mudanças sem destruir e recriar tudo.

```bash
helm upgrade crud-lab ./helm/crud-app -n crud-lab
```

**Exemplos de quando usar:**
- Mudou `replicaCount` de 2 para 3
- Atualizou a tag da imagem
- Adicionou uma variável de ambiente nova

### `helm history` — Quando usar?

Use para ver o histórico de todas as versões (revisões) instaladas. Útil antes de fazer rollback.

```bash
helm history crud-lab -n crud-lab
```

### `helm rollback` — Quando usar?

Use quando um `upgrade` quebrou algo e você quer voltar para a versão anterior que estava funcionando.

```bash
# Ver revisões disponíveis
helm history crud-lab -n crud-lab

# Voltar para revisão 1 (ou qualquer outra)
helm rollback crud-lab 1 -n crud-lab
```

**Exemplos de quando usar:**
- Fez upgrade e a app parou de funcionar
- Mudou uma config errada e quer reverter rápido

### `helm uninstall` — Quando usar?

Use APENAS quando quiser destruir completamente o ambiente. Remove todos os recursos criados pelo chart.

```bash
helm uninstall crud-lab -n crud-lab
```

**Exemplos de quando usar:**
- Terminou os estudos e quer limpar o cluster
- Vai recriar do zero com configurações diferentes
- Quer liberar recursos do cluster

> ⚠️ Após `uninstall`, os dados do PostgreSQL e SeaweedFS são perdidos (a menos que usem PersistentVolumes)

---

## 9. helm template — Seu melhor amigo para debug

Antes de aplicar, veja o YAML final gerado:

```bash
helm template crud-lab ./helm/crud-app
```

Saída (exemplo parcial):
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: crud-lab-app          # ← .Release.Name + "-app"
spec:
  replicas: 1                 # ← .Values.replicaCount
  ...
    containers:
      - name: app
        image: "localhost:5000/crud-k8s-lab:latest"   # ← .Values.image.* — WSL: 5000 | Mac: 5001
```

Se algo estiver errado, você vê aqui antes de aplicar no cluster.

---

## 10. Fluxo de trabalho com Helm

```
1. Editar values.yaml ou templates/
        │
2. helm lint ./helm/crud-app          ← Valida sintaxe
        │
3. helm template crud-lab ./helm/crud-app   ← Preview do YAML gerado
        │
4. helm upgrade crud-lab ./helm/crud-app -n crud-lab   ← Aplica no cluster
        │
5. kubectl get all -n crud-lab        ← Verifica resultado
        │
6. (Se deu errado) helm rollback crud-lab <revisão> -n crud-lab
```

---

## 11. YAMLs puros vs Helm — Comparação

| Aspecto | YAMLs puros (`k8s/`) | Helm (`helm/crud-app/`) |
|---------|---------------------|------------------------|
| Parametrização | Valores hardcoded | Configurável via values.yaml |
| Reutilização | Copiar e editar | Mesmo chart, valores diferentes |
| Versionamento | Manual | `helm history`, rollback automático |
| Instalação | `kubectl apply -f` (vários arquivos) | `helm install` (um comando) |
| Remoção | `kubectl delete -f` (vários arquivos) | `helm uninstall` (um comando) |
| Condicionais | Não tem | `{{- if }}` |
| Ecossistema | - | Charts prontos (Prometheus, Grafana, etc.) |

---

## 12. Charts de terceiros (Etapa 4 do README)

Helm tem um ecossistema de charts prontos. Na Etapa 4 usamos:

```bash
# Adicionar repositório
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts

# Buscar charts disponíveis
helm search repo kube-prometheus

# Instalar com valores customizados via --set
helm install monitoring prometheus-community/kube-prometheus-stack \
  -n monitoring --create-namespace \
  --set grafana.adminPassword=admin \
  --set grafana.service.type=NodePort \
  --set grafana.service.nodePort=30300
```

Isso instala Prometheus + Grafana + Alertmanager + dashboards prontos — tudo configurado e integrado. É o poder do Helm: reutilizar trabalho da comunidade.

---

## Ordem de estudo sugerida

1. **Chart.yaml** → entender identidade do chart
2. **values.yaml** → entender parametrização
3. **templates/** → entender substituição de variáveis
4. **helm template** → ver o resultado final
5. **helm install/upgrade** → aplicar no cluster
6. **helm history/rollback** → gerenciar versões
7. **Charts de terceiros** → reutilizar da comunidade
