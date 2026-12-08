# 🍎 CRUD K8s Lab — Mac Mini M4 (Apple Silicon)

Guia de instalação e execução para **🍎 macOS ARM64 (Apple Silicon) + 🐳 Docker Desktop**.

> 📖 Visão geral do projeto: [`README.md`](README.md)
>
> 📖 **Antes de tudo, leia:** [`docs/roteiro-setup_mac.md`](docs/roteiro-setup_mac.md) — explica cada ferramenta instalada e como controlar o que roda no seu Mac.
>
> 💡 Para etapas avançadas (🔍 EFK + 🐄 Rancher), veja [`docs/roteiro-rancher-efk-stack.md`](docs/roteiro-rancher-efk-stack.md)

---

## Pré-requisitos (Mac Mini M4 - máquina limpa)

```bash
# 1. Homebrew
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"

# 2. Docker Desktop (inclui Docker + Kubernetes)
brew install --cask docker
# Abra Docker Desktop → Settings → General → DESMARQUE "Start Docker Desktop when you sign in"
# Abra Docker Desktop → Settings → Kubernetes → Enable Kubernetes

# 3. Helm
brew install helm

# 4. Java 17 + Maven
brew install openjdk@17 maven
echo 'export PATH="/opt/homebrew/opt/openjdk@17/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc

# 5. Registry local (porta 5001 no host, pois 5000 é usada pelo AirPlay no macOS)
docker run -d -p 5001:5000 --restart=unless-stopped --name registry registry:2

# 6. Ingress Controller (Docker Desktop não inclui por padrão)
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.10.1/deploy/static/provider/cloud/deploy.yaml
```

### Verificar instalação

```bash
docker --version
kubectl get nodes          # Deve mostrar 1 node "Ready"
helm version
java -version
mvn -version
```

---

## Etapa 1: Entender e buildar a aplicação

> 📖 **Leia:** [`docs/roteiro-springboot.md`](docs/roteiro-springboot.md) — 🍃 Spring Boot, ☕ Java, anotações

```bash
cd crud-k8s-lab
mvn clean package -DskipTests
ls target/*.jar
```

---

## Etapa 2: Rodar local com 🐳 Docker Compose

> 📖 **Leia:** [`docs/roteiro-docker.md`](docs/roteiro-docker.md) — 🐳 Dockerfile, Docker Compose

> 💡 **Objetivo desta etapa:** Aprender Docker Compose — redes internas, volumes, depends_on, healthcheck. O Prometheus e Grafana aqui são apenas para ver o conceito de multi-container funcionando. **Tudo será descartado no final desta etapa** — a configuração definitiva de observabilidade acontece na Etapa 4 (Kubernetes).

```bash
docker compose up --build -d
docker compose ps

# Testar
curl -X POST http://localhost:8080/api/produtos \
  -H "Content-Type: application/json" \
  -d '{"nome":"Teclado","descricao":"Mecânico","preco":299.90}'

curl http://localhost:8080/api/produtos
```

### Acessar serviços (browser)

> ⚠️ Esses serviços só ficam acessíveis enquanto o `docker compose up` estiver rodando. Após `docker compose down`, tudo é removido.

| Serviço | URL | Credenciais |
|---------|-----|-------------|
| App (API) | http://localhost:8080/api/produtos | - |
| SeaweedFS (S3 API) | http://localhost:9000 | minioadmin / minioadmin |
| Grafana | http://localhost:3000 | admin / admin |
| Prometheus | http://localhost:9090 | - |
| pgAdmin | http://localhost:5050 | admin@admin.com / admin |

### Configurar pgAdmin

1. Acesse `http://localhost:5050` (admin@admin.com / admin)
2. **Add New Server** → Name: `crud-lab`
3. Aba **Connection**: Host `postgres`, Port `5432`, User `postgres`, Password `postgres`
4. Navegue em Databases > crudlab > Schemas > Tables

```bash
docker compose down
```

