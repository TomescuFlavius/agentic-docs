# Pașii

Regulile și traseul sunt în `README.md`. Aici: start, lecția 1 și runda 5 din PR #1 închisă cu Claude: întâi permisiunile, apoi restul. Le faci în ordinea asta. F1 și F2 rămân pe aceeași ramură, `feat/implement-feature-1`; PR #1 se îmbină o singură dată, la final, după ce profesorul confirmă în PR.

- **Pas:** Prompt · Gata când · PR.

Promptul e ținta: îl spui cu cuvintele tale. Comenzile: Git Bash. V1–V4 (ce skill-uri vede Claude, ce a chemat, cine a lucrat, hook-ul pe stdin) sunt cele din `LECTIA-1-JOACA.pdf`, „Bucla, la fiecare exercițiu”. Pregătirea Postman (P1–P10) și utilizatorii (tabelul U) sunt cei din `slot-mate-docs/PLAN.pdf`, „Pregătirea în Postman”.

## Cum citești „Gata când”

Fiecare „Gata când” e un tabel numerotat: **Unde** (folderul în care ești, sesiunea `claude` sau Postman), **Comandă** (o copiezi exact, în Git Bash), **Trebuie să vezi** (exact: un cod HTTP, o valoare, un număr), **☐** (bifezi).

- **Gata = TOATE rândurile trec, în ordine.** Un singur rând picat = pasul NU e gata, chiar dacă restul merge. Repari și reiei de la rândul picat.
- **Output-ul fiecărui rând îl lipești** (în issue sau în PR, cum scrie la pas), cu numărul rândului, și bifezi ☐ → ☑.
- Comenzile le copiezi din pagina de pe GitHub; în fișierul brut, `\|` din tabel înseamnă `|`.
- Pe un rând „în `claude`”, Comanda e ce îi scrii lui Claude, iar „Trebuie să vezi” e ce apare în sesiune.
- Pe un rând „Postman”, Comanda e cererea: metoda, URL-ul, Auth (No Auth sau Bearer) și Body, ca în plan.

---

## Start — trusa ta, cu proiectele cursului în ea

Trusa e a ta: `C:\mycode\agentic-projects` = repo-ul `agentic-toolkit`, cu lista albă din `.gitignore` și auto-sync-ul din `scripts/sync.ps1` (hook-ul `Stop`). Lângă ea aduci fișa, iar înăuntru cele trei proiecte ale cursului. Nimic nou.

**De mână** (Git Bash)

- [ ] Fișa, în afara trusei: `git clone git@github.com:TomescuFlavius/agentic-docs.git /c/mycode/agentic-docs`.
- [ ] Trusa la zi: `git -C /c/mycode/agentic-projects pull` (aduce `lectii/LECTIA-1-JOACA.pdf`, pus de profesor pe 9 dec.).
- [ ] Proiectele cursului, în trusă: `cd /c/mycode/agentic-projects && for r in agentic-online-shop agentic-online-school agentic-online-library; do git clone git@github.com:TomescuFlavius/$r.git; done`.
- [ ] Dacă mai ai copia veche `C:\mycode\slot-mate`: `git -C /c/mycode/slot-mate status --short` și `git -C /c/mycode/slot-mate log --oneline origin/feat/implement-feature-1..` nu arată nimic. De acum lucrezi doar în `/c/mycode/agentic-projects/slot-mate`.
- [ ] Atribuirea e oprită, în `~/.claude/settings.json`: `"attribution": { "commit": "", "pr": "" }`.

**Gata când** (`T` = `/c/mycode/agentic-projects`)

| # | Unde | Comandă | Trebuie să vezi | ☐ |
|---|---|---|---|---|
| 1 | `T` | `git fetch -q && git status -sb` | un singur rând: `## main...origin/main`, fără `[ahead` / `[behind` | ☐ |
| 2 | `T` | `ls` | printre ele: `agentic-online-library`, `agentic-online-school`, `agentic-online-shop`, `lectii`, `slot-mate` | ☐ |
| 3 | `T` | `git status --short` | nimic (lista albă ține proiectele în afara trusei) | ☐ |
| 4 | `T` | `git -C agentic-online-shop log --oneline \| wc -l` | `81` | ☐ |
| 5 | `T` | `ls agentic-online-shop` | `online-shop-client-react` există; `online-shop-client-angular` nu | ☐ |
| 6 | `T` | `git -C slot-mate fetch -q && git -C slot-mate status -sb` | un singur rând: `## feat/implement-feature-1...origin/feat/implement-feature-1` | ☐ |
| 7 | `T` | `git -C slot-mate log -1 --format=%h` | `51a0940` | ☐ |
| 8 | oriunde | `docker info --format '{{.ServerVersion}}'` | o versiune, nu eroare | ☐ |
| 9 | oriunde | `jq --version` | `jq-1.…` | ☐ |
| 10 | oriunde | `mvn -v` | `Apache Maven 3.9.…` și `Java version: 21.…` (pentru school și library, la pașii următori) | ☐ |
| 11 | oriunde | `ls /c/mycode/agentic-docs` | `LECTIA-1-JOACA.pdf`, `PASI.md`, `README.md` | ☐ |

