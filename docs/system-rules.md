# Regras do sistema

Responsáveis: Gabriel e Livia, em alinhamento com os responsáveis pelo projeto.

## Escopo aprovado pelo solicitante

O MVP e as etapas abaixo foram definidos explicitamente pelo solicitante nesta conversa. A aprovação do escopo não significa que as funcionalidades estejam implementadas nem autoriza alterações remotas.

### MVP — primeira versão, prioridade máxima

| Funcionalidade | Entrega prevista |
| --- | --- |
| Login e permissões | Perfis Administrador, Coordenação e Evangelizador, usando Supabase Auth. |
| Cadastro de usuários | Cadastro e gerenciamento dos evangelizadores. |
| Home | Página inicial com busca universal e atalhos principais. |
| Materiais | Cadastro, envio, organização, pesquisa e acesso aos arquivos do Google Drive. |
| Biblioteca de livros | Consulta e acesso aos livros disponíveis. |
| Ciclos e evangelizandos | Cadastro e organização dos evangelizandos por ciclo. |
| Chamada digital | Registro de presente, ausente e falta justificada. |
| Relatórios | Exportação das chamadas para Excel, incluindo relatórios anuais. |
| Responsividade | Funcionamento em computadores e celulares. |

### Segunda etapa

| Funcionalidade | Entrega prevista |
| --- | --- |
| Estudos | Criação, edição, compartilhamento e anotações. |
| Calendário | Eventos, datas e compromissos. |
| Comunicados | Avisos direcionados aos grupos. |
| Notificações | Notificações no portal e por e-mail. |
| Comentários e avaliações | Interação dos evangelizadores com os materiais. |
| Home aprimorada | Frases reflexivas, aniversariantes e destaques adicionais. |

### Etapas futuras

- Melhorias administrativas.
- Recursos adicionais de organização.
- Histórico e estatísticas mais avançadas.
- Novas funcionalidades conforme o uso do portal.

## Responsabilidades aprovadas

- Gabriel: frontend e backend fora das áreas de dados de Livia, Google Drive, telas de materiais e biblioteca, interface da chamada e geração de relatórios Excel.
- Livia: dados de usuários e permissões, materiais e livros, evangelizandos e ciclos, chamadas e frequência; modelos SQLAlchemy, sessões e migrações; configuração do Supabase Auth.
- Ambos: combinar dados, permissões, contratos e critérios de aceite; validar a integração. Ver `integration.md`.

## Detalhes ainda pendentes

O escopo está aprovado; faltam regras detalhadas. Não criar respostas para as questões abaixo sem acordo dos responsáveis.

- Quais operações cada perfil pode executar e quais dados pode consultar? Como ocorre o cadastro dos usuários?
- Quais campos e regras são necessários em cada cadastro? Como ciclos, evangelizandos e chamadas se relacionam?
- Como a chamada identifica cada registro e como deve tratar justificativas e eventuais alterações?
- Qual o alcance da busca universal e quais atalhos estarão na Home?
- Como arquivos e livros serão organizados e acessados no Drive? Quais operações e permissões são necessárias?
- Quais colunas, filtros e regras compõem os relatórios Excel e os relatórios anuais?
- Quais critérios de aceite e verificações confirmarão cada entrega, inclusive no celular?

Registrar as respostas aprovadas aqui; contratos em `integration.md` e dados em `../database/tables/` e `../database/relationships/`. Nenhum campo, rota ou tabela específica foi definido por esta atualização.

As regras de desenvolvimento e uso de IA estão em `../AGENTS.md`.
