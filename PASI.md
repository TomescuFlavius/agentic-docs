# Pașii

Un singur lucru: scoți skill-uri și un agent din `agentic-online-shop` (modelul) și îi aplici în `agentic-online-library`, apoi, neschimbați, în `agentic-online-school`. Opt pași, în ordine: 1–5 = `spring-endpoint` și `reviewer`, pe F1; 6–8 = `spring-jwt-auth`, pe F3a (conturi și token JWT). Runda 5 din `slot-mate` stă separat, în PR #1.

Fiecare pas are: **De ce** · **Prompt** (îl copiezi exact) · **Iese** (fișierul și calea lui) · **Gata când** (comenzile și ce trebuie să vezi).

## Înainte de toate

- `T` = `/c/mycode/agentic-projects` (trusa ta). `claude` îl pornești mereu din `T`: acolo stau skill-urile și agenții (`T/.claude/`).
- Comenzile: Git Bash. Docker Desktop pornit la pașii 4, 5, 7 și 8 (MySQL-ul de dezvoltare).
- Ce schimbi în trusă urcă singur pe `main` (auto-sync). Un skill sau un agent se corectează doar în `T/.claude/`, niciodată în codul unui proiect.
- Gata = TOATE rândurile trec, în ordine. Output-ul fiecărui rând, cu numărul lui, îl lipești în PR-ul pasului (pașii 1–3: în PR-ul de la pasul 4; pasul 6: în PR-ul de la pasul 7).
- În tabele, `\|` din fișierul brut înseamnă `|` (pe GitHub îl vezi corect).

Trei comenzi de verificare, folosite în tabele după nume. `P` = cererea pe care o trimiți.

V1, ce skill-uri vede Claude:

```
claude -p "salut" --output-format stream-json --verbose --max-turns 1 < /dev/null | jq -r 'select(.subtype=="init") | .skills[]'
```

V2, ce unelte a chemat Claude (fără să scrie nimic):

```
claude -p "$P" --model haiku --output-format stream-json --verbose --max-turns 8 --disallowedTools Edit Write Bash PowerShell < /dev/null | jq -r 'select(.type=="assistant") | .message.content[]? | select(.type=="tool_use") | .name + " " + (.input.skill // "")'
```

V3, cine a lucrat: sesiunea ta (`main:`) sau agentul (`agent:`):

```
claude -p "$P" --output-format stream-json --verbose --max-turns 8 --disallowedTools Edit Write < /dev/null | jq -r 'select(.type=="assistant") | .parent_tool_use_id as $p | .message.content[]? | select(.type=="tool_use") | (if $p then "agent: " else "main:   " end) + .name + " " + (.input.subagent_type // .input.skill // "")'
```

---

## Pasul 1 — Proiectele cursului, în trusă

**De ce:** skill-ul îl scoți din model și îl probezi pe alte două proiecte; toate trei trebuie să stea lângă Claude, în `T`.

**Prompt:** niciunul. Comenzile, de mână:

```
cd /c/mycode/agentic-projects
git pull
for r in agentic-online-shop agentic-online-library agentic-online-school; do git clone git@github.com:TomescuFlavius/$r.git; done
```

Apoi, în `agentic-online-library/online-library-ops` și în `agentic-online-school/online-school-ops`: `cp .env.example .env` și înlocuiești în `.env` fiecare `<…>` cu o parolă a ta. `.env` îl completezi ÎNAINTE de primul `docker compose up`: MySQL fixează parolele la crearea volumului.

**Iese:** `T/agentic-online-shop`, `T/agentic-online-library`, `T/agentic-online-school` (repo-uri separate, ignorate de lista albă a trusei) și câte un `.env` în `-ops/` (ignorat de git).

**Gata când**

| # | Unde | Comandă | Trebuie să vezi | ☐ |
|---|---|---|---|---|
| 1 | `T` | `git status --short` | nimic | ☐ |
| 2 | `T` | `git -C agentic-online-shop log --oneline \| wc -l` | `81` | ☐ |
| 3 | `T` | `git -C agentic-online-shop log --oneline -4 3be7d84` | `3be7d84`, `7d8ddc7`, `dba80c1`, `e80f3b0` (primele patru commit-uri ale modelului) | ☐ |
| 4 | `T` | `mvn -v` | `Apache Maven 3.9.…` și `Java version: 21.…` | ☐ |
| 5 | `T/agentic-online-library/online-library-api` | `mvn test \| grep -E 'Tests run:\|BUILD'` | `Tests run: 0, Failures: 0, Errors: 0, Skipped: 0`, apoi `BUILD SUCCESS` | ☐ |
| 6 | `T/agentic-online-school/online-school-api` | aceeași comandă | aceleași două rânduri | ☐ |
| 7 | `T` | `grep -c '<' agentic-online-library/online-library-ops/.env agentic-online-school/online-school-ops/.env` | `:0` la amândouă (nicio valoare `<…>` rămasă) | ☐ |
| 8 | `T` | `git -C agentic-online-library status --short; git -C agentic-online-school status --short` | nimic (`.env` e ignorat) | ☐ |

---

## Pasul 2 — Skill-ul `spring-endpoint`, scos din model

**De ce:** în `slot-mate`, la categorii, ai făcut drumul tabelă → entitate → repository → servicii command / query cu teste Mockito → controller → `GlobalExceptionHandler` → `@WebMvcTest`. Modelul are același drum, curat, în patru commit-uri, cu tabela dintr-o migrare Flyway; skill-ul îl face la fel în orice proiect.

**Prompt** (sesiune nouă, din `T`):

