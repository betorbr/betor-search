- source_spec: `/Users/douglas.paz/dev/betor-search/_bmad-output/implementation-artifacts/spec-health-api.md`
  summary: Adicionar graceful shutdown e timeouts explícitos no servidor HTTP.
  evidence: O review apontou ausência de SIGTERM/SIGINT handling e timeouts de servidor; isso é real, mas não é necessário para o primeiro corte do endpoint /health.
- source_spec: `/Users/douglas.paz/dev/betor-search/_bmad-output/implementation-artifacts/spec-1-1-interpretar-temporada-e-episodio-em-q.md`
  summary: Atualizar o parser HTTP para preservar parâmetros repetidos de temporada/episódio e decodificar seus valores URL-encoded na Story 1.2.
  evidence: `ParseHTTPQuery` sobrescreve chaves repetidas no mapa e lê `RawQuery` sem URL-decoding; ambos os comportamentos são anteriores à Story 1.1 e pertencem ao escopo já definido para a Story 1.2.
