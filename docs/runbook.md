# RUNBOOK.md

# Manual Operacional

Versão: 1.0

Status: Aprovado

---

# 1. Objetivo

Documentar os procedimentos operacionais da plataforma.

Este documento cobre:

* Operação diária
* Manutenção
* Atualizações
* Backup
* Recuperação
* Diagnóstico

---

# 2. Informações do Ambiente

## Infraestrutura

```text
Oracle Cloud
Ubuntu 22.04
4 vCPU
24 GB RAM
200 GB SSD
```

---

## Stack

```text
Docker
Portainer
Nginx Proxy Manager

PostgreSQL 17
pgvector

Ollama
Open WebUI
n8n

Cloudflare
```

---

# 3. Estrutura de Diretórios

```text
/opt/ai-platform

├── backups
├── compose
├── docs
├── logs
└── scripts
```

---

# 4. Serviços

## Containers Esperados

```text
svc-nginx-proxy-manager
svc-portainer
svc-postgres
svc-ollama
svc-open-webui
svc-n8n
```

---

# 5. Operação Diária

## Verificar Containers

```bash
docker ps
```

Resultado esperado:

Todos os containers em estado:

```text
Up
```

---

## Verificar Uso de Recursos

```bash
docker stats
```

Monitorar:

* CPU
* RAM

---

## Verificar Espaço em Disco

```bash
df -h
```

Alerta:

Uso acima de 80%.

---

# 6. PostgreSQL

## Acessar Banco

```bash
docker exec -it svc-postgres psql -U postgres
```

---

## Verificar Versão

```sql
SELECT version();
```

---

## Verificar Extensões

```sql
SELECT extname FROM pg_extension;
```

Resultado esperado:

```text
vector
```

---

# 7. Ollama

## Verificar Modelos

```bash
docker exec -it svc-ollama ollama list
```

---

## Testar Modelo

```bash
docker exec -it svc-ollama ollama run qwen3:14b
```

Prompt:

```text
Explique o que é Docker.
```

---

## Atualizar Modelo

```bash
docker exec -it svc-ollama ollama pull qwen3:14b
```

---

# 8. Open WebUI

## Verificações

Confirmar:

* Login funcional
* Histórico disponível
* Modelo visível
* Chat respondendo

---

# 9. n8n

## Verificações

Confirmar:

* Login funcional
* Workflows carregados
* PostgreSQL conectado

---

## Teste Rápido

Executar workflow:

```text
Manual Trigger
↓
Set
↓
Success
```

Resultado esperado:

Execução concluída.

---

# 10. Portainer

## Verificações

Confirmar:

* Login funcional
* Todos os containers visíveis
* Stacks carregadas

---

# 11. Backup

## PostgreSQL

Backup manual:

```bash
docker exec svc-postgres pg_dumpall -U postgres > backup.sql
```

---

## Open WebUI

Backup do volume:

```bash
docker run --rm \
-v data-open-webui:/source \
-v $(pwd):/backup \
alpine \
tar czf /backup/open-webui.tar.gz /source
```

---

## Nginx Proxy Manager

Backup do volume:

```bash
docker run --rm \
-v data-nginx:/source \
-v $(pwd):/backup \
alpine \
tar czf /backup/nginx.tar.gz /source
```

---

# 12. Restore

## PostgreSQL

```bash
cat backup.sql | docker exec -i svc-postgres psql -U postgres
```

---

## Volumes

Restaurar utilizando:

```bash
tar xzf arquivo.tar.gz
```

antes da recriação dos containers.

---

# 13. Atualizações

## Processo Obrigatório

```text
Backup
↓
Atualização
↓
Validação
↓
Liberação
```

---

## Atualizar Container

```bash
docker compose pull
docker compose up -d
```

---

## Pós Atualização

Validar:

* Open WebUI
* PostgreSQL
* Ollama
* n8n
* Portainer

---

# 14. Reinicialização da VPS

## Após reboot

Executar:

```bash
docker ps
```

Validar:

* Todos os containers iniciaram
* Domínios respondem
* HTTPS ativo

---

# 15. Troubleshooting

## Problema

Open WebUI não responde.

### Diagnóstico

```bash
docker logs svc-open-webui
```

### Correção

```bash
docker restart svc-open-webui
```

---

## Problema

Modelo não aparece.

### Diagnóstico

```bash
docker exec -it svc-ollama ollama list
```

### Correção

```bash
docker exec -it svc-ollama ollama pull qwen3:14b
```

---

## Problema

PostgreSQL indisponível.

### Diagnóstico

```bash
docker logs svc-postgres
```

### Correção

Verificar:

* Volume
* Espaço em disco
* Credenciais

---

## Problema

n8n não conecta ao banco.

### Diagnóstico

Verificar variáveis:

```text
DB_POSTGRESDB_HOST
DB_POSTGRESDB_DATABASE
DB_POSTGRESDB_USER
DB_POSTGRESDB_PASSWORD
```

---

## Problema

Certificado HTTPS inválido.

### Diagnóstico

Verificar:

* DNS
* Proxy Cloudflare
* Nginx Proxy Manager

---

# 16. Checklist Mensal

## Infraestrutura

* [ ] Espaço em disco abaixo de 80%
* [ ] Containers saudáveis
* [ ] Backups válidos

---

## IA

* [ ] Qwen3 operacional
* [ ] Open WebUI operacional

---

## Banco

* [ ] PostgreSQL operacional
* [ ] pgvector habilitado

---

## Automações

* [ ] n8n operacional
* [ ] Workflows críticos testados

---

## Segurança

* [ ] HTTPS válido
* [ ] Senhas revisadas
* [ ] Cloudflare ativo
