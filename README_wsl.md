# 🫟 CRUD K8s Lab — Windows 11 + WSL

Guia de instalação e execução para **🫟 Windows 11 com WSL Ubuntu + ☸️ K3s**.

> 📖 Visão geral do projeto: [`README.md`](README.md)

---

## Pré-requisitos

Nenhum serviço precisa estar instalado nativamente no Windows. Tudo roda em container via WSL.

```bash
#0. WSL
wsl --install -d Ubuntu --name crud_k8s_lab
user dataprev
pass dataprev

# 1. Docker
sudo apt update && sudo apt install docker.io -y
sudo usermod -aG docker $USER
sudo apt install util-linux-extra
newgrp docker

# 2. K3s (Kubernetes leve - já inclui containerd e kubectl)
echo "insecure" >> ~/.curlrc
curl -Lk https://get.k3s.io | sh -
k3s --version
sudo kubectl get nodes
sudo systemctl status k3s
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $USER:$USER ~/.kube/config
export KUBECONFIG=~/.kube/config
echo 'export KUBECONFIG=~/.kube/config' >> ~/.bashrc

# 3. Helm
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# 4. Java 17 + Maven (para build local)
sudo apt install openjdk-17-jdk maven -y

# 5. Registry local (para o K3s puxar suas imagens)
## sobe um registry de imagens Docker local para ter o crud
docker run -d -p 5000:5000 --restart=always --name registry registry:2
```

### Verificar instalação

```bash
docker --version
kubectl get nodes          # Deve mostrar 1 node "Ready"
helm version
java -version
mvn -version
```

> 💡 O K3s já inclui o Ingress Controller (Traefik). Não precisa instalar separado.

> 🏢 **Rede corporativa (proxy com TLS próprio):** O containerd do K3s não herda os certificados do proxy configurados no Docker. Execute isso antes de qualquer `helm install`:
> ```bash
> sudo mkdir -p /etc/rancher/k3s
> sudo tee /etc/rancher/k3s/registries.yaml << 'EOF'
> configs:
>   "quay.io":
>     tls:
>       insecure_skip_verify: true
>   "ghcr.io":
>     tls:
>       insecure_skip_verify: true
>   "registry.k8s.io":
>     tls:
>       insecure_skip_verify: true
>   "docker.io":
>     tls:
>       insecure_skip_verify: true
> EOF
> sudo systemctl restart k3s
> ```

---

## Etapa 1: Entender e buildar a aplicação

> 📖 **Leia:** [`docs/roteiro-springboot.md`](docs/roteiro-springboot.md) — 🍃 Spring Boot, ☕ Java
> e [`docs/roteiro-maven.md`](docs/roteiro-maven.md) — 🏗️ Maven, pom.xml

```bash
#Copiar a pasta src para o WSL e depois:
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

> ⚠️ Só ficam acessíveis enquanto `docker compose up` estiver rodando.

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

### Configurar Grafana

1. Acesse `http://localhost:3000` (admin/admin)
2. **Connections > Data Sources > Add data source** → Prometheus
3. URL: `http://prometheus:9090`
4. **Save & Test**
5. **Dashboards > Import** → ID `4701` (JVM Micrometer) → selecione `Prometheus` → **Import**
6. Corrigir datasource via API (necessário para os dropdowns funcionarem):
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
7. Gere tráfego para popular o dashboard:
   ```bash
   for i in $(seq 1 10); do curl -s http://localhost:8080/api/produtos > /dev/null; done
   ```
8. No dashboard, selecione nos dropdowns: **Application** = `crud-k8s-lab`, **Instance** = qualquer IP

> ⚠️ Alguns painéis (uptime, start time) podem aparecer N/A — é uma limitação conhecida do dashboard 4701 com o Micrometer moderno, não um erro da sua configuração. Métricas de memória, CPU, threads e HTTP requests funcionam normalmente.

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
# O prefixo "localhost:5000" não é apenas nome: o docker push usa ele para saber PARA ONDE enviar
# Sem esse prefixo, o push não saberia qual registry usar
docker tag crud-k8s-lab:latest localhost:5000/crud-k8s-lab:latest

