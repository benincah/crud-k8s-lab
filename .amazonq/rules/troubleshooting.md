# Troubleshooting Conhecido

## ImagePullBackOff
- Causa: containerd do K3s não herda config do Docker
- Solução: configurar `/etc/rancher/k3s/registries.yaml` com mirror para `localhost:5000`
- Após configurar: `sudo systemctl restart k3s`
- Verificar: `curl http://localhost:5000/v2/_catalog`

## Bad Gateway no Ingress (Traefik)
- Causa: NetworkPolicy bloqueando o Traefik (roda no namespace `kube-system`)
- Solução: adicionar `namespaceSelector` com `kubernetes.io/metadata.name: kube-system` nas NetworkPolicies
- Annotation necessária no Ingress: `traefik.ingress.kubernetes.io/router.entrypoints: web`

## pgAdmin "Connection refused" ao postgres
- Causa: NetworkPolicy do postgres não permite tráfego do pod pgadmin
- Solução: adicionar `podSelector: app=pgadmin` na regra de ingress do `netpol-postgres`

## Grafana sem dados no dashboard JVM
- Verificar se Prometheus target está UP: http://localhost:9091/targets
- Job correto no Prometheus: `crud-lab-app` (não `crud-k8s-lab`)
- Dropdown **Application** no dashboard: selecionar `crud-lab-app`
- Descobrir URL do dashboard: `curl -s -u admin:admin http://localhost:3000/api/search | python3 -c "import json,sys;[print('http://localhost:3000'+d['url']) for d in json.load(sys.stdin) if 'JVM' in d.get('title','')]"`

## Porta 9090 já em uso
- Usar porta alternativa: `kubectl port-forward ... 9091:9090 &`

## Arquivo editado no Windows não reflete no WSL
- Os arquivos são editados no VS Code (Windows) e precisam ser copiados para o WSL
- Sempre verificar com `grep` no WSL antes de aplicar YAMLs ou fazer helm upgrade

## Etapa 6 — erros NotFound ao deletar NetworkPolicies
- Normal: o `kubectl delete -f k8s/01-postgres.yaml` deleta o namespace junto
- Solução: sempre deletar `04-netpol.yaml` ANTES do `01-postgres.yaml`
