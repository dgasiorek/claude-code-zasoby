# Scenariusze E2E w planie — stack vue-spring (Vite + Spring Boot + agent-browser)

Slot stackowy (rejestr: `stacks/sloty.json` w repo szablonu). Rdzeń planowania (`/dev-plan` §3.4b i bramka 6.1) odsyła
tu po to, jak w tym stacku wygląda linia scenariusza, gdzie leżą seedy i czego narzędzie jazdy nie wykona. Plik nakłada
`tools/apply-stack.sh --stack vue-spring`.

## Linia scenariusza

- Scenariusz: `- [E2E] \`<flow>\` — <otwórz URL, kliknij X, sprawdź Y, screenshot> → <oczekiwany stan>`. Tester wykonuje
  scenariusz z opisu linii, plików flow nie ma.
- Autonomiczne E2E rdzenia wymaga projektu Supabase e2e, którego ten stack nie ma (`.claude/stack/e2e-srodowisko.md`,
  sekcja „Stan na tym stacku”). Przy planie ze scenariuszami `[E2E]` pytasz operatora o opt-out do `[Manual]` od razu,
  z rekomendacją `[Manual]` i tym powodem — pozycja setupu `.env.e2e` w checkliście zatrzyma autopilota przed fazą 1.
  Zachowanie, które da się sprawdzić testem integracyjnym backendu (`*IT.java` z MockMvc albo Testcontainers) albo testem
  komponentu, schodzi do `[Unit]` zamiast `[Manual]`.
- Punkty o Supabase z rdzenia (`supabase db push`, smoke RLS przez `psql "$SUPABASE_E2E_DB_URL"`, limity maili Supabase
  Auth) nie dotyczą tego stacku. Odmowę dostępu sprawdzasz żądaniem do endpointu z tokenem użytkownika bez uprawnienia
  (oczekiwane 403/404) — w teście integracyjnym backendu, a w `[E2E]` tylko przy działającym środowisku e2e.

## Seedy

- Dane testowe backendu: migracja Flyway z profilu e2e albo test (`src/test/resources/`), nigdy SQL na bazie dev.
  Seed jest deliverablem buildera: wiersz `Stwórz (e2e seed)` w tabeli plików IU ze ścieżką pliku i profilem, który go
  ładuje.

## Granice narzędzia jazdy

- **Natywne okno albo zewnętrzny system** (systemowy file picker i upload, popup SSO, zewnętrzne okno płatności, captcha,
  odebranie e-maila) — agent-browser tego nie wykona i scenariusz spadnie do operatora. Dane, które przyszłyby przez
  upload albo zewnętrzny system, wstrzykujesz seedem i asertujesz render; krok nie do obejścia → `[Manual]` w Operator
  checklist IU.

## Serwer aplikacji w scenariuszu

- Każdy zapis i odczyt idzie przez backend Spring: `E2E_START` musi uruchamiać backend i Vite z proxy `/api`, a sonda
  sprawdzać trasę zdrowia backendu z treścią (`E2E_HEALTH` + `E2E_HEALTH_TRESC`). Sam Vite odpowiada na `/api/*` stroną
  albo 404.
- Scenariusz sprawdzający status HTTP trasy backendu odpytuje trasę z listy proxy Vite albo port backendu, nigdy trasę
  spoza proxy na porcie Vite: Vite odpowiada na każdej ścieżce 200 i `index.html`.
