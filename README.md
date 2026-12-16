# Curs agentic — Flavius

Înveți să lucrezi agentic: agentul scrie, tu ceri, verifici și decizi. Pașii sunt în `PASI.md`.

## Cum merge

1. **Uneltele le scoți din model.** `agentic-online-shop` e aplicația care are deja tehnologiile cursului, construite pas cu pas: fiecare pas e un commit pe care îl citești (`git -C agentic-online-shop show --stat <commit>`). Din exemplul potrivit ceri lui Claude unealta: skill, subagent, hook, workflow, plugin, MCP.
2. **Unealta o aplici în celelalte proiecte:** întâi în `agentic-online-library`, apoi, neschimbată, în `agentic-online-school`. O unealtă neaplicată nu e gata.
3. **Unealta descrie procesul; convențiile vin din proiect.** Ce e general intră în unealtă; pachetele, forma erorilor, testele și versiunile rămân în `CLAUDE.md`-ul fiecărui proiect. Modelul, school și library sunt pe Maven, Java 21 și Flyway; `slot-mate` e pe Gradle și Java 25: aceeași unealtă, alte convenții.
4. **Agentul lucrează doar pe ce știi tu.** În `PASI.md` sunt doar pașii pe care îi poți face acum. Agentul nu aduce el o tehnologie nouă.
5. **Modelul nu se modifică.** Îl citești, nu scrii în el.

## Reguli de lucru

- Nu scrii cod de mână, nici în proiecte, nici în unelte. Dacă ceva e greșit, îi spui agentului ce și de ce.
- Cazurile de test le scrii tu. Cine scrie unealta nu o validează.
- „Gata când” e un tabel numerotat (`#` · Unde · Comandă · Trebuie să vezi · ☐) și îl rulezi tu, rând cu rând, în ordine. Gata = TOATE rândurile trec; unul picat = nu e gata. Output-ul fiecărui rând, cu numărul lui, intră în PR. Raportul agentului nu e dovadă: îl compari cu `git log` și cu ce ai rulat.
- În school și library, un feature = o ramură + un PR. În trusă, auto-sync-ul tău (`scripts/sync.ps1`) urcă totul pe `main`: un skill sau un agent se corectează doar acolo, nu în codul unui proiect.
- `slot-mate` (runda 5) merge separat, în PR #1, pe `feat/implement-feature-1`.
- Commit-uri: Conventional Commits, în engleză (`feat(books): …`, `test(books): …`), un commit pe pas, fără atribuire.
- În engleză e doar softul: codul, mesajele de eroare, uneltele din trusă (skills, agenți, hook-uri și mesajele lor), commit-urile. Fișele și PR-urile rămân în română.
- Fișa asta nu se dă agentului: stă în afara folderului de lucru. Promptul din pas îl copiezi în sesiune; cazurile de test le scrii tu în el.
- Dacă o unealtă greșește, repari regula din ea, nu linia din cod, și repeți proba într-o sesiune nouă.

## Traseul

| Pas | Ce faci | Ce iese | Extrasă din (model) | Aplicată în |
|---|---|---|---|---|
| 1 | aduci proiectele cursului în trusă | — | — | trusa |
| 2 | scoți skill-ul din model | `.claude/skills/spring-endpoint/` | `dba80c1`, `7d8ddc7`, `3be7d84`, `d652ede` | — |
| 3 | scoți agentul care doar citește | `.claude/agents/reviewer.md` | `dba80c1`, `7d8ddc7`, `3be7d84`, `online-shop-docs/` | — |
| 4 | F1 `Book` prin skill, verificat de agent, API pornit | `CLAUDE.md` + F1 în library | — | `agentic-online-library` |
| 5 | F1 `Course`, cu skill-ul și agentul neschimbate | `CLAUDE.md` + F1 în school | — | `agentic-online-school` |
| 6 | scoți skill-ul de conturi și token; `reviewer` primește regulile de securitate | `.claude/skills/spring-jwt-auth/` + `reviewer.md` | `deff11d`, `6834631`, `6a006ae`, `74f6ad7` | — |
| 7 | F3a: conturi, login, token JWT, permisiuni, adminul la pornire | F3a în library | — | `agentic-online-library` |
| 8 | F3a, cu skill-ul și agentul neschimbate | F3a în school | — | `agentic-online-school` |

