# Supabase

Responsável: Livia.

O uso de Supabase Auth foi aprovado pelo solicitante na definição do MVP. Livia é responsável pela configuração; Gabriel, pela integração com o frontend React e o backend FastAPI.

Perfis previstos: Administrador, Coordenação e Evangelizador. As permissões de cada perfil e o fluxo de cadastro ainda precisam ser detalhados em conjunto, sem presumir regras pelo nome do perfil.

A definir antes de configurar: ambiente de destino, fluxo de acesso, relação entre identidade de autenticação e dados de usuários, além dos contratos com a API. A aprovação tecnológica não autoriza por si só alterações em projeto remoto.

O Supabase não substitui o backend próprio. Migrações do banco seguem a arquitetura PostgreSQL/SQLAlchemy/Alembic e ficam em `../migrations/`.

Nenhum projeto remoto, tabela, autenticação ou configuração foi criado.
