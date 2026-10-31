---
stepsCompleted:
  - 1
  - 2
  - 3
inputDocuments:
  - _bmad-output/planning-artifacts/prds/prd-betor-search-2026-09-19-search/prd.md
  - _bmad-output/specs/spec-betor-search/SPEC.md
  - _bmad-output/planning-artifacts/architecture/architecture-betor-search-2026-09-18/ARCHITECTURE-SPINE.md
---

# betor-search - Epic Breakdown

## Overview

This document inventories the requirements for betor-search implementation planning. FR-1 through FR-8 are existing baseline requirements; the requested increment is FR-9 and FR-10.

## Requirements Inventory

### Functional Requirements

FR1: The service loads the public BeTor catalog into memory during startup.
FR2: The service refreshes the in-memory catalog on a configurable interval, defaulting to 30 minutes, and replaces it only after a successful full refresh.
FR3: The catalog component exposes current status, last attempt, last successful refresh, and any associated error.
FR4: Catalog synchronization does not require Basic Auth or credentials.
FR5: `/v1/search/` searches the in-memory catalog and preserves the existing response and pagination contract.
FR6: `/v1/search/` supports the Cardigann inputs `q`, `imdb_id`, `tmdb_id`, `item_type`, `season`, `episode`, `page`, and `size`.
FR7: `/health` includes catalog status; overall health is `DOWN` only when the catalog component is `DOWN`.
FR8: `/health` reports the latest synchronization timestamp and distinguishes `UP`, `DEGRADED`, and `DOWN` according to refresh success and cache availability.
FR9: Parse `SxxEyy` and `Sxx` qualifiers in `q` case-insensitively, applying their season and optional episode as filters while preserving any remaining title text. Aggregate extracted values with explicit `season` and `episode` parameters. Two-digit values are required; unpadded forms are not required.
FR10: Accept repeated `season` and `episode` parameters. Values within each field use OR semantics; season and episode fields combine as a cross product. Values extracted from `q` join the same sets.

### NonFunctional Requirements

NFR1: Network failures and invalid catalog payloads do not crash the service; a valid prior catalog remains available.
NFR2: Initial catalog loading is efficient for medium or large catalogs, using in-memory processing and pagination if needed.
NFR3: Self-hosting configuration uses clear environment variables and does not require secrets where they are unnecessary.
NFR4: Health output stays suitable for basic monitoring and avoids excessive internal details.
NFR5: Operational documentation includes runnable Docker and compiled-binary examples.

### Additional Requirements

- Follow the existing layered Go structure: HTTP transport/handlers adapt requests and responses, application packages own use-case behavior, contracts define external data shapes, and `cmd/server` owns HTTP bootstrap and wiring.
- Keep the search endpoint compatible with the public `/v1/search/` and Cardigann contract while adding qualifier parsing and repeated-filter behavior.
- No UX design contract was found; there are no UX design requirements for this API-only change.

### UX Design Requirements

None. This change is an API behavior update and no UX contract was provided.

### FR Coverage Map

FR1: Epic 1 baseline - Load the public catalog into memory at startup; no new story is required for this increment.
FR2: Epic 1 baseline - Refresh and replace the in-memory catalog on the configured schedule; no new story is required for this increment.
FR3: Epic 1 baseline - Expose catalog sync status and timestamps; no new story is required for this increment.
FR4: Epic 1 baseline - Synchronize without Basic Auth or credentials; no new story is required for this increment.
FR5: Epic 1 baseline - Search the local catalog through `/v1/search/`; preserved by Stories 1.1 and 1.2.
FR6: Epic 1 baseline - Support the Cardigann search filters and pagination; preserved by Stories 1.1 and 1.2.
FR7: Epic 1 baseline - Include catalog status in overall health; no new story is required for this increment.
FR8: Epic 1 baseline - Report the latest sync time and health state; no new story is required for this increment.
FR9: Epic 1, Story 1.1 - Extract season/episode qualifiers from `q` while preserving title text.
FR10: Epic 1, Story 1.2 - Support repeated season/episode filters with OR and cross-product semantics.

## Epic List

### Epic 1: Busca precisa de séries para Sonarr/Prowlarr
Integradores conseguem buscar itens do catálogo local por título e por temporada/episódio, inclusive quando Sonarr/Prowlarr envia os qualificadores dentro de `q`. FR-1 a FR-8 são a base existente; as novas histórias deste épico devem implementar o delta de FR-9 e FR-10, sem reimplementar essa base.
**FRs covered:** FR1, FR2, FR3, FR4, FR5, FR6, FR7, FR8, FR9, FR10.

## Epic 1: Busca precisa de séries para Sonarr/Prowlarr

Integradores conseguem buscar itens do catálogo local por título e por temporada/episódio, inclusive quando Sonarr/Prowlarr envia os qualificadores dentro de `q`.

### Story 1.1: Interpretar temporada e episódio em `q`

Como integrador do Sonarr/Prowlarr,
quero que `q` reconheça qualificadores de temporada e episódio,
para receber resultados precisos sem perder a busca pelo título.

**FR covered:** FR9.

**Acceptance Criteria:**

**Given** `q=S13E13`, **When** a busca for executada, **Then** ela aplica temporada 13 e episódio 13 sem exigir texto de título.

**Given** `q=Amerikai Horror Story S13E13`, **When** a busca for executada, **Then** preserva `Amerikai Horror Story` como busca textual e aplica temporada 13 e episódio 13.

**Given** `q=Adults S01`, **When** a busca for executada, **Then** preserva `Adults`, aplica temporada 1 e não inventa um episódio.

**Given** um qualificador em minúsculas, **When** a busca for executada, **Then** ele é reconhecido como o equivalente em maiúsculas.

**Given** valores explícitos de `season`/`episode` diferentes dos extraídos de `q`, **When** a busca for executada, **Then** agrega os valores em vez de substituir os explícitos.

**Given** filtros de temporada e episódio, **When** ambos forem aplicados, **Then** o item corresponde à combinação solicitada na mesma temporada, sem cruzar episódio de outra temporada.

**Given** uma consulta sem qualificador reconhecido, **When** a busca for executada, **Then** mantém o comportamento textual existente.

### Story 1.2: Aceitar múltiplas temporadas e episódios

Como integrador do Sonarr/Prowlarr,
quero enviar vários valores de `season` e `episode`,
para buscar alternativas sem perder combinações válidas.

**FRs covered:** FR10.

**Acceptance Criteria:**

**Given** `season=1&episode=1&episode=2`, **When** a busca for executada, **Then** retorna itens da temporada 1 com episódio 1 ou 2.

**Given** `season=1&season=2&episode=1&episode=2`, **When** a busca for executada, **Then** aceita as combinações S01E01, S01E02, S02E01 e S02E02 quando existirem no item.

**Given** filtros de temporada e episódio, **When** um item for avaliado, **Then** a combinação só corresponde se temporada e episódio pertencerem ao mesmo registro de episódio do item.

**Given** valores extraídos de `q` e parâmetros repetidos de temporada/episódio, **When** a busca for executada, **Then** os valores são agregados sem substituir nenhum deles.

**Given** valores separados por vírgula, **When** a busca for executada, **Then** a sintaxe existente continua funcionando.