## Ce ai deja

- Trusa ta, `agentic-toolkit` (`C:\mycode\agentic-projects`): lista albă din `.gitignore`, auto-sync la fiecare oprire (`scripts/sync.ps1`), `install.ps1`; skill-urile `new-repo`, `slotmate-endpoint`, `slotmate-tests`; agenții `github` și `reviewer`.
- Din `slot-mate` și din lecții: Spring Boot + Data JPA (controller, service, repository, DTO, validare, `GlobalExceptionHandler`), JWT cu `jjwt` și filtrul tău, BCrypt, teste Mockito, `@WebMvcTest`, Flyway, Docker, compose, Docker Hub, EC2, nginx.

## Ce știi → ce e nou

| Pas | Ce știi deja | Ce e nou |
|---|---|---|
| 1 | Git, Maven, `.env` + compose | nimic |
| 2 | drumul entitate → controller din `slot-mate`, Flyway, skill-urile tale | un skill scos din codul altcuiva, general, cu convențiile lăsate în `CLAUDE.md` |
| 3 | agentul tău `reviewer` | agent doar cititor, cu `skills:` și verificări luate din model |
| 4 | F1 din `slot-mate`, făcut acum în alt proiect | `CLAUDE.md` de proiect; corectura merge în skill, nu în cod |
| 5 | pasul 4 | nimic: aceleași unelte, alt proiect |
| 6 | JWT cu `jjwt`, BCrypt, filtrul și permisiunile din `slot-mate` F2 | un al doilea skill, cu rolurile luate din documentele proiectului |
| 7 | F2 din `slot-mate`, făcut acum în alt proiect | nimic nou ca tehnologie |
| 8 | pasul 7 | nimic: aceleași unelte, alte roluri |

## Pe disc

```
C:\mycode\agentic-projects\        trusa = repo-ul agentic-toolkit (al tău); Claude pornește de aici
  CLAUDE.md  README.md  .gitignore  .claude\  scripts\  lectii\
  agentic-online-shop\              modelul (doar clientul React): de aici scoți uneltele; nu se modifică
  agentic-online-library\           aici aplici întâi uneltele (pasul 4)
  agentic-online-school\            apoi aici, cu aceleași unelte (pasul 5)
  slot-mate\                        proiectul tău final (runda 5, în PR #1)
C:\mycode\agentic-docs\             fișele, în afara folderului de lucru
```

Fiecare proiect e repo separat (`git -C agentic-online-school …`); lista albă din `.gitignore` le ține în afara trusei. În Git Bash, `C:\mycode\agentic-projects` e `/c/mycode/agentic-projects`.

## Windows

- Git Bash pentru toate comenzile; hook-urile trusei sunt în PowerShell, legate ca `sync.ps1`. `jq --version` trebuie să răspundă (V1–V3 și „Gata când” îl folosesc). Dacă lipsește: `winget install jqlang.jq` (în PowerShell sau Git Bash), apoi închizi și redeschizi Git Bash.
- `slot-mate`: `./gradlew` din `slot-mate/slot-mate-api`. School, library și modelul: `mvn` (nu `mvnw`), pe Java 21.
- Docker Desktop pornit înainte de `docker compose` și de `./gradlew test` în `slot-mate`.
- School și library: `.env` îl completezi ÎNAINTE de primul `docker compose up` (MySQL fixează parolele la crearea volumului); `application.yaml` n-are parolă implicită: `export DB_PASSWORD=<parola-bazei>` înainte de `mvn spring-boot:run`.

Fișa se completează săptămânal, după lecțiile făcute.
