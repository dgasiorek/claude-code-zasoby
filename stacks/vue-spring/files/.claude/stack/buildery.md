# Buildery i warstwy — stack vue-spring (Vue 3 + Spring Boot)

Slot stackowy (rejestr: `stacks/sloty.json` w repo szablonu). Rdzeń odsyła tu po routing jednostek do builderów i ścieżki
warstw. Nazwy ról (`feature-builder-ui`, `feature-builder-data`, `feature-builder-fullstack`) są wspólne dla wszystkich
stacków. Plik nakłada `tools/apply-stack.sh --stack vue-spring`.

## Tabela builderów

`Delegate to:` = builder z `.claude/agents/`, dobrany po ścieżkach tabeli plików:

| Pliki IU | Delegate to | Skills in play |
|---|---|---|
| tylko UI: `*.vue` w `src/components/` i `src/views/`, composables prezentacyjne w `src/composables/`, `*.css`, `src/assets/` | `feature-builder-ui` | vue-tailwind-guidelines, ux-ui-guidelines |
| tylko backend: `src/main/java/`, `src/main/resources/db/migration/`, `src/test/java/`, `application*.yml`, `pom.xml` | `feature-builder-data` | spring-boot-guidelines, security, observability-guidelines |
| kontrakt API w obu warstwach (rekord DTO + endpoint + wrapper w `src/api.ts` + komponent) | `feature-builder-fullstack` | vue-tailwind-guidelines, ux-ui-guidelines, spring-boot-guidelines, security, observability-guidelines |

Wrapper w `src/api.ts` z typami odwzorowującymi DTO idzie do IU, która zmienia kontrakt: z endpointem w tej samej IU —
`feature-builder-fullstack`; do istniejącego endpointu, bez zmian w backendzie — `feature-builder-ui`. W workspace
z wieloma repo IU nie łączy plików dwóch repo, chyba że zmienia kontrakt, który oba czytają — wtedy tabela plików podaje
repo przy każdej ścieżce. Warianty `-figma` wybiera planner fazy tak jak w rdzeniu.

Skille `supabase-dev-guidelines` i `tailwind-react-guidelines` ten stack usuwa; buildery vue-spring ich nie ładują.

## Ścieżki warstw

- UI: ekrany, komponenty, layouty, nawigacja, animacje i stany widoczne dla użytkownika — pliki `*.vue`
  w `src/components/` i `src/views/`, composables prezentacyjne w `src/composables/`, `*.css`, `src/assets/`, router.
- Dane (pure-data): `src/main/java/`, `src/main/resources/db/migration/`, `application*.yml`, `pom.xml`, wrapper
  `src/api.ts` bez zmian w komponentach, testy i konfiguracja.
- Flaga warstwy prezentacji w review fazy: komponenty `.vue`, style, `index.html`, `public/`, `src/assets/`.
- Stała czytana przez backend i front (rejestr stałych planu): po stronie backendu w rekordzie albo klasie konfiguracji,
  po stronie frontu w module bez Vue (`src/config/…`, `src/utils/…`), nie w `src/components/` ani `src/views/`.