> ⚠️ `docker compose down` encerra e remove todos os containers desta etapa. Os dados do PostgreSQL e SeaweedFS são perdidos — isso é intencional. A partir da Etapa 5 tudo roda no Kubernetes.

---

## Etapa 3: Build da imagem 🐳 Docker para ☸️ Kubernetes

> 📖 **Leia:** [`docs/roteiro-docker.md`](docs/roteiro-docker.md) — 🐳 Dockerfile multi-stage

```bash
# Constrói a imagem a partir do Dockerfile (multi-stage: compila o .jar e monta a imagem final)
# -t crud-k8s-lab:latest → dá um nome local à imagem (para uso no seu ambiente)
# . → usa o Dockerfile na pasta atual
docker build -t crud-k8s-lab:latest .

# Cria um segundo nome para a MESMA imagem — nenhuma cópia é feita
# O prefixo "localhost:5001" não é apenas nome: o docker push usa ele para saber PARA ONDE enviar
# Sem esse prefixo, o push não saberia qual registry usar
# (porta 5001 pois 5000 é usada pelo AirPlay no macOS)
docker tag crud-k8s-lab:latest localhost:5001/crud-k8s-lab:latest

# Envia a imagem para o registry local (identificado pelo prefixo localhost:5001)
# A partir daqui o Kubernetes consegue puxar a imagem via localhost:5001
docker push localhost:5001/crud-k8s-lab:latest

# Confirma que a imagem chegou no registry
# Deve retornar: {"repositories":["crud-k8s-lab"]}
curl http://localhost:5001/v2/_catalog
```

---

## Etapa 4: 🔥 Prometheus + 📊 Grafana no ☸️ Kubernetes

> 📖 **Leia:** [`docs/roteiro-observabilidade.md`](docs/roteiro-observabilidade.md) — 🔥 Prometheus, 📊 Grafana, 📡 ServiceMonitor

> 💡 **Esta é a configuração definitiva de observabilidade** — diferente da Etapa 2 (Docker Compose), aqui o Prometheus usa ServiceMonitor para descobrir a app automaticamente. Precisa ser instalado **antes** da app (Etapa 5) para que o ServiceMonitor seja processado corretamente.

> ℹ️ **Relação com a Etapa 2:**
> - Se você executou `docker compose down` ao final da Etapa 2, não há conflito — nenhuma porta estará ocupada.
> - O Grafana e o Prometheus do K8s usam as **mesmas portas** (3000 e 9090), mas agora acessados via `port-forward` (túneo temporário) — não mais diretamente pelo Docker.
> - O Grafana no Mac **mantém `localhost:3000`**, mas agora depende do `port-forward` estar ativo. Se fechar o terminal onde ele roda, o acesso cai.
> - Os demais serviços (app, pgAdmin, SeaweedFS) ainda não existem no K8s — só sobem na Etapa 5.

```bash
# Registra o repositório Helm da comunidade Prometheus no seu Helm local
# "prometheus-community" é o apelido local; a URL é o repositório oficial
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts

# Atualiza o índice de charts disponíveis (como apt update)
# Garante que você vai instalar a versão mais recente do chart
helm repo update

# Instala o chart kube-prometheus-stack no cluster
# "monitoring" → nome da release (usado para referenciar depois: helm upgrade monitoring ...)
# "prometheus-community/kube-prometheus-stack" → chart a instalar (repositório/nome)
# -n monitoring → instala no namespace "monitoring"
# --create-namespace → cria o namespace se não existir
# --set grafana.adminPassword=admin → define a senha do Grafana (sobrescreve o valor padrão do chart)
# Nota: no Mac não usamos NodePort pois o Docker Desktop não o expõe diretamente — usamos port-forward
helm install monitoring prometheus-community/kube-prometheus-stack \
  -n monitoring --create-namespace \
  --set grafana.adminPassword=admin

# Verifica se todos os pods do stack subiram corretamente
# Aguarde todos mostrarem STATUS = Running antes de prosseguir
kubectl get pods -n monitoring
```

