# DEPLOYMENT_PLAN.md

# Plano de Implantação

Versão: 1.0

Status: Pronto para Execução

---

# Objetivo

Implantar a plataforma completa de IA na VPS Oracle Cloud seguindo uma sequência controlada e validável.

---

# Ordem Oficial de Implantação

```text
FASE 00 - Cloudflare
FASE 01 - VPS
FASE 02 - Docker
FASE 03 - Rede Docker
FASE 04 - Portainer
FASE 05 - PostgreSQL + pgvector
FASE 06 - Ollama
FASE 07 - Qwen3 14B
FASE 08 - Open WebUI
FASE 09 - n8n
FASE 10 - Nginx Proxy Manager
FASE 11 - Backup
FASE 12 - Homologação
```

---

# Estrutura de Diretórios

Criar:

```bash
mkdir -p /opt/ai-platform/{compose,backups,docs,logs,scripts}
```

Validar:

```bash
tree /opt/ai-platform
```

---

# Estrutura Compose

```text
/opt/ai-platform/compose

├── infrastructure
├── databases
├── ai
└── automation
```

---

# Arquivo Global

Criar:

```text
/opt/ai-platform/.env
```

Modelo:

```env
TZ=America/Sao_Paulo

POSTGRES_DB=ai_platform
POSTGRES_USER=admin
POSTGRES_PASSWORD=ALTERAR

N8N_ENCRYPTION_KEY=ALTERAR

OPENWEBUI_SECRET_KEY=ALTERAR
```

---

# Rede Docker

Criar:

```bash
docker network create network-ai
```

Validar:

```bash
docker network ls
```

---

# Implantação do Portainer

Diretório:

```text
compose/infrastructure
```

Arquivo:

```text
portainer.yml
```

Objetivo:

* Administração Docker
* Visualização de containers
* Gerenciamento de stacks

Validação:

```bash
docker ps
```

Container esperado:

```text
svc-portainer
```

---

# Implantação PostgreSQL

Diretório:

```text
compose/databases
```

Arquivo:

```text
postgres.yml
```

Configuração:

```text
PostgreSQL 17
pgvector
```

Volume:

```text
data-postgres
```

Validação:

```sql
SELECT version();
```

---

# Validação pgvector

Executar:

```sql
CREATE EXTENSION IF NOT EXISTS vector;
```

Validar:

```sql
SELECT extname
FROM pg_extension;
```

Resultado esperado:

```text
vector
```

---

# Implantação Ollama

Diretório:

```text
compose/ai
```

Arquivo:

```text
ollama.yml
```

Volume:

```text
data-ollama
```

Validação:

```bash
curl http://localhost:11434/api/tags
```

---

# Download do Modelo

Executar:

```bash
docker exec -it svc-ollama ollama pull qwen3:14b
```

Validar:

```bash
docker exec -it svc-ollama ollama list
```

Resultado esperado:

```text
qwen3:14b
```

---

# Implantação Open WebUI

Diretório:

```text
compose/ai
```

Arquivo:

```text
open-webui.yml
```

Integração:

```text
Open WebUI
→ Ollama
```

Validação:

* Login
* Modelo visível
* Chat funcional

---

# Implantação n8n

Diretório:

```text
compose/automation
```

Arquivo:

```text
n8n.yml
```

Banco:

```text
PostgreSQL
```

Não utilizar SQLite.

Validação:

Workflow de teste executado.

---

# Implantação Nginx Proxy Manager

Diretório:

```text
compose/infrastructure
```

Arquivo:

```text
npm.yml
```

Subdomínios:

```text
ia.dominio.com
n8n.dominio.com
portainer.dominio.com
```

SSL:

```text
Let's Encrypt
```

ou

```text
Cloudflare Origin Certificate
```

(decisão durante implantação)

---

# Cloudflare

Configurações mínimas:

```text
SSL/TLS = Full (Strict)
```

Proxy:

```text
ON
```

DNS:

```text
ia
n8n
portainer
```

---

# Homologação

Checklist final:

## IA

* [ ] Open WebUI acessível
* [ ] Qwen3 responde
* [ ] Histórico funcionando

## Banco

* [ ] PostgreSQL acessível
* [ ] pgvector ativo

## Automação

* [ ] n8n acessível
* [ ] Workflow teste executado

## Infraestrutura

* [ ] Portainer acessível
* [ ] Containers saudáveis

## Segurança

* [ ] HTTPS válido
* [ ] Cloudflare ativo

---

# Critério de Conclusão

A implantação será considerada concluída quando:

* Todos os containers estiverem operacionais.
* Todos os subdomínios estiverem funcionais.
* Todos os testes definidos no TASKS.md estiverem aprovados.
* O ambiente permanecer estável por 24 horas sem intervenção manual.