# Envia a imagem para o registry local (identificado pelo prefixo localhost:5000)
# A partir daqui o K3s consegue puxar a imagem via localhost:5000
docker push localhost:5000/crud-k8s-lab:latest

# Confirma que a imagem chegou no registry
# Deve retornar: {"repositories":["crud-k8s-lab"]}
curl http://localhost:5000/v2/_catalog
```

---

## Etapa 4: 🔥 Prometheus + 📊 Grafana no ☸️ Kubernetes

> 📖 **Leia:** [`docs/roteiro-observabilidade.md`](docs/roteiro-observabilidade.md) — 🔥 Prometheus, 📊 Grafana, 📡 ServiceMonitor

> 💡 **Esta é a configuração definitiva de observabilidade** — diferente da Etapa 2 (Docker Compose), aqui o Prometheus usa ServiceMonitor para descobrir a app automaticamente. Precisa ser instalado **antes** da app (Etapa 5) para que o ServiceMonitor seja processado corretamente.

> ℹ️ **Relação com a Etapa 2:**
> - Se você executou `docker compose down` ao final da Etapa 2, não há conflito — nenhuma porta estará ocupada.
> - O Grafana e o Prometheus do K8s usam as **mesmas portas** (3000 e 9090), mas agora acessados via `port-forward` (túneo temporário) ou NodePort — não mais diretamente pelo Docker.
> - O Grafana no WSL **muda de endereço**: deixa de ser `http://localhost:3000` e passa a ser `http://<IP-DO-WSL>:30300` (NodePort). Bookmarks e comandos antigos com `localhost:3000` para o Grafana não funcionam mais.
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
# --set grafana.service.type=NodePort → expõe o Grafana via NodePort (acessível pelo IP do WSL sem port-forward)
# --set grafana.service.nodePort=30300 → fixa a porta NodePort em 30300 (evita porta aleatória)
helm install monitoring prometheus-community/kube-prometheus-stack \
  -n monitoring --create-namespace \
  --set grafana.adminPassword=admin \
  --set grafana.service.type=NodePort \
  --set grafana.service.nodePort=30300

# Verifica se todos os pods do stack subiram corretamente
# Aguarde todos mostrarem STATUS = Running antes de prosseguir
kubectl get pods -n monitoring
```

### Acessar Grafana e Prometheus

```bash
# Descobrir IP do WSL (necessário para acessar o Grafana via NodePort)
# O WSL tem um IP próprio na rede interna do Windows — não é localhost
hostname -I | awk '{print $1}'

# Grafana → http://<IP-DO-WSL>:30300 (admin/admin)
# Acessível diretamente pelo NodePort — não precisa de port-forward

# Prometheus não usa NodePort — acesso via port-forward (túneo temporário)
# -n monitoring → namespace onde o Prometheus está rodando
# svc/monitoring-kube-prometheus-prometheus → nome do Service criado pelo chart
# 9090:9090 → porta_local:porta_do_service (ambas 9090 neste caso)
# & → roda em background, liberando o terminal
kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-prometheus 9090:9090 &
```

> 💡 O Grafana já vem com dezenas de dashboards prontos de Kubernetes — explore em **Dashboards > Browse**. O dashboard JVM da sua app só terá dados após a Etapa 7 (quando o Helm sobe a app com o ServiceMonitor).

---

## Etapa 5: Deploy com 📄 YAMLs puros (para aprender ☸️ K8s)

> 📖 **Leia:** [`docs/roteiro-kubernetes.md`](docs/roteiro-kubernetes.md) — ☸️ Pod, Deployment, Service, Ingress
> e [`docs/roteiro-acesso-servicos.md`](docs/roteiro-acesso-servicos.md) — 🚦 Port-forward vs Ingress

> ℹ️ **Relação com a Etapa 2:**
> - **App:** deixa de ser `http://localhost:8080` e passa a ser `http://app-a.local`, `app-b.local`, `app-c.local` via Ingress — uma instância vira três, cada uma com seu próprio hostname.
> - **pgAdmin e SeaweedFS:** os YAMLs desta etapa não incluem Ingress para eles — só ficam acessíveis via `port-forward` (Etapa 7 com Helm é que adiciona os Ingresses `pgadmin.local` e `minio.local`).
> - **Portas:** nenhum conflito com a Etapa 2, pois o `docker compose down` já foi executado.