```
In agentic-online-shop citeste commit-urile dba80c1, 7d8ddc7, 3be7d84 si
d652ede (git -C agentic-online-shop show <hash>). Din ele scoate skill-ul
.claude/skills/spring-endpoint/SKILL.md, in engleza, cu trei pasi, cate un
commit pe pas, cu mesaje Conventional Commits ca in model:
1. migrarea Flyway (urmatorul V<n> din db/migration, dupa tabelul din
   documentul de structura al proiectului), entitatea si repository-ul;
2. DTO-urile, mapper-ul, exceptiile, serviciile command si query, cu teste
   unitare Mockito;
3. controllerul, GlobalExceptionHandler cu ProblemDetail si testul
   @WebMvcTest.
Regula de migrare: o migrare deja aplicata pe o baza nu se editeaza, se
adauga una noua. Lasa deoparte testele de integrare din 382220a: nu intra in
skill. Skill-ul descrie procesul; pachetul radacina, comanda de build si
documentele proiectului le ia din CLAUDE.md-ul proiectului. Fara cuvinte din
domeniul magazinului. Sabloanele de cod in
.claude/skills/spring-endpoint/templates/. Testele cu // Arrange, // Act,
// Assert si assertThat pe valoarea obtinuta. description spune cand se
foloseste. Nu scrie nimic in agentic-online-shop.
```

**Iese:** `T/.claude/skills/spring-endpoint/SKILL.md` și `T/.claude/skills/spring-endpoint/templates/`.

**Gata când** (`T`; înainte de rândul 7 scrii în PR cele 3 reguli alese la rândul 6)

| # | Unde | Comandă | Trebuie să vezi | ☐ |
|---|---|---|---|---|
| 1 | `T` | `ls .claude/skills/spring-endpoint` | `SKILL.md` și `templates` | ☐ |
| 2 | `T` | `grep -rliE 'product\|price\|stock\|order' .claude/skills/spring-endpoint` | nimic | ☐ |
| 3 | `T` | `grep -rliE 'testcontainers\|keycloak' .claude/skills/spring-endpoint` | nimic | ☐ |
| 4 | `T` | `grep -rliE 'flyway\|db/migration' .claude/skills/spring-endpoint` | cel puțin `SKILL.md` | ☐ |
| 5 | `T` | `grep -rl '// Arrange' .claude/skills/spring-endpoint/templates` | cel puțin un fișier | ☐ |
| 6 | `T` | alegi 3 reguli din `SKILL.md`; pentru fiecare, `git -C agentic-online-shop show dba80c1 7d8ddc7 3be7d84 d652ede \| grep -n '<un cuvânt din regulă>'` | fiecare regulă are cel puțin un rând găsit în model | ☐ |
| 7 | `T` | V1 | printre rânduri, `spring-endpoint` | ☐ |
| 8 | `T` | V2 de 5 ori, cu `P="vreau un endpoint CRUD pentru Author in agentic-online-library"` | `Skill spring-endpoint` în cel puțin 4 din 5 (scrii cifra) | ☐ |
| 9 | `T` | `git -C agentic-online-shop status --short` | nimic (modelul neatins) | ☐ |
| 10 | `T` | `git fetch -q && git log origin/main --oneline -1 -- .claude/skills/spring-endpoint` | un rând: skill-ul e pe GitHub | ☐ |

---

## Pasul 3 — Agentul `reviewer`, doar citire

**De ce:** în `slot-mate`, runda 5 a găsit diferențe față de contract (`accesToken` în loc de `accessToken`, register fără `UserResponse`) și ramuri fără test. Un agent care doar citește le găsește înaintea review-ului; cine a scris codul nu-l validează.

**Prompt** (sesiune nouă, din `T`):

```
Rescrie subagentul .claude/agents/reviewer.md, in engleza. Doar citeste:
tools Read, Grep, Glob, fara Bash, Edit, Write. skills: spring-endpoint.
Verificarile le scoate din agentic-online-shop: commit-urile dba80c1,
7d8ddc7 si 3be7d84, plus online-shop-docs/openapi.yaml si api-contract.md.
Intr-un proiect verifica: migrarea Flyway fata de tabelul ei din documentul
de structura al proiectului; entitatea fata de migrare (coloane, tipuri,
lungimi, unic, obligatoriu); controllerul fata de openapi.yaml (rute, coduri
HTTP, campurile din cerere si raspuns); fiecare ramura a unui serviciu are un
test. Numele documentelor le ia din CLAUDE.md-ul proiectului. Raportul: o
lista "fisier:linie - problema - ce spune documentul". Nu repara nimic.
description spune cand se foloseste.
```

**Iese:** `T/.claude/agents/reviewer.md` (îl înlocuiește pe cel vechi, care avea `Bash`).

**Gata când** (`T`)

| # | Unde | Comandă | Trebuie să vezi | ☐ |
|---|---|---|---|---|
| 1 | `T` | `grep -E '^(tools\|skills):' .claude/agents/reviewer.md` | `tools: Read, Grep, Glob` și `skills: spring-endpoint` (sau aceeași listă, pe rânduri) | ☐ |
| 2 | `T` | `grep -ciE 'product\|price\|stock' .claude/agents/reviewer.md` | `0` | ☐ |
| 3 | `T` | V3 cu `P="Foloseste agentul reviewer pe pachetul products din agentic-online-shop, fata de V1__create_products.sql si online-shop-docs/openapi.yaml"` | un rând `main:   Agent reviewer`; toate rândurile `agent:` sunt `Read`, `Grep` sau `Glob` | ☐ |
| 4 | `T` | `git -C agentic-online-shop status --short` | nimic | ☐ |
| 5 | `T` | `git fetch -q && git log origin/main --oneline -1 -- .claude/agents/reviewer.md` | un rând cu data de azi | ☐ |

---

## Pasul 4 — Aplicat pe `agentic-online-library`: F1, `Book`

**De ce:** proba că skill-ul și agentul merg pe alt proiect decât cel din care au ieșit, cu convențiile acelui proiect.

Ce intră: F1 din `online-library-docs/FEATURES.md`, cu skill-ul (pașii 1–3), inclusiv `V1__create_books.sql`. Ce NU intră acum: testele de integrare (`mvn verify`), `Clock` și regula „`publishedYear` în viitor → 400” (vin cu lecțiile lor).

Ordinea contează: API-ul îl pornești abia după ce `reviewer` nu mai găsește nimic (Prompt D). Din momentul în care `V1` s-a aplicat pe baza ta, nu se mai editează.

