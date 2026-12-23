# Banco de dados e Supabase — Livia

Área de responsabilidade de Livia. Tecnologias aprovadas: PostgreSQL, SQLAlchemy e Alembic. Não há tabelas, SQL, credenciais, conexão remota ou configuração executável nesta etapa.

- `tables/`: documentação futura das tabelas aprovadas.
- `relationships/`: documentação futura dos relacionamentos aprovados.
- `migrations/`: reserva para o ambiente Alembic; `versions/` receberá revisões futuras.
- `supabase/`: documentação do Supabase Auth aprovado para o MVP; configuração sob responsabilidade de Livia, com integração frontend/backend de Gabriel.

Modelos SQLAlchemy ficarão em `../backend/app/models/` e configuração de acesso e sessões em `../backend/app/db/`, também sob responsabilidade de Livia. Não há um segundo fluxo de migrações via Supabase: a tecnologia aprovada para migrações é Alembic.

A preencher nas próximas etapas: ambiente Alembic, instruções de configuração segura, revisão e aplicação de migrações. Alinhar contratos com Gabriel em `../docs/integration.md` antes de implementar a integração.
