# Arquitetura

Responsáveis: Gabriel e Livia.

## Base organizacional

- `frontend/`: interface e integração com dados — Gabriel.
- `backend/app/`: API REST FastAPI em Python; área compartilhada, com modelos e acesso ao banco sob responsabilidade de Livia.
- `database/`: documentação PostgreSQL, migrações Alembic e materiais do Supabase — Livia.
- `assets/`: recursos visuais — Gabriel.
- `docs/`: decisões e acordos compartilhados.

## Tecnologias aprovadas

- Frontend: React, TypeScript, Vite e Tailwind CSS.
- Backend próprio: Python e FastAPI, expondo uma API REST.
- Dados: PostgreSQL, modelos SQLAlchemy e migrações Alembic.
- Integração externa: Google Drive API, com espaço reservado em `backend/app/integrations/google_drive/`.

O frontend terá sua integração com a API documentada em `integration.md`. O Supabase não substitui o backend FastAPI. Não há código ou configurações executáveis nesta etapa.

## Decisão tecnológica pendente

- Adotar ou não Supabase Auth. Não implementar autenticação antes dessa definição.

## Registro futuro de decisões

As tecnologias acima foram confirmadas pelo solicitante nesta etapa. Para decisões posteriores, registrar data, responsáveis, questão, escolha, justificativa e impactos nas outras áreas.
