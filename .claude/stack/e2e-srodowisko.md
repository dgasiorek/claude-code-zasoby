# Środowisko E2E — stack vue-spring (Vite + Spring Boot + agent-browser)

Slot stackowy (rejestr: `stacks/sloty.json` w repo szablonu). Rdzeń odsyła tu po to, jak stack stawia aplikację do E2E
i czym tester ją prowadzi. Plik nakłada `tools/apply-stack.sh --stack vue-spring`.

## Stan na tym stacku

Autonomiczne E2E rdzenia zakłada bazę w dedykowanym projekcie Supabase e2e (klucze bazy w `.env.e2e`, `supabase db push`
migracji i seedów, konto `E2E_TEST_EMAIL` w Supabase Auth). Stack vue-spring ma bazę Postgres za Spring Boot (Flyway)
i uwierzytelnienie JWT, więc bootstrap autopilota z planem `[E2E]` zatrzyma się na kluczach bazy e2e. Dopóki projekt nie
ma środowiska e2e dla tego stacku, scenariusze idą ścieżką z `.claude/stack/plan-e2e.md`, sekcja „Linia scenariusza”.

## Start aplikacji

- Dwa procesy: backend Spring Boot z profilem e2e (`mvn -f <moduł>/ spring-boot:run -Dspring-boot.run.profiles=e2e`)
  i Vite w trybie `--mode e2e` z proxy `/api` na backend. `E2E_START` uruchamia oba (wzór w
  `.claude/templates/e2e-env/README.md`, sekcja „Aplikacja z osobnym serwerem API”). Flagi Vite w pnpm podajesz bez `--`
  (`pnpm run dev --mode e2e --port <port> --strictPort`), w npm z `--` przed flagami: pnpm przekazuje `--` do skryptu,
  a Vite ignoruje argumenty po nim i wstaje na 5173.
- Adres: `E2E_URL`, domyślnie `http://localhost:5174` — obok domyślnego 5173 dev servera Vite.
- Baza e2e: osobna baza Postgres (Testcontainers albo kontener lokalny), nigdy baza dev; schemat zakłada Flyway przy
  starcie backendu z profilem e2e.

## Sonda zdrowia

- `E2E_HEALTH`: trasa zdrowia backendu przez proxy Vite (np. `<E2E_URL>/api/actuator/health`, gdy serwis ma Actuator
  pod prefiksem proxy), `E2E_HEALTH_TRESC`: `UP`. Sam Vite odpowiada 200 na każdej ścieżce (fallback SPA), więc sonda bez
  treści przechodzi także bez backendu. Ścieżka sondy musi być w trasach proxy `vite.config`.

## Narzędzie jazdy

- Tester `feature-tester-e2e` prowadzi aplikację przez `agent-browser` (open URL, snapshot, click, screenshot);
  scenariusz wykonuje z opisu linii `[E2E]`, plików flow nie ma.
- Kontrola narzędzia: `agent-browser doctor --offline --quick` i próbny zrzut `about:blank` w osobnej sesji.
