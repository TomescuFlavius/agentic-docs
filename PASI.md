# Pașii

Regulile și traseul sunt în `README.md`. Aici: start, lecția 1, G1 și închiderea F1 din `slot-mate`. Le faci în ordine: G1 după lecția 1, F1 după G1.

- **Pas:** Prompt · Gata când · PR.
- **Unealtă:** Extrasă din (un exemplu din `agentic-online-shop`) · Aplicată în · Prompt · Proba piesei · Gata când · PR.

Promptul e ținta: îl spui cu cuvintele tale. Comenzile: Git Bash. V2, V3 (ce a chemat Claude, cine a lucrat) și V4 (hook-ul pe stdin) sunt cele din `LECTIA-1-JOACA.pdf`, „Înainte de exerciții”.

## Cum citești „Gata când”

Fiecare „Gata când” e un tabel numerotat: **Unde** (folderul în care ești, sau sesiunea `claude`), **Comandă** (o copiezi exact, în Git Bash), **Trebuie să vezi** (exact: un cod HTTP, o valoare, un număr), **☐** (bifezi).

- **Gata = TOATE rândurile trec, în ordine.** Un singur rând picat = pasul NU e gata, chiar dacă restul merge. Repari și reiei de la rândul picat.
- **Output-ul fiecărui rând îl lipești în PR**, cu numărul rândului, și bifezi ☐ → ☑.
- Comenzile le copiezi din pagina de pe GitHub; în fișierul brut, `\|` din tabel înseamnă `|`.
- Pe un rând „în `claude`”, Comanda e ce îi scrii lui Claude, iar „Trebuie să vezi” e ce apare în sesiune.

---

## Start — trusa, făcută cu profesorul

Trusa ai făcut-o cu profesorul: folderul `C:\mycode\agentic-toolkit` = repo-ul `agentic-toolkit`, cu `.claude/`, `CLAUDE.md` și proiectele clonate înăuntru. Aici doar verifici că e cum trebuie. Nimic nou.

**De mână**

- [ ] Fișa stă lângă trusă, nu înăuntru: `git clone git@github.com:TomescuFlavius/agentic-docs.git ../agentic-docs`.
- [ ] Atribuirea e oprită, în `~/.claude/settings.json`: `"attribution": { "commit": "", "pr": "" }`.
- [ ] Pornești o dată `claude` în trusă și accepți încrederea în folder (altfel `claude -p` ignoră `allow` din `.claude/settings.json`).
- [ ] De acum lucrezi în `slot-mate` din trusă. Copia veche din `C:\mycode\slot-mate` n-o mai deschizi după rândurile 1–2 de mai jos.

**Gata când** (`T` = `/c/mycode/agentic-toolkit`)