```bash
# Pré-requisito: configurar o containerd do K3s para aceitar o registry local HTTP
# O K3s usa containerd como runtime — ele NÃO herda a config do Docker.
# Sem isso, os pods entram em ImagePullBackOff ao tentar puxar localhost:5000
sudo mkdir -p /etc/rancher/k3s
sudo tee /etc/rancher/k3s/registries.yaml << 'EOF'
mirrors:
  "localhost:5000":
    endpoint:
      - "http://localhost:5000"
EOF
sudo systemctl restart k3s

# Aguardar o K3s voltar (~20s) e confirmar
kubectl get nodes
# esperado: STATUS = Ready

# Confirmar que a imagem está no registry antes de aplicar os YAMLs
# Se retornar {} ou não tiver "crud-k8s-lab", refaça o push:
#   docker tag crud-k8s-lab:latest localhost:5000/crud-k8s-lab:latest
#   docker push localhost:5000/crud-k8s-lab:latest
curl http://localhost:5000/v2/_catalog
# esperado: {"repositories":["crud-k8s-lab"]}

# Cria todos os recursos definidos no arquivo YAML (Deployment + Service do PostgreSQL)
# apply → cria se não existe, atualiza se já existe
kubectl apply -f k8s/01-postgres.yaml

# Cria os recursos do SeaweedFS (S3 compativel)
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
# Descobrir IP do WSL (o Traefik escuta neste IP):
hostname -I | awk '{print $1}'

# Adiciona os hostnames apontando para o IP do WSL
# >> /etc/hosts → acrescenta ao final do arquivo (não sobrescreve)
sudo sh -c 'echo "<IP-DO-WSL> app-a.local" >> /etc/hosts'
sudo sh -c 'echo "<IP-DO-WSL> app-b.local" >> /etc/hosts'
sudo sh -c 'echo "<IP-DO-WSL> app-c.local" >> /etc/hosts'

# No Windows: C:\Windows\System32\drivers\etc\hosts
# Adicionar: <IP-DO-WSL> app-a.local app-b.local app-c.local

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

# Lista os produtos de cada app — cada uma tem seu próprio banco (mesmo PostgreSQL, schemas isolados por APP_NAME)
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

## Etapa 6: Remover deploy manual ANTES de usar Helm

> ⚠️ Etapas 5 e 7 são alternativas. Remova antes de prosseguir:

```bash
kubectl delete -f k8s/04-netpol.yaml
kubectl delete -f k8s/02-app.yaml
kubectl delete -f k8s/03-minio.yaml
kubectl delete -f k8s/01-postgres.yaml
```

---

## Etapa 7: Deploy com ⎈ Helm (forma profissional)

> 📖 **Leia:** [`docs/roteiro-helm.md`](docs/roteiro-helm.md) — ⎈ Helm charts, templates
> e [`docs/roteiro-acesso-servicos.md`](docs/roteiro-acesso-servicos.md) — 🚦 Port-forward vs Ingress

O chart Helm inclui **toda a infraestrutura**:
- App Java (Spring Boot) — 3 instâncias (app-a, app-b, app-c)
- PostgreSQL
- SeaweedFS (object storage S3)
- pgAdmin
- ServiceMonitor (para Prometheus)
- NetworkPolicies

```bash
# Instala o chart localizado em ./helm/crud-app no cluster
# "crud-lab" → nome da release (usado para referenciar nos comandos seguintes)
# ./helm/crud-app → caminho do chart (pasta local, não repositório remoto)
# -n crud-lab → instala no namespace "crud-lab"
# --create-namespace → cria o namespace se não existir
helm install crud-lab ./helm/crud-app -n crud-lab --create-namespace

# Lista as releases instaladas no namespace crud-lab
# Mostra nome, status, revisão e chart usado
helm list -n crud-lab

# Lista todos os recursos K8s criados pela release
# Mostra Pods, Services, Deployments, Ingresses e seus status
kubectl get all -n crud-lab
```

### Configurar hostnames para Ingress

```bash
# Descobrir IP do WSL
hostname -I | awk '{print $1}'

