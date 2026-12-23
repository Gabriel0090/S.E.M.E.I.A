# Arquitetura

Responsáveis: Gabriel e Livia.

## Base organizacional

- `frontend/`: interface e integração com dados — Gabriel.
- `backend/app/`: API REST FastAPI em Python — Gabriel, com modelos e acesso ao banco sob responsabilidade de Livia.
- `database/`: documentação PostgreSQL, migrações Alembic e materiais do Supabase — Livia.
- `assets/`: recursos visuais — Gabriel.
- `docs/`: decisões e acordos compartilhados.

## Tecnologias aprovadas

- Frontend: React, TypeScript, Vite e Tailwind CSS.
- Backend próprio: Python e FastAPI, expondo uma API REST.
- Dados: PostgreSQL, modelos SQLAlchemy e migrações Alembic.
- Integração externa: Google Drive API, com espaço reservado em `backend/app/integrations/google_drive/`.
- Autenticação: Supabase Auth — configuração de Livia e integração com frontend/backend de Gabriel.

O frontend terá sua integração com a API documentada em `integration.md`. O Supabase não substitui o backend FastAPI. Não há código ou configurações executáveis nesta etapa.

## Decisões aprovadas no planejamento do MVP

Registro documental: 2026-12-23 (UTC). Origem: definição explícita do solicitante nesta conversa. Responsáveis pela execução: Gabriel e Livia, conforme a divisão abaixo.

- O solicitante definiu Supabase Auth como parte do trabalho de Livia, substituindo a avaliação anterior. Gabriel integra o login às telas e à API; as permissões detalhadas ainda precisam ser combinadas.
- Gabriel assume frontend, backend fora das áreas de dados, Google Drive e geração de relatórios Excel. Livia mantém banco, modelos, sessões e Supabase Auth.
- A exportação Excel faz parte do MVP; nenhuma biblioteca de geração de planilhas foi escolhida.
- O motivo registrado é a definição explícita do MVP e da divisão de responsabilidades pelo solicitante nesta conversa. Os impactos entre as áreas estão em `integration.md`.

## Registro futuro de decisões

As tecnologias acima foram confirmadas pelo solicitante nesta etapa. Para decisões posteriores, registrar data, responsáveis, questão, escolha, justificativa e impactos nas outras áreas.