### Acessar serviços do Kubernetes (port-forward)

No Docker Desktop, `NodePort` não é acessível diretamente. Use `port-forward`:

```bash
# Grafana — cria um túneo da porta 3000 local para a porta 80 do Service do Grafana
# -n monitoring → namespace onde o Grafana está rodando
# svc/monitoring-grafana → nome do Service criado pelo chart (sempre "<release>-grafana")
# 3000:80 → porta_local:porta_do_service (Grafana escuta na 80 internamente, mapeamos para 3000)
# & → roda em background, liberando o terminal
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80 &
# → http://localhost:3000

# Prometheus — mesmo conceito, porta 9090 para 9090
# svc/monitoring-kube-prometheus-prometheus → nome do Service do Prometheus criado pelo chart
kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-prometheus 9090:9090 &
# → http://localhost:9090
```

> 💡 Cada `port-forward` ocupa o terminal. Use `&` no final para rodar em background, ou abra abas separadas.

### Configurar Grafana com Prometheus

O `kube-prometheus-stack` já instala o Grafana **com o Prometheus pré-configurado como datasource** e vários dashboards prontos de K8s. Não precisa adicionar datasource manualmente.

1. Acesse http://localhost:3000 (admin / admin)
2. Explore **Dashboards > Browse** — dezenas de dashboards prontos de Kubernetes, Node, etc.

> 💡 O dashboard JVM da sua app só terá dados após a Etapa 7 (quando o Helm sobe a app com o ServiceMonitor).

---

## Etapa 5: Deploy com 📄 YAMLs puros

> 📖 **Leia:** [`docs/roteiro-kubernetes.md`](docs/roteiro-kubernetes.md) — ☸️ Pod, Deployment, Service, Ingress

> ℹ️ **Relação com a Etapa 2:**
> - **App:** deixa de ser `http://localhost:8080` e passa a ser `http://app-a.local`, `app-b.local`, `app-c.local` via Ingress — uma instância vira três, cada uma com seu próprio hostname.
> - **pgAdmin e SeaweedFS:** os YAMLs desta etapa não incluem Ingress para eles — só ficam acessíveis via `port-forward` (Etapa 7 com Helm é que adiciona os Ingresses `pgadmin.local` e `minio.local`).
> - **Portas:** nenhum conflito com a Etapa 2, pois o `docker compose down` já foi executado.

> ⚠️ **Ingress Controller:** Se você ainda não instalou na etapa de pré-requisitos (item 6), faça agora — sem ele o Ingress não funciona:
> ```bash
> kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.10.1/deploy/static/provider/cloud/deploy.yaml
> kubectl wait --namespace ingress-nginx --for=condition=ready pod --selector=app.kubernetes.io/component=controller --timeout=120s
> ```

> ⚠️ **Mac: ajuste obrigatório antes de aplicar os YAMLs.** O `k8s/02-app.yaml` está configurado para WSL (porta `5000`, Traefik). No Mac você precisa ajustar dois valores:
> ```bash
> # 1. Porta do registry: 5000 → 5001 (AirPlay ocupa a 5000 no macOS)
> sed -i '' 's|localhost:5000/crud-k8s-lab|localhost:5001/crud-k8s-lab|g' k8s/02-app.yaml
>
> # 2. Ingress Controller: traefik → nginx (Docker Desktop usa nginx)
> sed -i '' 's|ingressClassName: traefik|ingressClassName: nginx|g' k8s/02-app.yaml
> ```

