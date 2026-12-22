# Backend — Python e FastAPI

Backend próprio com API REST. O Supabase não substitui esta camada. Nenhum código, pacote Python, rota, modelo ou autenticação foi implementado.

| Pasta | Finalidade futura | Responsabilidade |
| --- | --- | --- |
| `app/api/routes/` | Rotas da API REST FastAPI. | Compartilhada |
| `app/services/` | Serviços e regras de aplicação aprovadas. | Compartilhada |
| `app/config/` | Configurações por ambiente, sem segredos versionados. | Compartilhada |
| `app/models/` | Modelos SQLAlchemy para PostgreSQL. | Livia |
| `app/db/` | Acesso ao banco e sessões SQLAlchemy. | Livia |
| `app/schemas/` | Esquemas de entrada e saída da API. | Compartilhada |
| `app/validations/` | Validações conforme regras aprovadas. | Compartilhada |
| `app/integrations/google_drive/` | Integração com Google Drive API. | Compartilhada |

Gabriel mantém a responsabilidade principal pelo frontend e Livia pelos dados. As tarefas das demais áreas do backend devem ser combinadas entre os dois para evitar edição simultânea dos mesmos arquivos.

Migrações Alembic ficam em `../database/migrations/`. Contratos ficam em `../docs/integration.md`.

A preencher nas próximas etapas: configuração do projeto Python, entrada da aplicação FastAPI e instruções de ambiente, execução e verificação. Supabase Auth continua em avaliação.