# Adicionar ao /etc/hosts do WSL
sudo sh -c 'cat >> /etc/hosts << EOF
<IP-DO-WSL> app-a.local
<IP-DO-WSL> app-b.local
<IP-DO-WSL> app-c.local
<IP-DO-WSL> pgadmin.local
<IP-DO-WSL> minio-console.local
EOF'

# No Windows (C:\Windows\System32\drivers\etc\hosts), adicionar:
# <IP-DO-WSL> app-a.local app-b.local app-c.local pgadmin.local minio.local
```

### Acessar serviços via Ingress

> 💡 No WSL, o IP `172.19.207.240` não é acessível diretamente pelo Windows (rede NAT do WSL2). Use port-forward para acessar pelo browser do Windows.

```bash
# Port-forwards para acesso pelo browser do Windows (localhost)
kubectl port-forward -n crud-lab svc/pgadmin 5050:5050 &
kubectl port-forward -n crud-lab svc/minio 9000:9000 &
kubectl port-forward -n crud-lab svc/kibana 5601:5601 &
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80 &
```

| Serviço | URL via Ingress (WSL) | URL via Port-forward (Windows) | Credenciais |
|---------|---------------------|-------------------------------|-------------|
| App-A (API) | http://app-a.local/api/produtos | - | - |
| App-B (API) | http://app-b.local/api/produtos | - | - |
| App-C (API) | http://app-c.local/api/produtos | - | - |
| pgAdmin | http://pgadmin.local | http://localhost:5050 | admin@admin.com / admin |
| SeaweedFS (S3) | http://minio-console.local | http://localhost:9000 | minioadmin / minioadmin |
| Kibana | http://kibana.local | http://localhost:5601 | - |
| Grafana | http://\<IP-DO-WSL\>:30300 | http://localhost:3000 | admin / admin |

### Acessar serviços via port-forward (alternativa)

```bash
# pgAdmin → http://localhost:5050
# svc/pgadmin → nome do Service | 5050:5050 → porta_local:porta_do_service
kubectl port-forward -n crud-lab svc/pgadmin 5050:5050 &

# SeaweedFS S3 API → http://localhost:9000
kubectl port-forward -n crud-lab svc/minio 9000:9000 &

# Grafana → http://localhost:3000
# O Service do Grafana expõe na porta 80 internamente — mapeamos para 3000 localmente
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80 &

# Prometheus → http://localhost:9090
kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-prometheus 9090:9090 &
```

> 💡 Port-forward morre ao fechar o terminal. Ingress é permanente mas só acessível do WSL.

### Configurar pgAdmin

1. Acesse http://pgadmin.local (ou http://localhost:5050)
2. **Add New Server** → Name: `crud-lab`
3. Host: `postgres`, Port: `5432`, User: `postgres`, Password: `postgres`

### Comandos úteis

```bash
# Aplica alterações feitas no values.yaml ou templates/ sem destruir e recriar tudo
# Cria uma nova revisão — use "helm history" para ver o histórico
helm upgrade crud-lab ./helm/crud-app -n crud-lab

# Lista o histórico de revisões da release
# útil para saber qual revisão estava funcionando antes de um upgrade quebrar algo
helm history crud-lab -n crud-lab

# Volta para uma revisão anterior (ex: revisão 1)
# Use após um upgrade que quebrou algo
helm rollback crud-lab 1 -n crud-lab