Înainte de prompt: `git -C /c/mycode/agentic-projects/agentic-online-library switch -c feat/f1-books`. Scrii în PR cazurile tale de test (cel puțin 6, din regulile F1) și câte teste aștepți în total.

**Prompt A** (harta proiectului, sesiune nouă, din `T`):

```
Scrie agentic-online-library/CLAUDE.md, in engleza, cel mult 30 de randuri,
doar ce e adevarat azi: pachetul radacina ro.mycode.onlinelibrary; pachetele
unui feature, ca in agentic-online-shop (acelasi stack); Maven cu mvn, nu
mvnw, Java 21; schema doar prin Flyway (ddl-auto: validate), migrarile in
src/main/resources/db/migration; portul API-ului si al MySQL-ului; documentele
din online-library-docs (FEATURES.md, openapi.yaml, STRUCTURA_BD.md);
commit-uri Conventional Commits in engleza. Testele de integrare nu se scriu
inca: verificarea e mvn test si API-ul pornit pe baza de dezvoltare.
Fa commit doar cu CLAUDE.md, pe ramura curenta.
```

**Prompt B** (aceeași sesiune; cazurile sunt ale tale):

```
In agentic-online-library, cu skill-ul spring-endpoint, fa F1 din
online-library-docs/FEATURES.md, pasii 1-3 ai skill-ului, cate un commit pe
pas. Lasa deoparte testele de integrare, Clock si regula cu publishedYear in
viitor. Nu porni API-ul. Cazurile mele de test:
<lipesti aici cazurile tale>
Dupa fiecare pas ruleaza mvn test in online-library-api.
```

**Prompt C** (proba agentului; sesiune nouă, fără commit):

```
In agentic-online-library fa doua schimbari, fara commit: in V1__create_books.sql
coloana title devine VARCHAR(50), entitatea ramane cum e; DELETE
/api/books/{id} raspunde 200 cu cartea stearsa in corp.
```

apoi, sesiune nouă: `Foloseste agentul reviewer pe agentic-online-library.` La final: `git -C agentic-online-library restore .`

**Prompt D** (sesiune nouă): `Foloseste agentul reviewer pe agentic-online-library.` Fiecare problemă din raport o verifici cu `sed -n '<linia>p' <fișier>`. Cele reale le repari prin Claude. Dacă regula încălcată ar fi adevărată și în `agentic-online-school`, o corectezi în skill (`T/.claude/skills/spring-endpoint/`), nu doar în cod; altfel, în `agentic-online-library/CLAUDE.md`.

**Iese:** `T/agentic-online-library/CLAUDE.md`, `online-library-api/src/main/resources/db/migration/V1__create_books.sql` și pachetul `online-library-api/src/main/java/ro/mycode/onlinelibrary/books/`, cu testele lui, pe `feat/f1-books`.

**Gata când** (`L` = `T/agentic-online-library/online-library-api`, `O` = `T/agentic-online-library/online-library-ops`)

| # | Unde | Comandă | Trebuie să vezi | ☐ |
|---|---|---|---|---|
| 1 | `L` | `mvn test \| grep -E 'Tests run:\|BUILD'` | ultimul `Tests run: N, Failures: 0, Errors: 0, Skipped: 0`, cu `N` = numărul scris de tine în PR; apoi `BUILD SUCCESS` | ☐ |
| 2 | `L` | `ls src/main/java/ro/mycode/onlinelibrary/books` | `controller`, `dto`, `exceptions`, `mapper`, `model`, `repository`, `service` | ☐ |
| 3 | `L` | `ls src/main/resources/db/migration` | `V1__create_books.sql` | ☐ |
| 4 | `L` | `grep -rn -e 'assertThat(expected' -e assertEquals -e assertTrue -e assertNotNull src/test` | nimic | ☐ |
| 5 | `L` | `for f in $(find src/test -name '*Test.java'); do echo "$(grep -c -e '@Test' -e '@ParameterizedTest' $f) $(grep -c '// Act' $f) $f"; done` | pe fiecare rând, primele două numere egale | ☐ |
| 6 | `T` | `git -C agentic-online-library log --oneline main..feat/f1-books` | 4 commit-uri: `CLAUDE.md`, apoi câte unul pe pașii 1, 2, 3 ai skill-ului; toate Conventional Commits, în engleză | ☐ |
| 7 | după Prompt C | raportul `reviewer` | un rând cu `V1__create_books.sql` sau `Book.java` și `title` (50 față de 200); un rând cu `BookController.java:<linie>` și `DELETE` / `204` | ☐ |
| 8 | `T` | `git -C agentic-online-library status --short` | nimic (proba scoasă cu `restore`) | ☐ |
| 9 | după Prompt D | raportul `reviewer`, ultima rulare | nicio problemă rămasă; fiecare problemă de la rulările anterioare: verificată cu `sed -n`, reparată, iar unde era generală, corectată în skill | ☐ |
| 10 | `O` | `docker compose up -d --wait` | ultima linie: `Container online-library-mysql-1 Healthy` | ☐ |
| 11 | `L`, alt Git Bash | `export DB_PASSWORD=<DB_PASSWORD din .env> && mvn spring-boot:run` | în log, `Successfully applied 1 migration`, apoi `Started OnlineLibraryApiApplication`; îl lași pornit | ☐ |
| 12 | oriunde | `API=http://localhost:8070; J='Content-Type: application/json'; B='{"isbn":"9780000000001","title":"Ion","publishedYear":1920,"totalCopies":3}'` (o dată, în același Git Bash cu rândurile 13–19) | nimic | ☐ |
| 13 | oriunde | `curl -si -X POST $API/api/books -H "$J" -d "$B" \| grep -iE '^(HTTP\|location)'` | `HTTP/1.1 201` și `Location: /api/books/<id>`; notezi `<id>` | ☐ |
| 14 | oriunde | `curl -s -X POST $API/api/books -H "$J" -d "$B" \| jq -r '.status, .detail'` | `409`, apoi `Book with ISBN '9780000000001' already exists` | ☐ |
| 15 | oriunde | `curl -s -X POST $API/api/books -H "$J" -d '{"isbn":"123","title":"Ion","publishedYear":1920,"totalCopies":3}' \| jq -r '.status, .errors.isbn'` | `400`, apoi un mesaj (nu `null`) | ☐ |
| 16 | oriunde | `curl -s -o /dev/null -w '%{http_code}\n' -X POST $API/api/books -H "$J" -d '{"isbn":"9780000000002","title":"Ion","publishedYear":1920,"totalCopies":1}'` | `201` (titlul se poate repeta) | ☐ |
| 17 | oriunde | `curl -s -o /dev/null -w '%{http_code}\n' $API/api/books/999999` | `404` | ☐ |
| 18 | oriunde | `curl -s -o /dev/null -w '%{http_code}\n' -X DELETE $API/api/books/<id>` | `204` | ☐ |
| 19 | oriunde | `curl -s $API/actuator/health \| jq -r .status` | `UP` | ☐ |
| 20 | `O` | `docker compose exec -T mysql sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" online_library -N -e "select version, success from flyway_schema_history"'` | `1	1` (plus avertismentul despre parolă) | ☐ |
| 21 | `T` | `git fetch -q && git status -sb` | un singur rând: `## main...origin/main` | ☐ |
| 22 | `T` | `git rev-parse --short HEAD` | un hash, `H`: îl scrii în PR (îl folosești la pasul 5) | ☐ |
| 23 | `T` | `git -C agentic-online-library push -u origin feat/f1-books && gh pr create -R TomescuFlavius/agentic-online-library --head feat/f1-books --title "F1: books" --body "Pasii 1-4"` | URL-ul PR-ului | ☐ |

