# dev-docs-complete — fragmenty stacku vue-spring (Vue 3 + Vite + Spring Boot)

Slot stackowy skilla (rejestr: `stacks/sloty.json` w repo szablonu). Wstawki do dokumentu smoke'u operatora, które zależą
od stacku; układ dokumentu, źródła pozycji i hierarchia stanu są w SKILL.md. Plik nakłada
`tools/apply-stack.sh --stack vue-spring`.

## Smoke operatora

- Narzędzie jazdy automatu (nagłówek smoke'u): „<M> scenariuszy E2E w przeglądarce”.
- Czego automat nie sprawdzi: wygląd na prawdziwym ekranie, natywne okna przeglądarki (file picker, print, powiadomienia),
  odczucie animacji, responsywność na realnym urządzeniu, zachowanie backendu na danych spoza testów (prawdziwe
  integracje między serwisami, które testy zastępują stubami WireMock).
- Klasa błędów niewidocznych w testach (przykład do „Dlaczego to nie jest formalność”): Tailwind cicho ignoruje
  nieistniejące klasy; typy w `src/api.ts` mogą rozjechać się z rekordem DTO, a testy frontu na atrapach tego nie złapią.
- Start aplikacji w sekcji 0: `- [ ] Backend uruchomiony (\`mvn -f <moduł>/ spring-boot:run\`), dev server frontu (\`<pm> run dev\`), aplikacja otwiera się na localhost:5173`.
- Warunek środowiskowy, który nie wchodzi do smoke'u: dev server w trybie `--mode e2e`.

## Punkty wizualne

Punkty wizualne ocenia agent w sesji /dev-smoke, a czyta je skrypt narzędzia makiet, dlatego linia spoza formatu wypada z oceny.

- Zdanie przed pierwszym punktem wizualnym smoke'u: „Punkty wizualne ocenia agent w sesji /dev-smoke: dostaniesz grupy różnic do decyzji i próbę kontrolną do 18 punktów.”
- Kontrola po zapisie pliku: `node .claude/scripts/makieta/makieta.mjs sprawdz --smoke <plik> --pola`. Kod 1 = pole problemy (linie spoza
  formatu albo bez PNG makiety) — popraw wskazane linie i uruchom kontrolę jeszcze raz; smoke bez punktów wizualnych daje kod 0.