# Remove TODOS os recursos criados pela release (Deployments, Services, Ingresses, etc.)
# ⚠️ Dados do PostgreSQL e SeaweedFS são perdidos
helm uninstall crud-lab -n crud-lab
```

### Dashboard JVM no Grafana

Agora que a app está rodando com o ServiceMonitor ativo, o Grafana pode mostrar métricas da JVM.

1. Certifique-se que o port-forward do Grafana está ativo:
   ```bash
   kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80 &
   ```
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
6. Descubra a URL exata do dashboard gerado:
   ```bash
   curl -s -u admin:admin http://localhost:3000/api/search | \
     python3 -c "import json,sys;[print('http://localhost:3000'+d['url']) for d in json.load(sys.stdin) if 'JVM' in d.get('title','')]"
   ```
7. Acesse a URL retornada e selecione nos dropdowns: **Application** = `crud-lab-app`, **Instance** = qualquer IP

> ⚠️ Alguns painéis (uptime, start time) podem aparecer N/A — é uma limitação conhecida do dashboard 4701 com o Micrometer moderno, não um erro da sua configuração. Métricas de memória, CPU, threads e HTTP requests funcionam normalmente.

---

## Etapa 8: 🪣 SeaweedFS - Upload de arquivos

> 📖 **Leia:** [`docs/roteiro-seaweedfs.md`](docs/roteiro-seaweedfs.md) — 🪣 Object storage, buckets, upload

### Criar o bucket

```bash
# Cria um pod temporário usando a imagem da AWS CLI para executar um comando S3
# kubectl run → cria um pod avulso (não gerenciado por Deployment)
# s3-init → nome do pod
# --image=amazon/aws-cli → imagem com o cliente AWS CLI instalado
# --restart=Never → pod não reinicia após terminar (job de uso único)
# -- sh -c "..." → comando executado dentro do pod ao iniciar
# AWS_ACCESS_KEY_ID / AWS_SECRET_ACCESS_KEY → credenciais do SeaweedFS (definidas no ConfigMap)
# --endpoint-url http://minio:9000 → aponta para o SeaweedFS dentro do cluster via DNS do Service
# s3 mb s3://produtos → "make bucket" — cria o bucket chamado "produtos"
kubectl run s3-init -n crud-lab --image=amazon/aws-cli --restart=Never -- \
  sh -c "AWS_ACCESS_KEY_ID=minioadmin AWS_SECRET_ACCESS_KEY=minioadmin aws --endpoint-url http://minio:9000 s3 mb s3://produtos"

# Aguarda o pod terminar de executar o comando
sleep 10

# Verifica o resultado — deve mostrar: make_bucket: produtos
kubectl logs -n crud-lab s3-init

# Remove o pod temporário (não é mais necessário)
kubectl delete pod s3-init -n crud-lab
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
# /api/produtos/1/upload → endpoint de upload, onde "1" é o ID do produto criado acima
# -F "file=@meu-arquivo.pdf" → envia o arquivo como multipart/form-data
# @ → indica que é um caminho de arquivo local (não texto)
curl -X POST http://app-a.local/api/produtos/1/upload \
  -F "file=@meu-arquivo.pdf"
```

### Verificar via AWS CLI

```bash
# Executa o comando AWS CLI dentro do pod da app para listar o conteúdo do bucket
# deploy/app-a → alvo é o Deployment (K8s escolhe qual pod usar)
# -- sh -c "..." → comando executado dentro do pod
# s3 ls s3://produtos/1/ → lista os arquivos do bucket no "diretório" do produto ID 1
kubectl exec -n crud-lab deploy/crud-lab-app -- \
  sh -c "aws --endpoint-url http://minio:9000 s3 ls s3://produtos/1/"
```

---

## Etapa 9: GUI para ☸️ Kubernetes (🔭 LENS)

> 📖 **Leia:** [`docs/roteiro-lens.md`](docs/roteiro-lens.md) — 🔭 LENS, 🖥️ k9s

### Instalar LENS no Windows

1. Baixe em https://k8slens.dev/ e instale
2. Crie conta ou faça login

### Configurar (WSL → Windows)

1. No WSL: `cat ~/.kube/config`
2. No LENS (Windows): **File > Add Cluster** → cole o conteúdo
3. Ajuste o campo `server` para o IP do WSL:
   ```bash
   hostname -I | awk '{print $1}'
   ```
   Troque `https://127.0.0.1:6443` por `https://<IP-DO-WSL>:6443`
4. **Add Cluster** → aguarde conectar

### Navegar pelo cluster

| Seção no LENS | O que mostra | Equivalente kubectl |
|---------------|-------------|-------------------|
| **Workloads > Pods** | Todos os pods, status, restarts | `kubectl get pods -A` |
| **Workloads > Deployments** | Deployments, réplicas | `kubectl get deployments -A` |
| **Network > Services** | Services, portas, IPs | `kubectl get svc -A` |
| **Network > Ingresses** | Rotas de entrada | `kubectl get ingress -A` |
| **Config > Secrets** | Secrets (base64) | `kubectl get secrets -A` |

