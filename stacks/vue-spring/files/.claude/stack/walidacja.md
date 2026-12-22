# Walidacja — stack vue-spring (Vitest + Vite, Maven)

Slot stackowy (rejestr: `stacks/sloty.json` w repo szablonu). Rdzeń odsyła tu po wszystko, co w walidacji zależy od
runnera testów i narzędzia builda. Prawa środowiska agenta (limit 600 s jednego wywołania Bash, praca w tle
powyżej 10 minut) są w rdzeniu i obowiązują niezależnie od tego pliku. Plik nakłada `tools/apply-stack.sh --stack vue-spring`.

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
  przy `-q`; uruchamiasz go bez `-q` i w tle, bo może przekroczyć 10 minut.
- Może przekroczyć 10 minut, więc idzie w tło: pełny suite frontu po zmianie zależności/configu i `mvn clean verify`
  modułu z testami na Testcontainers. Reszta (test pliku, test klasy, ciepły suite, build frontu) biegnie na pierwszym planie.
- Po zmianie `package.json` / lockfile / `vite.config` / `vitest.config` przez kogokolwiek w tym runie: pierwszy vitest
  traktuj jako ZIMNY.
- Vitest uruchamiaj z `--reporter=dot`: krótkie wyjście, a w logu z tła widać postęp.
- Jednostka dodająca nową zależność (biblioteka npm, config vite/vitest, zależność Mavena) → sama w swojej fali budowania:
  równoległe zimne runnery po inwalidacji cache duplikują pracę i ryzykują limit czasu komendy.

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