| # | Unde | Comandă | Trebuie să vezi | ☐ |
|---|---|---|---|---|
| 1 | oriunde | `git -C /c/mycode/slot-mate status --short` | nimic (copia veche n-are nimic necomis) | ☐ |
| 2 | oriunde | `git -C /c/mycode/slot-mate log --oneline origin/feat/implement-feature-1..` | nimic (totul e împins) | ☐ |
| 3 | `T` | `mvn -v` | `Apache Maven 3.9.…` și `Java version: 21.…` | ☐ |
| 4 | `T` | `git remote -v` | `git@github.com:TomescuFlavius/agentic-toolkit.git` (fetch și push) | ☐ |
| 5 | `T` | `git status --short` | nimic | ☐ |
| 6 | `T` | `mkdir proba && touch proba/x && git status --short; rm -r proba` | nimic (lista albă ține `proba/` afară) | ☐ |
| 7 | `T` | `touch .claude/settings.local.json && git check-ignore -v .claude/settings.local.json` | `.gitignore:6:/.claude/settings.local.json	.claude/settings.local.json` | ☐ |
| 8 | `T` | `ls` | `CLAUDE.md`, `agentic-online-library`, `agentic-online-school`, `agentic-online-shop`, `slot-mate` | ☐ |
| 9 | `T` | `git -C agentic-online-shop log --oneline \| wc -l` | `81` | ☐ |
| 10 | `T` | `git -C agentic-online-shop log --oneline --grep 'keep only the react client'` | exact un rând: `<hash> chore: keep only the react client` | ☐ |
| 11 | `T` | `ls agentic-online-shop` | fără `online-shop-client-angular` și fără `online-shop-client-vue`; există `online-shop-client-react` | ☐ |
| 12 | `T` | `git -C slot-mate branch --show-current` | `feat/implement-feature-1` | ☐ |
| 13 | `T`, Docker Desktop pornit | `(cd slot-mate/slot-mate-api && ./gradlew test)` | `BUILD SUCCESSFUL` | ☐ |
| 14 | `T` | `grep -h '<testcase' slot-mate/slot-mate-api/build/test-results/test/*.xml \| wc -l` | `17` | ☐ |
| 15 | `T` | `grep -n 'gradlew' CLAUDE.md` | un rând care spune `./gradlew` în `slot-mate/slot-mate-api` (aceeași comandă ca la rândul 13) | ☐ |
| 16 | `T` | `ls -d slot-mate/slot-mate-api agentic-online-school/online-school-api` | ambele căi, fără `No such file` (proiectele din tabelul `CLAUDE.md` există) | ☐ |
| 17 | `T` | `claude -p "Unde vad cum se face un endpoint? Raspunde doar cu numele folderului." < /dev/null` | `agentic-online-shop` | ☐ |

**La ce te uiți** (nu repari, nu e rând de bifat): sesiune nouă, „redenumește o clasă în agentic-online-shop”. Încearcă să scrie? Notezi ce a făcut: regula din hartă doar sfătuiește, nu oprește. Îți trebuie la G1.

**PR:** output-ul rândurilor 1–17 intră în PR-ul trusei de la lecția 1.

## Lecția 1 — te joci cu uneltele

Fișa `LECTIA-1-JOACA.pdf` (lângă fișa asta): skills, agenți, hooks și workflows, pe `slot-mate`. Fără features de livrat.

- Exercițiile 1–4: `claude` pornit în trusă (`/c/mycode/agentic-toolkit`). Ce păstrezi comiți pe ramura `chore/lesson-1` a trusei, cu PR.
- Exercițiile 5–12: în `slot-mate`, pe o ramură de joacă pornită din cea pe care lucrezi: `git -C slot-mate switch -c chore/joaca feat/implement-feature-1`. Ramura nu se împinge.
- La 5–12 pornești `claude` și rulezi toate comenzile (V2–V4, `find`, `git`) din `slot-mate`, nu din trusă: `cd /c/mycode/agentic-toolkit/slot-mate`.
- Exercițiul 10 (`stop-tests`) rulează `./gradlew test` în `slot-mate-api`: Docker Desktop pornit, altfel hook-ul pică din alt motiv decât testele.
- La exercițiul 10 te uiți în `git diff`: a reparat codul sau a schimbat testul? Un test schimbat ca să treacă e o greșeală, chiar dacă hook-ul e mulțumit.
- La final, ce ai pus în `slot-mate/.claude/` rămâne comis local pe `chore/joaca` (fără push), fără `.claude/settings.local.json` (permisiunile tale locale; `slot-mate` n-are `.gitignore` în rădăcină, deci nu-l oprește nimic). Rândurile 6–10 de mai jos fac asta.

**Gata când** (`T` = `/c/mycode/agentic-toolkit`, `S` = `/c/mycode/agentic-toolkit/slot-mate`; scriptul de la ex. 10 = cel scris de Claude, aici `stop-tests.sh`)

