# 🪣 Roteiro de Estudo: SeaweedFS (Object Storage S3)

## 1. O que é Object Storage?

**Analogia:** Um "Google Drive programável". Você armazena arquivos (objetos) em pastas (buckets) e acessa via API.

Este projeto usa **SeaweedFS** como object storage local, compatível com a API do Amazon S3 — ou seja, tudo que funciona com S3 funciona aqui. É ideal para:
- Upload de arquivos (PDFs, imagens, backups)
- Armazenamento de logs
- Data lake

> **Por que SeaweedFS?** O MinIO removeu as imagens públicas e binários open-source. O SeaweedFS é uma alternativa open-source compatível com S3, disponível no Docker Hub como `chrislusf/seaweedfs`.

---

## 2. Conceitos fundamentais

| Conceito | Analogia | Exemplo no projeto |
|----------|----------|-------------------|
| **Bucket** | Pasta raiz | `produtos` |
| **Object** | Arquivo dentro do bucket | `1/manual.pdf` |
| **Key** | Caminho do arquivo | `1/manual.pdf` (id do produto + nome) |
| **Endpoint** | URL do servidor | `http://minio:9000` |
| **Access Key** | Usuário | `minioadmin` |
| **Secret Key** | Senha | `minioadmin` |

---

## 3. SeaweedFS no projeto

### Docker Compose:

```yaml
minio:
  image: chrislusf/seaweedfs
  command: server -s3 -s3.port=9000 -s3.config=/etc/seaweedfs/s3.json -dir=/data -volume.port=8888 -filer.port=8111
  ports:
    - "9000:9000"     # API S3 (aplicação usa esta)
    - "9333:9333"     # Master node
  volumes:
    - miniodata:/data
    - ./seaweedfs-s3.json:/etc/seaweedfs/s3.json
```

> ⚠️ `-volume.port=8888` evita conflito com a porta 8080 da aplicação Spring Boot. `-filer.port=8111` evita conflito de porta gRPC interna entre o volume server e o filer (ambos usariam 18888 por padrão).

O arquivo `seaweedfs-s3.json` define as credenciais de acesso:

```json
{
  "identities": [
    {
      "name": "minioadmin",
      "credentials": [
        { "accessKey": "minioadmin", "secretKey": "minioadmin" }
      ],
      "actions": ["Admin", "Read", "Write", "List", "Tagging"]
    }
  ]
}
```

| Porta | Uso |
|-------|-----|
| 9000 | API S3 (a app Java se conecta aqui) |
| 9333 | Master node do SeaweedFS |

### Kubernetes (k8s/03-minio.yaml):

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: seaweedfs-s3-config
  namespace: crud-lab
data:
  s3.json: |
    { "identities": [{ "name": "minioadmin", "credentials": [{ "accessKey": "minioadmin", "secretKey": "minioadmin" }], "actions": ["Admin","Read","Write","List","Tagging"] }] }
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: minio
  namespace: crud-lab
spec:
  replicas: 1
  selector:
    matchLabels:
      app: minio
  template:
    metadata:
      labels:
        app: minio
    spec:
      containers:
        - name: minio
          image: chrislusf/seaweedfs
          args: ["server", "-s3", "-s3.port=9000", "-s3.config=/etc/seaweedfs/s3.json", "-dir=/data"]
          ports:
            - containerPort: 9000
            - containerPort: 9333
          volumeMounts:
            - name: s3config
              mountPath: /etc/seaweedfs
      volumes:
        - name: s3config
          configMap:
            name: seaweedfs-s3-config
---
apiVersion: v1
kind: Service
metadata:
  name: minio
  namespace: crud-lab
spec:
  selector:
    app: minio
  ports:
    - name: api
      port: 9000
    - name: master
      port: 9333