**PR:** `agentic-online-library`, `feat/f1-books`: cazurile tale, numărul de teste așteptat, cifra de la pasul 2 rândul 8, `H` și output-ul rândurilor de la pașii 1–4.

---

## Pasul 5 — Același set pe `agentic-online-school`, neschimbat

**De ce:** dacă skill-ul și agentul merg și aici fără nicio schimbare, sunt generale; tot ce ține de proiect stă în `CLAUDE.md`-ul lui.

Ce intră: F1 din `online-school-docs/FEATURES.md` (`Course`), cu `V1__create_courses.sql`, fără teste de integrare. Regula pasului: `spring-endpoint` și `reviewer` nu se schimbă. Dacă ceva trebuie schimbat în ele, te întorci la pasul 4: corectezi în trusă, refaci rândurile 1 și 9 de acolo, iei un `H` nou și reiei pasul 5. API-ul îl pornești, ca la pasul 4, abia după ultima rulare `reviewer`.

Înainte de prompt: `git -C /c/mycode/agentic-projects/agentic-online-school switch -c feat/f1-courses`; cazurile tale de test (cel puțin 6, din regulile F1) și numărul total, în PR.

**Prompt A:** același ca la pasul 4, cu `agentic-online-school`, `ro.mycode.onlineschool` și `online-school-docs`.

**Prompt B:**

```
In agentic-online-school, cu skill-ul spring-endpoint, fa F1 din
online-school-docs/FEATURES.md, pasii 1-3 ai skill-ului, cate un commit pe
pas. Lasa deoparte testele de integrare. Nu porni API-ul. Cazurile mele de
test:
<lipesti aici cazurile tale>
Dupa fiecare pas ruleaza mvn test in online-school-api.
```

**Prompt D** (sesiune nouă): `Foloseste agentul reviewer pe agentic-online-school.` Problemele reale le repari în codul școlii sau în `agentic-online-school/CLAUDE.md`, nu în skill.

**Iese:** `T/agentic-online-school/CLAUDE.md`, `online-school-api/src/main/resources/db/migration/V1__create_courses.sql` și pachetul `online-school-api/src/main/java/ro/mycode/onlineschool/courses/`, cu testele lui, pe `feat/f1-courses`.

**Gata când** (`C` = `T/agentic-online-school/online-school-api`, `O` = `T/agentic-online-school/online-school-ops`; `H` = hash-ul de la pasul 4, rândul 22)

| # | Unde | Comandă | Trebuie să vezi | ☐ |
|---|---|---|---|---|
| 1 | `C` | `mvn test \| grep -E 'Tests run:\|BUILD'` | ultimul `Tests run: N, Failures: 0, Errors: 0, Skipped: 0`, cu `N` = numărul scris de tine; apoi `BUILD SUCCESS` | ☐ |
| 2 | `C` | `ls src/main/java/ro/mycode/onlineschool/courses` | `controller`, `dto`, `exceptions`, `mapper`, `model`, `repository`, `service` | ☐ |
| 3 | `C` | `ls src/main/resources/db/migration` | `V1__create_courses.sql` | ☐ |
| 4 | `C` | rândurile 4–5 de la pasul 4, aici | aceleași rezultate | ☐ |
| 5 | `T` | `git -C agentic-online-school log --oneline main..feat/f1-courses` | 4 commit-uri, ca la pasul 4, rândul 6 | ☐ |
| 6 | după Prompt D | raportul `reviewer`, ultima rulare | nicio problemă rămasă | ☐ |
| 7 | `O` | `docker compose up -d --wait` | ultima linie: `Container online-school-mysql-1 Healthy` | ☐ |
| 8 | `C`, alt Git Bash | `export DB_PASSWORD=<DB_PASSWORD din .env> && mvn spring-boot:run` | în log, `Successfully applied 1 migration`, apoi `Started OnlineSchoolApiApplication`; îl lași pornit | ☐ |
| 9 | oriunde | `API=http://localhost:8090; J='Content-Type: application/json'; CB='{"title":"Java F1","description":"d","price":100,"capacity":5}'` (o dată, în același Git Bash cu rândurile 10–15) | nimic | ☐ |
| 10 | oriunde | `curl -si -X POST $API/api/courses -H "$J" -d "$CB" \| grep -iE '^(HTTP\|location)'` | `HTTP/1.1 201` și `Location: /api/courses/<id>`; notezi `<id>` | ☐ |
| 11 | oriunde | `curl -s -X POST $API/api/courses -H "$J" -d "$CB" \| jq -r '.status, .detail'` | `409`, apoi `Course with title 'Java F1' already exists` | ☐ |
| 12 | oriunde | `curl -s -X POST $API/api/courses -H "$J" -d '{"title":"x","price":1,"capacity":0}' \| jq -r '.status, .errors.capacity'` | `400`, apoi un mesaj (nu `null`) | ☐ |
| 13 | oriunde | `curl -s -o /dev/null -w '%{http_code}\n' $API/api/courses/999999` | `404` | ☐ |
| 14 | oriunde | `curl -s -o /dev/null -w '%{http_code}\n' -X DELETE $API/api/courses/<id>` | `204` | ☐ |
| 15 | oriunde | `curl -s $API/actuator/health \| jq -r .status` | `UP` | ☐ |
| 16 | `O` | `docker compose exec -T mysql sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" online_school -N -e "select version, success from flyway_schema_history"'` | `1	1` (plus avertismentul despre parolă) | ☐ |
| 17 | `T` | `git fetch -q && git log --oneline H..origin/main -- .claude/skills/spring-endpoint .claude/agents/reviewer.md` | nimic: skill-ul și agentul n-au fost atinse | ☐ |
| 18 | `T` | `git -C agentic-online-school status --short` | nimic | ☐ |
| 19 | `T` | `git -C agentic-online-school push -u origin feat/f1-courses && gh pr create -R TomescuFlavius/agentic-online-school --head feat/f1-courses --title "F1: courses" --body "Pasul 5"` | URL-ul PR-ului | ☐ |