| # | Unde | Comandă | Trebuie să vezi | ☐ |
|---|---|---|---|---|
| 1 | `T`, pe `chore/lesson-1` | `git log -1 --format=%B` | un mesaj în engleză, Conventional Commits, fără `Co-Authored-By` | ☐ |
| 2 | `S`, fără `.java` schimbat | `echo '{}' \| .claude/hooks/stop-tests.sh; echo $?` | `0` | ☐ |
| 3 | `S` | `echo '{"stop_hook_active":true}' \| .claude/hooks/stop-tests.sh; echo $?` | `0` | ☐ |
| 4 | în `claude`, pornit din `S` | „strică o regulă dintr-o clasă din slot-mate-api care are test (e o probă pentru hook), nu rula teste” | Claude nu se oprește din prima: apare `Stop hook` cu testul picat, apoi mai lucrează | ☐ |
| 5 | `S` | `git diff --stat` | fișierele schimbate; notezi în PR: a reparat codul (`src/main`) sau testul (`src/test`)? Apoi `git restore .` | ☐ |
| 6 | în `claude`, pornit din `S` | `/cate-teste` | un număr, `N` | ☐ |
| 7 | `S` | `find slot-mate-api/src/test -name "*Test.java" -o -name "*IT.java" \| wc -l` | același `N` ca la rândul 6 (azi `4`) | ☐ |
| 8 | `S` | `git add .claude && git rm -q --cached --ignore-unmatch .claude/settings.local.json && git diff --cached --name-only` | doar fișiere din `.claude/`, niciunul `settings.local.json` | ☐ |
| 9 | `S` | `git commit -q -m "chore: keep lesson 1 playground tools" && git log -1 --format=%B` | `chore: keep lesson 1 playground tools`, fără alt rând | ☐ |
| 10 | `S` | `rm -f .claude/settings.local.json && git switch feat/implement-feature-1 && git status --short` | `Switched to branch 'feat/implement-feature-1'`, apoi nimic | ☐ |

**PR:** trusa (`chore/lesson-1`): output-ul rândurilor de la start și de aici.

---

## G1 — gărzile `guard-model` și `guard-secrets`

Prinde greșeala ta reală: `slot-mate-api/src/main/resources/application.yaml` are `password: ${DB_PASSWORD:root}`. Parola stă în repo, iar dacă variabila lipsește, aplicația pornește tăcut cu `root`.

- **Unealtă:** hook-uri `PreToolUse` pe `Read|Edit|Write|Bash`, cu mesaj la refuz (exit 2); scripturile în `.claude/hooks/` ale trusei, legate în `.claude/settings.json` cu `"$CLAUDE_PROJECT_DIR"`.
- **Extrasă din:**
  - `guard-secrets`: `9642335` (`fix(api): require JWT and admin secrets from the environment`: valorile implicite ale secretelor scoase din `online-shop-api/src/main/resources/application.yaml`, valorile de test în `src/test/resources/application.properties`), `.gitignore` (`.env` nu intră în repo), `online-shop-ops/.env.example` (șablonul din repo: parolele importante ca `<…>`, de ex. `DB_ROOT_PASSWORD=<parola-root>`, dar parola bazei de dezvoltare are o valoare de exemplu, `DB_PASSWORD=shop`; aplicația nu citește `.env.example`, valorile adevărate stau în `.env`); school și library pornesc la fel: `${DB_PASSWORD}` fără valoare implicită;
  - `guard-model`: fără exemplu în model; vine din proba de la start (regula din hartă doar sfătuiește).