```bash
# Cria todos os recursos definidos no arquivo YAML (Deployment + Service do PostgreSQL)
# apply → cria se não existe, atualiza se já existe
kubectl apply -f k8s/01-postgres.yaml

# Cria os recursos do SeaweedFS (S3 compatível)
kubectl apply -f k8s/03-minio.yaml

# Cria os recursos da app (Deployment + Service + Ingress para app-a, app-b, app-c)
kubectl apply -f k8s/02-app.yaml

# Cria as NetworkPolicies (regras de tráfego entre pods)
kubectl apply -f k8s/04-netpol.yaml

# Lista todos os recursos criados no namespace crud-lab
# Mostra Deployments, Pods, Services, Ingresses e seus status
kubectl get all -n crud-lab

# Acompanha os logs da app-a em tempo real
# -l app=app-a → filtra pods pela label app=app-a
# -f → segue o log (equivalente ao tail -f)
kubectl logs -n crud-lab -l app=app-a -f

# Configura /etc/hosts para que os hostnames do Ingress funcionem
# O Ingress roteia por hostname — sem essa entrada o browser não sabe para onde ir
# No Mac com Docker Desktop o Ingress escuta em 127.0.0.1
sudo sh -c 'echo "127.0.0.1 app-a.local" >> /etc/hosts'
sudo sh -c 'echo "127.0.0.1 app-b.local" >> /etc/hosts'
sudo sh -c 'echo "127.0.0.1 app-c.local" >> /etc/hosts'

# Testa se a app responde via Ingress
curl http://app-a.local/api/produtos
curl http://app-b.local/api/produtos
curl http://app-c.local/api/produtos

# Popula cada app com um produto diferente para validar o roteamento por hostname
curl -X POST http://app-a.local/api/produtos \
  -H "Content-Type: application/json" \
  -d '{"nome":"Teclado","descricao":"Mecânico RGB","preco":299.90}'

curl -X POST http://app-b.local/api/produtos \
  -H "Content-Type: application/json" \
  -d '{"nome":"Mouse","descricao":"Sem fio 1600dpi","preco":149.90}'

curl -X POST http://app-c.local/api/produtos \
  -H "Content-Type: application/json" \
  -d '{"nome":"Monitor","descricao":"27 polegadas 144Hz","preco":1299.90}'

# Lista os produtos de cada app
curl http://app-a.local/api/produtos
curl http://app-b.local/api/produtos
curl http://app-c.local/api/produtos

# Abre um shell interativo dentro do pod app-a para testar NetworkPolicy
# exec → executa comando dentro do pod
# -it → modo interativo com terminal
# deploy/app-a → alvo é o Deployment (K8s escolhe qual pod usar)
# -n crud-lab → namespace
# -- /bin/sh → comando a executar dentro do pod
kubectl exec -it deploy/app-a -n crud-lab -- /bin/sh
# Dentro do pod:
# curl --max-time 5 http://app-b/api/produtos   # ✅ deve funcionar (NetworkPolicy permite)
# curl --max-time 5 http://app-c/api/produtos   # ❌ deve ser bloqueado (NetworkPolicy nega)
```

---

## Etapa 6: Remover deploy manual antes do ⎈ Helm

```bash
# Remova as NetworkPolicies primeiro — o delete do postgres apaga o namespace
# e as policies somem junto antes de serem removidas individualmente
kubectl delete -f k8s/04-netpol.yaml
kubectl delete -f k8s/02-app.yaml
kubectl delete -f k8s/03-minio.yaml
kubectl delete -f k8s/01-postgres.yaml
```

---

## Etapa 7: Deploy com ⎈ Helm

> 📖 **Leia:** [`docs/roteiro-helm.md`](docs/roteiro-helm.md) — ⎈ Helm charts, templates, comandos
> 📖 **Para entender como acessar os serviços:** [`docs/roteiro-acesso-servicos.md`](docs/roteiro-acesso-servicos.md) — 🚦 Port-forward vs Ingress

O chart Helm inclui **toda a infraestrutura** da aplicação:
- App Java (Spring Boot) — 3 instâncias (app-a, app-b, app-c)
- PostgreSQL (banco de dados)
- SeaweedFS (object storage S3)
- pgAdmin (cliente visual para o banco)
- NetworkPolicies

Cada componente tem um template próprio em `helm/crud-app/templates/` e pode ser habilitado/desabilitado via `values.yaml`.

