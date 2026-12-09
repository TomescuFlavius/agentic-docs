# Curs agentic — Flavius

Înveți să lucrezi agentic: agentul scrie, tu ceri, verifici și decizi. Pașii sunt în `PASI.md`.

## Cum merge

1. **Uneltele le scoți din model.** `agentic-online-shop` e aplicația care are deja tehnologiile cursului, construite pas cu pas: fiecare pas e un commit pe care îl citești (`git -C agentic-online-shop show --stat <commit>`). Din exemplul potrivit ceri lui Claude unealta: skill, subagent, hook, workflow, plugin, MCP.
2. **Unealta o aplici în celelalte proiecte:** întâi în `slot-mate`, apoi în `agentic-online-school` și `agentic-online-library`. O unealtă neaplicată nu e gata; dacă într-un proiect nu se poate încă, pasul spune de ce.
3. **Unealta descrie procesul; convențiile vin din proiect.** Ce e general intră în unealtă; pachetele, forma erorilor, testele și versiunile rămân în `CLAUDE.md`-ul fiecărui proiect. Modelul e pe Maven, Java 21, Keycloak și Flyway; `slot-mate` e pe Gradle, Java 25, JWT-ul tău și tabelele făcute de Hibernate: aceeași unealtă, alte convenții.
4. **Agentul lucrează doar pe ce știi tu.** În `PASI.md` sunt doar pașii pe care îi poți face acum. Agentul nu aduce el o tehnologie nouă.
5. **Modelul nu se modifică.** Îl citești, nu scrii în el.

## Reguli de lucru

- Nu scrii cod de mână, nici în proiecte, nici în unelte. Dacă ceva e greșit, îi spui agentului ce și de ce.
- Cazurile de test le scrii tu. Cine scrie unealta nu o validează.
- „Gata când” e un tabel numerotat (`#` · Unde · Comandă · Trebuie să vezi · ☐) și îl rulezi tu, rând cu rând, în ordine. Gata = TOATE rândurile trec; unul picat = nu e gata. Output-ul fiecărui rând, cu numărul lui, intră în PR. Raportul agentului nu e dovadă: îl compari cu `git log` și cu ce ai rulat.
- Un pas = o ramură + un PR în fiecare repo atins, îmbinat înainte de pasul următor. Și în trusă. Ramura pornește din cea pe care lucrezi (în `slot-mate`, `feat/implement-feature-1` până se îmbină PR #1).
- Commit-uri: Conventional Commits, în engleză (`fix(config): …`, `test(category): …`), un commit pe problemă, fără atribuire.
- În engleză e doar softul: codul, mesajele de eroare, uneltele din trusă (skills, agenți, hook-uri și mesajele lor), commit-urile. Fișele și PR-urile rămân în română.
- Fișa asta nu se dă agentului: stă în afara folderului de lucru, iar promptul îl scrii tu, cu cuvintele tale.
- Dacă o unealtă greșește, repari regula din ea, nu linia din cod, și repeți proba într-o sesiune nouă.

## Traseul

| Pas | Ce faci | Unealta care iese | Extrasă din (model) | Aplicată în |
|---|---|---|---|---|
| start | verifici trusa făcută cu profesorul | harta `CLAUDE.md` | — | trusa |
| lecția 1 | te joci: skills, agenți, hooks, workflows (`LECTIA-1-JOACA.pdf`) | doar de joacă | — | `slot-mate` |
| G1 | gărzile | hooks `guard-model`, `guard-secrets` | `9642335` | model, school, library, `slot-mate` |
| F1 | închizi F1 din `slot-mate` cu Claude (`PLAN.pdf` + review-ul din PR #1), până pe EC2; PR #1 îmbinat | — | — | `slot-mate` |

## Ce ai deja

- `slot-mate`, F1 (categoriile): `GET` și `POST /api/categories`, `ProblemDetail` pe 400 și 409, 17 teste verzi (unit cu Mockito, `@WebMvcTest`, integrare pe MySQL din Testcontainers), `Dockerfile` în două etape, imaginea `flavius14/slot-mate-api:1.1` pe Docker Hub, compose-ul din `slot-mate-ops/`, PR #1.
- Din lecții: Spring Boot + Data JPA, JWT cu `jjwt` și `oauth2ResourceServer`, JUnit + Mockito, Docker și compose, Docker Hub.

## Ce știi → ce e nou

| Pas | Ce știi deja | Ce e nou |
|---|---|---|
| start | Git, GitHub, Claude Code | trusa ca repo, cu listă albă |
| lecția 1 | `./gradlew test`, PR-uri | skill, subagent, hook, workflow (doar de joacă) |
| G1 | `application.yaml`, variabile de mediu | hook `PreToolUse` care refuză, cu mesaj |
| F1 | tot F1 din `PLAN.pdf` | nimic: lucrezi prin Claude, cu gărzile pornite |

## Pe disc

```
C:\mycode\agentic-toolkit\       trusa = repo-ul agentic-toolkit, făcută cu profesorul; Claude pornește de aici
  CLAUDE.md  .gitignore  .gitattributes  .claude\
  agentic-online-shop\            modelul (doar clientul React): de aici scoți uneltele; nu se modifică
  agentic-online-school\          de construit
  agentic-online-library\         de construit
  slot-mate\                      proiectul tău: aici aplici întâi uneltele
C:\mycode\agentic-docs\           fișele, în afara folderului de lucru
```

Fiecare proiect e repo separat (`git -C agentic-online-school …`); lista albă din `.gitignore` le ține în afara trusei. În Git Bash, `C:\mycode\agentic-toolkit` e `/c/mycode/agentic-toolkit`.

## Windows

- Git Bash pentru toate comenzile; `jq --version` trebuie să răspundă (hook-urile și „Gata când” îl folosesc). Dacă lipsește: `winget install jqlang.jq` (în PowerShell sau Git Bash), apoi închizi și redeschizi Git Bash.
- `slot-mate`: `./gradlew` din `slot-mate/slot-mate-api`. School, library și modelul: `mvn` (nu `mvnw`), pe Java 21.
- Docker Desktop pornit înainte de `./gradlew test` (testele de integrare pornesc MySQL în Testcontainers), de `mvn verify` și de `docker compose`.
- School și library: `.env` îl completezi ÎNAINTE de primul `docker compose up` (MySQL fixează parolele la crearea volumului); `application.yaml` n-are parolă implicită: `export DB_PASSWORD=<parola-bazei>` înainte de `mvn spring-boot:run`.

Fișa se completează săptămânal, după lecțiile făcute.
