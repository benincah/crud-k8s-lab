# Convenções do Projeto

## Java / Spring Boot
- Pacote base: `com.lab.crud`
- Controllers em `com.lab.crud.controller`, anotados com `@RestController`
- Models em `com.lab.crud.model`, anotados com `@Entity`
- Repositories em `com.lab.crud.repository`, extendendo `JpaRepository`
- Configs em `com.lab.crud.config`
- Sempre adicionar `log.info(...)` nos endpoints dos controllers (necessário para EFK)
- Variáveis de ambiente injetadas via `@Value` ou `application.yml`

## Kubernetes / YAMLs
- Namespace: sempre `crud-lab`
- Labels padrão nos pods: `app: <nome-do-servico>`
- NetworkPolicies sempre incluem regra para `kube-system` (Traefik/NGINX precisa passar)
- Probes: `readinessProbe` em `/actuator/health` com `initialDelaySeconds: 20`, `livenessProbe` com `initialDelaySeconds: 30`
- Imagem da app: `localhost:5000/crud-k8s-lab:latest` (WSL) ou `localhost:5001/crud-k8s-lab:latest` (Mac)
- ingressClassName: `traefik` (WSL/K3s) ou `nginx` (Mac/Docker Desktop)

## Helm
- Release name: `crud-lab`
- Chart path: `./helm/crud-app`
- Recursos criados com prefixo `crud-lab-` (ex: `crud-lab-app`)
- Sempre usar `helm upgrade` para atualizar, nunca deletar e recriar
- Após mudanças no chart, copiar arquivos para o WSL antes de fazer upgrade

## Docker
- Build: `docker build -t crud-k8s-lab:latest .`
- Tag para registry WSL: `docker tag crud-k8s-lab:latest localhost:5000/crud-k8s-lab:latest`
- Tag para registry Mac: `docker tag crud-k8s-lab:latest localhost:5001/crud-k8s-lab:latest`
- Push: `docker push localhost:5000/crud-k8s-lab:latest`
- Verificar registry: `curl http://localhost:5000/v2/_catalog`

## Plataformas
- WSL: K3s, Traefik, registry porta 5000, Grafana via port-forward localhost:3000
- Mac: Docker Desktop, NGINX, registry porta 5001, Grafana via port-forward localhost:3000
- Arquivos editados no Windows (VS Code) precisam ser copiados para o WSL antes de aplicar