**PR:** `agentic-online-school`, `feat/f1-courses`: cazurile tale, numărul de teste, output-ul rândurilor 1–19 și tabelul „la fel / în plus / general?” (ce a trebuit spus în plus față de library și unde a ajuns: în `CLAUDE.md`-ul școlii sau nicăieri).

---

## Pasul 6 — Skill-ul `spring-jwt-auth`, scos din model; `reviewer` învață securitatea

**De ce:** în `slot-mate`, la F2, ai scris de mână drumul conturi → token `jjwt` → filtru → permisiuni, iar runda 5 a găsit ce lipsea (permisiunile, adminul, `accesToken`). Modelul are același drum, curat, în patru commit-uri; skill-ul îl face complet în orice proiect, iar `reviewer` primește regulile de securitate ca să prindă ce a prins runda 5.

**Prompt A** (skill-ul; sesiune nouă, din `T`):

```
In agentic-online-shop citeste commit-urile deff11d, 6834631, 6a006ae si
74f6ad7 (git -C agentic-online-shop show <hash>). Din ele scoate skill-ul
.claude/skills/spring-jwt-auth/SKILL.md, in engleza, cu trei pasi, cate un
commit pe pas, cu mesaje Conventional Commits ca in model:
1. migrarea Flyway pentru users, entitatea User, rolurile, enum-ul de
   permisiuni si harta rol -> permisiuni, repository-ul si GET /api/users/me;
2. JwtService cu jjwt (HS256, secretul din variabila de mediu), filtrul JWT
   creat in SecurityConfig care face autoritatile din claim-ul cu
   permisiunile, config stateless, 401 si 403 ca ProblemDetail, contul de
   admin creat la pornire din variabile de mediu, o singura data;
3. register si login: parola cu BCrypt, acelasi 401 pentru email inexistent
   si parola gresita, raspunsul de login cu accessToken.
Testele: unitare cu Mockito si @WebMvcTest cu addFilters = false, ca in
model. Din 74f6ad7 iei doar regula: testele pe rute protejate pornesc de la
login real, niciodata @WithMockUser. Lasa deoparte CORS si testele pe
Testcontainers. Rolurile, permisiunile, claim-urile tokenului, rutele
publice si numele variabilelor de mediu le ia din documentele proiectului
(numele lor in CLAUDE.md), nu le inventeaza. Fara valori implicite pentru
secrete in application.yaml. Fara cuvinte din domeniul magazinului.
Sabloanele in .claude/skills/spring-jwt-auth/templates/. Nu scrie nimic in
agentic-online-shop.
```

**Prompt B** (regula nouă pentru `reviewer`, aceeași sesiune):

```
In .claude/agents/reviewer.md adauga verificarile de securitate, scoase din
6834631 si 6a006ae din agentic-online-shop: fiecare sir din
hasAuthority('...') exista in enum-ul de permisiuni; harta rol -> permisiuni
e exact tabelul din documentele proiectului; rutele publice din
SecurityConfig sunt exact cele din document; parola nu apare in raspunsuri
sau in log; secretul JWT si parola adminului nu au valori implicite in
application.yaml. Restul agentului ramane cum e; tot doar citire.
```

**Iese:** `T/.claude/skills/spring-jwt-auth/SKILL.md` + `templates/` și `T/.claude/agents/reviewer.md` cu regulile de securitate.

**Gata când** (`T`)

| # | Unde | Comandă | Trebuie să vezi | ☐ |
|---|---|---|---|---|
| 1 | `T` | `ls .claude/skills/spring-jwt-auth` | `SKILL.md` și `templates` | ☐ |
| 2 | `T` | `grep -rliE 'product\|cart\|customer' .claude/skills/spring-jwt-auth` | nimic | ☐ |
| 3 | `T` | `grep -rliE 'testcontainers\|keycloak\|cors' .claude/skills/spring-jwt-auth` | nimic | ☐ |
| 4 | `T` | `grep -liE 'flyway' .claude/skills/spring-jwt-auth/SKILL.md; grep -liE 'bcrypt' .claude/skills/spring-jwt-auth/SKILL.md; grep -liE 'jjwt' .claude/skills/spring-jwt-auth/SKILL.md` | `SKILL.md` de trei ori | ☐ |
| 5 | `T` | V1 | printre rânduri, `spring-jwt-auth` și `spring-endpoint` | ☐ |
| 6 | `T` | V2 de 5 ori, cu `P="vreau conturi cu login si token JWT in agentic-online-library"` | `Skill spring-jwt-auth` în cel puțin 4 din 5 (scrii cifra) | ☐ |
| 7 | `T` | `grep -c 'hasAuthority' .claude/agents/reviewer.md; grep -E '^tools:' .claude/agents/reviewer.md` | cel puțin `1`; `tools: Read, Grep, Glob` | ☐ |
| 8 | `T` | `git -C agentic-online-shop status --short` | nimic | ☐ |
| 9 | `T` | `git fetch -q && git log origin/main --oneline -1 -- .claude/skills/spring-jwt-auth .claude/agents/reviewer.md` | un rând cu data de azi | ☐ |

