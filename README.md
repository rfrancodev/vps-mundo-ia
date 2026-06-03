# README.md

# AI Platform

Plataforma privada de Inteligência Artificial hospedada em VPS Oracle Cloud para desenvolvimento de software, automações, agentes de IA e gestão de conhecimento.

---

# Objetivo

Disponibilizar um ambiente centralizado para:

* Desenvolvimento de software
* DevOps
* Automação de processos
* Agentes de IA
* RAG (Retrieval Augmented Generation)
* Gestão de conhecimento
* Experimentação de LLMs locais

A plataforma prioriza modelos locais para minimizar dependência de provedores externos e custos por token.

---

# Infraestrutura

## Servidor

```text
Oracle Cloud VPS
Ubuntu 22.04
4 vCPU
24 GB RAM
200 GB SSD
```

---

## Rede

```text
Cloudflare
↓
Nginx Proxy Manager
↓
Serviços Internos
```

---

# Arquitetura

```text
Internet
    │
Cloudflare
    │
    ▼
Nginx Proxy Manager
    │
    ├── ia.dominio.com
    │       │
    │       ▼
    │   Open WebUI
    │       │
    │       ▼
    │     Ollama
    │       │
    │       ▼
    │   Qwen3 14B
    │
    ├── n8n.dominio.com
    │       │
    │       ▼
    │      n8n
    │
    └── portainer.dominio.com
            │
            ▼
        Portainer

                │
                ▼

         PostgreSQL + pgvector
```

---

# Stack

## Infraestrutura

* Docker
* Docker Compose
* Portainer
* Nginx Proxy Manager
* Cloudflare

## IA

* Ollama
* Open WebUI
* Qwen3 14B

## Banco de Dados

* PostgreSQL 17
* pgvector

## Automação

* n8n

---

# Estrutura do Projeto

```text
/opt/ai-platform

├── backups
├── compose
│
│   ├── infrastructure
│   ├── databases
│   ├── ai
│   └── automation
│
├── docs
├── logs
└── scripts
```

---

# Containers

```text
svc-nginx-proxy-manager
svc-portainer
svc-postgres
svc-ollama
svc-open-webui
svc-n8n
```

---

# Volumes

```text
data-postgres
data-ollama
data-open-webui
data-n8n
data-portainer
data-nginx
```

---

# Rede Docker

```text
network-ai
```

Todos os containers devem participar desta rede.

---

# Domínios

## Produção

```text
ia.dominio.com
n8n.dominio.com
portainer.dominio.com
```

## Reservados

```text
api.dominio.com
agents.dominio.com
monitor.dominio.com
docs.dominio.com
```

---

# Ordem de Implantação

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

# Documentação

## Produto

```text
docs/PRD.md
```

Define objetivos, escopo e requisitos.

---

## Arquitetura

```text
docs/SPEC.md
```

Define arquitetura e componentes.

---

## Padrões

```text
docs/DESIGN_SYSTEM.md
```

Define nomenclatura, redes, volumes e convenções.

---

## Implementação

```text
docs/TASKS.md
```

Define etapas de implantação e testes.

---

## Operação

```text
docs/RUNBOOK.md
```

Define manutenção, backup e troubleshooting.

---

## Implantação

```text
docs/DEPLOYMENT_PLAN.md
```

Define a sequência operacional de deploy.

---

# Regras do Projeto

## Obrigatório

* Docker para todos os serviços.
* Persistência através de volumes.
* HTTPS em todos os acessos externos.
* Backup antes de qualquer atualização.
* Utilização da rede network-ai.

---

## Proibido

* Containers sem persistência.
* Senhas hardcoded.
* Bancos expostos publicamente.
* Alterações diretas em produção sem backup.

---

# Critério de Sucesso

O projeto será considerado operacional quando:

* Open WebUI estiver acessível externamente.
* Qwen3 estiver respondendo consultas.
* PostgreSQL estiver funcional.
* pgvector estiver habilitado.
* n8n estiver operacional.
* Portainer estiver operacional.
* HTTPS estiver ativo em todos os serviços.
* Todos os testes do TASKS.md estiverem aprovados.
