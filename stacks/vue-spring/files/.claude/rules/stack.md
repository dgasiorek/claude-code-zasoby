---
paths:
  - "**/*.{ts,tsx,js,jsx,mjs,cjs}"
  - "**/*.sql"
  - "**/*.vue"
  - "**/*.java"
  - "**/application*.yml"
  - "**/pom.xml"
---

# Reguły stacku: Vue 3 + Spring Boot

Mechanizmy stacku do reguł z `.claude/rules/coding-rules.md`; sekcje mają te same nazwy. Przy sprzeczności w kodzie aplikacji wygrywa ten plik — także wszędzie, gdzie reguły rdzenia zakładają React, Supabase albo Hono. Reguły rdzenia bez takiego założenia obowiązują bez zmian: w plikach `.vue` tak jak w `.ts`, a w Javie te, które nie dotyczą składni TypeScriptu. Plik nakłada `tools/apply-stack.sh --stack vue-spring`.

## Pilnuje ESLint i bramki domknięcia

- Pliki `.vue` sprawdza ESLint projektu tak jak `.ts`; progi rozmiaru liczysz dla bloku `<script setup>`.
- W Javie te same reguły (rozmiar, puste `catch`, nieużywany kod) pilnuje checkstyle w `mvn verify`, z regułą DEV-502 na wycieki sekretów w logach. Błąd checkstyle naprawiasz w kodzie, a konfiguracji checkstyle nie ruszasz.

## Testowanie

- Front: Vitest + @vue/test-utils; komponent testujesz przez wyrenderowany DOM i interakcję użytkownika, nie przez stan instancji (`wrapper.vm`).
- Backend: JUnit 5 + AssertJ + Mockito, integracyjne na Testcontainers, integracje między serwisami na stubach WireMock (`src/test/resources/__files`) — nigdy prawdziwe HTTP. Pytanie „undefined” z rdzenia w Javie brzmi: czy test przeszedłby, gdyby każda wywołana metoda zwracała `null` albo pusty wynik.
- Próg JaCoCo modułu (90–95%) jest twardą bramką: brak pokrycia uzupełniasz testem, progu nie obniżasz.
- `waitFor` z rdzenia to we froncie `flushPromises` albo `vi.waitFor`; reguła o asercji albo `throw` na każdej ścieżce callbacku obowiązuje tak samo.

## Organizacja kodu

- Front: test leży obok pliku źródłowego (`Component.spec.ts` obok `Component.vue`, `useX.spec.ts` obok `useX.ts`).
- Backend: testy w `src/test/java/` w pakiecie testowanej klasy (`*Test.java` jednostkowe, `*IT.java` integracyjne).
- Wartość zależna od czasu w Javie idzie przez wstrzykiwany `Clock`, nie `LocalDate.now()` w polu statycznym.

## Obsługa błędów

- Backend: wyjątek domenowy mapuje na status HTTP istniejący `@RestControllerAdvice`, w formacie odpowiedzi błędu, którego używa serwis; bez `ResponseEntity` składanego w kontrolerze i bez `catch (Exception e)`. Logujesz przez SLF4J (logback z maskowaniem sekretów) z kodem błędu i przyczyną. Koperta `{ data, error }` i Hono z rdzenia nie dotyczą tego stacku.
- Front: błąd żądania obsługuje `useFetchWrapper` i komunikat AppMessenger; bez `console.*` w kodzie produkcyjnym.

## Zależności

- Front używa pnpm; wersje bierzesz z `catalog:` workspace'u, a paczki workspace importujesz przez nazwę (`@fuse/*`), nie po ścieżce względnej. Poza katalogiem wersje w `package.json` przypinasz dokładnie.
- Wersje zależności Mavena tylko w `<dependencyManagement>` rodzica; moduł deklaruje zależność bez `<version>`. Wersja modułu różni się od wersji rodzica (pilnuje `maven-enforcer-plugin`), a `<version>` modułów bumpuje pipeline.
- Komendy walidacyjne bierzesz z `package.json` i `pom.xml` konkretnego modułu (`.claude/stack/walidacja.md`).

## Bezpieczeństwo