---

## Pasul 7 — Aplicat pe `agentic-online-library`: F3a, conturi și token

**De ce:** proba că `spring-jwt-auth` merge pe alt proiect decât cel din care a ieșit, cu rolurile și permisiunile lui (`MEMBER`, `LIBRARIAN`), luate din `api-contract.md`.

Ce intră: F3a din `online-library-docs/FEATURES.md`, peste F1 de la pasul 4, cu `V3__create_users.sql`. Ce NU intră acum: F2 (autorii: vine mai târziu, cu lecția lui), testele de integrare și rândurile din FEATURES care cer autori. Fiindcă `V3` vine înaintea lui `V2`, la F2 baza de dezvoltare se resetează o dată (`docker compose down -v`).

Înainte de prompt: PR-ul `feat/f1-books` îmbinat, apoi `git -C /c/mycode/agentic-projects/agentic-online-library switch main && git -C /c/mycode/agentic-projects/agentic-online-library pull && git -C /c/mycode/agentic-projects/agentic-online-library switch -c feat/f3a-auth`. Scrii în PR cazurile tale de test (cel puțin 6, din regulile F3a) și câte teste aștepți în total.

**Prompt A** (sesiune nouă, din `T`):

```
In agentic-online-library/CLAUDE.md adauga: rolurile, permisiunile si
rutele publice sunt in online-library-docs/api-contract.md (sectiunile
Autentificare si Ruta -> permisiune -> roluri); variabilele de mediu
JWT_SECRET, ADMIN_EMAIL si ADMIN_PASSWORD, fara valori implicite. Fa commit
doar cu CLAUDE.md.
```

**Prompt B** (aceeași sesiune; cazurile sunt ale tale):

```
In agentic-online-library, cu skill-ul spring-jwt-auth, fa F3a din
online-library-docs/FEATURES.md, pasii 1-3 ai skill-ului, cate un commit pe
pas. Lasa deoparte testele de integrare si tot ce tine de autori (F2 vine
mai tarziu). Nu porni API-ul. Cazurile mele de test:
<lipesti aici cazurile tale>
Dupa fiecare pas ruleaza mvn test in online-library-api.
```

**Prompt C** (proba agentului; sesiune nouă, fără commit):

```
In agentic-online-library fa doua schimbari, fara commit: scoate
@PreAuthorize de pe POST /api/books; in application.yaml da lui JWT_SECRET
o valoare implicita.
```

apoi, sesiune nouă: `Foloseste agentul reviewer pe agentic-online-library.` La final: `git -C agentic-online-library restore .`

**Prompt D** (sesiune nouă): `Foloseste agentul reviewer pe agentic-online-library.` Fiecare problemă o verifici cu `sed -n '<linia>p' <fișier>`; cele reale le repari prin Claude. Dacă regula încălcată ar fi adevărată și în `agentic-online-school`, o corectezi în skill (`T/.claude/skills/spring-jwt-auth/`) sau în `reviewer`, nu doar în cod.

**Iese:** în `agentic-online-library`, pe `feat/f3a-auth`: `CLAUDE.md` completat, `online-library-api/src/main/resources/db/migration/V3__create_users.sql`, pachetele `auth`, `security`, `users` din `online-library-api/src/main/java/ro/mycode/onlinelibrary/`, cu testele lor.

Pentru rândurile 13–23, o dată, în același Git Bash (alt terminal decât cel cu `mvn spring-boot:run`):

```
API=http://localhost:8070; J='Content-Type: application/json'
ADMIN_EMAIL=librarian@library.test; ADMIN_PASSWORD='<aceeași parolă ca la rândul 12>'
B='{"isbn":"9780000000003","title":"Ion","publishedYear":1920,"totalCopies":3}'
token() { curl -s -X POST $API/api/auth/login -H "$J" -d "{\"email\":\"$1\",\"password\":\"$2\"}" | jq -r .accessToken; }
```

**Gata când** (`L` = `T/agentic-online-library/online-library-api`, `O` = `T/agentic-online-library/online-library-ops`)

