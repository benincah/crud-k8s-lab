# 🪣 Roteiro de Estudo: MinIO (Object Storage)

## 1. O que é MinIO?

**Analogia:** Um "Google Drive programável". Você armazena arquivos (objetos) em pastas (buckets) e acessa via API S3.

MinIO foi o object storage original deste projeto — compatível com a API do Amazon S3, ideal para:
- Upload de arquivos (PDFs, imagens, backups)
- Armazenamento de logs
- Data lake

> ⚠️ **Status atual:** O MinIO removeu as imagens públicas do Docker Hub e os binários open-source em 2024/2025. Este projeto migrou para **SeaweedFS** como substituto. Veja [`roteiro-seaweedfs.md`](roteiro-seaweedfs.md) para a implementação atual.

---

## 2. Conceitos fundamentais (válidos para qualquer object storage S3-compatível)

| Conceito | Analogia | Exemplo no projeto |
|----------|----------|-------------------|
| **Bucket** | Pasta raiz | `produtos` |
| **Object** | Arquivo dentro do bucket | `1/manual.pdf` |
| **Key** | Caminho do arquivo | `1/manual.pdf` (id do produto + nome) |
| **Endpoint** | URL do servidor | `http://minio:9000` |
| **Access Key** | Usuário | `minioadmin` |
| **Secret Key** | Senha | `minioadmin` |

---

## 3. Como a App Java usa o SDK do MinIO

O SDK do MinIO é compatível com qualquer endpoint S3 — incluindo SeaweedFS, AWS S3, e outros.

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
    minioClient.putObject(PutObjectArgs.builder()
            .bucket(bucket)                              // "produtos"
            .object(id + "/" + file.getOriginalFilename()) // "1/manual.pdf"
            .stream(file.getInputStream(), file.getSize(), -1)
            .contentType(file.getContentType())
            .build());
}
```

### Fluxo:

```
[Usuário] → POST /api/produtos/1/upload (com arquivo)
    → [App Java] → MinioClient.putObject → [SeaweedFS bucket "produtos"]
                                                └── 1/manual.pdf
```

> 💡 O `MinioClient` aponta para `http://minio:9000` — que é o DNS interno do Service K8s chamado `minio`, rodando SeaweedFS. O nome do Service foi mantido como `minio` para não precisar alterar o código Java.

---

## 4. Por que o nome do serviço ainda é "minio"?

No `docker-compose.yml` e nos YAMLs K8s, o serviço de object storage ainda se chama `minio`:

```yaml
services:
  minio:           # nome do serviço = DNS interno
    image: chrislusf/seaweedfs
```

Isso é intencional — o código Java usa `http://minio:9000` como endpoint. Manter o nome evita alterar variáveis de ambiente e configurações da aplicação.

---

## 5. MinIO vs SeaweedFS vs S3

| Aspecto | MinIO (original) | SeaweedFS (atual) | Amazon S3 |
|---------|-----------------|-------------------|-----------|
| Disponibilidade | ❌ Removido do Docker Hub | ✅ Docker Hub público | ✅ Cloud AWS |
| API S3 | ✅ Compatível | ✅ Compatível | ✅ Original |
| Console web | ✅ Sim (porta 9001) | ❌ Não tem | ✅ AWS Console |
| Custo | Gratuito | Gratuito | Pago por uso |
| Uso ideal | Dev/staging | Dev/staging | Produção cloud |

---

## 6. Migração para produção (AWS S3)

Para migrar do SeaweedFS local para o S3 em produção, basta trocar as variáveis de ambiente — o código Java não muda:

```yaml
# values.yaml (produção)
app:
  minio:
    url: https://s3.amazonaws.com
    accessKey: <aws-access-key-id>
    secretKey: <aws-secret-access-key>
    bucket: meu-bucket-producao
```

---

## Ordem de estudo sugerida

1. **Conceitos** → bucket, object, key (seção 2)
2. **SDK Java** → entender MinioClient (seção 3)
3. **Implementação atual** → ver [`roteiro-seaweedfs.md`](roteiro-seaweedfs.md)
4. **Migração S3** → entender portabilidade (seção 6)
