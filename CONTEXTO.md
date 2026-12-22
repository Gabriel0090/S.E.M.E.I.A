# S.E.M.E.I.A.

Sistema de Estudos, Materiais, Evangelização, Integração e Aprendizado.

## Objetivo desta etapa

Preparar uma fundação modular para dois desenvolvedores trabalharem de forma organizada e independente, com pontos de integração documentados. Não há aplicação implementada nesta etapa.

## Estado inicial encontrado

O repositório continha somente os metadados de `.git`, sem commits e sem arquivos de projeto. Nenhum arquivo anterior foi alterado ou removido durante a criação da estrutura.

## Responsabilidades

| Área | Responsável | Local |
| --- | --- | --- |
| Frontend | Gabriel | `frontend/` |
| Recursos visuais do frontend | Gabriel | `assets/` |
| Banco de dados, Supabase e estruturas relacionadas | Livia | `database/`, `backend/app/models/` e `backend/app/db/` |
| API, serviços e integração Google Drive | Área compartilhada; tarefas distribuídas entre Gabriel e Livia | `backend/`, exceto as áreas de dados acima |
| Arquitetura, regras e contratos de integração | Gabriel e Livia | `docs/` e documentos da raiz |

## Organização

- `frontend/src/`: páginas, componentes, layouts, serviços, hooks, configurações e estilos para React com TypeScript, Vite e Tailwind CSS.
- `backend/app/`: API REST FastAPI, serviços, configurações, modelos SQLAlchemy, validações e integrações.
- `database/`: documentação de tabelas e relacionamentos PostgreSQL, reserva para migrações Alembic e documentação relacionada ao Supabase.
- `docs/`: arquitetura, regras do sistema e acordos de integração.
- `assets/`: imagens, ícones, logotipos e outros recursos visuais. A forma de servir ou importar esses arquivos depende da tecnologia aprovada.

## Arquitetura definida pelo projeto

- Frontend: React, TypeScript, Vite e Tailwind CSS.
- Backend próprio: Python, FastAPI e API REST. O Supabase não substitui essa camada.
- Dados: PostgreSQL, SQLAlchemy e Alembic.
- Integração: Google Drive API, com área reservada no backend.
- Única decisão tecnológica em avaliação: uso de Supabase Auth.

Nenhuma dependência foi instalada e nenhum ambiente, recurso remoto, tabela, migração ou funcionalidade foi implementado. Os detalhes de requisitos, contratos e modelo de dados serão documentados nas próximas etapas.

Consulte `ANDAMENTO.md` para as próximas etapas e `AGENTS.md` para as regras obrigatórias.