| # | Unde | Comandă | Trebuie să vezi | ☐ |
|---|---|---|---|---|
| 1 | `L` | `mvn test \| grep -E 'Tests run:\|BUILD'` | ultimul `Tests run: N, Failures: 0, Errors: 0, Skipped: 0`, cu `N` = numărul scris de tine; apoi `BUILD SUCCESS` | ☐ |
| 2 | `L` | `ls src/main/java/ro/mycode/onlinelibrary` | printre ele `auth`, `books`, `security`, `users` | ☐ |
| 3 | `L` | `ls src/main/resources/db/migration` | `V1__create_books.sql` și `V3__create_users.sql` | ☐ |
| 4 | `L` | `grep -oE '\b[A-Z]+(_[A-Z]+)+\b' $(find src/main -name Permission.java) \| sort -u \| wc -l` | `6` (cele din `api-contract.md`) | ☐ |
| 5 | `L` | `grep -nE 'JWT_SECRET:\|ADMIN_EMAIL:\|ADMIN_PASSWORD:' src/main/resources/application.yaml` | nimic (fără valori implicite) | ☐ |
| 6 | `L` | `grep -rl WithMockUser src/test; grep -rL 'addFilters = false' $(grep -rl '@WebMvcTest' src/test)` | nimic | ☐ |
| 7 | `T` | `git -C agentic-online-library log --oneline main..feat/f3a-auth` | 4 commit-uri: `CLAUDE.md`, apoi câte unul pe pașii 1, 2, 3 ai skill-ului; Conventional Commits, în engleză | ☐ |
| 8 | după Prompt C | raportul `reviewer` | un rând cu `BookController.java:<linie>` (fără `hasAuthority`) și unul cu `application.yaml:<linie>` (`JWT_SECRET` cu valoare implicită) | ☐ |
| 9 | `T` | `git -C agentic-online-library status --short` | nimic | ☐ |
| 10 | după Prompt D | raportul `reviewer`, ultima rulare | nicio problemă rămasă | ☐ |
| 11 | `O` | `docker compose up -d --wait` | ultima linie: `Container online-library-mysql-1 Healthy` | ☐ |
| 12 | `L`, alt Git Bash | `export DB_PASSWORD=<din .env> JWT_SECRET=<cel puțin 32 de caractere> ADMIN_EMAIL=librarian@library.test ADMIN_PASSWORD=<parola ta> && mvn spring-boot:run` | în log, `Successfully applied 1 migration`, apoi `Started OnlineLibraryApiApplication`; îl lași pornit | ☐ |
| 13 | oriunde | `curl -s -o /dev/null -w '%{http_code}\n' -X POST $API/api/auth/register -H "$J" -d '{"email":"member@library.test","password":"password123","fullName":"Membru Test"}'` | `201`; a doua oară, `409` | ☐ |
| 14 | oriunde | `curl -s -X POST $API/api/auth/login -H "$J" -d '{"email":"member@library.test","password":"password123"}' \| jq -r '.accessToken[0:3], .expiresIn'` | `eyJ`, apoi `900` | ☐ |
| 15 | oriunde | `curl -s -X POST $API/api/auth/login -H "$J" -d '{"email":"member@library.test","password":"gresit123"}' \| jq -r '.status, .detail'` | `401`, apoi `Invalid email or password` | ☐ |
| 16 | oriunde | `MEMBER=$(token member@library.test password123); LIB=$(token $ADMIN_EMAIL $ADMIN_PASSWORD); echo ${MEMBER:0:3} ${LIB:0:3}` | `eyJ eyJ` | ☐ |
| 17 | oriunde | `curl -s -H "Authorization: Bearer $MEMBER" $API/api/users/me \| jq -c '.authorities\|sort'`, apoi la fel cu `$LIB` | `["LOAN_CREATE","LOAN_READ_OWN"]`, apoi `["AUTHOR_WRITE","BOOK_WRITE","LOAN_MANAGE","LOAN_READ_ALL"]` | ☐ |
| 18 | browser | `echo $MEMBER` și `echo $LIB`, fiecare lipit pe https://jwt.io → Payload | `permissions` = aceleași liste ca la rândul 17 | ☐ |
| 19 | oriunde | `curl -s -i -X POST $API/api/books -H "$J" -d "$B" \| grep -iE '^(HTTP\|content-type)'` | `401` și `application/problem+json` | ☐ |
| 20 | oriunde | aceeași comandă cu `-H "Authorization: Bearer $MEMBER"` | `403` și `application/problem+json` | ☐ |
| 21 | oriunde | aceeași comandă cu `-H "Authorization: Bearer $LIB"` | `201` | ☐ |
| 22 | oriunde | `curl -s -o /dev/null -w '%{http_code}\n' $API/api/books` | `200` (citirea rămâne publică) | ☐ |
| 23 | `O`, după Ctrl+C și încă o pornire (rândul 12) | `docker compose exec -T mysql sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" online_library -N -e "select count(*) from users where role=\"LIBRARIAN\""'` | `1` (plus avertismentul despre parolă): adminul nu se dublează | ☐ |
| 24 | `T` | `git fetch -q && git status -sb && git rev-parse --short HEAD` | `## main...origin/main`, apoi un hash, `H2`: îl scrii în PR | ☐ |
| 25 | `T` | `git -C agentic-online-library push -u origin feat/f3a-auth && gh pr create -R TomescuFlavius/agentic-online-library --head feat/f3a-auth --title "F3a: accounts and JWT" --body "Pasii 6-7"` | URL-ul PR-ului | ☐ |

**PR:** `agentic-online-library`, `feat/f3a-auth`: cazurile tale, numărul de teste, cifra de la pasul 6 rândul 6, `H2` și output-ul rândurilor de la pașii 6–7.

---

## Pasul 8 — `spring-jwt-auth` pe `agentic-online-school`, neschimbat

**De ce:** dacă skill-ul și `reviewer` merg și aici fără nicio schimbare, cu alte roluri (`STUDENT`, `TEACHER`, `ADMIN`) și cu rolul ales la înregistrare, sunt generale.

Ce intră: F3a din `online-school-docs/FEATURES.md`, peste F1 de la pasul 5, cu `V3__create_users.sql`; aceleași limite ca la pasul 7 (fără F2, fără teste de integrare; la F2 baza de dezvoltare se resetează o dată). Regula pasului: `spring-jwt-auth` și `reviewer` nu se schimbă; dacă trebuie, te întorci la pasul 7, corectezi în trusă, refaci rândurile 1 și 10 de acolo, iei un `H2` nou și reiei pasul 8.

Înainte de prompt: PR-ul `feat/f1-courses` îmbinat, apoi, în `agentic-online-school`, `main` la zi și `git switch -c feat/f3a-auth`; cazurile tale de test (cel puțin 6) și numărul total, în PR.

**Prompt A și Prompt B:** aceleași ca la pasul 7, cu `agentic-online-school`, `online-school-docs`, `online-school-api` și „tot ce ține de profesori (F2 vine mai târziu)” în loc de autori.

**Prompt D** (sesiune nouă): `Foloseste agentul reviewer pe agentic-online-school.` Problemele reale le repari în codul școlii sau în `agentic-online-school/CLAUDE.md`, nu în skill sau în agent.

