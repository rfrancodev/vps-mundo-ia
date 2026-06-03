# TASKS.md

# Plano de Implementação

Versão: 1.0

Status: Aprovado para Execução

---

# Regras Gerais

Nenhuma fase poderá iniciar antes da aprovação da fase anterior.

Toda fase deverá possuir:

* Objetivo
* Tarefas
* Critérios de Aceite
* Testes Obrigatórios
* Handoff

---
# FASE 00 — Cloudflare e DNS

## Objetivo

Preparar domínio, DNS e Cloudflare para receber os serviços da plataforma.

Esta fase deve ser concluída antes de qualquer implantação.

---

## Tarefas

### Cloudflare

* [ ] Adicionar domínio ao Cloudflare
* [ ] Confirmar domínio ativo
* [ ] Configurar SSL/TLS como Full (Strict)
* [ ] Habilitar proxy Cloudflare

---

### DNS

Criar os seguintes registros:

* [ ] ia.dominio.com
* [ ] n8n.dominio.com
* [ ] portainer.dominio.com

Todos apontando para o IP público da VPS.

---

### Planejamento de Expansão

Reservar os seguintes subdomínios para uso futuro:

* [ ] api.dominio.com
* [ ] agents.dominio.com
* [ ] monitor.dominio.com
* [ ] docs.dominio.com

---

## Critérios de Aceite

* Domínio resolvendo corretamente.
* Cloudflare ativo.
* SSL configurado.
* Subdomínios criados.

---

## Testes Obrigatórios

### Teste 01

Validar resolução DNS.

```bash
nslookup ia.dominio.com
```

Resultado esperado:

Retorno do IP da VPS.

---

### Teste 02

Validar DNS do n8n.

```bash
nslookup n8n.dominio.com
```

Resultado esperado:

Retorno do IP da VPS.

---

### Teste 03

Validar DNS do Portainer.

```bash
nslookup portainer.dominio.com
```

Resultado esperado:

Retorno do IP da VPS.

---

### Teste 04

Verificar status SSL no Cloudflare.

Resultado esperado:

```text
SSL/TLS = Full (Strict)
```

---

### Teste 05

Verificar proxy habilitado.

Resultado esperado:

```text
Proxy Status = Proxied
```

Ícone de nuvem laranja ativo.

---

## Handoff

Liberar FASE 01 — Preparação da VPS.

---

# FASE 01 — Preparação da VPS

## Objetivo

Preparar o servidor para receber a plataforma.

---

## Tarefas

* [ ] Atualizar Ubuntu
* [ ] Configurar timezone
* [ ] Configurar usuário administrativo
* [ ] Configurar SSH seguro
* [ ] Instalar utilitários básicos
* [ ] Criar estrutura de diretórios do projeto

---

## Estrutura Esperada

```text
/opt/ai-platform

├── backups
├── compose
├── docs
├── logs
└── scripts
```

---

## Critérios de Aceite

* Sistema atualizado
* SSH funcional
* Estrutura criada

---

## Testes Obrigatórios

### Teste 01

```bash
ls -la /opt/ai-platform
```

Resultado esperado:

```text
backups
compose
docs
logs
scripts
```

---

### Teste 02

```bash
whoami
```

Resultado esperado:

Usuário administrativo correto.

---

## Handoff

Liberar FASE 02.

---

# FASE 02 — Docker

## Objetivo

Instalar Docker Engine e Docker Compose.

---

## Tarefas

* [ ] Instalar Docker
* [ ] Habilitar inicialização automática
* [ ] Validar Docker Compose

---

## Critérios de Aceite

Docker operacional.

---

## Testes Obrigatórios

### Teste 01

```bash
docker version
```

Resultado esperado:

Cliente e servidor ativos.

---

### Teste 02

```bash
docker compose version
```

Resultado esperado:

Versão exibida.

---

### Teste 03

```bash
docker run hello-world
```

Resultado esperado:

Container executado com sucesso.

---

## Handoff

Liberar FASE 03.

---

# FASE 03 — Rede Base

## Objetivo

Criar infraestrutura Docker compartilhada.

---

## Tarefas

* [ ] Criar network-ai

---

## Critérios de Aceite

Rede disponível.

---

## Testes Obrigatórios

```bash
docker network ls
```

Resultado esperado:

```text
network-ai
```

---

## Handoff

Liberar FASE 04.

---

# FASE 04 — Portainer

## Objetivo

Instalar ambiente de gerenciamento Docker.

---

## Tarefas

* [ ] Criar volume Portainer
* [ ] Implantar container
* [ ] Conectar à network-ai

---

## Critérios de Aceite

Portainer acessível.

---

## Testes Obrigatórios

### Teste 01

```bash
docker ps
```

Resultado esperado:

Container Portainer ativo.

---

### Teste 02

Acessar interface web.

Resultado esperado:

Tela de login.

---

## Handoff

Liberar FASE 05.

---

# FASE 05 — PostgreSQL + pgvector

## Objetivo

Implantar banco principal da plataforma.

---

## Tarefas

* [ ] Criar volume PostgreSQL
* [ ] Implantar PostgreSQL 17
* [ ] Habilitar pgvector
* [ ] Criar usuário administrativo
* [ ] Criar database principal

---

## Critérios de Aceite

Banco funcional.

---

## Testes Obrigatórios

### Teste 01

```bash
docker exec -it svc-postgres psql -U postgres
```

Resultado esperado:

Conexão realizada.

---

### Teste 02

```sql
SELECT extname
FROM pg_extension;
```

Resultado esperado:

```text
vector
```

presente.

---

### Teste 03

```sql
SELECT version();
```

Resultado esperado:

PostgreSQL 17.

---

## Handoff

Liberar FASE 06.

---

# FASE 06 — Ollama

## Objetivo

Implantar motor de inferência.

---

## Tarefas

* [ ] Criar volume Ollama
* [ ] Implantar container
* [ ] Validar API

---

## Critérios de Aceite

Ollama funcional.

---

## Testes Obrigatórios

### Teste 01

```bash
curl http://ollama:11434/api/tags
```

Resultado esperado:

JSON válido.

---

### Teste 02

Container ativo.

```bash
docker ps
```

---

## Handoff

Liberar FASE 07.

---

# FASE 07 — Modelo Qwen3 14B

## Objetivo

Disponibilizar modelo principal.

---

## Tarefas

* [ ] Download do modelo
* [ ] Registro no Ollama
* [ ] Primeiro teste de inferência

---

## Critérios de Aceite

Modelo respondendo.

---

## Testes Obrigatórios

### Teste 01

```bash
ollama list
```

Resultado esperado:

```text
qwen3:14b
```

---

### Teste 02

Prompt de validação.

```text
Explique o que é Docker.
```

Resultado esperado:

Resposta válida.

---

## Handoff

Liberar FASE 08.

---

# FASE 08 — Open WebUI

## Objetivo

Disponibilizar interface principal.

---

## Tarefas

* [ ] Implantar Open WebUI
* [ ] Integrar com Ollama
* [ ] Configurar persistência

---

## Critérios de Aceite

Chat operacional.

---

## Testes Obrigatórios

### Teste 01

Login funcional.

---

### Teste 02

Modelo listado.

---

### Teste 03

Chat retornando respostas.

---

## Handoff

Liberar FASE 09.

---

# FASE 09 — n8n

## Objetivo

Implantar motor de automação.

---

## Tarefas

* [ ] Implantar n8n
* [ ] Configurar PostgreSQL
* [ ] Configurar persistência

---

## Critérios de Aceite

n8n operacional.

---

## Testes Obrigatórios

### Teste 01

Login funcional.

---

### Teste 02

Workflow de teste executado.

Exemplo:

```text
Manual Trigger
↓
Set
↓
Success
```

---

## Handoff

Liberar FASE 10.

---

# FASE 10 — Nginx Proxy Manager

## Objetivo

Publicar serviços externamente.

---

## Tarefas

* [ ] Implantar NPM
* [ ] Configurar SSL
* [ ] Configurar proxy reverso

---

## Critérios de Aceite

Serviços acessíveis externamente.

---

## Testes Obrigatórios

### Teste 01

```text
https://ia.dominio.com
```

Abre corretamente.

---

### Teste 02

```text
https://n8n.dominio.com
```

Abre corretamente.

---

### Teste 03

```text
https://portainer.dominio.com
```

Abre corretamente.

---

## Handoff

Liberar FASE 11.

---

# FASE 11 — Backup

## Objetivo

Garantir recuperação do ambiente.

---

## Tarefas

* [ ] Backup PostgreSQL
* [ ] Backup Open WebUI
* [ ] Backup Portainer
* [ ] Backup NPM

---

## Critérios de Aceite

Backups restauráveis.

---

## Testes Obrigatórios

### Teste 01

Restaurar banco em ambiente temporário.

Resultado esperado:

Dados íntegros.

---

### Teste 02

Validar arquivos de backup.

Resultado esperado:

Arquivos gerados sem erro.

---

## Handoff

Liberar FASE 12.

---

# FASE 12 — Homologação Final

## Objetivo

Validar plataforma completa.

---

## Cenários Obrigatórios

### Cenário 01

Chat IA funcionando.

---

### Cenário 02

Open WebUI acessível externamente.

---

### Cenário 03

n8n executando workflow.

---

### Cenário 04

PostgreSQL operacional.

---

### Cenário 05

Portainer operacional.

---

### Cenário 06

HTTPS válido em todos os serviços.

---

## Critério Final

Projeto considerado concluído quando todos os cenários forem aprovados.