- Konfigurację lokalną albo e2e rozpoznajesz po aktywnym profilu Springa (`spring.profiles.active`, `@Profile`) na backendzie i po `import.meta.env.MODE` we froncie.
- Dane z zewnątrz walidujesz na granicy: na backendzie `@Valid` i adnotacje Jakarta na rekordzie DTO, we froncie walidatory z `src/utils/validators.ts`. Zoda nie dodajesz tylko po to, żeby spełnić literę reguły rdzenia.
- Rolę czytasz z claimów JWT walidowanych przez `JwtConfig` serwisu; autoryzacja to `@PreAuthorize` i reguły filter chain, deny-by-default. Reguły rdzenia o `user_metadata`, RLS, `GRANT` w migracjach Supabase i funkcjach `security definer` nie dotyczą tego stacku.
- Zapytania JPA i `@Query` (także natywne) tylko z parametrami, bez sklejania z danymi użytkownika.
- Sekrety czytasz z `${VAR:default}` albo Consula; w `application*.yml`, kodzie frontu i logach nie ma haseł, tokenów ani kluczy. Dane uwierzytelniające Nexusa leżą w `~/.m2/settings.xml`, nie w repo.

## Type safety

- Poza `as const` dopuszczasz `as` tylko przy zawężaniu DOM (`event.target as HTMLInputElement` w handlerze szablonu).
- Composable publiczny ma jawny typ zwracany, a propsy deklarujesz `defineProps<...>()`.
- Typecheck frontu to `vue-tsc`, nie `tsc` — `tsc` nie widzi bloków `<template>`.
- W Javie: bez raw types i niesprawdzanych rzutowań, `Optional` zamiast `null` w zwracanych wartościach, DTO jako `record`.

## Performance

- Budżetu paczki nie pilnuje bramka domknięcia; rozmiar nowej zależności frontu sprawdzasz przed dodaniem i podajesz w odchyleniach.
- Ciężki widok ładujesz dynamicznie (`defineAsyncComponent` albo `() => import()` w routerze).
- N+1 w JPA rozwiązujesz `JOIN FETCH` albo `@EntityGraph`, a kolekcje stronicujesz (`Pageable`).

## Async i React

Sekcja rdzenia dotyczy Reacta; w tym stacku obowiązuje zamiast niej:

- Efekt w Vue (`watch`, `watchEffect`) z async unieważnia wynik w `onCleanup`: abort albo sprawdzenie, czy odpowiedź dotyczy bieżących parametrów; sprzątanie composable (timery, nasłuchy, `AbortController`) robisz w `onScopeDispose`.
- Limit czasu wywołania sieciowego: `AbortSignal.timeout` we froncie, timeouty połączenia i odczytu w `RestTemplate` na backendzie.
- Kilka źródeł async zapisujących ten sam stan sprawdza po każdym `await` licznik generacji albo identyfikator bieżącego kontekstu; `watch` zależy od prymitywu (`() => user.value?.id`), nie od obiektu.
- Stan ładowania z więcej niż jedną flagą opisujesz unią dyskryminowaną; `Promise.allSettled`, `Promise.finally()`, flaga anulowania w pętli `requestAnimationFrame` i blokada operacji wykluczających się obowiązują jak w rdzeniu.
- Wartości pochodne liczysz przez `computed`, a nie metody wołane w szablonie; argumenty composables przyjmujesz jako `MaybeRefOrGetter` i czytasz `toValue()`.
- React Compilera ten stack nie ma; reguła rdzenia o `useMemo` i `useCallback` nie dotyczy.

## Architektura

- Front: widok → komponent → composable (`src/composables/use*.ts`) → wrapper w `src/api.ts` na `useFetchWrapper` → backend. Komponent nie woła `fetch`, stan globalny trzyma store Pinia (`src/store.ts`), preferencje `usePersistedStorage`.
- Backend: kontroler → serwis → repozytorium albo klient, podział pakietów `api/service/domain/infra`; kontroler nie woła repozytorium, a encje JPA nie wychodzą przez API — kontroler mówi rekordami DTO.
- Kontrakt API to rekord DTO; typy TS w `src/api.ts` go odwzorowują pole po polu (camelCase), nigdy odwrotnie. Zmiana kontraktu jest świadomą decyzją, nie skutkiem ubocznym refaktoru.

## Wiele repozytoriów

- W workspace z wieloma repo (`cn-projects`, `gio-projects`) każde repo ma własny branch i własny commit. Zmiana kontraktu API to commit w każdym repo, które ten kontrakt czyta, w jednym zadaniu.