```bash
# Instala o chart localizado em ./helm/crud-app no cluster
# "crud-lab" → nome da release (usado para referenciar nos comandos seguintes)
# ./helm/crud-app → caminho do chart (pasta local, não repositório remoto)
# -n crud-lab → instala no namespace "crud-lab"
# --create-namespace → cria o namespace se não existir
# ⚠️ Mac: antes de instalar, ajuste o values.yaml para porta 5001 e ingressClassName nginx:
# sed -i '' 's|localhost:5000/crud-k8s-lab|localhost:5001/crud-k8s-lab|g' helm/crud-app/values.yaml
# sed -i '' 's|className: traefik|className: nginx|g' helm/crud-app/values.yaml
helm install crud-lab ./helm/crud-app -n crud-lab --create-namespace

# Lista as releases instaladas no namespace crud-lab
# Mostra nome, status, revisão e chart usado
helm list -n crud-lab

# Lista todos os recursos K8s criados pela release
kubectl get all -n crud-lab
```

### Configurar hostnames (apenas uma vez)

Para acessar os serviços via Ingress (sem port-forward), adicione ao `/etc/hosts`:

```bash
sudo sh -c 'cat >> /etc/hosts << EOF
127.0.0.1 app-a.local
127.0.0.1 app-b.local
127.0.0.1 app-c.local
127.0.0.1 pgadmin.local
127.0.0.1 minio-console.local
EOF'
```

### Acessar serviços via Ingress (recomendado)

Acesso permanente — funciona enquanto os pods estiverem rodando, sem precisar de comandos extras.

| Serviço | URL | Credenciais |
|---------|-----|-------------|
| App-A (API) | http://app-a.local/api/produtos | - |
| App-B (API) | http://app-b.local/api/produtos | - |
| App-C (API) | http://app-c.local/api/produtos | - |
| pgAdmin | http://pgadmin.local | admin@admin.com / admin |
| SeaweedFS (S3) | http://minio-console.local | minioadmin / minioadmin |

### Acessar serviços via port-forward (alternativa)

Se o Ingress não estiver configurado, use port-forward (túnel temporário):

```bash
# pgAdmin → http://localhost:5050
kubectl port-forward -n crud-lab svc/pgadmin 5050:5050 &

# SeaweedFS S3 API → http://localhost:9000
kubectl port-forward -n crud-lab svc/minio 9000:9000 &

# Grafana (namespace monitoring) → http://localhost:3000
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80 &

# Prometheus (namespace monitoring) → http://localhost:9090
kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-prometheus 9090:9090 &
```

> 💡 Port-forward morre ao fechar o terminal. Ingress é permanente. Veja [`docs/roteiro-acesso-servicos.md`](docs/roteiro-acesso-servicos.md) para entender a diferença.

### Configurar pgAdmin para acessar o banco

1. Acesse http://pgadmin.local (ou http://localhost:5050)
2. **Add New Server** → Name: `crud-lab`
3. Aba **Connection**:
   - Host: `postgres`
   - Port: `5432`
   - Username: `postgres`
   - Password: `postgres`
4. Navegue em Databases > crudlab > Schemas > Tables

### Comandos úteis (referência para o dia a dia)

> ⚠️ Não execute tudo de uma vez — são comandos para usar conforme necessidade.

```bash
# Aplica alterações feitas no values.yaml ou templates/ sem destruir e recriar tudo
helm upgrade crud-lab ./helm/crud-app -n crud-lab

# Lista o histórico de revisões da release
# útil para saber qual revisão estava funcionando antes de um upgrade quebrar algo
helm history crud-lab -n crud-lab

# Volta para uma revisão anterior (ex: revisão 1)
helm rollback crud-lab 1 -n crud-lab

# Remove TODOS os recursos criados pela release
# ⚠️ Dados do PostgreSQL e SeaweedFS são perdidos
helm uninstall crud-lab -n crud-lab
```

### Dashboard JVM no Grafana