---

## Etapa 10: 🔍 EFK — Centralização de Logs

> 📖 **Leia:** [`docs/roteiro-efk.md`](docs/roteiro-efk.md) — 🔍 Elasticsearch, 🌊 Fluentd, 📈 Kibana

### O que é EFK?

```
[App logs → stdout] → [Fluentd coleta] → [Elasticsearch armazena] → [Kibana visualiza]
```

### Passo 1: Pull prévio das imagens pesadas

```bash
docker pull docker.elastic.co/elasticsearch/elasticsearch:8.13.0
docker pull docker.elastic.co/kibana/kibana:8.13.0
```

> 💡 As imagens são ~1GB cada. Baixar via `docker pull` é mais estável que o pull interno do kubelet.

### Passo 2: Rebuild da app

```bash
cd crud-k8s-lab
mvn clean package -DskipTests
docker build -t crud-k8s-lab:latest .
docker tag crud-k8s-lab:latest localhost:5000/crud-k8s-lab:latest
docker push localhost:5000/crud-k8s-lab:latest
```

### Passo 3: Deploy do EFK

```bash
helm upgrade crud-lab ./helm/crud-app -n crud-lab
kubectl get pods -n crud-lab -w
```

### Passo 4: Restart da app

```bash
kubectl rollout restart deployment app-a -n crud-lab
kubectl rollout restart deployment app-b -n crud-lab
kubectl rollout restart deployment app-c -n crud-lab
kubectl rollout status deployment app-a -n crud-lab --timeout=60s
```

### Passo 5: Recriar Fluentd

```bash
kubectl exec -n crud-lab $(kubectl get pod -n crud-lab -l app=fluentd -o name | head -1) -- rm -f /var/log/fluentd-containers.log.pos
kubectl delete pod -n crud-lab -l app=fluentd
sleep 15
```

### Passo 6: Configurar hostname

```bash
sudo sh -c 'echo "<IP-DO-WSL> kibana.local" >> /etc/hosts'
# No Windows: adicionar <IP-DO-WSL> kibana.local ao hosts
```

### Passo 7: Gerar logs e verificar

```bash
for i in $(seq 1 10); do curl -s http://app-a.local/api/produtos > /dev/null; done
curl -X POST http://app-a.local/api/produtos \
  -H "Content-Type: application/json" \
  -d '{"nome":"Teste EFK","descricao":"Log test","preco":10}'

sleep 10
kubectl exec -n crud-lab deploy/elasticsearch -- curl -s http://localhost:9200/_cat/indices
kubectl logs -n crud-lab -l app=fluentd --tail=5
```

### Passo 8: Acessar Kibana

1. Acesse http://kibana.local
2. **Management > Stack Management > Kibana > Data Views**
3. **Create data view**
4. Name: `crud-app-logs`, Index pattern: `crud-app-logs-*`, Timestamp: `@timestamp`
5. **Save data view to Kibana**
6. **Discover** → selecione `crud-app-logs` → logs aparecem em tempo real

### Consultas KQL úteis

```
level: "INFO"
logger_name: "com.lab.crud.controller.ProdutoController"
message: "produto"
level: "ERROR" AND message: "produto"
```

---

## Etapa 11: 🐄 Rancher — Gerenciamento ☸️ Kubernetes

> 📖 **Leia:** [`docs/roteiro-rancher.md`](docs/roteiro-rancher.md) — 🐄 Rancher, 🔐 RBAC, 🔒 TLS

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

helm install rancher rancher-stable/rancher \
  -n cattle-system --create-namespace \
  --set hostname=rancher.local \
  --set bootstrapPassword=admin \
  --set ingress.ingressClassName=traefik \
  --set replicas=1

