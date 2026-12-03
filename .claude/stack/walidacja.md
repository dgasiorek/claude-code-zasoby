# Walidacja — stack vue-spring (Vitest + Vite, Maven)

Slot stackowy (rejestr: `stacks/sloty.json` w repo szablonu). Rdzeń odsyła tu po wszystko, co w walidacji zależy od
runnera testów i narzędzia builda. Prawa środowiska agenta (watchdog 180 s ciszy, limit 600 s foreground Bash, praca
w tle z pollingiem) są w rdzeniu i obowiązują niezależnie od tego pliku. Plik nakłada `tools/apply-stack.sh --stack vue-spring`.

## Runner testów i build

Komendy bierzesz z `package.json` i `pom.xml` modułu, którego dotyczy jednostka; w workspace z wieloma repo — z repo tej jednostki.

- Front — runner testów: vitest. Typecheck `pnpm type-check` (vue-tsc, nie `tsc`), lint i testy ze `scripts` w `package.json`.
- Front — test jednego pliku (np. pozycja `Weryfikacja` w planie): `pnpm vitest run <ścieżka>`.
- Front — krok build: skrypt `build` z `package.json` (zwykle `vue-tsc -b && vite build`); brak skryptu build → build = `n/a`.
- Backend — test jednej klasy: `mvn -q -f <moduł>/ test -Dtest=<Klasa>`.
- Backend — krok build: `mvn -f <moduł>/ clean verify` (kompilacja, testy, checkstyle, JaCoCo). W pozycji `Weryfikacja`
  IU zostawiasz go domknięciu fazy.
- Domknięcie fazy sprawdza, że build frontu przechodzi, a przy zmianach w `src/main/java/` albo `pom.xml` także
  `mvn clean verify` modułu.

## Zimny runner

- Zimny vitest po inwalidacji cache (Vite optimizeDeps / zmiana zależności lub configu) potrafi MILCZEĆ przez fazę
  transform/prebundle PRZED pierwszym outputem reportera — cisza to nie zwis; żaden reporter nie pomaga.
- Pierwszy `mvn` w module po zmianie `pom.xml` (albo na świeżym `~/.m2`) pobiera zależności z Nexusa i potrafi milczeć
  przy `-q`; uruchamiasz go bez `-q` albo w tle z pollingiem.
- Komendy mogące trwać >100 s: vitest po zmianie zależności/configu, pełny suite frontu, `mvn clean verify`
  (Testcontainers startuje kontenery), build frontu.
- Po zmianie `package.json` / lockfile / `vite.config` / `vitest.config` przez kogokolwiek w tym runie: pierwszy vitest
  traktuj jako ZIMNY (pełna procedura tła).
- Vitest uruchamiaj z `--reporter=dot`: strumieniowany stdout W TRAKCIE foreground Bash resetuje watchdog, więc chroni
  WARM suite'y w oknie 180–600 s. NIE chroni: zimnego cache (transform milczy do końca) ani komend >600 s.
- Jednostka dodająca nową zależność (biblioteka npm, config vite/vitest, zależność Mavena) → strategia serial: równoległe
  zimne runnery po inwalidacji cache duplikują pracę i ryzykują watchdog-kill.

## Flake infrastruktury

Błąd infrastruktury workera w pełnym suicie frontu: `[vitest-worker]: Timeout calling "fetch"`, `Timeout calling`,
`worker terminated`, `ENOMEM`, `heap out of memory`. Backend: `Could not find a valid Docker environment`
(Testcontainers bez Dockera), `Could not transfer artifact` (Nexus niedostępny) — to środowisko, nie kod.

Vitest w projekcie z szablonem uruchamiasz z `--dir src` (albo katalogiem kodu): bez tego zbiera też pliki testów spod `.claude/**` (własne testy projektu, kopie w `.claude/.backups/` i `.claude/worktrees/`).

Katalog z `--dir` i miejsce uruchomienia komendy liczysz od katalogu pakietu z runnerem: w projekcie z modułem frontu (`frontend/`, `*-ui/`) komendę uruchamiasz w nim, nie w korzeniu, bo z korzenia `--dir src` daje „No test files found”.

## Rozgrzewka cache

Cel: zbudować cache transformacji vitest (`node_modules/.vite` / optimizeDeps) PRZED fazami implementacji.

1. Runner: rozgrzewka dotyczy WYŁĄCZNIE vitest. Brak vitest w `package.json` (inny runner lub brak testów) → rozgrzewka zbędna.
   Maven rozgrzewki nie potrzebuje poza pierwszym pobraniem zależności (sekcja „Zimny runner”).
2. Plik: JEDEN test komponentu z najcięższym setupem — `*.spec.ts` montujący komponenty Vue (`src/components/`,
   `src/views/` — transform SFC + jsdom + ciężkie zależności są najdroższe). Bez żadnego testu komponentu w repo (projekt
   greenfield): tymczasowy plik `.autopilot-warmup.spec.ts` w katalogu testowym projektu z trywialnym `mount` komponentu
   `{ render: () => h('div', 'warmup') }` (przez `@vue/test-utils`; funkcja `render`, bo build runtime Vue bez
   kompilatora nie przyjmie opcji `template`) i 1 asercją; usuwasz go po rozgrzewce.
3. Komenda biegu: `<pm> vitest run <plik> --reporter=dot` (pm z lockfile: `bun.lockb`→bunx, pnpm→pnpm, yarn→yarn, npm→npx).