```

---

## 4. Como a App Java usa o SeaweedFS (via SDK MinIO)

### Configuração (MinioConfig.java):

```java
@Bean
public MinioClient minioClient() {
    return MinioClient.builder()
            .endpoint(url)              // http://minio:9000
            .credentials(accessKey, secretKey)
            .build();
}
```

### Upload de arquivo (ProdutoController.java):

```java
@PostMapping("/{id}/upload")
public ResponseEntity<Produto> upload(@PathVariable Long id, @RequestParam("file") MultipartFile file) {
    // ...
    minioClient.putObject(PutObjectArgs.builder()
            .bucket(bucket)                              // "produtos"
            .object(id + "/" + file.getOriginalFilename()) // "1/manual.pdf"
            .stream(file.getInputStream(), file.getSize(), -1)
            .contentType(file.getContentType())
            .build());
    // ...
}
```

### Fluxo:

```
[Usuário] → POST /api/produtos/1/upload (com arquivo)
    → [App Java] → putObject → [SeaweedFS bucket "produtos"]
                                    └── 1/manual.pdf
```

---

## 5. Console Web

O SeaweedFS não tem console web visual como o MinIO. Para gerenciar buckets e objetos use a API S3 diretamente ou o `aws cli`:

```bash
# Instalar aws cli
sudo apt-get install -y awscli

# Configurar apontando para o SeaweedFS local
aws configure set aws_access_key_id minioadmin
aws configure set aws_secret_access_key minioadmin
aws configure set default.region us-east-1

# Listar buckets
aws --endpoint-url http://localhost:9000 s3 ls

# Criar bucket
aws --endpoint-url http://localhost:9000 s3 mb s3://produtos

# Listar objetos
aws --endpoint-url http://localhost:9000 s3 ls s3://produtos
```

---

## 6. Criar bucket no Kubernetes (pod temporário)

No Kubernetes, use um pod temporário com `aws cli` para criar o bucket:

```bash
kubectl run s3-init -n crud-lab --image=amazon/aws-cli --restart=Never -- \
  sh -c "aws --endpoint-url http://minio:9000 s3 mb s3://produtos"

sleep 10
kubectl logs -n crud-lab s3-init
kubectl delete pod s3-init -n crud-lab
```

---

## 7. AWS CLI — uso local

```bash
# Instalar
sudo apt-get install -y awscli

# Configurar
aws configure set aws_access_key_id minioadmin
aws configure set aws_secret_access_key minioadmin
aws configure set default.region us-east-1

# Criar bucket
aws --endpoint-url http://localhost:9000 s3 mb s3://produtos

# Upload de arquivo
aws --endpoint-url http://localhost:9000 s3 cp meu-arquivo.pdf s3://produtos/

# Listar objetos
aws --endpoint-url http://localhost:9000 s3 ls s3://produtos

# Download
aws --endpoint-url http://localhost:9000 s3 cp s3://produtos/meu-arquivo.pdf ./download.pdf
```

---

## 8. SeaweedFS vs S3 (Amazon)

| Aspecto | SeaweedFS | Amazon S3 |
|---------|----------|-----------|
| Onde roda | Self-hosted (seu servidor) | Cloud AWS |
| Custo | Gratuito | Pago por uso |
| API | Compatível com S3 | API original |
| Uso ideal | Dev/staging, on-premise | Produção cloud |
| Migração | Trocar endpoint e credenciais | - |

**Vantagem:** Você desenvolve com SeaweedFS local e em produção troca para S3 mudando apenas a URL e credenciais no `application.yml`.

---

## 9. Boas práticas

- **Não armazene arquivos no banco de dados** — use object storage (SeaweedFS/S3)
- **Use nomes de bucket descritivos** — `produtos`, `backups`, `logs`
- **Organize objetos por prefixo** — `{id}/{filename}` facilita listagem
- **Configure lifecycle policies** — deletar objetos antigos automaticamente
- **Em produção:** use replicação e versionamento de objetos

---

## Ordem de estudo sugerida

1. **Conceitos** → bucket, object, key
2. **AWS CLI** → criar bucket, listar objetos
3. **API via app** → entender MinioClient no Java
4. **Integração K8s** → Service `minio:9000` como DNS interno