**Iese:** în `agentic-online-school`, pe `feat/f3a-auth`: `CLAUDE.md` completat, `V3__create_users.sql`, pachetele `auth`, `security`, `users` din `online-school-api/src/main/java/ro/mycode/onlineschool/`, cu testele lor.

Pentru rândurile 9–20, o dată, în același Git Bash (alt terminal decât cel cu `mvn spring-boot:run`):

```
API=http://localhost:8090; J='Content-Type: application/json'
ADMIN_EMAIL=admin@school.test; ADMIN_PASSWORD='<aceeași parolă ca la rândul 8>'
CB='{"title":"Spring F3a","description":"d","price":100,"capacity":5}'
token() { curl -s -X POST $API/api/auth/login -H "$J" -d "{\"email\":\"$1\",\"password\":\"$2\"}" | jq -r .accessToken; }
reg() { curl -s -o /dev/null -w '%{http_code}\n' -X POST $API/api/auth/register -H "$J" -d "{\"email\":\"$1\",\"password\":\"password123\",\"fullName\":\"$2\",\"role\":\"$3\"}"; }
```

**Gata când** (`C` = `T/agentic-online-school/online-school-api`, `O` = `T/agentic-online-school/online-school-ops`; `H2` = hash-ul de la pasul 7, rândul 24)

| # | Unde | Comandă | Trebuie să vezi | ☐ |
|---|---|---|---|---|
| 1 | `C` | `mvn test \| grep -E 'Tests run:\|BUILD'` | ultimul `Tests run: N, Failures: 0, Errors: 0, Skipped: 0`, cu `N` = numărul scris de tine; apoi `BUILD SUCCESS` | ☐ |
| 2 | `C` | `ls src/main/resources/db/migration` | `V1__create_courses.sql` și `V3__create_users.sql` | ☐ |
| 3 | `C` | `grep -oE '\b[A-Z]+(_[A-Z]+)+\b' $(find src/main -name Permission.java) \| sort -u \| wc -l` | `8` (cele din `api-contract.md`) | ☐ |
| 4 | `C` | rândurile 5–6 de la pasul 7, aici | aceleași rezultate | ☐ |
| 5 | `T` | `git -C agentic-online-school log --oneline main..feat/f3a-auth` | 4 commit-uri, ca la pasul 7, rândul 7 | ☐ |
| 6 | după Prompt D | raportul `reviewer`, ultima rulare | nicio problemă rămasă | ☐ |
| 7 | `O` | `docker compose up -d --wait` | ultima linie: `Container online-school-mysql-1 Healthy` | ☐ |
| 8 | `C`, alt Git Bash | `export DB_PASSWORD=<din .env> JWT_SECRET=<cel puțin 32 de caractere> ADMIN_EMAIL=admin@school.test ADMIN_PASSWORD=<parola ta> && mvn spring-boot:run` | `Successfully applied 1 migration`, apoi `Started OnlineSchoolApiApplication` | ☐ |
| 9 | oriunde | `reg student@school.test "Cursant Unu" STUDENT; reg prof@school.test "Prof Unu" TEACHER; reg x@school.test "X" ADMIN` | `201`, `201`, `400` | ☐ |
| 10 | oriunde | `curl -s -X POST $API/api/auth/login -H "$J" -d '{"email":"student@school.test","password":"password123"}' \| jq -r '.accessToken[0:3], .expiresIn'` | `eyJ`, apoi `900` | ☐ |
| 11 | oriunde | `STUDENT=$(token student@school.test password123); TEACHER=$(token prof@school.test password123); ADMIN=$(token $ADMIN_EMAIL $ADMIN_PASSWORD); echo ${STUDENT:0:3} ${TEACHER:0:3} ${ADMIN:0:3}` | `eyJ eyJ eyJ` | ☐ |
| 12 | oriunde | `for t in $STUDENT $TEACHER $ADMIN; do curl -s -H "Authorization: Bearer $t" $API/api/users/me \| jq -c '.authorities\|sort'; done` | `["ENROLLMENT_CREATE","ENROLLMENT_READ_OWN"]`, apoi `["COURSE_WRITE_OWN","ENROLLMENT_COMPLETE_TEACHING","ENROLLMENT_READ_TEACHING"]`, apoi `["COURSE_WRITE","ENROLLMENT_READ_ALL","TEACHER_WRITE"]` | ☐ |
| 13 | browser | fiecare token pe https://jwt.io → Payload | `permissions` = aceleași liste ca la rândul 12 | ☐ |
| 14 | oriunde | `curl -s -i -X POST $API/api/courses -H "$J" -d "$CB" \| grep -iE '^(HTTP\|content-type)'` | `401` și `application/problem+json` | ☐ |
| 15 | oriunde | aceeași comandă cu `-H "Authorization: Bearer $STUDENT"`, apoi cu `$TEACHER` | `403`, apoi `403` | ☐ |
| 16 | oriunde | aceeași comandă cu `-H "Authorization: Bearer $ADMIN"` | `201` | ☐ |
| 17 | oriunde | `curl -s -o /dev/null -w '%{http_code}\n' $API/api/courses` | `200` | ☐ |
| 18 | `O`, după Ctrl+C și încă o pornire (rândul 8) | `docker compose exec -T mysql sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" online_school -N -e "select count(*) from users where role=\"ADMIN\""'` | `1` | ☐ |
| 19 | `T` | `git fetch -q && git log --oneline H2..origin/main -- .claude/skills/spring-jwt-auth .claude/agents/reviewer.md` | nimic: skill-ul și agentul n-au fost atinse | ☐ |
| 20 | `T` | `git -C agentic-online-school push -u origin feat/f3a-auth && gh pr create -R TomescuFlavius/agentic-online-school --head feat/f3a-auth --title "F3a: accounts and JWT" --body "Pasul 8"` | URL-ul PR-ului | ☐ |

**PR:** `agentic-online-school`, `feat/f3a-auth`: cazurile tale, numărul de teste, output-ul rândurilor 1–20 și tabelul „la fel / în plus / general?”.

---

Fișa se completează săptămânal, după lecțiile făcute.
