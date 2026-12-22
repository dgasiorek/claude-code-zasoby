# dev-plan — fragmenty stacku vue-spring (Vue 3 + Spring Boot)

Slot stackowy skilla (rejestr: `stacks/sloty.json` w repo szablonu). Routing builderów i scenariusze E2E są we wspólnych
slotach `.claude/stack/buildery.md` i `.claude/stack/plan-e2e.md`; tu leży to, czego używa tylko planowanie. Plik
nakłada `tools/apply-stack.sh --stack vue-spring`.

## Przygotowanie operatora

- Klucze klienta (publiczne, trafiają do paczki): `VITE_*`. Sekrety backendu: zmienne `${VAR}` w `application*.yml`
  albo Consul — nigdy w repo.
- Assety i treści: favicon, ikony, ilustracje stanów pustych; IU z assetami pracują w `public/` i `src/assets/`.
- Środowisko E2E: ten stack nie ma środowiska e2e rdzenia (`.claude/stack/e2e-srodowisko.md`, sekcja „Stan na tym
  stacku”); scenariusze `[E2E]` → pytanie o opt-out do `[Manual]` z rekomendacją. Uwagę `plan.mjs sprawdz` o planie
  z interfejsem bez linii `[E2E]` pokazujesz wtedy w handoffie z tym powodem.
- Dostęp do Nexusa (`~/.m2/settings.xml`) i Dockera (Testcontainers) na maszynie autopilota — bez nich `mvn verify` pada
  na środowisku, nie na kodzie.

## Tabela plików

- `plan.mjs linie` i progi 300/360 dotyczą plików JS/TS. Dla `*.vue` liczysz linie bloku `<script setup>`, a dla `*.java`
  wpisujesz linie z `wc -l`; próg rozmiaru w Javie pilnuje checkstyle w `mvn verify`, więc ocenę wymiarów robisz przy tych
  samych progach co dla TS.
- Test Javy (`src/test/java/**/*Test.java`, `*IT.java`) ma w tabeli akcję `Test (unit)`, bo walidacja planu rozpoznaje plik
  testu po akcji albo po rozszerzeniu JS/TS.
- Migracja Flyway (`src/main/resources/db/migration/V<nr>__opis.sql`) to wiersz `Stwórz`. Uwagę `plan.mjs sprawdz` „opis
  wspomina migrację, a pole Pliki nie ma pliku w supabase/migrations/” przy IU z plikiem Flyway pokazujesz w handoffie jako
  znany fałszywy alarm tego stacku.
