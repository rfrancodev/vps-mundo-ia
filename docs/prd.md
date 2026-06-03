# PRD - Plataforma Privada de IA para Desenvolvimento e Automação

## 1. Visão Geral

### Nome do Projeto

Servidor IA Privado

### Objetivo

Disponibilizar uma plataforma privada de Inteligência Artificial hospedada em VPS própria, permitindo o desenvolvimento de software, automações, agentes de IA e análise de documentos sem dependência obrigatória de serviços pagos por token.

A plataforma deverá fornecer uma experiência semelhante aos assistentes modernos de IA, mantendo controle total dos dados, infraestrutura e modelos utilizados.

---

## 2. Problema

Ferramentas comerciais de IA possuem limitações relacionadas a:

* Custos recorrentes por assinatura ou consumo de tokens
* Dependência de provedores externos
* Restrições de privacidade
* Limitações de customização
* Dificuldade de integração com fluxos internos

O projeto busca criar uma solução própria que reduza essas dependências.

---

## 3. Objetivos do Produto

### Objetivos Principais

* Disponibilizar acesso privado a modelos LLM executados em VPS.
* Auxiliar no desenvolvimento de software.
* Auxiliar na criação de automações.
* Auxiliar na criação de agentes de IA.
* Permitir análise de documentos.
* Permitir expansão futura para múltiplos usuários.

### Objetivos Secundários

* Centralizar ferramentas de IA em uma única plataforma.
* Criar ambiente reutilizável para projetos profissionais.
* Servir como laboratório para experimentação de agentes e workflows.

---

## 4. Público-Alvo

### Usuário Inicial

Administrador da plataforma.

Responsabilidades:

* Utilização diária da IA.
* Administração da infraestrutura.
* Criação de agentes.
* Criação de automações.

### Usuários Futuros

Usuários convidados.

Permissões:

* Utilização da IA.
* Acesso controlado a ferramentas autorizadas.
* Histórico individual de conversas.

---

## 5. Escopo da Versão Inicial (MVP)

### Chat com IA

O sistema deve permitir:

* Conversação em linguagem natural.
* Histórico de conversas.
* Criação de múltiplas conversas.
* Upload de arquivos.
* Consulta de documentos enviados.

### Desenvolvimento de Software

A IA deve auxiliar em:

* Programação.
* Revisão de código.
* Arquitetura de sistemas.
* DevOps.
* Banco de dados.
* APIs.
* Automações.

### Gestão de Conhecimento

O sistema deve permitir:

* Armazenamento de documentos.
* Consulta semântica.
* Recuperação contextual de informações.
* Persistência de dados operacionais através de PostgreSQL.

### Integração com Fluxos

O sistema deve permitir integração futura com:

* Workflows automatizados.
* APIs externas.
* Ferramentas corporativas.

---

## 6. Funcionalidades Obrigatórias

### F001 - Chat IA

Usuário deve conseguir conversar com a IA.

### F002 - Histórico

Usuário deve visualizar conversas anteriores.

### F003 - Upload de Arquivos

Usuário deve enviar documentos para análise.

### F004 - Busca Contextual

Sistema deve recuperar informações relevantes dos documentos enviados.

### F005 - Multiusuário

Sistema deve suportar múltiplos usuários futuramente.

### F006 - Controle de Acesso

Sistema deve permitir autenticação.

### F007 - Administração

Administrador deve possuir acesso completo à plataforma.

## F008 — Persistência de Dados

O sistema deve utilizar PostgreSQL como banco de dados principal para serviços que necessitem persistência estruturada.

### F009 - Workflows

Sistema deve suportar integração com mecanismos de automação.



---

## 7. Requisitos Não Funcionais

### RNF001 - Baixo Custo

A solução deve operar utilizando recursos gratuitos da VPS Oracle.

### RNF002 - Privacidade

Dados enviados pelos usuários não devem ser compartilhados com terceiros.

### RNF003 - Escalabilidade

A arquitetura deve permitir crescimento futuro.

### RNF004 - Disponibilidade

Serviços devem reiniciar automaticamente após falhas.

### RNF005 - Manutenibilidade

Toda a infraestrutura deve ser gerenciada por containers.

### RNF006 - Segurança

Acesso externo deve ocorrer exclusivamente através de HTTPS.

## RNF007 — Flexibilidade de Modelos

A arquitetura deverá permitir a utilização de múltiplos modelos LLM no futuro sem necessidade de alterações estruturais significativas.

O Qwen3 14B Q4_K_M será o modelo padrão inicial da plataforma, mas a solução deverá possibilitar a substituição ou adição de novos modelos compatíveis com Ollama.

### RNF008 - Observabilidade

A plataforma deve fornecer visibilidade básica de saúde dos serviços.

---

## 8. Restrições

### Infraestrutura

* Oracle Cloud VPS
* 4 vCPU
* 24 GB RAM
* 200 GB SSD
* Ubuntu 22.04

### IA

Modelo principal:

* Qwen3 14B Q4_K_M

### Hospedagem

* Domínio próprio
* Cloudflare

---

## 9. Critérios de Sucesso

A plataforma será considerada bem-sucedida quando:

* O usuário conseguir utilizar a IA diariamente para desenvolvimento.
* O ambiente suportar múltiplos projetos simultaneamente.
* O sistema permanecer estável durante uso contínuo.
* Os serviços puderem ser administrados sem acesso frequente ao terminal.
* O ambiente permitir expansão futura para múltiplos usuários.
* A arquitetura permitir a troca ou inclusão de novos modelos sem necessidade de reconstrução da plataforma.

---

## 10. Fora do Escopo do MVP

Não fazem parte da primeira versão:

* Treinamento de modelos próprios.
* Fine-tuning.
* Cluster distribuído.
* GPU dedicada.
* Alta disponibilidade.
* Balanceamento de carga.
* Marketplace de agentes.
* Cobrança de usuários.
