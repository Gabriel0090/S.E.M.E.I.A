# Integração entre frontend e dados

Responsáveis: Gabriel (frontend e backend fora das áreas de dados) e Livia (dados e Supabase Auth).

A arquitetura prevê frontend React/TypeScript integrado à API REST do backend FastAPI, PostgreSQL com SQLAlchemy e Alembic, e integração com Google Drive API. Nenhum contrato foi detalhado ou implementado. Alterações que afetem as duas áreas devem ser combinadas e documentadas aqui antes da implementação.

## Conteúdo a definir

- Rotas REST e contratos entre frontend e backend.
- Contratos de acesso PostgreSQL via SQLAlchemy e evolução por Alembic.
- Operações e permissões necessárias da integração Google Drive API.
- Operações aprovadas, entradas, saídas e validações.
- Responsabilidade pelas validações em cada camada.
- Tratamento de erros e comportamento esperado na interface.
- Regras de acesso dos perfis Administrador, Coordenação e Evangelizador; Supabase Auth já aprovado.
- Configurações por ambiente, sem registrar valores secretos.
- Procedimento para comunicar e validar mudanças nos contratos.

## O que cada pessoa precisa entregar para a outra no MVP

| Parte | Gabriel entrega para Livia | Livia entrega para Gabriel |
| --- | --- | --- |
| Login e usuários | Necessidades das telas, do cadastro e da API para aplicar permissões. | Configuração do Supabase Auth e modelo dos usuários/permissões, após acordo das regras. |
| Materiais e livros | Operações da API/Drive e informações necessárias nas telas e na busca. | Modelo dos materiais e livros e forma acordada de relacioná-los aos arquivos. |
| Ciclos e evangelizandos | Necessidades de cadastro, organização e consulta nas telas/API. | Modelo e relações dos ciclos e evangelizandos. |
| Chamada digital | Interface e operações para registrar presente, ausente e falta justificada. | Modelo dos registros de chamada e frequência, com integridade acordada. |
| Relatórios Excel | Definição da exportação e formato a combinar, incluindo relatórios anuais. | Dados e relações necessários para consultar as chamadas corretamente. |
| Home e celular | Busca universal, atalhos e telas adaptadas a computadores e celulares. | Estrutura de dados necessária às consultas aprovadas, alinhada com Gabriel. |

## Ordem simples para trabalhar

1. Juntos, detalhar os dados, permissões e o que significa concluir cada função do MVP.
2. Gabriel descreve o que as telas/API precisam; Livia propõe os dados e relações. Os dois revisam antes de implementar.
3. Combinar entradas, saídas, erros e acesso para cada função. Acordar também as operações Drive, o fluxo Supabase Auth e o formato Excel.
4. Com os contratos acordados, Gabriel pode preparar interface/API e Livia pode preparar dados/Auth em paralelo. Gabriel pode usar exemplos fictícios compatíveis com os contratos enquanto aguarda o banco; isso não substitui a validação conjunta.
5. Integrar login e cadastros; depois materiais/livros e ciclos/evangelizandos; chamada depende dos dados e regras correspondentes; relatórios dependem dos registros de chamada. Validar Home e responsividade junto das entregas.

A ordem é uma orientação pelas dependências, sem datas de entrega. A segunda etapa e as etapas futuras estão em `system-rules.md` e não entram no MVP.
