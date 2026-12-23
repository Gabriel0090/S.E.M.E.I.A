# S.E.M.E.I.A.

Sistema de Estudos, Materiais, Evangelização, Integração e Aprendizado.

Projeto desenvolvido por Gabriel e Livia. No momento, o repositório contém a estrutura e a documentação; as funcionalidades ainda não foram implementadas.

## Por onde começar

- [Contexto do projeto](CONTEXTO.md): tecnologias e responsabilidades.
- [MVP e próximas etapas](docs/system-rules.md): o que será entregue.
- [Andamento](ANDAMENTO.md): o que está pronto e o que falta.
- [Integração](docs/integration.md): o que cada pessoa precisa combinar com a outra.
- [Regras do projeto](AGENTS.md): orientações para desenvolvimento e uso de IA.

## Para que serve cada branch

Uma branch é uma linha de trabalho do Git. Ela permite desenvolver sem alterar diretamente a versão estável.

| Branch | Para que serve | Quem trabalha nela |
| --- | --- | --- |
| `main` | Guardar a versão estável, depois da revisão e dos testes. | Recebe as entregas aprovadas da `dev`. |
| `dev` | Reunir as alterações e conferir se as partes funcionam juntas. | Gabriel e Livia integram seus trabalhos aqui. |
| `feature/backend` | Desenvolver API FastAPI, serviços, Google Drive e relatórios Excel. | Gabriel. |
| `feature/front` | Desenvolver telas, componentes, estilos, navegação e recursos visuais. | Gabriel. |
| `feature/dados` | Desenvolver banco, modelos SQLAlchemy, sessões, migrações e Supabase Auth. | Livia. |

Os modelos em `backend/app/models/` e o acesso ao banco em `backend/app/db/` ficam na responsabilidade de Livia, mesmo estando dentro de `backend/`.

## Como o trabalho chega até a main

```text
feature/backend ─┐
feature/front ───┼──> dev ──> main
feature/dados ───┘
```

1. Cada pessoa faz alterações e commits na branch da sua área.
2. Quando uma parte estiver pronta, ela é revisada e integrada na `dev`.
3. Na `dev`, vocês conferem se as partes funcionam juntas.
4. Só depois da validação, a entrega vai da `dev` para a `main`.

Não façam commits de funcionalidades diretamente na `main`. Os nomes de branches combinados são em minúsculas, com o prefixo `feature/`. Por enquanto, usem as três branches de área acima e façam uma tarefa pequena por vez.

Essa é uma regra de trabalho: criar branches não bloqueia commits na `main`. A proteção automática da branch no serviço remoto não foi configurada nesta etapa.

## Exemplo do dia a dia

Antes de trocar de branch, use `git status` para conferir se há trabalho sem commit. Termine de registrar esse trabalho antes de mudar de área.

Exemplo de Gabriel trabalhando nas telas:

```bash
git switch feature/front
git merge dev
# Fazer uma alteração pequena e conferir o resultado.
git status
git add frontend/ assets/
git diff --cached
git commit -m "feat(front): adiciona tela de login"
```

Livia usa `feature/dados`; Gabriel usa `feature/backend` para o backend. No `git add`, indiquem apenas os arquivos ou pastas relacionados à tarefa. Confiram o que será incluído antes do commit e nunca adicionem credenciais ou dados pessoais reais.

`git merge dev` traz para sua branch o que já foi integrado na `dev`. Se houver um conflito, parem para entender as duas alterações e combinem a correção; não descartem o trabalho da outra pessoa.

## Revisão e integração

Quando as branches estiverem publicadas no remoto, abram um Pull Request (pedido de revisão) da `feature/...` para a `dev`. Descrevam o que mudou e como foi conferido. A outra pessoa revisa antes da integração. Para uma entrega estável, abram outro Pull Request da `dev` para a `main`.

Antes de começar uma nova tarefa, atualizem a `dev` local com o remoto e tragam essas alterações para a branch da área:

```bash
git switch dev
git pull --ff-only origin dev
git switch feature/front
git merge dev
```

Troquem `feature/front` pela branch em que vão trabalhar. Esse exemplo pressupõe que a `dev` já tenha sido publicada em `origin`. Se o Git não conseguir atualizar, confiram a mensagem antes de continuar; não usem comandos para forçar ou apagar histórico.

Publicar uma branch pela primeira vez é uma operação separada da criação local. Exemplo, quando forem compartilhar a branch:

```bash
git push -u origin feature/front
```

Depois da publicação inicial, `git push` envia os novos commits da branch atual.

## Padrão dos commits

Um commit deve representar uma mudança pequena e coerente. Usem o formato:

```text
tipo(area): descrição curta do que mudou
```

| Tipo | Quando usar | Exemplo de mensagem |
| --- | --- | --- |
| `feat` | Funcionalidade nova. | `feat(front): adiciona tela de login` |
| `fix` | Correção de um problema. | `fix(backend): corrige consulta de materiais` |
| `docs` | Alteração de documentação. | `docs(projeto): explica o fluxo das branches` |
| `chore` | Preparação ou manutenção do projeto. | `chore(dados): prepara configuração do Alembic` |
| `refactor` | Organização de código sem mudar seu comportamento. | `refactor(backend): organiza os serviços` |
| `test` | Criação ou ajuste de testes. | `test(dados): verifica registros de chamada` |

Áreas mais usadas: `front`, `backend`, `dados` e `projeto`. Escrevam a descrição em português, com um verbo que explique a mudança. Evitem mensagens vagas como `ajustes`, `atualização` ou `coisas novas`.

Os exemplos são apenas mensagens de commits futuros; não indicam funcionalidades já implementadas. A documentação deve acompanhar as decisões e entregas, e os commits antigos não precisam ser reescritos para seguir este padrão.
