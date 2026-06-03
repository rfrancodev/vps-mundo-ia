# SPEC.md

# Especificação Técnica

Versão: 1.0

Status: Aprovado para Implementação

---

# 1. Objetivo

Definir a arquitetura técnica da plataforma de IA privada hospedada em VPS Oracle Cloud.

Este documento descreve:

* Componentes do sistema
* Fluxos de comunicação
* Responsabilidades dos serviços
* Estratégia de armazenamento
* Estratégia de rede
* Limitações conhecidas

---

# 2. Arquitetura Geral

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

            Postgresql
```

---

# 3. Componentes

## 3.1 Open WebUI

Responsabilidade:

* Interface principal do usuário.
* Histórico de conversas.
* Upload de documentos.
* Integração com Ollama.
* Integração futura com RAG.

Não executa inferência.

---

## 3.2 Ollama

Responsabilidade:

* Execução dos modelos LLM.
* Gerenciamento dos modelos instalados.
* Disponibilização de API local.

Modelo inicial:

* Qwen3 14B Q4_K_M

Modelos futuros:

* Qwen Coder
* DeepSeek Distill
* Outros compatíveis

---

## 3.3 PostgreSQL

Responsabilidade:

- Banco de dados relacional principal.
- Persistência do n8n.
- Persistência futura de agentes.
- Armazenamento de configurações estruturadas.

Versão inicial:

PostgreSQL 17

Utilizado para armazenamento vetorial com pgvector

---

## 3.4 n8n

Responsabilidade:

* Workflows.
* Integrações.
* Agentes.
* Automações.

Integrações previstas:

* Open WebUI
* Ollama
* APIs externas
* Qdrant

---

## 3.5 Portainer

Responsabilidade:

* Administração Docker.
* Gerenciamento de stacks.
* Logs.
* Reinício de containers.
* Atualizações.

Não será utilizado para monitoramento avançado.

---

## 3.6 Nginx Proxy Manager

Responsabilidade:

* Reverse proxy.
* HTTPS.
* Certificados.
* Exposição dos serviços.

---

# 4. Domínios

Padrão oficial da plataforma:

```text
ia.dominio.com
n8n.dominio.com
portainer.dominio.com
```

Reservados para expansão futura:

```text
api.dominio.com
agents.dominio.com
monitor.dominio.com
```

---

# 5. Rede Docker

Rede principal:

```text
network-ai
```

Todos os containers deverão participar da mesma rede.

Objetivos:

* Comunicação interna.
* Isolamento.
* Facilidade de manutenção.

---

# 6. Persistência

Todos os dados deverão utilizar volumes Docker dedicados.

Volumes previstos:

```text
open-webui-data
ollama-data
pg-data
n8n-data
npm-data
portainer-data
```

Nenhum dado crítico deverá permanecer apenas dentro do container.

---

# 7. Fluxos

## Fluxo de Chat

```text
Usuário
    ↓
Open WebUI
    ↓
Ollama
    ↓
Qwen3
    ↓
Resposta
```

---

## Fluxo de RAG

```text
Usuário
    ↓
Open WebUI
    ↓
Postgresql
    ↓
Contexto
    ↓
Ollama
    ↓
Resposta
```

---

## Fluxo de Automação

```text
Evento
    ↓
n8n
    ↓
Ollama
    ↓
Postgresql
    ↓
Ação
```

---

# 8. Segurança

## Exposição Externa

Todos os acessos deverão utilizar HTTPS.

Cloudflare será o ponto de entrada externo.

---

## Autenticação

Cada serviço possuirá autenticação própria.

Serviços protegidos:

* Open WebUI
* n8n
* Portainer

---

## Acesso SSH

Permitido apenas para administração.

Não deverá ser utilizado para operação diária.

---

# 9. Estratégia de Backup

Itens obrigatórios:

* Configurações do Nginx Proxy Manager
* Dados Open WebUI
* Dados Postgresql
* Dados n8n
* Configurações Portainer

Periodicidade inicial:

* Semanal

Expansão futura:

* Backup automatizado

---

# 10. Estratégia de Atualização

Atualizações deverão ocorrer por serviço.

Ordem recomendada:

1. Backup
2. Atualização da imagem
3. Recriação do container
4. Validação funcional

Atualizações nunca deverão ocorrer sem backup prévio.

---

# 11. Limitações Conhecidas

Infraestrutura disponível:

* 4 vCPU
* 24 GB RAM
* Sem GPU

Impactos:

* Inferência limitada por CPU.
* Baixa concorrência simultânea.
* Modelos acima de 30B não são recomendados.

---

# 12. Critérios de Aceite

A especificação será considerada implementada quando:

* Todos os serviços estiverem containerizados.
* Todos os serviços estiverem acessíveis via domínio.
* Open WebUI estiver integrado ao Ollama.
* Qwen3 14B estiver operacional.
* Postgresql estiver operacional.
* n8n estiver operacional.
* Portainer estiver operacional.
* Persistência de dados estiver validada.
* HTTPS estiver ativo em todos os serviços.
