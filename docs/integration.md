# Integração entre frontend e dados

Responsáveis: Gabriel (frontend) e Livia (dados e Supabase), com alinhamento conjunto das tarefas do backend.

A arquitetura prevê frontend React/TypeScript integrado à API REST do backend FastAPI, PostgreSQL com SQLAlchemy e Alembic, e integração com Google Drive API. Nenhum contrato foi detalhado ou implementado. Alterações que afetem as duas áreas devem ser combinadas e documentadas aqui antes da implementação.

## Conteúdo a definir

- Rotas REST e contratos entre frontend e backend.
- Contratos de acesso PostgreSQL via SQLAlchemy e evolução por Alembic.
- Operações e permissões necessárias da integração Google Drive API.
- Operações aprovadas, entradas, saídas e validações.
- Responsabilidade pelas validações em cada camada.
- Tratamento de erros e comportamento esperado na interface.
- Regras de acesso; adoção de Supabase Auth ainda em avaliação.
- Configurações por ambiente, sem registrar valores secretos.
- Procedimento para comunicar e validar mudanças nos contratos.
