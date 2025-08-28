# Diagnóstico Empresarial - MVP

Este repositório contém o código e documentação do projeto **Plataforma de Diagnóstico Empresarial**.

## Estrutura

- `frontend/` → Código do front-end gerado pelo Lovable.ai
- `backend/`
  - `migrations/` → Scripts SQL de criação das tabelas e políticas no Supabase
  - `functions/` → Funções Edge (ex: geração de relatórios em PDF)
- `seeds/` → Arquivos CSV/JSON com base inicial de perguntas e respostas
- `prompts/` → Prompts utilizados no Lovable.ai e especificações do sistema
- `docs/` → Documentação complementar, fluxos e diagramas

## Como usar

1. Configure o Supabase e rode as migrations de `backend/migrations/`.
2. Importe os seeds em `seeds/` no Supabase (via Table Editor ou importador no app).
3. Use os prompts em `prompts/` para regenerar/ajustar o front-end com Lovable.ai.

---
Projeto iniciado em 2025 por Gabriel Souza.