Agora que a app está rodando com o ServiceMonitor ativo, o Grafana pode mostrar métricas da JVM.

1. Certifique-se que o port-forward do Grafana está ativo: `kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80 &`
2. Acesse http://localhost:3000 (admin / admin)
3. **Dashboards > New > Import** → ID `4701` → **Load** → selecione `Prometheus` → **Import**
4. Corrigir datasource via API (necessário para os dropdowns funcionarem):
   ```bash
   DASH_UID=$(curl -s -u admin:admin http://localhost:3000/api/search | \
     python3 -c "import json,sys;[print(d['uid']) for d in json.load(sys.stdin) if 'JVM' in d.get('title','')]" | head -1)
   curl -s -u admin:admin http://localhost:3000/api/dashboards/uid/$DASH_UID | \
     python3 -c "
   import json,sys
   data=json.load(sys.stdin)
   dash=data['dashboard']
   s=json.dumps(dash).replace('\${DS_PROMETHEUS}','prometheus')
   dash=json.loads(s); dash['id']=None
   print(json.dumps({'dashboard':dash,'overwrite':True}))" | \
     curl -s -u admin:admin -X POST -H 'Content-Type: application/json' \
       -d @- http://localhost:3000/api/dashboards/db
   ```
5. Gere tráfego para popular o dashboard:
   ```bash
   for i in $(seq 1 10); do curl -s http://app-a.local/api/produtos > /dev/null; done
   ```
6. Selecione nos dropdowns: **Application** = `crud-lab-app`, **Instance** = qualquer IP

> ⚠️ Alguns painéis (uptime, start time) podem aparecer N/A — é uma limitação conhecida do dashboard 4701 com o Micrometer moderno, não um erro da sua configuração. Métricas de memória, CPU, threads e HTTP requests funcionam normalmente.

---

## Etapa 8: 🪣 SeaweedFS - Upload de arquivos

> 📖 **Leia:** [`docs/roteiro-seaweedfs.md`](docs/roteiro-seaweedfs.md) — 🪣 Object storage, buckets, upload

### Criar o bucket

```bash
# Instala o aws CLI (se ainda não tiver)
brew install awscli

# Abre um túnel local para o Service minio dentro do cluster
# Necessário pois a NetworkPolicy bloqueia pods sem a label crud-lab-app
# O port-forward contorna isso roteando pelo kubectl (que tem acesso direto)
kubectl port-forward -n crud-lab svc/minio 9000:9000 &

# Cria o bucket "produtos" via aws CLI apontando para localhost:9000
# AWS_ACCESS_KEY_ID / AWS_SECRET_ACCESS_KEY → credenciais do SeaweedFS
# --endpoint-url → aponta para o SeaweedFS via port-forward (não para a AWS real)
AWS_ACCESS_KEY_ID=minioadmin AWS_SECRET_ACCESS_KEY=minioadmin \
  aws --endpoint-url http://localhost:9000 s3 mb s3://produtos
# esperado: make_bucket: produtos

# Confirma que o bucket foi criado
AWS_ACCESS_KEY_ID=minioadmin AWS_SECRET_ACCESS_KEY=minioadmin \
  aws --endpoint-url http://localhost:9000 s3 ls
# esperado: <data> produtos
```

### Testar upload

```bash
# Cria um produto via API para ter um ID válido para associar ao arquivo
curl -X POST http://app-a.local/api/produtos \
  -H "Content-Type: application/json" \
  -d '{"nome":"Manual","descricao":"PDF do produto","preco":0}'

# Cria um arquivo local de teste para simular o upload
echo "conteudo de teste" > meu-arquivo.pdf

# Faz upload do arquivo associando ao produto de ID 1
curl -X POST http://app-a.local/api/produtos/1/upload \
  -F "file=@meu-arquivo.pdf"
```

### Verificar via AWS CLI

