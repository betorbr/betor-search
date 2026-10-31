# Epic 1 Context: Busca precisa de séries para Sonarr/Prowlarr

<!-- Compiled from planning artifacts. Edit freely. Regenerate with compile-epic-context if planning docs change. -->

## Goal

Permitir que integrações Sonarr/Prowlarr encontrem itens do catálogo local por título e por temporada/episódio, inclusive quando os qualificadores vêm dentro de `q`. O incremento adiciona interpretação e combinação de filtros à busca existente, sem reimplementar a sincronização do catálogo nem alterar o contrato público já estabelecido.

## Stories

- Story 1.1: Interpretar temporada e episódio em `q`
- Story 1.2: Aceitar múltiplas temporadas e episódios

## Requirements & Constraints

- Preservar `/v1/search/`, o formato de resposta, a paginação e os filtros já suportados; consultas sem qualificador reconhecido mantêm a busca textual existente.
- Reconhecer em `q` qualificadores `SxxEyy` e `Sxx`, sem diferenciar maiúsculas de minúsculas e exigindo dois dígitos. Remover o qualificador do texto pesquisado, preservando o título restante; não exigir título quando `q` contiver apenas o qualificador. Formas sem zero à esquerda não são necessárias.
- Agregar temporada e episódio extraídos de `q` aos valores explícitos, sem substituir nenhum deles. Aceitar valores repetidos; valores do mesmo campo são alternativas (OR) e os campos de temporada e episódio combinam-se em produto cruzado.
- Quando ambos os filtros forem aplicados, a temporada e o episódio precisam corresponder à mesma ocorrência de episódio do item. Manter a sintaxe existente de valores separados por vírgula.

## Technical Decisions

- A busca consulta o catálogo em memória; não adicionar banco de dados, cache distribuído, sincronização incremental ou busca/ranking avançados para este incremento.
- Manter a arquitetura Go em camadas: transporte adapta HTTP, aplicação concentra comportamento de caso de uso, contratos definem formas externas e `cmd/server` mantém bootstrap e wiring. Respeitar essas fronteiras ao adicionar o comportamento, sem deslocar a responsabilidade do bootstrap.
- A busca deve continuar compatível com os parâmetros Cardigann e o contrato HTTP existente. Não introduzir dependência de chamadas ao BeTor por requisição.

## Cross-Story Dependencies

- Story 1.2 compartilha com Story 1.1 a agregação dos valores extraídos de `q` e dos filtros explícitos. A interpretação deve fornecer valores que possam participar das mesmas alternativas e combinações cruzadas, sem perder a associação de temporada e episódio na ocorrência do item.