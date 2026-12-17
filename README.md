# agentic-docs

Înveți să lucrezi agentic: transformi în unelte AI ce ai învățat deja și le folosești ca să construiești `agentic-online-school` și `agentic-online-library`.

**Regula:** iei ceva ce ai învățat (din `slot-mate`, din lecții sau din modelul `agentic-online-shop`) și îl transformi într-o unealtă în trusa `agentic-toolkit`. O aplici de două ori: întâi în school, apoi în library, într-o sesiune nouă, cu un prompt de un rând. Dacă la library a trebuit să explici ceva în plus, repari unealta. Pașii sunt în `PASI.md`, în ordinea feature-urilor F1 → F3a → O → F2 → F3b → F4.

## Reguli de lucru

1. Nu scrii cod de mână: îl cere sesiunea ta lui Claude, iar cine scrie nu validează. Cazurile de test le scrii tu.
2. Fiecare pas pe ramura lui (`feat/<unealtă>` în trusă, ramura feature-ului în proiect), cu PR în fiecare repo atins; niciodată direct pe `main`.
3. Commit-uri în engleză, Conventional Commits cu scope (`feat(courses): …`, `chore(start): …`, `docs(claude): …`), fără `Co-Authored-By`.
4. „Gata când” se dovedește prin rulare: lipești în PR output-ul (`mvn test`, `curl`, `docker compose ps`), iar ultimul rând din PR e „Toate bifele pasului: bifate.”.
5. `agentic-online-shop` și `slot-mate` doar se citesc în pașii ăștia; `slot-mate` merge separat, în PR #1. Lucrezi în Git Bash, cu `mvn`, `python` și `jq`.

## Uneltele (27)

- **Skill-uri (15):** `compose-local`, `flyway-migration`, `spring-endpoint`, `spring-error-handling`, `spring-unit-tests`, `spring-webmvc-tests`, `feature-check`, `spring-config-secrets`, `jwt-auth`, `spring-permissions`, `dockerfile`, `docker-publish`, `compose-ops`, `nginx-gateway`, `spring-paged-search`
- **Agenți (5):** `tester`, `reviewer`, `github`, `security-reviewer`, `ops-builder`
- **Workflow-uri (2):** `feature-api`, `feature-ship`
- **Hook-uri (5, la final):** `guard-secrets`, `guard-model`, `guard-git`, `guard-migrations`, `stop-tests`

Fișa se completează după ce faci lecțiile și pașii.
