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
- În proiecte, un pas = o ramură + un PR, îmbinat înainte de pasul următor. În `slot-mate`, F1 și F2 stau pe aceeași ramură, `feat/implement-feature-1` (PR #1), îmbinată o singură dată, la final, după confirmarea profesorului.
- În trusă, auto-sync-ul tău (`scripts/sync.ps1`) urcă totul pe `main`; dovada unui pas de trusă stă într-un issue al pasului, cu output-ul lipit.
- Commit-uri: Conventional Commits, în engleză (`fix(config): …`, `test(category): …`), un commit pe problemă, fără atribuire.
- În engleză e doar softul: codul, mesajele de eroare, uneltele din trusă (skills, agenți, hook-uri și mesajele lor), commit-urile. Fișele și PR-urile rămân în română.
- Fișa asta nu se dă agentului: stă în afara folderului de lucru, iar promptul îl scrii tu, cu cuvintele tale.
- Dacă o unealtă greșește, repari regula din ea, nu linia din cod, și repeți proba într-o sesiune nouă.

## Traseul

| Pas | Ce faci | Unealta care iese | Extrasă din (model) | Aplicată în |
|---|---|---|---|---|
| start | aduci fișa lângă trusa ta și proiectele cursului în ea | — | — | trusa |
| lecția 1 | te joci pe trusa ta: skills, agenți, hooks, workflows (`LECTIA-1-JOACA.pdf`, 14 exerciții) | doar de joacă, plus garda din auto-sync și `slotmate-endpoint` reparat | — | trusa, `slot-mate` |
| R5-1 | permisiunile din tabelul „Cine ce poate” al planului, în cod, verificate pe fiecare rol (B4, B5, M6) | — | — | `slot-mate` |
| R5-2 | runda 5 închisă cu Claude, F1 + F2 până pe EC2; PR #1 îmbinat după confirmare | `slotmate-tests` reparat după plan | — | `slot-mate` |

## Ce ai deja

- Trusa ta, `agentic-toolkit` (`C:\mycode\agentic-projects`): lista albă din `.gitignore`, auto-sync la fiecare oprire (`scripts/sync.ps1`), `install.ps1` care leagă skill-urile și agenții în `~/.claude`; skill-urile `new-repo`, `slotmate-endpoint`, `slotmate-tests`, `example-skill`; agenții `github` și `reviewer`.
- `slot-mate`, pe `feat/implement-feature-1` (PR #1): F1, categoriile (`GET` și `POST /api/categories`, `ProblemDetail` pe 400 și 409, testele cu Mockito, `@WebMvcTest` și Testcontainers), `Dockerfile` în două etape, imaginea `flavius14/slot-mate-api:1.1`; F2 început: `User` + `Role`, register, login, `/api/users/me`, parola cu BCrypt, token HS256 cu `jjwt`, `JwtAuthFilter`, 401 ca `ProblemDetail`.
- Din lecții: Spring Boot + Data JPA, Spring Security cu JWT, JUnit + Mockito, Docker și compose, Docker Hub.

## Ce știi → ce e nou

| Pas | Ce știi deja | Ce e nou |
|---|---|---|
| start | Git, GitHub, trusa ta | nimic |
| lecția 1 | `./gradlew test`, skill-urile și agenții tăi | `permissions`, subagent doar cititor, `skills:` în agent, hook-uri `PreToolUse` / `Stop` în PowerShell, workflows (de joacă) |
| R5-1 | Spring Security, JWT, `@EnableMethodSecurity` | nimic: tabelul din plan, citit de Claude, verificat de tine pe fiecare rol |
| R5-2 | tot F1 și F2 din `PLAN.pdf` | nimic: lucrezi prin Claude, cu skill-urile tale reparate și `reviewer` la final |

## Pe disc

```
C:\mycode\agentic-projects\        trusa = repo-ul agentic-toolkit (al tău); Claude pornește de aici
  CLAUDE.md  README.md  .gitignore  .claude\  scripts\  lectii\
  agentic-online-shop\              modelul (doar clientul React): de aici scoți uneltele; nu se modifică
  agentic-online-school\            de construit
  agentic-online-library\           de construit
  slot-mate\                        proiectul tău: aici aplici întâi uneltele
C:\mycode\agentic-docs\             fișele, în afara folderului de lucru
```

Fiecare proiect e repo separat (`git -C agentic-online-school …`); lista albă din `.gitignore` le ține în afara trusei. În Git Bash, `C:\mycode\agentic-projects` e `/c/mycode/agentic-projects`.

## Windows

- Git Bash pentru toate comenzile; hook-urile trusei sunt în PowerShell, legate ca `sync.ps1`. `jq --version` trebuie să răspundă (V1–V3 și „Gata când” îl folosesc). Dacă lipsește: `winget install jqlang.jq` (în PowerShell sau Git Bash), apoi închizi și redeschizi Git Bash.
- `slot-mate`: `./gradlew` din `slot-mate/slot-mate-api`. School, library și modelul: `mvn` (nu `mvnw`), pe Java 21.
- Docker Desktop pornit înainte de `./gradlew test` (testele de integrare pornesc MySQL în Testcontainers), de `mvn verify` și de `docker compose`.
- Cererile către `slot-mate` le faci în Postman, cu environment-urile din `PLAN.pdf` („Pregătirea în Postman”).
- School și library: `.env` îl completezi ÎNAINTE de primul `docker compose up` (MySQL fixează parolele la crearea volumului); `application.yaml` n-are parolă implicită: `export DB_PASSWORD=<parola-bazei>` înainte de `mvn spring-boot:run`.

Fișa se completează săptămânal, după lecțiile făcute.
