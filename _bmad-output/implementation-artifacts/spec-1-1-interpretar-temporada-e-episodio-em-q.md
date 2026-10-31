---
title: 'Story 1.1: Interpretar temporada e episódio em q'
type: 'feature'
created: '2026-10-30'
status: 'done'
route: 'oneshot'
review_loop_iteration: 0
context: []
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** Sonarr/Prowlarr pode enviar temporada e episódio dentro de `q`. Hoje esse conteúdo é tratado como texto de busca, reduzindo ou distorcendo os resultados da busca por título.

**Approach:** Reconhecer qualificadores `SxxEyy` e `Sxx`, sem diferenciar maiúsculas de minúsculas, convertê-los em filtros, preservar o texto restante e agregar os valores explícitos. Quando temporada e episódio forem filtrados juntos, a ocorrência do episódio precisa corresponder à temporada selecionada.

</frozen-after-approval>

## Implementation Notes

- `Service.Search` extrai o primeiro qualifier `SxxEyy` ou `Sxx`, sem diferenciar caixa, agrega os números aos filtros existentes e remove o token da busca textual.
- Quando temporada e episódio estão ativos, `matchQuery` valida os dois valores na mesma ocorrência de `Episode`; filtros isolados mantêm o comportamento anterior.
- Alterados `internal/search/application/service.go`, `internal/search/application/service_test.go` e `internal/search/transport/handler_test.go`.
- Testes cobrindo texto com qualifier, qualifier isolado em minúsculas, temporada sem episódio, agregação explícita e URL-decoding pela rota HTTP.

### Code Map

- `internal/search/application/service.go` — `Service.Search` chama `extractSeasonEpisodeQualifier` antes de filtrar; `matchQuery` correlaciona temporada e episódio na mesma ocorrência.
- `internal/search/transport/handler.go` — `Handler.ServeHTTP` entrega o valor decodificado de `q` ao serviço, preservando o contrato do endpoint.
- `internal/search/application/service_test.go` — regressões para qualifiers, agregação com filtros explícitos e associação temporada/episódio.
- `internal/search/transport/handler_test.go` — regressão HTTP com título URL-decoded e qualifier em minúsculas.

### Constraints

- Reconhecer apenas `SxxEyy` e `Sxx` com dois dígitos, aceitando maiúsculas e minúsculas. Formas sem zero à esquerda não são requisito.
- `SxxEyy` aplica temporada e episódio; `Sxx` aplica somente temporada.
- Quando `q` tiver apenas o qualifier, executar a busca por filtro sem exigir texto de título. Sem qualifier reconhecido, preservar a busca textual atual.
- Unir os valores extraídos aos parâmetros explícitos; os parâmetros conflitantes não se substituem.
- Quando ambos os filtros estiverem ativos, exigir um registro de episódio do item que corresponda à combinação de temporada e episódio permitida.
- Não alterar contrato HTTP, autenticação, sincronização do catálogo ou a investigação de 2026-10-20.

### Verification

- `go test ./internal/search/application ./internal/search/transport` — esperado: todos os testes de parsing, filtro e handler passam.
- `go test ./...` — esperado: suite completa passa sem regressões.

## Review Triage Log

- defer — `ParseHTTPQuery` sobrescreve chaves repetidas; comportamento anterior à Story 1.1, já previsto para a Story 1.2.
- defer — `ParseHTTPQuery` não decodifica valores percent-encoded; comportamento anterior à Story 1.1, agrupado com o trabalho de parsing HTTP da Story 1.2.