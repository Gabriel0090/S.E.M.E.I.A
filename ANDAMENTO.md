# Andamento — S.E.M.E.I.A.

## Fundação inicial

- [x] Inspecionar o repositório e identificar a estrutura existente.
- [x] Separar as áreas de frontend e banco de dados.
- [x] Reservar diretórios para documentação e recursos estáticos.
- [x] Documentar responsabilidades de Gabriel e Livia.
- [x] Criar regras obrigatórias para desenvolvimento e uso de IA.
- [x] Registrar tecnologias confirmadas e a avaliação inicial de Supabase Auth, posteriormente aprovado na definição do MVP.
- [x] Reservar a estrutura do backend próprio FastAPI e integração Google Drive API.
- [x] Manter esta etapa sem funcionalidades, dependências e alterações no Supabase.

## Definições antes da implementação

- [x] Documentar no `README.md` o fluxo aprovado `feature/backend`, `feature/front` e `feature/dados` → `dev` → `main`, com responsabilidades e padrão de commits.

- [x] Confirmar frontend React, TypeScript, Vite e Tailwind CSS.
- [x] Confirmar backend próprio Python/FastAPI com API REST.
- [x] Confirmar PostgreSQL, SQLAlchemy, Alembic e integração Google Drive API.
- [x] Registrar a nova divisão: Gabriel assume frontend e backend fora das áreas de dados; Livia assume dados e Supabase Auth.
- [x] Registrar o escopo do MVP como prioridade máxima, a segunda etapa e as etapas futuras definidos pelo solicitante em `docs/system-rules.md`.
- [x] Registrar adoção do Supabase Auth e os perfis Administrador, Coordenação e Evangelizador.
- [ ] Detalhar regras e critérios de aceite das funções aprovadas — Gabriel e Livia, com os responsáveis pelo projeto.
- [ ] Detalhar arquitetura e regras do sistema em `docs/` — Gabriel e Livia.
- [ ] Definir contratos de integração, tratamento de erros e configuração por ambiente — Gabriel e Livia.
- [ ] Definir estrutura de dados e documentar tabelas e relacionamentos — Livia.
- [ ] Detalhar regras de acesso de cada perfil e contratos do Supabase Auth — Gabriel e Livia.
- [ ] Documentar ambientes e fluxo de configuração e migrações Alembic — Livia.

## MVP — entregas ainda não implementadas

O escopo está aprovado como prioridade máxima. Os itens abaixo permanecem pendentes até implementação e verificação; os detalhes de regras estão em `docs/system-rules.md` e as dependências em `docs/integration.md`.

- [ ] Login e permissões dos três perfis — Livia configura Auth/dados; Gabriel integra telas e API.
- [ ] Cadastro e gerenciamento dos evangelizadores — Gabriel nas telas/API; Livia nos dados.
- [ ] Home com busca universal e atalhos principais — Gabriel, com dados alinhados com Livia.
- [ ] Materiais: cadastro, envio, organização, pesquisa e acesso ao Drive — Gabriel nas telas/API/Drive; Livia nos dados.
- [ ] Biblioteca: consulta e acesso aos livros — Gabriel nas telas/API; Livia nos dados.
- [ ] Cadastro e organização dos evangelizandos por ciclo — Gabriel nas telas/API; Livia nos dados.
- [ ] Chamada digital: presente, ausente e falta justificada — Gabriel na interface/API; Livia nos registros e frequência.
- [ ] Exportação das chamadas para Excel, incluindo relatórios anuais — Gabriel, usando dados preparados por Livia.
- [ ] Funcionamento em computadores e celulares — Gabriel; validação conjunta.

## Etapas posteriores

- Segunda etapa: Estudos (criação, edição, compartilhamento e anotações), Calendário, Comunicados, Notificações no portal/e-mail, Comentários e avaliações, Home aprimorada com frases reflexivas, aniversariantes e destaques.
- Futuro: melhorias administrativas, organização adicional, histórico/estatísticas avançados e novas funcionalidades conforme o uso.
- Nenhuma dessas funções foi implementada ou incluída no MVP por esta atualização.

## Implementação futura, após as definições correspondentes

- [ ] Preparar configurações React/TypeScript, Vite e Tailwind e preencher as pastas conforme os requisitos aprovados — Gabriel.
- [ ] Preparar configurações e estrutura Python/FastAPI e integração Google Drive API — Gabriel.
- [ ] Adicionar recursos visuais aprovados e definir como serão consumidos — Gabriel.
- [ ] Preparar configuração PostgreSQL e modelos e sessões SQLAlchemy sem versionar credenciais — Livia.
- [x] Atualizar a documentação do Supabase para registrar a aprovação do Auth e as pendências de integração.
- [ ] Configurar Supabase Auth — Livia, após detalhar o fluxo, definir o ambiente de destino e obter autorização para a operação.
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
- `database/supabase/README.md`: decisão aprovada sobre Supabase Auth e futura documentação de configuração e integração.
- `assets/README.md`: convenções de recursos visuais quando forem definidas.
- `CONTEXTO.md` e este checklist: atualizar conforme decisões e entregas reais.

Os `.gitkeep` são marcadores vazios; não devem ser preenchidos. Os futuros arquivos de código, configurações e migrações serão criados somente nas etapas aprovadas.
