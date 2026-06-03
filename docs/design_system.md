# DESIGN_SYSTEM.md

# Platform Design System

Versão: 1.0

Status: Aprovado

---

# 1. Objetivo

Definir padrões obrigatórios para:

* Infraestrutura
* Containers
* Redes
* Volumes
* Domínios
* Segurança
* Backup
* Organização do ambiente

Este documento busca garantir consistência e facilitar manutenção futura.

---

# 2. Convenções Gerais

## Idioma

Padrão oficial:

* Inglês

Motivo:

* Compatibilidade com Docker
* Compatibilidade com Linux
* Compatibilidade com ferramentas DevOps

---

## Formatação

Utilizar:

```text
kebab-case
```

Exemplos:

```text
open-webui
nginx-proxy-manager
postgres-db
```

Não utilizar:

```text
OpenWebUI
open_webui
Open-WebUI
```

---

# 3. Domínios

## Produção

Padrão:

```text
servico.dominio.com
```

Implementação inicial:

```text
ia.dominio.com
n8n.dominio.com
portainer.dominio.com
```

Reservados para expansão:

```text
api.dominio.com
agents.dominio.com
monitor.dominio.com
docs.dominio.com
```

---

# 4. Containers

## Padrão de Nome

```text
svc-{nome}
```

Exemplos:

```text
svc-open-webui
svc-ollama
svc-postgres
svc-n8n
svc-portainer
svc-nginx-proxy-manager
```

---

# 5. Volumes

## Padrão

```text
data-{servico}
```

Exemplos:

```text
data-open-webui
data-ollama
data-qdrant
data-postgres
data-n8n
data-portainer
data-nginx
```

---

# 6. Redes Docker

## Rede Principal

```text
network-ai
```

Todos os containers devem participar desta rede.

Objetivos:

* Comunicação interna.
* Isolamento.
* Simplificação operacional.

---

# 7. Estrutura de Diretórios

## Raiz do Projeto

```text
/opt/ai-platform
```

Estrutura:

```text
/opt/ai-platform

├── compose
├── backups
├── docs
├── logs
└── scripts
```

---

## Compose Files

```text
/opt/ai-platform/compose
```

Arquivos:

```text
docker-compose.yml
docker-compose.override.yml
```

---

## Backups

```text
/opt/ai-platform/backups
```

Estrutura:

```text
postgres/
open-webui/
npm/
```

---

# 8. PostgreSQL

## Banco Principal

Versão padrão:

PostgreSQL 17

Extensões obrigatórias:

- pgvector

Responsabilidades:

- Persistência do n8n
- Persistência futura de agentes
- Metadados da plataforma
- Armazenamento vetorial
- Embeddings
- RAG
- Memória de agentes

O PostgreSQL será o banco de dados único da plataforma.

# 9. Estratégia de Vetorização

A plataforma utilizará pgvector como mecanismo padrão para:

- Busca semântica
- RAG
- Memória de agentes
- Recuperação contextual

Não serão utilizados bancos vetoriais dedicados durante o MVP.

---

# 10. Ollama

## Padrão de Modelos

Modelo inicial:

```text
qwen3:14b
```

Modelos futuros:

```text
qwen3-coder
deepseek-r1
deepseek-distill
```

O sistema deve permitir coexistência de múltiplos modelos.

---

# 11. Segurança

## Exposição Externa

Somente:

```text
80
443
```

devem estar expostos publicamente.

---

## Serviços Internos

Não expor:

```text
PostgreSQL
Ollama
```

Acesso apenas pela rede Docker.

---

## Credenciais

Obrigatório:

* Senhas únicas
* Senhas fortes
* Armazenamento em arquivo .env

Proibido:

* Senhas hardcoded
* Credenciais em docker-compose

---

# 12. Logs

Todos os containers devem utilizar:

```text
json-file
```

Limites:

```text
max-size=10m
max-file=5
```

Objetivo:

Evitar crescimento excessivo de disco.

---

# 13. Backup

## Frequência

Semanal

---

## Serviços Obrigatórios

```text
PostgreSQL
Open WebUI
Nginx Proxy Manager
```

---

## Política

Antes de:

* Atualizações
* Migrações
* Alterações estruturais

deve existir backup válido.

---

# 14. Atualizações

Ordem obrigatória:

```text
Backup
↓
Atualização
↓
Validação
↓
Liberação
```

Nunca atualizar diretamente em produção sem validação.

---

# 15. Observabilidade

Ferramenta principal:

```text
Portainer
```

Monitoramento avançado:

Fora do escopo do MVP.

---

# 16. Padrões de Expansão

Novos serviços devem seguir:

Container:

```text
svc-{nome}
```

Volume:

```text
data-{nome}
```

Subdomínio:

```text
{nome}.dominio.com
```

Rede:

```text
network-ai
```

---

# 17. Critérios de Conformidade

Uma implantação será considerada compatível com este Design System quando:

* Todos os containers seguirem o padrão de nomenclatura.
* Todos os volumes seguirem o padrão definido.
* Todos os serviços estiverem na rede network-ai.
* Nenhum banco estiver exposto publicamente.
* Todas as credenciais estiverem externalizadas.
* Todos os domínios seguirem o padrão definido.
* Todos os serviços críticos possuírem persistência.

---

# Roadmap de Expansão

## Serviços Planejados

### Redis

Status:
Planejado para versões futuras.

Possíveis utilizações:

- Cache de consultas
- Filas de processamento
- Memória temporária para agentes
- Integração avançada com n8n
- Rate limiting
- Armazenamento de sessões

Container previsto:

svc-redis

Volume previsto:

data-redis

Subdomínio:

Não aplicável (uso interno)

Rede:

network-ai