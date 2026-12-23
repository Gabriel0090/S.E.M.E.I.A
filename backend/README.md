# Backend — Python e FastAPI

Backend próprio com API REST. O Supabase não substitui esta camada. Nenhum código, pacote Python, rota, modelo ou autenticação foi implementado.

| Pasta | Finalidade futura | Responsabilidade |
| --- | --- | --- |
| `app/api/routes/` | Rotas da API REST FastAPI. | Gabriel |
| `app/services/` | Serviços e regras de aplicação aprovadas, incluindo geração de relatórios Excel. | Gabriel |
| `app/config/` | Configurações por ambiente, sem segredos versionados. | Gabriel |
| `app/models/` | Modelos SQLAlchemy para PostgreSQL. | Livia |
| `app/db/` | Acesso ao banco e sessões SQLAlchemy. | Livia |
| `app/schemas/` | Esquemas de entrada e saída da API. | Gabriel |
| `app/validations/` | Validações conforme regras aprovadas. | Gabriel |
| `app/integrations/google_drive/` | Integração com Google Drive API. | Gabriel |

Gabriel assume frontend e backend fora das áreas de dados. Livia mantém modelos, sessões, migrações e configuração do Supabase Auth. Os dois combinam os dados, as permissões e os contratos antes da implementação.

Migrações Alembic ficam em `../database/migrations/`. Contratos ficam em `../docs/integration.md`.

A preencher nas próximas etapas: configuração do projeto Python, entrada da aplicação FastAPI e instruções de ambiente, execução e verificação. Supabase Auth está aprovado; a integração será detalhada com Livia. Nenhuma biblioteca de exportação Excel foi definida.