```bash
# Lista os arquivos do bucket no "diretório" do produto ID 1
# Usa o port-forward do minio (porta 9000 local → 9000 do Service)
# Se o port-forward não estiver ativo: kubectl port-forward -n crud-lab svc/minio 9000:9000 &
AWS_ACCESS_KEY_ID=minioadmin AWS_SECRET_ACCESS_KEY=minioadmin \
  aws --endpoint-url http://localhost:9000 s3 ls s3://produtos/1/
```

---

## Etapa 9: GUI para ☸️ Kubernetes (🔭 LENS)

> 📖 **Leia:** [`docs/roteiro-lens.md`](docs/roteiro-lens.md) — 🔭 LENS, 🖥️ k9s

### Por que usar uma GUI?

Até agora você usou `kubectl` para tudo — funciona, mas exige memorizar comandos e não dá visão geral rápida. Uma GUI para K8s permite:
- Ver todos os pods, services e deployments de uma vez
- Acompanhar logs em tempo real sem terminal
- Escalar replicas com um clique
- Identificar problemas visualmente (pods em vermelho = erro)
- Navegar entre namespaces rapidamente

### Instalar LENS

```bash
brew install --cask lens
```

### Configurar

1. Abra o **LENS** (Launchpad ou Spotlight)
2. Crie uma conta (ou faça login se já tiver)
3. O LENS detecta automaticamente o kubeconfig em `~/.kube/config`
4. Clique no cluster **docker-desktop** na lista
5. Aguarde conectar — deve mostrar o status "Connected"

> 💡 No Mac com Docker Desktop, o kubeconfig já está configurado. Não precisa importar nada manualmente.

### Navegar pelo cluster

| Seção no LENS | O que mostra | Equivalente kubectl |
|---------------|-------------|--------------------|
| **Workloads > Pods** | Todos os pods, status, restarts | `kubectl get pods -A` |
| **Workloads > Deployments** | Deployments, réplicas desejadas vs atuais | `kubectl get deployments -A` |
| **Network > Services** | Services, portas, IPs internos | `kubectl get svc -A` |
| **Network > Ingresses** | Rotas de entrada, hostnames | `kubectl get ingress -A` |
| **Config > Secrets** | Secrets (dados sensíveis, base64) | `kubectl get secrets -A` |
| **Storage > PVCs** | Volumes persistentes | `kubectl get pvc -A` |

### Tarefas comuns no LENS

**Ver logs de um pod:**
1. Workloads > Pods > selecione o namespace `crud-lab`
2. Clique no pod (ex: `app-a-xxx`)
3. Clique no ícone de **logs** (canto superior direito do painel)

**Escalar um deployment:**
1. Workloads > Deployments > `app-a`
2. Clique no deployment
3. No painel, altere o número de réplicas

**Entrar no terminal de um pod:**
1. Workloads > Pods > selecione o pod
2. Clique no ícone de **terminal** (Shell)
3. Equivale a `kubectl exec -it <pod> -- /bin/sh`

**Ver eventos (troubleshooting):**
1. Selecione o namespace `crud-lab`
2. Vá em **Events** — mostra erros recentes, restarts, falhas de pull de imagem

### Alternativa terminal: k9s

Se preferir ficar no terminal com visual interativo:

```bash
brew install k9s
k9s
```

- Navegação por teclado (estilo vim)
- Leve e rápido
- `:pods`, `:svc`, `:deploy` para navegar
- `l` para logs, `s` para shell, `d` para describe

---

## Notas específicas Mac M4

- Todas as imagens Docker rodam **nativamente ARM64** (sem emulação)
- Performance excelente — M4 tem I/O rápido para containers
- Se precisar buildar imagem multi-arch (para deploy em cluster x86): `docker buildx build --platform linux/amd64,linux/arm64 -t localhost:5001/crud-k8s-lab:latest --push .`
- O shell padrão é **zsh** (configs vão em `~/.zshrc` ao invés de `~/.bashrc`)
- **Nada inicia no boot** — quando quiser trabalhar: `open -a Docker` — quando terminar: `osascript -e 'quit app "Docker"'`
