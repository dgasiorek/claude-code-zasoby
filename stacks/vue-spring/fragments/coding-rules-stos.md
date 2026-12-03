---
paths:
  - "**/*.vue"
  - "**/*.java"
  - "**/application*.yml"
  - "**/pom.xml"
---

## Stack projektu (Vue 3 + Spring Boot)

Sekcję dopisuje `tools/apply-stack.sh --stack vue-spring`. Mechanizmy i wyjątki tego stacku (Vue zamiast Reacta, Spring Boot i JPA zamiast Supabase i Hono, Maven, wiele repozytoriów) są w `.claude/rules/stack.md` w sekcjach o tych samych nazwach co tutaj; przy sprzeczności w kodzie aplikacji wygrywa tamten plik. Reguły tego pliku bez założenia Reacta, Supabase albo Hono obowiązują bez zmian — w plikach `.vue` tak jak w `.ts`, a w Javie te, które nie dotyczą składni TypeScriptu.
