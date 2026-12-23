# Regras obrigatórias — S.E.M.E.I.A.

Estas regras se aplicam a todo o repositório, a desenvolvedores e a assistentes de IA.

## Escopo e decisões

- Leia `CONTEXTO.md` e `ANDAMENTO.md` antes de alterar o projeto.
- Execute somente o escopo solicitado. Na etapa inicial, crie apenas estrutura e documentação.
- Não implemente funcionalidades, páginas, componentes visuais, autenticação ou tabelas nesta etapa.
- Respeite a arquitetura aprovada: React, TypeScript, Vite e Tailwind CSS no frontend; Python e FastAPI em API REST no backend próprio; PostgreSQL, SQLAlchemy e Alembic nos dados; Google Drive API para integração; Supabase Auth para autenticação.
- Não substitua tecnologias aprovadas nem adicione decisões técnicas sem definição explícita dos responsáveis. Apresente a dúvida e registre a decisão aprovada.
- Não instale dependências nem gere configurações de ferramentas sem necessidade e autorização de escopo.
- Não invente requisitos, regras de negócio, entidades ou funcionalidades. Registre dúvidas como pendências.

## Organização e colaboração

- Gabriel é responsável por `frontend/`, pela preparação dos recursos em `assets/` e pelo backend fora das áreas de dados de Livia, incluindo integração Google Drive e geração de relatórios Excel.
- Livia é responsável por `database/`, `backend/app/models/` e `backend/app/db/`, incluindo documentação de dados e configuração do Supabase Auth.
- Gabriel e Livia devem combinar as interfaces entre backend, dados e autenticação antes de implementar ou editar os mesmos arquivos. A divisão aprovada está em `CONTEXTO.md` e `docs/integration.md`.
- Mudanças nas interfaces entre frontend e dados devem ser combinadas entre Gabriel e Livia e registradas em `docs/integration.md`.
- Preserve arquivos existentes e trabalho de outras pessoas. Não apague, sobrescreva ou reorganize conteúdo sem necessidade demonstrada.
- Use nomes descritivos e consistentes; mantenha diretórios em inglês, em minúsculas, e arquivos Markdown descritivos em `kebab-case`, exceto os documentos obrigatórios da raiz.
- Mantenha páginas, componentes, layouts, acesso a serviços, hooks, configurações e estilos nas respectivas pastas. Use TypeScript no frontend e Python no backend quando a implementação for autorizada.
- Mantenha modelos SQLAlchemy em `backend/app/models/`, acesso e sessões de banco em `backend/app/db/` e migrações Alembic em `database/migrations/`. Evite duplicar modelos em outras áreas.
- Atualize a documentação e o checklist quando o escopo ou uma decisão mudar. Só marque como concluído o que foi verificado.

## Dados, segurança e IA

- Não versione senhas, tokens, chaves privadas, credenciais ou dados pessoais reais; use exemplos fictícios na documentação.
- Credenciais privilegiadas do Supabase nunca devem ser expostas no frontend.
- Não execute alterações no Supabase, migrações ou operações destrutivas sem solicitação explícita para essa operação e definição do ambiente de destino.
- Antes de implementar dados, documente tabelas, relacionamentos e regras de acesso aprovados. Migrações futuras devem ser revisadas e rastreáveis.
- Assistentes de IA devem inspecionar o estado atual, explicitar dúvidas e relatar arquivos alterados e verificações realizadas. Não alegue execução, testes ou aprovação que não ocorreram.
- Ao implementar código em etapas futuras, realize verificações adequadas ao escopo e informe limitações encontradas.

## Placeholders

Arquivos `.gitkeep` apenas preservam pastas vazias no Git. Podem ser removidos quando a pasta receber conteúdo real; não são módulos nem configurações.