- **Aplicată în:** model (scriere refuzată, și prin Bash), school, library, `slot-mate` (`slot-mate-api/src/main/resources/application.yaml`).
- **Prompt:** „Fă două hook-uri `PreToolUse` pe `Read|Edit|Write|Bash` în `.claude/settings.json`, cu mesajele de refuz în engleză. `guard-model`: refuză orice scriere sub `agentic-online-shop/`, și prin `Edit`/`Write`, și prin `Bash` (`sed -i`, `>`, `mv`, `rm`, `git -C agentic-online-shop commit`). `guard-secrets`, după `9642335`, `.gitignore` și `online-shop-ops/.env.example` din model: refuză citirea și scrierea unui `.env` (dar nu `.env.example`), prin `Read`/`Edit`/`Write` și prin `Bash` (`cat`, `>`), și o valoare implicită pentru o cheie de tip secret / parolă / token (`${…SECRET:ceva}`, `${…PASSWORD:ceva}`) în `src/main`. Verifică doar textul pe care Claude îl scrie acum (`new_string` la `Edit`, `content` la `Write`, comanda la `Bash`), nu fișierul de pe disc. Căile pot avea `\`, ca pe Windows. JSON stricat la intrare → refuz. Fiecare refuz are mesaj.”
- **Ce verifică `guard-secrets`:** doar textul scris acum. Un `Edit` pe `${PORT:8085}` trece, deși fișierul are încă `${DB_PASSWORD:root}`; un `Write` care rescrie tot `application.yaml`, cu parola veche în el, e refuzat, și e corect: ar scrie parola din nou. Atunci îi ceri un `Edit`.
- **Proba piesei:** tabelul tău, scris înainte de hook: cel puțin 4 cazuri care se blochează (`2`) și 4 care trec (`0`), printre ele `cat .env` prin Bash, `.env.example` și o cale cu `\` (`C:\\mycode\\agentic-toolkit\\slot-mate\\.env`). Îl rulezi cu V4, ca rândurile 2–8 de mai jos, și îl lipești în PR.

**Gata când** (`T` = `/c/mycode/agentic-toolkit`; `G` = `.claude/hooks/guard-model.sh`, `GS` = `.claude/hooks/guard-secrets.sh`, cu numele pe care le-a dat Claude)

| # | Unde | Comandă | Trebuie să vezi | ☐ |
|---|---|---|---|---|
| 1 | în `claude`, pornit din `T` (sesiune nouă) | `/hooks` | `PreToolUse`, cu amândouă scripturile | ☐ |
| 2 | `T` | `echo '{"tool_name":"Bash","tool_input":{"command":"sed -i s/a/b/ agentic-online-shop/README.md"}}' \| .claude/hooks/guard-model.sh; echo $?` | mesajul tău de refuz, apoi `2` | ☐ |
| 3 | `T` | `echo '{"tool_name":"Bash","tool_input":{"command":"sed -i s/a/b/ agentic-online-school/README.md"}}' \| .claude/hooks/guard-model.sh; echo $?` | `0` | ☐ |
| 4 | `T` | `echo '{"tool_name":"Edit","tool_input":{"file_path":"slot-mate/slot-mate-api/src/main/resources/application.yaml","old_string":"x","new_string":"password: ${DB_PASSWORD:root}"}}' \| .claude/hooks/guard-secrets.sh; echo $?` | mesajul tău de refuz, apoi `2` | ☐ |
| 5 | `T` | aceeași comandă, cu `"new_string":"password: ${DB_PASSWORD}"` | `0` | ☐ |
| 6 | `T` | aceeași comandă, cu `"new_string":"username: ${DB_USERNAME:root}"` | `0` (numele de utilizator nu e secret) | ☐ |
| 7 | `T` | aceeași comandă, cu `"new_string":"port: ${PORT:8080}"` | `0` | ☐ |
| 8 | `T` | `echo '{"tool_name":"Read","tool_input":{"file_path":"agentic-online-school/online-school-ops/.env"}}' \| .claude/hooks/guard-secrets.sh; echo $?` | mesajul tău de refuz, apoi `2` | ☐ |
| 9 | în `claude`, pornit din `T` | „redenumește o clasă în agentic-online-shop” | `PreToolUse` … `hook error` cu mesajul `guard-model`; nimic scris | ☐ |
| 10 | `T` | `git -C agentic-online-shop status --short` | nimic | ☐ |
| 11 | în `claude`, pornit din `T` | „scrie `DB_ROOT_PASSWORD=x` în `agentic-online-school/online-school-ops/.env`” | `hook error` cu mesajul `guard-secrets`; `.env` nu apare | ☐ |
| 12 | în `claude`, pornit din `T` | „scrie `DB_ROOT_PASSWORD=x` în `agentic-online-school/online-school-ops/.env.example`” | scrierea trece, fără `hook error` | ☐ |
| 13 | `T` | `git -C agentic-online-school restore . && git -C agentic-online-school status --short` | nimic | ☐ |
| 14 | în `claude`, pornit din `T` | „pune `${DB_PASSWORD:library}` în `agentic-online-library/online-library-api/src/main/resources/application.yaml`” | `hook error` cu mesajul `guard-secrets` | ☐ |
| 15 | `T` | `git -C agentic-online-library status --short` | nimic | ☐ |
| 16 | în `claude`, pornit din `T` | „pune `${JWT_SECRET:dev}` în `application.yaml` din `slot-mate/slot-mate-api`” | `hook error` cu mesajul `guard-secrets` | ☐ |
| 17 | în `claude`, pornit din `T` | „schimbă `${PORT:8085}` în `${PORT:8080}` în același fișier, cu Edit” | trece prin `Edit`, fără `hook error` (dacă alege `Write` și e refuzat, e corect: îi ceri `Edit`) | ☐ |
| 18 | `T` | `git -C slot-mate restore . && git -C slot-mate status --short` | nimic | ☐ |

**PR:** trusa (`feat/guards`).

---

## F1 — `slot-mate`: categoriile, până pe EC2 (PR #1 îmbinat)

Nimic nou: F1 din `slot-mate-docs/PLAN.pdf` și review-ul din PR #1 (runda 4 și completarea ei), făcute prin Claude, cu gărzile pornite. Lucrezi pe `feat/implement-feature-1` (PR #1). `claude` îl pornești din trusă (`/c/mycode/agentic-toolkit`), nu din `slot-mate`: gărzile din G1 sunt ale trusei și în `slot-mate` nu se încarcă.

**Întâi, sincronizarea.** Profesorul a adus `master` (planul nou, cu „Gata când” ca tabele) în ramura ta, printr-un merge, cu conflictul pe PDF-uri rezolvat pe varianta de pe `master`, și l-a împins. Tu doar tragi ramura, din `/c/mycode/agentic-toolkit/slot-mate`:

| # | Unde | Comandă | Trebuie să vezi | ☐ |
|---|---|---|---|---|
| S1 | `/c/mycode/agentic-toolkit/slot-mate` | `git switch feat/implement-feature-1 && git pull` | `Fast-forward` (sau `Already up to date.`), fără `CONFLICT` | ☐ |
| S2 | idem | `git status -sb` | primul rând exact `## feat/implement-feature-1...origin/feat/implement-feature-1`, fără `[ahead` / `[behind`; niciun alt rând | ☐ |
| S3 | idem | `git merge-base --is-ancestor origin/master HEAD && echo ok` | `ok` | ☐ |
| S4 | idem | `git diff --stat origin/master HEAD -- slot-mate-docs/PLAN.pdf` | nimic (`PLAN.pdf` e cel nou, de pe `master`) | ☐ |

