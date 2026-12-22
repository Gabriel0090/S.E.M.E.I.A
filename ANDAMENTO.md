# Andamento — S.E.M.E.I.A.

## Fundação inicial

- [x] Inspecionar o repositório e identificar a estrutura existente.
- [x] Separar as áreas de frontend e banco de dados.
- [x] Reservar diretórios para documentação e recursos estáticos.
- [x] Documentar responsabilidades de Gabriel e Livia.
- [x] Criar regras obrigatórias para desenvolvimento e uso de IA.
- [x] Registrar tecnologias confirmadas e a avaliação de Supabase Auth.
- [x] Reservar a estrutura do backend próprio FastAPI e integração Google Drive API.
- [x] Manter esta etapa sem funcionalidades, dependências e alterações no Supabase.

## Definições antes da implementação

- [x] Confirmar frontend React, TypeScript, Vite e Tailwind CSS.
- [x] Confirmar backend próprio Python/FastAPI com API REST.
- [x] Confirmar PostgreSQL, SQLAlchemy, Alembic e integração Google Drive API.
- [ ] Distribuir tarefas do backend compartilhado — Gabriel e Livia.
- [ ] Levantar e aprovar requisitos, prioridades e critérios de aceite — Gabriel e Livia, com os responsáveis pelo projeto.
- [ ] Detalhar arquitetura e regras do sistema em `docs/` — Gabriel e Livia.
- [ ] Definir contratos de integração, tratamento de erros e configuração por ambiente — Gabriel e Livia.
- [ ] Definir estrutura de dados e documentar tabelas e relacionamentos — Livia.
- [ ] Decidir sobre Supabase Auth e detalhar regras de acesso — Gabriel e Livia.
- [ ] Documentar ambientes e fluxo de configuração e migrações Alembic — Livia.

## Áreas funcionais a detalhar

Os itens abaixo vêm do nome do projeto. São temas para levantamento, não especificações aprovadas nem autorização para implementação.

- [ ] Estudos: levantar necessidades e delimitar escopo.
- [ ] Materiais: levantar necessidades e delimitar escopo.
- [ ] Evangelização: levantar necessidades e delimitar escopo.
- [ ] Integração: esclarecer o significado e delimitar escopo.
- [ ] Aprendizado: levantar necessidades e delimitar escopo.

## Implementação futura, após as definições correspondentes

- [ ] Preparar configurações React/TypeScript, Vite e Tailwind e preencher as pastas conforme os requisitos aprovados — Gabriel.
- [ ] Preparar configurações e estrutura Python/FastAPI e integração Google Drive API — área compartilhada.
- [ ] Adicionar recursos visuais aprovados e definir como serão consumidos — Gabriel.
- [ ] Preparar configuração PostgreSQL e modelos e sessões SQLAlchemy sem versionar credenciais — Livia.
- [ ] Atualizar a documentação do Supabase após a decisão sobre Auth — Livia.
- [ ] Elaborar e revisar migrações conforme o modelo de dados aprovado — Livia.
- [ ] Validar a integração entre frontend e dados conforme os contratos acordados — Gabriel e Livia.

## Arquivos a preencher ou atualizar

- `docs/architecture.md`: decisões técnicas aprovadas e sua justificativa.
- `docs/system-rules.md`: requisitos e regras de negócio aprovados.
- `docs/integration.md`: contratos entre frontend e dados.
- `database/tables/README.md`: documentação das tabelas, depois de aprovadas.
- `database/relationships/README.md`: documentação dos relacionamentos, depois de aprovados.
- `frontend/README.md`: instruções de execução para React/TypeScript, Vite e Tailwind CSS.
- `backend/README.md`: instruções de execução FastAPI e organização da integração Google Drive API.
- `database/README.md`: instruções PostgreSQL, SQLAlchemy e Alembic.
- `database/supabase/README.md`: resultado da avaliação de Supabase Auth.
- `assets/README.md`: convenções de recursos visuais quando forem definidas.
- `CONTEXTO.md` e este checklist: atualizar conforme decisões e entregas reais.

Os `.gitkeep` são marcadores vazios; não devem ser preenchidos. Os futuros arquivos de código, configurações e migrações serão criados somente nas etapas aprovadas.
