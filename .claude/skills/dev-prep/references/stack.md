# dev-prep — fragmenty stacku vue-spring (Vue 3 + Spring Boot)

Slot stackowy skilla (rejestr: `stacks/sloty.json` w repo szablonu). Ścieżki i pola checklisty, które zależą od stacku;
klasyfikacja UI / pure-data idzie za `.claude/stack/buildery.md`, sekcja „Ścieżki warstw”. Plik nakłada
`tools/apply-stack.sh --stack vue-spring`.

## Skan repo

| Co sprawdzasz | Gdzie |
|---|---|
| Istniejące route'y / widoki | `src/views/`, `src/router/` (albo `src/router.ts`) |
| Assety | `public/`, `src/assets/` |
| Endpointy i kontrakty API | kontrolery w `src/main/java/**/api/`, rekordy DTO, wrappery w `src/api.ts` |
| Schemat bazy | `src/main/resources/db/migration/` (Flyway) |

## Serwer API w E2E

- `E2E_START` musi uruchamiać backend Spring Boot z profilem e2e i Vite z proxy `/api`; stan środowiska e2e tego stacku:
  `.claude/stack/e2e-srodowisko.md`.

## Makiety

- Pole wymiarów ekranu: **Breakpointy**; w szablonie checklisty „Breakpointy: mobile + desktop”.
- Ścieżka ekranu przy statusie „modyfikacja”: `src/views/<x>.vue`.