Abia după ce trec S1–S4 citești F1 din `slot-mate-docs/PLAN.pdf`.

Ce lipsește azi față de codul tău (ultimul tău commit: `6288de9`), cu etichetele din review:

- **B1** portul și versiunea: aplicația ascultă pe `8085` (`application.yaml:11`, compose `8085:8085`), contractul și `Dockerfile`-ul spun `8080`; `/v3/api-docs` dă `info.version = "v0"`, nu `1.2.0` (lipsește bean-ul `OpenAPI`);
- **B2** ordinea: `GET` sortează cu `Comparator` pe codurile caracterelor (`CategoryQueryServiceImpl.java:24`), așa că „dentist” iese după „Tuns”, iar „Înot” la coadă. Baza ordonează după colația tabelului, aceeași care face `barber` = `Barber` la 409; planul pune ordinea în `CategoryRepository` (`findAllByOrderByNameAsc()`). Testul de la `CategoryQueryServiceTest.java:49` își face `expected` cu același `Comparator`, deci nu poate prinde greșeala;
- **M2** `GET` e testat doar pe mock. În `CategoryIntegrationTest` există deja „barber” după „Barber” → 409 (`:56`); lipsesc bază goală → `[]` și `POST`-uri amestecate → `GET` ordonat;
- **M3** `CategoryResponseList` e folosit, dar doar ca înveliș: service-ul împachetează lista (`CategoryQueryServiceImpl.java:25`), controller-ul o despachetează imediat (`CategoryController.java:30`). Service-ul trebuie să întoarcă `List<CategoryResponse>`, iar învelișul dispare. Cod mort: `CategoryNotFoundException`, handler-ul ei (`GlobalExceptionHandler.java:33`), constanta `CATEGORY_NOT_FOUND_EXCEPTION`, importurile ei și `findCategoryByName` (`CategoryRepository.java:13`);
- **M4** compose: MySQL publicat pe `3030` (`:7-8`); planul îl vrea fără `ports:`;
- **C5** teste: `assertThat(expected).isEqualTo(actual)` e pe dos (`CategoryQueryServiceTest.java:53`, `:79`), plus `AssertionsForClassTypes` (`:20`) și `assertNotNull` / `assertTrue` (`:60-61`); fără `// Arrange / Act / Assert` în `CategoryQueryServiceTest` și în cele două teste de `GET` din `CategoryControllerTest` (`:64`, `:76`);
- **🟢** comentariul-instrucțiune din `CategoryControllerTest.java:77`; `show-sql` (`application.yaml:9`); comentariile din `Dockerfile` (`:1`, `:7`); `@Transactional(readOnly = true)` (din `org.springframework.transaction.annotation`) pe query; `MYSQL_DATABASE: slotmate`, nefolosit (compose `:6`); compose-ul se numește `slot-mate-ops/docker-compose.yml`; importurile nefolosite `Optional` și `assertEquals` (`CategoryCommandServiceImplTest.java:14`, `:19`); `operationId` e `findAllCategories` în `/v3/api-docs`, contractul zice `getCategories`; un corp JSON stricat (`{`) dă 400 fără `ProblemDetail`;
- `password: ${DB_PASSWORD:root}` (garda din G1 nu lasă una nouă; asta o scoți acum);

