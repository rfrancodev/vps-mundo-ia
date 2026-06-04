# CHANGELOG

Todas as mudanças relevantes da plataforma devem ser registradas neste documento.

---

# 2026-06-03

## Projeto Inicial

### Infraestrutura

* Repositório GitHub criado.
* Oracle Cloud escolhida como provedora da VPS.
* Instância ARM64 (Ampere) provisionada.
* Ubuntu 22.04.5 LTS selecionado como sistema operacional.
* Kernel Oracle atualizado para a versão 6.8.0-1054.

### Arquitetura

* Arquitetura baseada em Docker aprovada.
* Rede Docker compartilhada definida como `network-ai`.
* Cloudflare definido como camada de entrada.
* Nginx Proxy Manager definido como proxy reverso.

### Inteligência Artificial

* Ollama selecionado como engine de inferência.
* Open WebUI selecionado como interface principal.
* Qwen3 14B definido como modelo inicial para testes.

### Banco de Dados

* PostgreSQL 17 aprovado como banco principal.
* pgvector aprovado para armazenamento vetorial.
* Qdrant removido da arquitetura.

### Automação

* n8n aprovado como plataforma de automação.

### Governança

* Processo baseado em Spec Driven Development (SDD).
* Documentação inicial criada:

  * PRD.md
  * SPEC.md
  * DESIGN_SYSTEM.md
  * TASKS.md
  * RUNBOOK.md
  * DEPLOYMENT_PLAN.md

---

# Convenções

## Registro de Alterações

Formato:

YYYY-MM-DD

### Categoria

* Adicionado
* Alterado
* Removido
* Corrigido

Exemplo:

## 2026-07-15

### Adicionado

* Redis para cache.

### Alterado

* Atualização do PostgreSQL 17 para PostgreSQL 18.

### Removido

* Serviço legado de monitoramento.

### Corrigido

* Configuração de backup automatizado.