**Dovada:** output-ul rândurilor 1–11, în primul comentariu al issue-ului de la lecția 1.

---

## Lecția 1 — joaca, pe trusa ta

Fișa: `LECTIA-1-JOACA.pdf` (lângă fișa asta și în `T/lectii/`): 14 exerciții, pe trusa ta și pe `slot-mate`. Ex. 1 e făcut (skill-urile tale). Fără features de livrat.

- Exercițiile 2–4, 13 și prima parte din 14 le faci în trusă (`claude` pornit din `T`). Auto-sync-ul le urcă pe `main`: `git log origin/main` e dovada.
- Exercițiile 5–12 și proba de la 14 le faci în `slot-mate`, pe ramura de joacă `chore/joaca`, pornită din **`b462087`**, nu din `feat/implement-feature-1` cum scrie în fișă: la `51a0940` pică 14 din 20 de teste, iar hook-ul de la ex. 10 și proba de la ex. 14 n-ar mai arăta nimic. Din `T/slot-mate`: `git switch -c chore/joaca b462087`. Ramura nu se împinge.
- Docker Desktop pornit la ex. 10 și 14 (`./gradlew test` pornește MySQL în Testcontainers).
- Două exerciții te pregătesc pentru runda 5: ex. 10 (`stop-tests`: Claude nu se oprește cu testele roșii; la `51a0940` ai comis 14 teste roșii, B1) și ex. 14 (`slotmate-endpoint` nu mai copiază sortarea în Java; B3).
- Output-ul: un issue în trusă, `gh issue create -R TomescuFlavius/agentic-toolkit -t "Lectia 1 - joaca" -b "Start si lectia 1"`, apoi câte un comentariu pe exercițiu, cu tabelul lui bifat și output-ul lipit.

**Gata când** (`T` = `/c/mycode/agentic-projects`, `S` = `T/slot-mate`; pe lângă tabelele celor 14 exerciții din fișă)

| # | Unde | Comandă | Trebuie să vezi | ☐ |
|---|---|---|---|---|
| 1 | `T` | `ls .claude/skills` | printre ele `pr-status` (ex. 3) | ☐ |
| 2 | `T` | `grep -o -e 'gh pr merge' -e 'gh repo delete' -e 'git push --force' .claude/settings.json \| wc -l` | `3` (ex. 4) | ☐ |
| 3 | `T` | `ls scripts` | `guard-secrets.ps1`, `install.ps1`, `sync.ps1` (ex. 13) | ☐ |
| 4 | `T` | `git log --all -S'DB_PASSWORD:root' --oneline` | nimic: secretul de probă n-a ajuns în niciun commit (ex. 13) | ☐ |
| 5 | `T` | `grep -n -i -e repository -e CASE_INSENSITIVE -e 8085 .claude/skills/slotmate-endpoint/SKILL.md` | regula 7 cere ordonarea în `repository`; `CASE_INSENSITIVE` și `8085` apar doar în regula „nu copia” (ex. 14) | ☐ |
| 6 | `S` | `git merge-base --is-ancestor b462087 chore/joaca && echo ok` | `ok` | ☐ |
| 7 | `S` | `git log -1 --format=%s chore/joaca` | `chore: keep lesson 1 playground tools` | ☐ |
| 8 | `S` | `git ls-tree -r --name-only chore/joaca -- .claude` | `cititor.md` și `verificator-erori.md` în `agents/`; `guard-env.ps1`, `guard-push.ps1`, `stop-tests.ps1` în `hooks/`; `cate-teste.js` și `verifica-raspuns.js` în `workflows/`; `settings.json`; niciun `settings.local.json` | ☐ |
| 9 | `S` | `git branch --show-current && git status --short` | `feat/implement-feature-1`, apoi nimic | ☐ |
| 10 | GitHub | issue-ul „Lectia 1 - joaca” din `agentic-toolkit` | start (rândurile 1–11) + 14 comentarii, ex. 1–14, fiecare cu tabelul bifat; plus rândurile 1–9 de aici | ☐ |