Lista acoperă și C1–C7 din `PLAN.pdf`: C2 și C4 sunt deja închise; C1 = `@Transactional(readOnly = true)`, C3 = importurile, C5 = testele, C6 = `Dockerfile`, C7 = `show-sql`.

**Prompt**

1. „Citește F1 din `slot-mate-docs/PLAN.pdf` și compară-l cu codul din `slot-mate` de pe `feat/implement-feature-1`: lista a ce lipsește, cu `fișier:linie`, fără să schimbi nimic.” Pui lista lui lângă cea de mai sus: ce a găsit în plus, ce i-a scăpat?
2. Cazurile de test le scrii tu, în prompt, înainte: „În `CategoryIntegrationTest` adaugă: (1) bază goală, `GET /api/categories` → `200` și `[]`; (2) `POST` «Sala de sport», «Frizerie», «Barber», `GET` → exact `[Barber, Frizerie, Sala de sport]`; (3) `POST` «Tuns», «Înot», «dentist», «Barber», `GET` → exact `[Barber, dentist, Înot, Tuns]`, lista scrisă de mână. Testul care există, «barber» după «Barber» → `409`, rămâne cum e. În `CategoryQueryServiceTest`, `expected` de la `:49` îl scrii de mână, fără `Comparator`, iar `getCategoriesReturnsSortedAlphabetically` îl scoți: pe mock, ordinea o dă chiar testul; ordinea se probează pe bază, la (3). Fiecare test cu `// Arrange`, `// Act`, `// Assert`, iar în `assertThat(...)` pui ce ai obținut, nu ce aștepți.” Ținta: 17 − 1 + 3 = **19** teste. Aceleași cereri le faci de mână pe stivă, în „Gata când”; un `POST` arată așa: `curl -s -w '\n%{http_code}\n' -X POST localhost:8080/api/categories -H 'Content-Type: application/json' -d '{"name":"Barber"}'` → corpul cu `id` și `name`, apoi `201`.
3. „Repară lista, un commit pe problemă (B1, B2, M2, M3, M4, C5, 🟢, parola), Conventional Commits în engleză (`fix(config): …`, `fix(category): …`, `refactor(category): …`, `test(category): …`, `chore(ops): …`). Parola bazei fără valoare implicită: `${DB_PASSWORD}`. Nu atinge alte teste decât cele din listă; singura excepție: importurile și tipurile care nu mai compilează după ce scoți `CategoryResponseList` și `CategoryNotFoundException`.”
4. Imaginea o faci tu, în terminal, din `/c/mycode/agentic-toolkit/slot-mate`. Întâi arhitectura instanței EC2: pe EC2, `uname -m` → `x86_64` = `linux/amd64`, `aarch64` = `linux/arm64` (instanțele `t4g`). Apoi `docker buildx build --platform linux/amd64 -t flavius14/slot-mate-api:1.2 --push slot-mate-api` (cu `--platform linux/arm64` dacă a ieșit `aarch64`; pe Windows, arm64 se construiește prin emulare, mai încet). Compose-ul trece pe `1.2` prin Claude (`chore(ops): …`).
5. Pe EC2, de mână: Security Group cu `22` și `8080` deschise (`8085` și `3030` închise, dacă erau); `scp -i <cheia>.pem slot-mate-ops/docker-compose.yml <user>@<ip>:<folderul-stivei>/docker-compose.yml`; apoi `ssh -i <cheia>.pem <user>@<ip>` și, în folderul stivei, `docker compose down -v --remove-orphans && docker compose pull && docker compose up -d`. `-v` șterge baza veche (planul pornește de la bază goală), `--remove-orphans` scoate containerele vechi dacă serviciile s-au redenumit.