kubectl get pods -n cattle-system -w
```

> 💡 No WSL com K3s, o ingressClassName é `traefik` (diferente do Docker Desktop Mac que usa `nginx`).

### Configurar hostname

```bash
sudo sh -c 'echo "<IP-DO-WSL> rancher.local" >> /etc/hosts'
# No Windows: adicionar <IP-DO-WSL> rancher.local ao hosts
```

### Primeiro acesso

1. Acesse https://rancher.local (aceite o certificado autoassinado)
2. Password de bootstrap: `admin`
3. Defina nova senha
4. Aceite a URL do server

### Explorar o Rancher

| Seção | O que fazer |
|-------|-------------|
| **Cluster Management** | Ver cluster `local` |
| **Cluster Explorer** | Visão completa (substitui LENS) |
| **Workloads** | Ver pods, deployments |
| **Apps & Marketplace** | Instalar Helm charts pelo browser |
| **Users & Authentication** | Criar usuários, definir permissões (RBAC) |

> 📖 **Próximo passo:** Para fazer o deploy de toda a stack pela GUI do Rancher (sem terminal), veja [`docs/roteiro-deploy-via-rancher.md`](docs/roteiro-deploy-via-rancher.md)

---

## Troubleshooting

<details>
<summary>🔧 ImagePullBackOff no Elasticsearch/Kibana</summary>

```bash
docker pull docker.elastic.co/elasticsearch/elasticsearch:8.13.0
docker pull docker.elastic.co/kibana/kibana:8.13.0
kubectl delete pod -n crud-lab -l app=elasticsearch
kubectl delete pod -n crud-lab -l app=kibana
```
</details>

<details>
<summary>🔧 Fluentd "pattern not matched"</summary>

O K3s usa containerd (formato CRI). O chart já usa o parser `regexp` correto. Se ver esse erro:

```bash
kubectl exec -n crud-lab <fluentd-pod> -- head -3 /var/log/containers/*app-a*.log
helm upgrade crud-lab ./helm/crud-app -n crud-lab
kubectl delete pod -n crud-lab -l app=fluentd
```
</details>

<details>
<summary>🔧 Fluentd "400 - Rejected by Elasticsearch"</summary>

Índice com mapeamento corrompido:

```bash
kubectl exec -n crud-lab deploy/elasticsearch -- curl -s -X DELETE "http://localhost:9200/crud-app-logs-YYYY.MM.DD"
kubectl exec -n crud-lab $(kubectl get pod -n crud-lab -l app=fluentd -o name | head -1) -- rm -f /var/log/fluentd-containers.log.pos
kubectl delete pod -n crud-lab -l app=fluentd
sleep 15
for i in $(seq 1 5); do curl -s http://app-a.local/api/produtos > /dev/null; done
kubectl exec -n crud-lab deploy/elasticsearch -- curl -s http://localhost:9200/_cat/indices
```
</details>

<details>
<summary>🔧 Kibana "Ready to try Kibana? First, you need data"</summary>

Elasticsearch não recebeu dados. Verifique:
1. A app tem `log.info(...)` nos endpoints
2. Fluentd está rodando: `kubectl logs -n crud-lab -l app=fluentd --tail=5`
3. Gere tráfego e aguarde 10s
4. Confirme índice: `kubectl exec -n crud-lab deploy/elasticsearch -- curl -s http://localhost:9200/_cat/indices`
</details>

<details>
<summary>🔧 Rancher não abre (connection refused)</summary>

Pods ainda subindo: `kubectl get pods -n cattle-system -w`
Verificar logs: `kubectl logs -n cattle-system -l app=rancher --tail=10`
</details>

<details>
<summary>🔧 Helm upgrade com conflito "spec.replicas"</summary>

O LENS ou outro cliente escalou manualmente o deployment:

```bash
kubectl delete deployment crud-lab-app -n crud-lab
helm upgrade crud-lab ./helm/crud-app -n crud-lab
```
</details>

---

## Resumo dos serviços

| Serviço | URL | Credenciais | Protocolo |
|---------|-----|-------------|-----------|
| App-A (API) | http://app-a.local/api/produtos | - | HTTP |
| App-B (API) | http://app-b.local/api/produtos | - | HTTP |
| App-C (API) | http://app-c.local/api/produtos | - | HTTP |
| pgAdmin | http://pgadmin.local | admin@admin.com / admin | HTTP |
| SeaweedFS (S3) | http://minio-console.local | minioadmin / minioadmin | HTTP |
| Kibana (logs) | http://kibana.local | - | HTTP |
| Grafana (métricas) | http://localhost:3000 (port-forward) | admin / admin | HTTP |
| Rancher | https://rancher.local | admin / (sua senha) | HTTPS |