**Dovada:** issue-ul (trusa urcă pe `main` prin auto-sync, iar `chore/joaca` rămâne locală, deci aici nu e PR).

---

## R5-1 — `slot-mate`: permisiunile, din tabelul planului (B4, B5, M6)

Runda 5 (PR #1, pe `51a0940`) a găsit: `GET /api/categories` fără token → `401` (B4); cu tokenul Anei (CLIENT), `POST /api/categories` → `201`, iar în token `permissions: []`; login-ul de admin → `401`, contul nu există (B5); `Permission` are 1 din cele 13 (M6). Cauza e una: tabelul „Cine ce poate” din `PLAN.pdf` (înainte de F1) și F2 „Permisiuni” n-au ajuns în cod. Pasul ăsta le aduce pe toate, verificate pe fiecare rol, nu doar pe cererile din review.

Nimic nou: Spring Security cu filtrul și JWT-ul tău, `@EnableMethodSecurity` (îl ai deja în `SecurityConfig`), Postman ca în plan. Lucrezi pe `feat/implement-feature-1`, cu `claude` pornit din `T/slot-mate`.

- **Tiparul prins:** repari doar ce ți se arată. Review-ul a numit două cereri; tabelul are 13 permisiuni pe 5 coloane (vizitator, CLIENT, PROVIDER, ADMIN, AGENT), plus rutele vizitatorului. Claude îl citește rând cu rând, iar tu îl verifici pe fiecare rol.

**Înainte de prompt, pe hârtie** (intră în PR; fără să te uiți la rândurile 11–13 de mai jos): din tabelul „Cine ce poate”, câte permisiuni are în token CLIENT, PROVIDER și ADMIN; din paragraful de sub tabel, rutele vizitatorului care există deja în `slot-mate-api`.

**Prompt**

1. „Citește din `slot-mate-docs/PLAN.pdf` tabelul «Cine ce poate» și paragrafele de sub el, apoi F2: «Model/repository», «Permisiuni», «Service» și «Intrare». Compară-le cu codul din `slot-mate-api`: un tabel cu fiecare rând din plan → ce e în cod, cu `fișier:linie` → la fel / diferă / lipsește. Separat: rutele publice din plan care există deja în cod, față de `SecurityConfig`. Nu schimba nimic.” Pui tabelul lui lângă hârtia ta: ce a găsit în plus, ce i-a scăpat? Ce i-a scăpat îi spui tu, în aceeași sesiune.
2. Cazurile de test le scrii tu, în prompt, înainte: „Un test de integrare cu login real, fără `@WithMockUser`: tokenul vine din register → login, iar al adminului din login-ul cu datele din proprietățile de test. Cazurile: `POST /api/categories` fără token → `401`; cu token de CLIENT → `403`; cu token de PROVIDER → `403`; cu token de ADMIN → `201`; `GET /api/categories` fără token → `200`; login de CLIENT → în token, `permissions` = exact cele 5 din coloana CLIENT. Fiecare test cu `// Arrange`, `// Act`, `// Assert`; în `assertThat(...)` pui ce ai obținut. Scrie-le întâi și arată-mi-le roșii, înainte de orice reparație.”
3. „Repară ce lipsește din tabelul de la 1, un commit pe problemă, Conventional Commits în engleză (`feat(security): …`, `fix(security): …`, `test(security): …`). Testele vechi de categorii nu le atingi: le repari la pasul următor (B1).”

**Pornești aplicația** pentru rândurile din Postman: MySQL-ul tău de dezvoltare din `slot-mate-api/docker-compose-local.yaml` (portul `6666`, cel din `DB_URL`-ul implicit) și aplicația din Gradle. Imaginea nouă o faci abia la pasul următor.

**Gata când** (`A` = `T/slot-mate/slot-mate-api`, `S` = `T/slot-mate`; Postman pe environment-ul `slot-mate local`, `{{base}}` = `http://localhost:8080`, P1–P10 din plan făcute; `adminEmail` / `adminPassword` = valorile cu care pornește aplicația)

| # | Unde | Comandă | Trebuie să vezi | ☐ |
|---|---|---|---|---|
| 1 | `A` | `grep -oE '\b[A-Z]+(_[A-Z]+)+\b' src/main/java/ro/mycode/app/security/Permission.java \| sort -u \| wc -l` | `13` (M6) | ☐ |
| 2 | `A` | `grep -rhoE "hasAuthority\(['\"][A-Z_]+" src/main \| grep -oE '[A-Z_]{3,}' \| sort -u \| while read p; do grep -qw "$p" src/main/java/ro/mycode/app/security/Permission.java && echo "ok $p" \|\| echo "LIPSA $p"; done` | cel puțin `ok CATEGORY_MANAGE`; niciun `LIPSA` (fiecare șir din `hasAuthority` există în enum) | ☐ |
| 3 | `A` | `grep -rnw AGENT src/main/java` | nimic (AGENT intră în F10, odată cu contul agentului) | ☐ |
| 4 | `A`, Docker pornit | `./gradlew test --tests '<clasa ta de la promptul 2>'` | `BUILD SUCCESSFUL` | ☐ |
| 5 | `A` | `grep -c '<testcase' build/test-results/test/TEST-*<clasa ta>.xml` | cel puțin `6` (cazurile tale de la promptul 2) | ☐ |
| 6 | `A` | `docker compose -f docker-compose-local.yaml down -v && docker compose -f docker-compose-local.yaml up -d --wait` | ultima linie: `Container …-mysql-1 Healthy` | ☐ |
| 7 | `A`, alt Git Bash | `./gradlew bootRun` | în log, `Started SlotMateApiApplication`; îl lași pornit | ☐ |
| 8 | Postman | `GET {{base}}/api/categories`, No Auth | `200 OK` (B4) | ☐ |
| 9 | Postman | `POST {{base}}/api/categories`, No Auth, `{"name":"Barber"}` | `401 Unauthorized`; Content-Type `application/problem+json` | ☐ |
| 10 | Postman | `POST {{base}}/api/auth/register`, No Auth, `{"email":"ana@example.com","password":"password123","fullName":"Ana Pop","role":"CLIENT"}`, apoi `{"email":"p1@example.com","password":"password123","fullName":"Paul Popa","role":"PROVIDER"}` | `201 Created` la amândouă | ☐ |
| 11 | Postman + jwt.io | login Ana (P6) → `tokenAna`, apoi P10 (tokenul e în câmpul pe care îl întoarce azi login-ul; numele lui îl repari la pasul următor, B6) | `permissions` are exact 5: `ASSISTANT_USE`, `BOOKING_CANCEL`, `BOOKING_CREATE`, `BOOKING_VIEW`, `NOTIFICATION_VIEW` | ☐ |
| 12 | Postman + jwt.io | login `p1@example.com` / `password123` → `tokenP1`, apoi P10 | `permissions` are exact 9 (coloana PROVIDER); fără `CATEGORY_MANAGE`, fără `BOOKING_CREATE` | ☐ |
| 13 | Postman + jwt.io | login `{{adminEmail}}` / `{{adminPassword}}` → `tokenAdmin`, apoi P10 | `200 OK`; `permissions` are exact 3, printre ele `CATEGORY_MANAGE` (B5) | ☐ |
| 14 | Postman | `POST {{base}}/api/categories`, Bearer `{{tokenAna}}`, `{"name":"Barber"}` | `403 Forbidden`; Content-Type `application/problem+json` (B5) | ☐ |
| 15 | Postman | aceeași cerere, Bearer `{{tokenP1}}` | `403 Forbidden` | ☐ |
| 16 | Postman | aceeași cerere, Bearer `{{tokenAdmin}}` | `201 Created` | ☐ |
| 17 | Postman | `GET {{base}}/api/categories`, No Auth | `200 OK`; `Barber` e în listă | ☐ |
| 18 | `A`, după Ctrl+C și încă un `./gradlew bootRun` | `docker compose -f docker-compose-local.yaml exec -T mysql mysql -uroot -proot -N -e "select count(*) from slot_mate_api_db.users where role='ADMIN'"` | `1` (plus avertismentul despre parolă): adminul nu se dublează la a doua pornire | ☐ |
| 19 | `S` | `git log --oneline 51a0940..HEAD --no-merges` | un commit pe problemă, toate în engleză, Conventional Commits | ☐ |
| 20 | `S` | `git push && git status -sb` | un singur rând: `## feat/implement-feature-1...origin/feat/implement-feature-1` | ☐ |

**PR:** `slot-mate` PR #1, un comentariu „R5-1 permisiuni”: hârtia ta, tabelul lui Claude de la promptul 1 și output-ul rândurilor 1–20, cu numărul lor.

---

## R5-2 — `slot-mate`: runda 5 închisă, F1 + F2 până pe EC2

Ce a rămas din runda 5: B1 (`./gradlew clean test` 6/20), B2 (pe `8080` nu răspunde nimic, imaginea veche în compose, `v0`), B3 (categoriile cu diacritice la coadă), B6 (`accesToken`; register nu întoarce `UserResponse`), M1 (testele lipsă), M2–M5 și 🟢. Lucrezi prin Claude, cu uneltele tale din trusă: `slotmate-tests` și `slotmate-endpoint` (reparat la ex. 14); la final `reviewer` citește, iar tu verifici.

- **Tiparul prins:** legăturile de configurare. Runda 5 a pornit compose-ul tău și a dat de imaginea `1.1`, construită înainte de schimbare; testele verzi nu arată asta. „Gata când” cere stiva pornită din imaginea nouă, local și pe EC2.

**Prompt**

1. „Citește runda 5 din PR #1 (`gh pr view 1 -R TomescuFlavius/slot-mate --comments` și comentariile pe linii, `gh api repos/TomescuFlavius/slot-mate/pulls/1/comments`) și F1 + F2 din `slot-mate-docs/PLAN.pdf`. Listă cu ce a rămas deschis, cu `fișier:linie`, fără ce ai reparat la R5-1. Nu schimba nimic.” O compari cu lista de mai sus: lipsește ceva?
2. În trusă, înainte de teste: `slotmate-tests` cere `@WebMvcTest` pentru controller, iar F2 din plan („Testele vechi, în același commit cu securitatea”) cere altceva pentru `CategoryControllerTest`. Îi ceri lui Claude să repare regula din skill după plan, ca la ex. 14; apoi, sesiune nouă în `slot-mate`, V2 cu o cerere de teste → `Skill slotmate-tests`.
3. Cazurile de test le scrii tu, în prompt, înainte: „În `CategoryIntegrationTest`, fiecare `POST` cu tokenul de admin; bază goală, `GET /api/categories` → `200` și `[]`; `POST` «Sala de sport», «Frizerie», «Barber», «închirieri», apoi `GET` → exact `[Barber, Frizerie, închirieri, Sala de sport]`, lista scrisă de mână. `CategoryControllerTest`: aceleași cazuri ca azi, cum cere F2. `AuthService` cu Mockito: email existent → `409`, parolă greșită → `401`, parola salvată e hash-ul. Fiecare test cu `// Arrange`, `// Act`, `// Assert` și `assertThat(actual)`.” Câte teste trebuie să iasă în total calculezi tu acum și scrii numărul în PR.
4. „Repară lista de la 1, un commit pe problemă (B1, B2, B3, B6, M1–M5, 🟢), Conventional Commits în engleză. Nu schimba un test ca să treacă: dacă un test vechi pică, îmi spui de ce.”
5. Sesiune nouă: „Folosește agentul reviewer pe `git diff 51a0940..HEAD`, față de F1 și F2 din `slot-mate-docs/PLAN.pdf`.” Fiecare problemă numită o verifici cu `sed -n '<linia>p' <fișier>`; cele reale merg înapoi la promptul 4.
6. Imaginea și compose-ul, după F1 „Livrare” și F2 „Livrare” din plan: compose-ul devine `slot-mate-ops/docker-compose.yml`, serviciul `api`, imaginea `flavius14/slot-mate-api:1.2`, MySQL fără `ports:`, iar `JWT_SECRET`, `ADMIN_EMAIL`, `ADMIN_PASSWORD` în `environment:`. Imaginea o construiești tu: local `docker build`, pentru EC2 `docker buildx build --platform <arhitectura instanței> … --push` (rândurile 10 și 13).

**Gata când** (`A` = `T/slot-mate/slot-mate-api`, `S` = `T/slot-mate`, `O` = `S/slot-mate-ops`; Docker Desktop pornit)

| # | Unde | Comandă | Trebuie să vezi | ☐ |
|---|---|---|---|---|
| 1 | `A` | `./gradlew clean test` | `BUILD SUCCESSFUL` (B1) | ☐ |
| 2 | `A` | `grep -h '<testcase' build/test-results/test/*.xml \| wc -l` | exact numărul calculat de tine la promptul 3 | ☐ |
| 3 | `A` | `grep -L 'adminToken' src/test/java/ro/mycode/app/category/CategoryIntegrationTest.java src/test/java/ro/mycode/app/category/controller/CategoryControllerTest.java; grep -rl WithMockUser src/test` | nimic (F2 L2) | ☐ |
| 4 | `A` | `grep -rn -e CategoryResponseList -e CategoryNotFoundException -e findCategoryByName -e Comparator -e CASE_INSENSITIVE -e InvalidRegistrationRoleException src` | nimic (B3, M4) | ☐ |
| 5 | `A` | `grep -rn -e 'assertThat(expected' -e AssertionsForClassTypes -e assertNotNull -e assertTrue -e jakarta.transaction -e show-sql -e accesToken src` | nimic (M2, B6, 🟢) | ☐ |
| 6 | `A` | `for f in $(find src/test -name '*Test.java'); do echo "$(grep -c -e '@Test' -e '@ParameterizedTest' $f) $(grep -c '// Act' $f) $f"; done` | pe fiecare rând, primele două numere egale | ☐ |
| 7 | `S` | `ls slot-mate-ops; grep -n -e 'ports:' -e 3030 -e 'image:' -e '^  [a-z]*:$' slot-mate-ops/docker-compose.yml` | doar `docker-compose.yml` (fără `docker-compose-slot-mate-api.yaml`); serviciile `mysql:` și `api:`; un singur `ports:`, niciun `3030`; două `image:`, `mysql:8.4` și `flavius14/slot-mate-api:1.2` | ☐ |
| 8 | `S` | `grep -n -e JWT_SECRET -e ADMIN_EMAIL -e ADMIN_PASSWORD slot-mate-ops/docker-compose.yml` | trei rânduri, în `environment:` al lui `api` (M5) | ☐ |
| 9 | `A` | `docker compose -f docker-compose-local.yaml down` (MySQL-ul de la R5-1 oprit) | `Container …-mysql-1 Removed` | ☐ |
| 10 | `S` | `docker build -t flavius14/slot-mate-api:1.2 slot-mate-api` | la final, `naming to docker.io/flavius14/slot-mate-api:1.2` | ☐ |
| 11 | `O` + Postman | `PLAN.pdf`, F1, „Gata când, local”, L2–L11, cu o singură schimbare: la L5, L6, L7, L9, `POST`-ul are Bearer `{{tokenAdmin}}` (tokenul îl iei după L4, cu F2 L15 ①) | fiecare rând exact cum scrie în plan (L8: `Barber, Frizerie, închirieri, Sala de sport`; L11: `1.2.0`) | ☐ |
| 12 | Postman | `PLAN.pdf`, F2, „Gata când, local”, L4–L17 (L1–L2 sunt rândurile 1–3 de aici; L3 = stiva pornită deja la rândul 11) | fiecare rând exact cum scrie în plan (L8 `accessToken`, L9 5 permisiuni, L14 `403`, L15 `201`, L16 `200`) | ☐ |
| 13 | EC2 (ssh), apoi PC | pe EC2 `uname -m`; pe PC `docker buildx imagetools inspect flavius14/slot-mate-api:1.2 \| grep Platform` | arhitectura instanței (`x86_64` = `linux/amd64`, `aarch64` = `linux/arm64`) e printre rândurile `Platform:` | ☐ |
| 14 | EC2 + Postman | `PLAN.pdf`, F1 E1–E5, apoi F2 E1–E4 (pe environment-ul `slot-mate EC2`, cu aceeași schimbare la `POST` ca la rândul 11) | fiecare rând exact cum scrie în plan | ☐ |
| 15 | `S` | `git log --oneline 51a0940..HEAD --no-merges` | commit-urile de la R5-1 și R5-2: un commit pe problemă, toate în engleză, Conventional Commits | ☐ |
| 16 | `S` | `git push && git status -sb` | un singur rând: `## feat/implement-feature-1...origin/feat/implement-feature-1` | ☐ |
| 17 | `S` | `gh pr view 1 --json mergeable --jq .mergeable` | `MERGEABLE` | ☐ |

**PR:** `slot-mate` PR #1, un comentariu „R5-2, runda 5 închisă”: lista de la promptul 1, numărul de teste calculat, raportul `reviewer` cu ce ai verificat și output-ul rândurilor 1–17 (și al rândurilor din plan), cu numărul lor. Îl îmbini abia după ce profesorul confirmă în PR: o singură îmbinare, pentru F1 și F2.

---

Fișa se completează săptămânal, după lecțiile făcute.