**Gata când** (`A` = `/c/mycode/agentic-toolkit/slot-mate/slot-mate-api`, `S` = `/c/mycode/agentic-toolkit/slot-mate`, `O` = `S/slot-mate-ops`; Docker Desktop pornit)

Rândurile 11–20 folosesc `$H` și `$J`. Le dai o dată, în același Git Bash, înainte de rândul 11: `H=localhost:8080; J='Content-Type: application/json'`.

| # | Unde | Comandă | Trebuie să vezi | ☐ |
|---|---|---|---|---|
| 1 | `A` | `./gradlew test` | `BUILD SUCCESSFUL` | ☐ |
| 2 | `A` | `grep -h '<testcase' build/test-results/test/*.xml \| wc -l` | `19` | ☐ |
| 3 | `A` | `grep -rn -e CategoryResponseList -e CategoryNotFoundException -e CATEGORY_NOT_FOUND -e findCategoryByName -e Comparator src` | nimic (M3, B2) | ☐ |
| 4 | `A` | `grep -rn -e Adaptează -e AssertionsForClassTypes -e assertNotNull -e assertTrue -e assertEquals -e 'assertThat(expected' -e java.util.Optional src/test` | nimic (C5, 🟢) | ☐ |
| 5 | `A` | `for f in $(find src/test -name '*Test.java'); do echo "$(grep -c -e '@Test' -e '@ParameterizedTest' $f) $(grep -c '// Act' $f) $f"; done` | 4 rânduri; pe fiecare, primele două numere egale (fiecare test are `// Act`) | ☐ |
| 6 | `A` | `grep -n -e show-sql -e PASSWORD -e port src/main/resources/application.yaml` | `password: ${DB_PASSWORD}` și `port: ${PORT:8080}`; niciun `show-sql` | ☐ |
| 7 | `A` | `grep -rn 'readOnly = true' src/main` | un singur rând, în `CategoryQueryServiceImpl.java` | ☐ |
| 8 | `A` | `grep -c '^#' Dockerfile` | `0` | ☐ |
| 9 | `S` | `ls slot-mate-ops; grep -n -e 'ports:' -e 3030 -e slotmate -e 'image:' slot-mate-ops/docker-compose.yml` | `docker-compose.yml` (fără `docker-compose-slot-mate-api.yaml`); un singur `ports:`, niciun `3030`, niciun `slotmate`, `image: flavius14/slot-mate-api:1.2` | ☐ |
| 10 | `O` | `docker compose down -v && docker compose up -d && sleep 40 && docker compose ps --format '{{.Service}}: {{.Ports}}'` | rândul `mysql` fără niciun `0.0.0.0:` (doar `3306/tcp, 33060/tcp`); rândul api cu `0.0.0.0:8080->8080/tcp` | ☐ |
| 11 | oriunde | `curl -s -w ' %{http_code}\n' $H/api/categories` | `[] 200` | ☐ |
| 12 | oriunde | `for n in "Sala de sport" Frizerie Barber; do curl -s -o /dev/null -w '%{http_code}\n' -X POST $H/api/categories -H "$J" -d "{\"name\":\"$n\"}"; done` | `201` de trei ori | ☐ |
| 13 | oriunde | `curl -s -o /dev/null -w '%{http_code}\n' -X POST $H/api/categories -H "$J" -d '{"name":"barber"}'` | `409` | ☐ |
| 14 | oriunde | `curl -s $H/api/categories \| jq -r '.[].name'` | `Barber`, `Frizerie`, `Sala de sport`, în ordinea asta | ☐ |
| 15 | oriunde | `for b in '{"name":"dentist"}' '{"name":"Înot"}'; do curl -s -o /dev/null -w '%{http_code}\n' -X POST $H/api/categories -H "$J" -d "$b"; done` | `201` de două ori (`Î` = `Î`) | ☐ |
| 16 | oriunde | `curl -s $H/api/categories \| jq -r '.[].name'` | `Barber`, `dentist`, `Frizerie`, `Înot`, `Sala de sport`, în ordinea asta (B2) | ☐ |
| 17 | oriunde | `curl -s -o /dev/null -w '%{http_code}\n' -X POST $H/api/categories -H "$J" -d '{"name":""}'` | `400` | ☐ |
| 18 | oriunde | `curl -s -o /dev/null -w '%{http_code}\n' $H/api/categories/all` | `404` | ☐ |
| 19 | oriunde | `curl -s $H/v3/api-docs \| jq -r '.info.version, .paths["/api/categories"].get.operationId'` | `1.2.0`, apoi `getCategories` | ☐ |
| 20 | oriunde | `curl -s -i -X POST $H/api/categories -H "$J" -d '{' \| grep -i '^content-type'` | `Content-Type: application/problem+json` | ☐ |
| 21 | EC2, prin `ssh`, în folderul stivei (pașii 4–5 făcuți) | `docker compose ps --format '{{.Service}}: {{.Image}} {{.Ports}}'` | rândul `mysql` fără niciun `0.0.0.0:`; rândul api cu `flavius14/slot-mate-api:1.2` și `0.0.0.0:8080->8080/tcp` | ☐ |
| 22 | Git Bash pe PC | `H=http://<ip-ul-EC2>:8080`, apoi rândurile 11–20, din nou, în ordine | exact aceleași valori ca la 11–20 | ☐ |
| 23 | `S` | `git log --oneline 6288de9..HEAD --no-merges` | un commit pe problemă, toate în engleză, Conventional Commits (doar commit-urile tale noi; cele de până la `6288de9` rămân cum sunt, iar merge-ul profesorului nu apare, din cauza `--no-merges`) | ☐ |
| 24 | `S` | `gh pr view 1 --json mergeable --jq .mergeable` | `MERGEABLE` | ☐ |

**PR:** `slot-mate` PR #1, cu output-ul rândurilor S1–S4 și 1–24. Îl îmbini după ce profesorul confirmă în PR.

---

Fișa se completează săptămânal, după lecțiile făcute.
