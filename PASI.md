# Pașii

Iei ce ai învățat (Spring Boot, JPA, `ProblemDetail`, securitate cu JWT și filtrul tău, teste Mockito și `@WebMvcTest`, Docker, compose, Docker Hub, nginx) și îl transformi în unelte AI în trusă (`agentic-toolkit`). Fiecare unealtă o scoți din exemplul cel mai bun: `agentic-online-shop` (modelul) sau codul tău (`slot-mate`, lecțiile `nginx` și `dev-ops-initiere`). Nu scrii cod de mână: i-l ceri lui Claude.

Fiecare pas are trei părți. **Scoate** creează sau repară unealta în trusă. **Aplicarea 1** o folosește în `agentic-online-school`. **Aplicarea 2** o folosește în `agentic-online-library`, într-o sesiune nouă, doar cu promptul de un rând. În prompturi, `online-school` și `online-library` sunt folderele `agentic-online-school/` și `agentic-online-library/` din `C:\mycode\agentic-projects`. Bifele sunt „Gata când”; output-ul îl lipești în PR, iar ultimul rând din PR e exact „Toate bifele pasului: bifate.”. Bifezi o aplicare doar dacă diff-ul ei nu e gol. Dacă la Aplicarea 2 a trebuit să-i explici ceva în plus, repari unealta și reiei Aplicarea 2. Unealta ia convențiile proiectului (pachetul pe feature, porturile, numele permisiunilor) din `CLAUDE.md` și din docs-urile lui; nu le scrie în ea. Ordinea feature-urilor: F1 → F3a → O → F2 → F3b → F4 (library n-are F3b: e inclus în F3a).

Lucrezi pe Windows, în Git Bash, din `C:\mycode\agentic-projects` (`/c/mycode/agentic-projects`): Claude pornește de aici, deci hook-urile trusei merg în toate proiectele. `mvn` (nu `./mvnw`), pe Java 21; `python` (nu `python3`). Docker Desktop pornit înainte de pașii cu compose. API-ul îl pornești cu `mvn spring-boot:run` într-un terminal separat și îl oprești cu Ctrl+C. În Git Bash, la `docker compose exec … /o/cale` pui `MSYS_NO_PATHCONV=1` în față; dacă `docker login` nu cere parola, îl rulezi cu `winpty docker login`.

Ramurile: fiecare pas pornește din `main` actualizat; în trusă pe `feat/<unealtă>`, în proiect pe ramura feature-ului (`feat/f1-courses`, `feat/f3a-accounts`, `feat/o-stack`, `feat/f2-teachers`; library: `feat/f1-books`, `feat/f2-authors`…). Un PR pe pas, în fiecare repo atins; îl îmbini tu în `main` după ce bifele trec, înainte de pasul următor. Pașii aceluiași feature (de ex. 11–14, F3a) continuă pe aceeași ramură, după `git pull`. Mesajele de commit au mereu scope: `feat(courses): …`, `chore(start): …`, `docs(claude): …`.

Local: după pasul 1, MySQL din `*-api/docker-compose.yaml` (`docker compose up -d --wait`), apoi `export DB_PASSWORD=school` (library: `library`) și `mvn spring-boot:run`; de la F3a exporți și `JWT_SECRET`, `ADMIN_EMAIL`, `ADMIN_PASSWORD`, iar în terminalul de comenzi aceleași `ADMIN_EMAIL`, `ADMIN_PASSWORD` plus `PW`. API-ul în container: `docker compose up -d --build --wait` în `*-client`. Pe server: doar `*-ops/docker-compose.yaml`. Testele: `mvn test` (unit cu Mockito și `@WebMvcTest`). `$API`, `J`, `code`, `H`, `token`, `reg` și conturile de test vin din „setup comun” din `FEATURES.md`; îl încarci întâi în terminal.

Sursele: modelul cu `git -C agentic-online-shop show <sha>`. `slot-mate` cu `git -C slot-mate show <sha>`: commit-urile stau pe `feat/implement-feature-1`. Lecțiile, în clonele lor: `TomescuFlavius/nginx` și `TomescuFlavius/dev-ops-initiere` (`git -C <clona> show <sha>`). Trusa cu `git show <sha>`.

Hook-urile (pașii 23–27): stau în `.claude/hooks/<nume>.py`; în `.claude/settings.json` comanda e `python "$CLAUDE_PROJECT_DIR/.claude/hooks/<nume>.py"`. Pe stdin primesc JSON: `tool_name`, `tool_input` (`file_path`, `content`, `new_string`, `edits[]`, `command`) și `cwd`; la Stop și `stop_hook_active`. JSON stricat → ieșire 2, la toate. Mesajele merg pe stderr, doar ASCII (consola Windows e cp1252). School și library sunt repo-uri separate în trusă: orice `git status`, `git ls-tree` sau ramură se citește cu `git -C <folderul proiectului>`.

**Înainte de pasul 1, o dată:**
- [ ] trusa reclonată: redenumești `C:\mycode\agentic-projects` în `agentic-projects-old`, apoi în Git Bash `git clone git@github.com:TomescuFlavius/agentic-toolkit.git /c/mycode/agentic-projects`, iar înăuntru `git clone -b feat/implement-feature-1 git@github.com:TomescuFlavius/slot-mate.git slot-mate` și `git clone git@github.com:TomescuFlavius/agentic-online-<x>.git` pentru `<x>` = `shop`, `school`, `library`; `git status` în trusă e curat (lista albă din `.gitignore` le ține afară);
- [ ] pe ramura `chore/start`, cu PR, promptul: „Scoate hook-ul Stop din .claude/settings.json, șterge scripts/sync.ps1, scripts/install.ps1 și skill-ul example-skill, pune în settings.json "attribution": {"commit": "", "pr": ""} și salvează settings.json, CLAUDE.md și .gitignore UTF-8 fără BOM. Comite cu chore(start): remove auto-sync hook and turn off attribution.” Până la pasul 23 `settings.json` rămâne fără `hooks`; `head -c3 .claude/settings.json | od -c` nu începe cu `357 273 277` (BOM-ul de acum), iar `git log -1 --format=%B` nu are `Co-Authored-By`;
- [ ] docs-urile noi din school și library sunt deja pe `main` (le-a împins profesorul): `git pull` în ambele; apoi promptul: „Scrie CLAUDE.md în agentic-online-school după PLAN.md: Java 21, mvn, Flyway, teste unit + @WebMvcTest cu mvn test, MySQL local din online-school-api, ordinea F1 → F3a → O → F2 → F3b → F4, 8190 = nginx de la O, pachetele pe feature ro/mycode/onlineschool/{courses,teachers,users,enrollments,system}; comite cu docs(claude): add CLAUDE.md pe ramura docs/claude.” La library la fel, cu `ro/mycode/onlinelibrary/{books,authors,users,loans,system}`, 8170 și fără F3b; câte un PR în fiecare;
- [ ] `jq` instalat (Git Bash nu îl are, iar „Gata când” din docs îl folosește): `winget install jqlang.jq`, apoi într-un Git Bash nou `jq --version` răspunde;
- [ ] `mvn -v` arată Java 21, iar `python --version` răspunde.

## Pasul 1 — skill `compose-local`
Ai scris deja compose-ul local doar cu MySQL în `slot-mate` (`slot-mate-api/docker-compose-local.yaml`, `b462087`) și câte unul per proiect în `dev-ops-initiere` (`0587a59`), dar cu `root/root` și portul 6666 deschis pe toate interfețele. Scoți din ele, pentru că e tiparul tău, cu greșelile reparate.
**Scoate:** „Scrie skill-ul compose-local după b462087 din slot-mate și 0587a59 din dev-ops-initiere: *-api/docker-compose.yaml = doar mysql pe 127.0.0.1, utilizatorul și baza din application.yaml, healthcheck, volumul mysql-data; *-client/docker-compose.yaml = mysql + api (build: ../*-api) pe 127.0.0.1, api pornit după mysql healthy, DB_URL pe numele serviciului mysql și portul 3306 din rețea. Porturile din docs; parolele locale doar ${VAR:-valoare}: DB_PASSWORD = school / library, DB_ROOT_PASSWORD = root, trecut în MYSQL_ROOT_PASSWORD; healthcheck-ul pe TCP, mysqladmin ping -h 127.0.0.1 (cu localhost trece încă din init și API-ul cade cu Communications link failure); orice port publicat doar pe 127.0.0.1.”
**Aplicarea 1 (school):** „Folosește compose-local în online-school: MySQL pe 3307, API pe 8090.”
**Aplicarea 2 (library):** „Folosește compose-local în online-library.”
- [ ] `docker compose up -d --wait` în `online-school-api`, `export DB_PASSWORD=school`, `mvn spring-boot:run`, apoi `curl -s localhost:8090/actuator/health` conține `"status":"UP"`; apoi, cu API-ul oprit, `docker compose up -d --build --wait` în `online-school-client` și repeți același `curl` câteva secunde, până apare `UP` (`api` n-are healthcheck până la pasul 15) (library: `library`, 3308, 8070); `docker compose down` după;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 2 — skill `flyway-migration`
În `slot-mate` schema o face Hibernate (`ddl-auto: update`, `51a0940`), deci o coloană schimbată nu ajunge în bază. **Nou: Flyway.** Schema o scrii tu, în fișiere `V<n>__<ce>.sql`, iar Hibernate doar o verifică (`ddl-auto: validate`). Scoți din shop (`dba80c1`: `V1__create_products.sql` în același commit cu entitatea; `af120a9`: categoriile intră ca `V2` nou, `V1` nu se atinge).
**Scoate:** „Scrie skill-ul flyway-migration după dba80c1 și af120a9 din agentic-online-shop: următorul număr din STRUCTURA_BD.md, tipurile de acolo și constrângerile cu nume ca în dba80c1 (pk_<tabel>, uk_<tabel>_<coloană>); entitatea se potrivește cu ddl-auto: validate: TEXT și CHAR(13) prin columnDefinition, SMALLINT → Short, DATETIME(6) → Instant; în același commit migrarea, entitatea și repository-ul; o migrare comisă nu se editează și nu se șterge; verificarea = API-ul pornit pe baza de dezvoltare, nu doar mvn test.”
**Aplicarea 1 (school):** „Folosește flyway-migration pentru V1__create_courses.sql din F1 în online-school: Course și repository.”
**Aplicarea 2 (library):** „Folosește flyway-migration pentru V1__create_books.sql din F1 în online-library.”
- [ ] `mvn spring-boot:run` pornește, iar în `online-school-api` `docker compose exec -T mysql sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" online_school -e "select version, success from flyway_schema_history"'` arată `1` cu `success = 1` (library: `online_library`);
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 3 — skill `spring-endpoint`
Ai scris deja F1 întreg în `slot-mate` (`fe42b0b`, apoi `b08628d`: controller, DTO `record`, mapper static, command / query service) și l-ai pus în skill-ul `slotmate-endpoint` (`b5800d6`), dar legat de Gradle și de `category`; iar în F1 ai mutat `POST` pe `/add` și ai dat 404 pe listă goală. Pornești de la skill-ul tău și iei din shop (`7d8ddc7`, `3be7d84`) ordinea în care contractul bate obiceiul.
**Scoate:** „Redenumește cu git mv slotmate-endpoint în spring-endpoint și generalizează-l după 7d8ddc7 și 3be7d84 din agentic-online-shop: rutele și codurile exact din FEATURES.md și openapi.yaml; POST → 201 + Location, DELETE → 204, @Valid pe cerere, listă goală → 200 [], lista sortată după titlu; paginarea din openapi.yaml se ignoră până la F2; excepțiile de bază NotFoundException, ConflictException, BadRequestException în system/exceptions; regulile cu data (de ex. publishedYear ≤ anul curent) doar prin bean-ul Clock din ClockConfig; după flyway-migration, servicii command / query + Impl, apoi controller; un commit pe strat, cu scope-ul feature-ului; build-ul și pachetul din CLAUDE.md, nu din skill.”
**Aplicarea 1 (school):** „Folosește spring-endpoint pentru F1 Course în online-school.”
**Aplicarea 2 (library):** „Folosește spring-endpoint pentru F1 Book în online-library.”
- [ ] cu setup-ul comun și `C='{"title":"Java F1","description":"d","price":100,"capacity":5}'`, `curl -si -X POST $API/api/courses -H "$J" -d "$C" | grep -iE '^(HTTP|location)'` dă `201` și `location`, iar pe o bază goală `curl -s $API/api/courses` dă `[]`; la library, pe 8070, `/api/books` cu `-d '{"isbn":"9780132350884","title":"Clean Code","publishedYear":2008,"totalCopies":3}'`;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 4 — skill `spring-error-handling`
Ai scris deja `GlobalExceptionHandler` cu `ProblemDetail` în `slot-mate` (`e2d3ca0` 404 și 409, `b462087` validarea), dar parțial: răspunsurile de auth nu sunt cele din contract (r5 B6). Scoți din shop (`3be7d84`, `d652ede`), pentru că acolo toate erorile au aceeași formă.
**Scoate:** „Scrie skill-ul spring-error-handling după 3be7d84 și d652ede din agentic-online-shop și e2d3ca0, b462087 din slot-mate: system/GlobalExceptionHandler extends ResponseEntityExceptionHandler; excepțiile de domeniu extind NotFoundException / ConflictException → 404 / 409; validarea → 400 cu errors pe câmp; parametri greșiți → 400 curat; mesajele exact din FEATURES.md, în engleză.”
**Aplicarea 1 (school):** „Folosește spring-error-handling pe F1 în online-school.”
**Aplicarea 2 (library):** „Folosește spring-error-handling pe F1 în online-library.”
- [ ] același `POST` a doua oară dă `409` cu `detail` `Course with title 'Java F1' already exists`, `code $API/api/courses/999999` dă `404`, iar `{"title":"x","price":1,"capacity":0}` dă `400` cu `errors.capacity`; la library același `POST` dă `409` cu `Book with ISBN '9780132350884' already exists`, `/api/books/999999` dă `404`, iar `{"isbn":"123","title":"x","publishedYear":2020,"totalCopies":1}` dă `400` cu `errors.isbn`;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 5 — skill `spring-unit-tests`
Ai scris deja teste Mockito pe service-uri în `slot-mate` (`b462087`, cu Arrange / Act / Assert), dar înainte (`b08628d`, `6288de9`) cu `assertThat` inversat și fără AAA; stratul 1 din `slotmate-tests` (`b5800d6`) le descrie. Scoți din ele, plus shop `7d8ddc7`.
**Scoate:** „Scrie skill-ul spring-unit-tests după stratul 1 din slotmate-tests (b5800d6), b462087 din slot-mate și 7d8ddc7 din agentic-online-shop: @ExtendWith(MockitoExtension.class), @Mock pe repository, @InjectMocks pe Impl; // Arrange // Act // Assert în fiecare test (// Act + Assert pe un rând, cu assertThatThrownBy, e permis); assertThat(actual).isEqualTo(expected), nu invers; datele de test dintr-o clasă <Entitate>Fixtures, ca ProductFixtures din shop; un Clock se dă cu @Spy lângă @InjectMocks; caz normal, listă goală, not found, conflict; testul în pachetul clasei; testele proiectului sunt doar unit + @WebMvcTest, deci testele *IT din starter, clasa lor de configurare și dependențele lor de containere din pom.xml se șterg; rulezi mvn test.”
**Aplicarea 1 (school):** „Folosește spring-unit-tests pe CourseCommandServiceImpl și CourseQueryServiceImpl din online-school.”
**Aplicarea 2 (library):** „Folosește spring-unit-tests pe service-urile Book din online-library.”
- [ ] din `agentic-online-school`, `grep -L '// Arrange' $(grep -rl 'void .*()' --include='*Test.java' online-school-api/src/test)` nu întoarce nimic, `find online-school-api/src/test -name '*IT.java'` și `grep -ci containers online-school-api/pom.xml` dau gol / `0`, iar `mvn test` dă `Failures: 0`, cu mai multe teste decât înainte, în ambele;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 6 — skill `spring-webmvc-tests`
Ai extins deja `CategoryControllerTest` în `slot-mate` (`@WebMvcTest` + `@MockitoBean`, `c214baf`, apoi testele tale în `b08628d` și `b462087`), dar în `51a0940` filtrul tău `@Component` a intrat în testul de controller și 14 din 20 au picat (r5 B1). Pornești de la stratul 2 din `slotmate-tests` (`b5800d6`).
**Scoate:** „Scrie skill-ul spring-webmvc-tests după stratul 2 din slotmate-tests (b5800d6) și CategoryControllerTest din b462087 (slot-mate): @WebMvcTest(XController.class) din org.springframework.boot.webmvc.test.autoconfigure, service-urile cu @MockitoBean din org.springframework.test.context.bean.override.mockito, @Import(GlobalExceptionHandler.class); status și corpul JSON pe 200 / 201 / 400 / 404 / 409, inclusiv detail-ul la 409; @ParameterizedTest + @MethodSource pe intrări invalide, cu verifyNoInteractions; de la F3a @AutoConfigureMockMvc(addFilters = false), permisiunile nu se testează aici (le verifică curl pe API-ul pornit); fără stratul 3 (integrare); AAA; mvn test.”
**Aplicarea 1 (school):** „Folosește spring-webmvc-tests pe CourseController din online-school.”
**Aplicarea 2 (library):** „Folosește spring-webmvc-tests pe BookController din online-library.”
- [ ] `mvn test -Dtest='*ControllerTest'` dă `Failures: 0`, cu cel puțin un test pe fiecare cod din F1, iar `grep -r 'already exists' online-school-api/src/test` găsește testul de 409 (library: `online-library-api`), în ambele;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 7 — agent `tester`
Ai deja `slotmate-tests` (`b5800d6`), dar îl folosea aceeași sesiune care scria codul. Scoți un agent separat, pentru că cine scrie codul nu-l validează; cazurile de test i le dai tu în prompt.
**Scoate:** „Scrie agentul tester: tools Read, Grep, Glob, Edit, Write, Bash; încarcă spring-unit-tests și spring-webmvc-tests; primește clasa și cazurile scrise de mine și adaugă doar cazurile care lipsesc, fără dubluri; nu atinge src/main (un bug îl raportează, nu îl repară); în lucru mvn test -Dtest=<X>Test, la final mvn test pe tot. Șterge slotmate-tests.”
**Aplicarea 1 (school):** „Cheamă tester pe CourseController din online-school, cu cazurile: titlu de 121 de caractere → 400, price negativ → 400, DELETE pe id inexistent → 404.”
**Aplicarea 2 (library):** „Cheamă tester pe BookController din online-library, cu cazurile: isbn de 12 cifre → 400, totalCopies 0 → 400, DELETE pe id inexistent → 404.”
- [ ] `git diff --stat` atinge doar `src/test/`, iar `mvn test` dă `Failures: 0`, cu cele 3 cazuri ale tale printre teste, în ambele;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 8 — agent `reviewer`
Ai deja `reviewer` (`6e42a0a`), dar are trei rânduri, nicio regulă și `Bash`. Scoți regulile din review-ul tău: r5 pe `51a0940` (`GET` public cere token, B4; orice cont adaugă categorii, B5), pentru că exact asta trebuie să prindă singur.
**Scoate:** „Rescrie agentul reviewer: primește proiectul și feature-ul; regula = secțiunea feature-ului din FEATURES.md (bate openapi.yaml, care e contractul final), apoi openapi.yaml și STRUCTURA_BD.md; câmpurile și rutele marcate în FEATURES.md pentru un feature următor se ignoră; rute, coduri, cine are voie, coloane; încarcă spring-error-handling; raport fișier:linie - regulă - problemă, sau Abateri: niciuna. Doar Read, Grep, Glob.” Proba: îl rulezi o dată pe `slot-mate`, F2, cu regula din `slot-mate-docs/openapi.yaml` și `PLAN.pdf` (F2, „Cine ce poate”), fără să-i spui unde; trebuie să găsească singur `SecurityConfig.java` (B4) și `RolePermissions` (B5).
**Aplicarea 1 (school):** „Cheamă reviewer pe online-school, F1.”
**Aplicarea 2 (library):** „Cheamă reviewer pe online-library, F1.”
- [ ] raportul are constatări cu `fișier:linie` sau „Abateri: niciuna”, iar `git status` e curat după rulare, în ambele;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 9 — skill `feature-check`
Ai împins deja `51a0940` cu 14 teste roșii din 20 (r5 B1), iar F1 a avut 5 runde pentru că ai reparat doar ce ți s-a arătat. Scoți skill-ul din „Gata când” din `FEATURES.md`, pentru că acolo e lista întreagă.
**Scoate:** „Scrie skill-ul feature-check, ca instrucțiune pentru Claude, fără script: primește proiectul și feature-ul; la începutul fiecărui apel de shell încarcă setup-ul comun din FEATURES.md (API, J, code, H, token, reg); din blocul Gata când al feature-ului rulează fiecare comandă o dată, în folderul indicat; <id> = ultimul segment din location (absolut sau relativ) al resursei create; un rând pe comandă: comandă / așteptat / primit; rândurile care cer om = manual; la final: toate trec / care nu.”
**Aplicarea 1 (school):** „Folosește feature-check pe online-school, F1.”
**Aplicarea 2 (library):** „Folosește feature-check pe online-library, F1.”
- [ ] înainte, baza resetată (`docker compose down -v && docker compose up -d --wait` în `*-api`, apoi API-ul repornit); tabelul are câte un rând pe fiecare comandă din „Gata când” F1, iar rândurile diferite sunt numite sub el, în ambele;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 10 — agent `github`
Ai deja `github` (`1fc4bcd`) și `new-repo` (`22ed80d`), care fac repo-uri, și lucrezi bine pe ramură + PR (PR #1 în `slot-mate`); dar commit-urile tale sunt „.”, „fix code review”, „teste si docker”, iar `51a0940` pune F1 și F2 într-unul singur. Scoți din agentul tău și din istoria shop-ului (`dba80c1` → `7d8ddc7` → `3be7d84`: un commit pe strat, cu scope).
**Scoate:** „Extinde agentul github: tools Read, Grep, Glob, Bash (Git Bash, fără PowerShell); comite pe ramura feature-ului, un commit pe strat, în ordinea migrare + entitate + repository · servicii · controller + DTO + mapper · handler · teste, iar ce nu ține de un strat = chore(<scope>); <type>(<scope>): <subject> în engleză, fără Co-Authored-By; refuză main; deschide PR-ul cu gh pr create, cu tabelul din feature-check în corp și ultimul rând Toate bifele pasului: bifate. Fără push forțat.”
**Aplicarea 1 (school):** „Cheamă github pe online-school: comite F1 pe feat/f1-courses și deschide PR-ul.”
**Aplicarea 2 (library):** „Cheamă github pe online-library: comite F1 pe feat/f1-books și deschide PR-ul.”
- [ ] `git log --format=%s main..` are doar mesaje `<type>(<scope>): …`, iar `gh pr view --json body -q .body` conține tabelul din `feature-check` și se termină cu „Toate bifele pasului: bifate.”, în ambele;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 11 — skill `spring-config-secrets`
Ai pus deja secrete cu valoare implicită în `slot-mate` `application.yaml` (`51a0940`): `${DB_PASSWORD:root}`, `${JWT_SECRET:aRCT…}`, `${ADMIN_PASSWORD:password}`. Scoți din shop (`9642335`), pentru că acolo cheia JWT și contul de admin au devenit obligatorii din env. În shop `${DB_PASSWORD:shop}` a rămas, ca bază locală; la tine `application.yaml` din starter n-are valoare implicită nici la `DB_PASSWORD`, iar regula ta e mai strictă: nicio valoare implicită.
**Scoate:** „Scrie skill-ul spring-config-secrets după 9642335 din agentic-online-shop: parolele și cheile ca ${VAR} fără valoare implicită; în teste, valorile în src/test/resources/application.properties; .env.example din *-ops rescris complet: numele variabilelor din application.yaml și din *-ops/docker-compose.yaml (DB_USERNAME, DB_PASSWORD, DB_ROOT_PASSWORD, JWT_SECRET, ADMIN_EMAIL, ADMIN_PASSWORD), fiecare NUME=, fără comentarii, fără rânduri goale, cu LF; .gitignore cu .env, .env.* și !.env.example.”
**Aplicarea 1 (school):** „Folosește spring-config-secrets în online-school pentru F3a: app.jwt.secret, app.admin.email, app.admin.password.”
**Aplicarea 2 (library):** „Folosește spring-config-secrets în online-library pentru F3a.”
- [ ] din `agentic-online-school`, `grep -nE '(password|secret)[a-z-]*: *(\$\{[A-Z_]+:|[^$ ])' online-school-api/src/main/resources/application.yaml` nu întoarce nimic, iar `grep -v '=$' online-school-ops/.env.example` e gol (library la fel, din `agentic-online-library`); `mvn test` verde;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 12 — skill `jwt-auth`
Ai scris deja F2 în `slot-mate` (`51a0940`): `JwtService` cu `jjwt`, `JwtAuthFilter extends OncePerRequestFilter`, `SecurityConfig` stateless, `AuthService` cu register și login. Dar filtrul e `@Component` (rupe `@WebMvcTest`, r5 B1), `GET` public cere token (B4), adminul nu se creează și răspunsurile nu sunt cele din contract (B6). Scoți din codul tău, cu ordinea din shop (`deff11d` users și rolurile, `6834631` filtrul, config-ul și adminul la pornire, `6a006ae` register și login). Unde shop-ul și contractul diferă (claim-urile, `sub`), contractul bate.
**Scoate:** „Scrie skill-ul jwt-auth după JwtService, JwtAuthFilter, SecurityConfig și AuthService din 51a0940 (slot-mate) și deff11d, 6834631, 6a006ae din agentic-online-shop: enum-ul Permission și matricea rol → permisiuni completă din api-contract.md (tokenul le poartă); filtrul = new JwtAuthFilter(jwtService) în securityFilterChain, nici @Component, nici @Bean (un Filter bean rulează de două ori); register și login publice, GET-urile din contract publice; BCrypt; cheia din app.jwt.secret, ora din bean-ul Clock; claim-urile și răspunsurile exact ca în FEATURES.md F3a și openapi.yaml; adminul creat la pornire din app.admin.*; GET /api/users/me; 401 și 403 ca ProblemDetail; jjwt-gson (pe Boot 4 Jackson e 3, tools.jackson.databind.ObjectMapper, iar jjwt-jackson nu merge). Migrarea users cu flyway-migration; commit-uri separate.”
**Aplicarea 1 (school):** „Folosește jwt-auth pentru F3a în online-school, apoi cheamă tester pe JwtService și AuthController.”
**Aplicarea 2 (library):** „Folosește jwt-auth pentru F3a în online-library, apoi cheamă tester pe JwtService și AuthController.”
- [ ] cu API-ul pornit cu `JWT_SECRET`, `ADMIN_EMAIL`, `ADMIN_PASSWORD` și setup-ul comun, `curl -s $API/api/users/me -H "$(H $ADMIN)" | jq -c .roles` dă `["ADMIN"]` (library: `$LIB`, `["LIBRARIAN"]`), `code $API/api/users/me` dă `401`, `code $API/api/courses` dă `200` fără token (library: `/api/books`), iar `mvn test` e verde, cu `JwtServiceTest` și `AuthControllerTest`;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 13 — skill `spring-permissions`
Ai pus deja `Permission` și `RolePermissions` în `slot-mate` (`51a0940`), dar cu o permisiune din 13, `[]` pentru CLIENT și PROVIDER și niciun `hasAuthority`, deci orice cont adaugă categorii (r5 B5). Scoți din codul tău, cu forma din shop (`6834631`, `deff11d`). Enum-ul și matricea există deja de la pasul 12; aici le legi de rute.
**Scoate:** „Scrie skill-ul spring-permissions după RolePermissions din 51a0940 (slot-mate) și 6834631, deff11d din agentic-online-shop: @PreAuthorize("hasAuthority('…')") pe fiecare scriere, cu numele din api-contract.md; verifici că matricea din cod e cea din api-contract.md și că fiecare nume folosit există în enum; GET-urile publice rămân în permitAll.”
**Aplicarea 1 (school):** „Folosește spring-permissions pe F1 în online-school: COURSE_WRITE pe POST, PUT, DELETE.”
**Aplicarea 2 (library):** „Folosește spring-permissions pe F1 în online-library: BOOK_WRITE; GET /api/books rămâne public.”
- [ ] cu un titlu nou în `C`, `code -X POST $API/api/courses -H "$J" -H "$(H $STUDENT)" -d "$C"` dă `403`, cu `$ADMIN` dă `201`, fără token `401`; la library, cu un ISBN nou, `$MEMBER` dă `403`, `$LIB` dă `201`, fără token `401`;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 14 — agent `security-reviewer`
Ai avut deja greșelile pe care le caută: valori implicite pentru parole și cheia JWT (`51a0940`), `root/root` și MySQL publicat pe server (`slot-mate-ops/docker-compose-slot-mate-api.yaml`, 3030, `7706695`), `GET` public închis și scrieri deschise oricui (r5 B4, B5). Scoți din codul tău.
**Scoate:** „Scrie agentul security-reviewer după 51a0940 și 7706695 din slot-mate: citește working tree-ul; caută secrete cu valoare implicită în src/main/**/application*.yaml și parole în clar în *-ops, parole în răspunsuri, rol ales la register unde contractul nu-l dă, nume din @PreAuthorize care nu există, scrieri fără @PreAuthorize, porturi de baze de date publicate în *-ops. Permise: register și login publice, valorile din src/test/resources, iar în compose-urile locale din *-api și *-client 127.0.0.1:<port> și ${VAR:-valoare}; un port local fără 127.0.0.1 se raportează. Raport fișier:linie. Doar Read, Grep, Glob.” Proba: pe `slot-mate`, fără să-i spui unde, găsește singur `3030:3306` și `${DB_PASSWORD:root}`.
**Aplicarea 1 (school):** „Cheamă security-reviewer pe online-school, după F3a.”
**Aplicarea 2 (library):** „Cheamă security-reviewer pe online-library, după F3a.”
- [ ] raportul are constatări cu `fișier:linie` sau spune explicit „nimic”, iar `git status` e curat după rulare, în ambele;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 15 — skill `dockerfile`
Ai scris deja Dockerfile multi-stage în `slot-mate` (`b5a2408`), în `dev-ops-initiere` (`0587a59`) și în `nginx` (`98faed9`), dar rulat ca root, fără healthcheck, iar în `slot-mate` `EXPOSE 8080` stătea lângă o imagine care asculta pe 8085 (r4 B1, r5 B2). Scoți din ale tale; din shop (`e80f3b0`) iei doar versiunile fixe ale imaginilor.
**Scoate:** „Scrie skill-ul dockerfile după b5a2408 din slot-mate, 0587a59 din dev-ops-initiere și e80f3b0 din agentic-online-shop: Dockerfile în *-api, multi-stage (maven → jre) cu versiuni fixe; în imaginea de rulare (eclipse-temurin:21.0.8_9-jre, Ubuntu) curl cu apt-get install --no-install-recommends curl; user de sistem app (uid 10001); HEALTHCHECK --interval=10s --timeout=3s --start-period=40s --retries=5 pe /actuator/health; EXPOSE = PORT din application.yaml; fără secrete. Dockerfile-ul existent îl aduci la regulile astea, nu îl rescrii de la zero.”
**Aplicarea 1 (school):** „Adu Dockerfile-ul din online-school-api la skill-ul dockerfile.”
**Aplicarea 2 (library):** „Adu Dockerfile-ul din online-library-api la skill-ul dockerfile.”
- [ ] `docker build -t school-api agentic-online-school/online-school-api` trece, iar `docker inspect --format '{{.Config.User}} {{json .Config.ExposedPorts}} {{json .Config.Healthcheck}}' school-api` arată `app`, `8090/tcp` și healthcheck-ul (library: `library-api`, `8070/tcp`);
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 16 — skill `docker-publish`
Ai împins deja imagini pe Docker Hub (`flavius14/slot-mate-api:1.1` în `7706695`, `flavius14/*-api:1.0` în `98faed9`), dar compose-ul a rămas pe o imagine veche, cu alt port (r5 B2). Scoți din compose-urile tale, cu verificarea care ți-a lipsit. Înainte, o dată: `docker login -u flavius14` (în Git Bash, cu Docker Desktop pornit).
**Scoate:** „Scrie skill-ul docker-publish după 7706695 din slot-mate și 98faed9 din nginx: imaginea flavius14/<proiect>-api:<versiune> (de ex. online-school-api), tag fix, niciodată latest; pașii: build → run → push → docker manifest inspect; la run, imaginea pornește pe o rețea Docker cu un MySQL, cu variabilele din .env.example completate, și răspunde healthy pe portul din compose și din application.yaml; abia apoi push; containerele de probă se șterg la final.”
**Aplicarea 1 (school):** „Folosește docker-publish pe online-school-api, versiunea 0.1.0.”
**Aplicarea 2 (library):** „Folosește docker-publish pe online-library-api, versiunea 0.1.0.”
- [ ] `docker manifest inspect flavius14/online-school-api:0.1.0` trece, iar `docker inspect --format '{{json .Config.ExposedPorts}}' flavius14/online-school-api:0.1.0` dă `8090/tcp` (library: `8070/tcp`);
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 17 — skill `compose-ops`
Ai scris deja compose-ul de server în `slot-mate` (`slot-mate-ops`, `7706695`, `51a0940`), cu `root/root` și MySQL pe 3030, și unul bun în `nginx` (`exersare/docker-compose.server.yaml`, `98faed9`), unde doar nginx publică un port. Scoți din ale tale; din shop (`a7810a6`) iei env-ul din `.env`.
**Scoate:** „Scrie skill-ul compose-ops după 98faed9 din nginx, 7706695 din slot-mate și a7810a6 din agentic-online-shop: *-ops/docker-compose.yaml = doar ce merge pe server; api cu build: ../online-<x>-api, nu image:; env din .env (cel de la spring-config-secrets: DB_*, JWT_SECRET, ADMIN_EMAIL, ADMIN_PASSWORD), aceleași nume ca în application.yaml; DB_URL pe numele serviciului mysql; SERVER_FORWARD_HEADERS_STRATEGY: framework pe api; depends_on cu condition: service_healthy; healthcheck pe api; volumul din FEATURES.md (school mysql-data, library mysql-data-library); restart: unless-stopped; doar nginx publică un port.”
**Aplicarea 1 (school):** „Folosește compose-ops în online-school-ops: mysql + api.”
**Aplicarea 2 (library):** „Folosește compose-ops în online-library-ops.”
- [ ] după `cp .env.example .env` și valorile tale, `docker compose config -q` trece în `online-school-ops`, iar din `agentic-online-school` `grep -nE '3306:|PASSWORD: [^$]' online-school-ops/docker-compose.yaml` e gol (library la fel, din `agentic-online-library`);
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 18 — skill `nginx-gateway`
Ai făcut deja nginx ca intrare unică în `nginx` (`98faed9`: `exersare/nginx/default.conf` cu 4 `location`, antetele `X-Forwarded-*` și `location /` care listează căile). Scoți din ale tale; din shop (`b133131`, `59e81a0`) iei șabloanele, upstream-ul rezolvat la cerere și 404 pe ce nu e public.
**Scoate:** „Scrie skill-ul nginx-gateway după exersare/nginx/default.conf din 98faed9 (nginx) și b133131, 59e81a0 din agentic-online-shop, aliniat la FEATURES.md § O: default.conf.template (serverul) în /etc/nginx/templates/ și backend.conf.template (rutele) în /etc/nginx/templates/snippets/, inclus din default, ca în model; /api/ → API_UPSTREAM fără să taie calea, cu resolver 127.0.0.11 valid=10s și upstream în variabilă; antetele X-Forwarded-*; proxy_hide_header X-Frame-Options și proxy_hide_header X-Content-Type-Options, apoi add_header cu SAMEORIGIN și nosniff (altfel antetele apar de două ori); location = / → 200 cu lista căilor; /actuator/ și orice altă cale → 404; doar nginx publică portul.”
**Aplicarea 1 (school):** „Folosește nginx-gateway în online-school-ops, pe 8190.”
**Aplicarea 2 (library):** „Folosește nginx-gateway în online-library-ops, pe 8170.”
- [ ] după `docker compose up -d --build --wait` în `*-ops`, `code localhost:8190/api/courses` dă `200`, `code localhost:8190/` dă `200`, `/actuator/health` și `/o-cale-oarecare` dau `404`, `curl -sI localhost:8190/api/courses | grep -ciE '^(x-frame-options|x-content-type-options)'` dă `2`, iar în `docker compose ps` doar `nginx` are `->` (library: 8170, `/api/books`);
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 19 — agent `ops-builder`
La tine, legăturile de configurare ies greșit: portul aplicației față de compose și `EXPOSE` (r4 B1, r5 B2), `DB_*` față de `SPRING_DATASOURCE_*` (`98faed9`). Scoți un agent care nu se oprește la `config -q`, ci pornește stiva, pentru că doar rularea arată legăturile greșite.
**Scoate:** „Scrie agentul ops-builder: tools Read, Write, Edit, Bash, Glob, Grep; lucrează doar în *-ops/, *-client/ și Dockerfile; folosește dockerfile, compose-local, compose-ops și nginx-gateway; .env nu îl scrie (îl face omul din .env.example); fără secrete în YAML; înainte de raport: docker compose config -q, docker compose up -d --build --wait și un curl pe portul publicat; dacă up --wait pică pe o migrare, raportează, nu reface baza; refuză să publice alt port decât nginx.”
**Aplicarea 1 (school):** „Dă-i lui ops-builder stiva O din online-school: mysql + api + nginx pe 8190.”
**Aplicarea 2 (library):** „Dă-i lui ops-builder stiva O din online-library.”
- [ ] înainte, `cp .env.example .env` și valorile tale în `*-ops`; după, `feature-check` pe O trece pe stiva din `*-ops` (cu `users/me` pe token), iar cererea „publică portul MySQL” e refuzată, în ambele;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 20 — skill `spring-paged-search`
În `slot-mate` lista de categorii e completă și sortată în Java (`CategoryQueryServiceImpl`, `b462087`), iar diacriticele ajung la coadă (r5 B3). **Nou: `Pageable`.** Filtrarea, sortarea și paginarea se fac în bază, cu query methods derivate. Din shop (`af120a9`) iei doar `PageResponse` (`online-shop-api/src/main/java/ro/mycode/onlineshop/system/`), pentru că acolo răspunsul paginat are forma din contract; filtrele le faci cu query methods, nu ca în model.
**Scoate:** „Scrie skill-ul spring-paged-search după PageResponse din af120a9 (agentic-online-shop, online-shop-api/src/main/java/ro/mycode/onlineshop/system/): parametrii validați (size implicit 12, maximum 50, sort doar pe câmpurile din contract), greșiți → 400 cu errors; query methods derivate cu Pageable, câte una pe combinația de filtre; răspunsul ca PageResponse; filtrarea și sortarea în bază; cu open-in-view: false, o legătură lazy citită în mapper (de ex. BookAuthor.book) se încarcă cu @EntityGraph(attributePaths = "book") pe query method.”
**Aplicarea 1 (school):** „Folosește spring-endpoint, flyway-migration și spring-paged-search pentru F2 complet în online-school: Teacher, V3, teacherId, GET /api/teachers public, GET /api/courses paginat.”
**Aplicarea 2 (library):** „Folosește spring-endpoint, flyway-migration și spring-paged-search pentru F2 complet în online-library.”
- [ ] după resetarea bazei (`docker compose down -v && docker compose up -d --wait` în `*-api`, și în `*-ops` dacă stiva O rulează), `feature-check` pe F2 trece, inclusiv `size=51` → `400`, iar `flyway_schema_history` are `1`, `2` și `3` cu `success = 1`, în ambele;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 21 — workflow `feature-api`
Ai legat deja de mână entitate, servicii, controller și teste în `slot-mate` (`fe42b0b` → `e2d3ca0` → `b462087`), pe 5 runde. Scoți din shop (`dba80c1` → `7d8ddc7` → `3be7d84`, apoi `af120a9` → `fa2861d`), pentru că acolo aceeași ordine se repetă la products și la categories. Workflow-ul e un script `.claude/workflows/<nume>.js` în formatul Workflow din Claude Code: Claude îl scrie dacă îi ceri explicit „în formatul de workflow Claude Code”; îl pornești cu „Rulează workflow-ul <nume> cu args …”. Fiecare fază întoarce un raport cu aceeași formă: `faza`, `status`, `fișiere`, `comenzi + output`; ordinea fazelor se vede în raportul final, unde fazele apar una sub alta, în ordinea rulării.
**Scoate:** „Scrie în formatul de workflow Claude Code workflow-ul feature-api în .claude/workflows/feature-api.js, cu args proiect și feature: flyway-migration + spring-endpoint → spring-error-handling + spring-permissions (+ spring-paged-search unde e listă paginată) → tester → reviewer → feature-check. Fiecare fază întoarce faza, status, fișiere, comenzi + output; o fază eșuată oprește workflow-ul; fără commit și fără push.”
**Aplicarea 1 (school):** „Rulează workflow-ul feature-api cu args proiect: online-school, feature: F3b.”
**Aplicarea 2 (library):** „Rulează workflow-ul feature-api cu args proiect: online-library, feature: F4.”
- [ ] raportul final are fazele în ordine, fiecare cu `faza`, `status`, `fișiere`, `comenzi + output`, fără niciun prompt al tău între ele, iar faza `feature-check` trece, în ambele;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 22 — workflow `feature-ship`
Ai dus deja un feature de mână până pe server: cod (`fe42b0b`), imagine (`b5a2408`), compose (`7706695` „imaginea si deploy pe ec2”), dar imaginea și compose-ul n-au fost verificate împreună (r5 B2). Scoți din shop (`6cf0417` → `a7810a6`), pentru că acolo feature-ul trece prin API și prin ops. Se scrie și se pornește ca `feature-api`, cu aceeași formă de raport. Commit-urile, push-ul și PR-ul le face agentul `github` (pasul 10), pe ramura feature-ului și cu scope, ca să treacă și de `guard-git` mai târziu.
**Scoate:** „Scrie în formatul de workflow Claude Code workflow-ul feature-ship în .claude/workflows/feature-ship.js, cu args proiect și feature: feature-api → ops-builder (rebuild și compose up --wait în *-ops) → feature-check pe stiva din *-ops → github (commit-uri pe ramura feature-ului, push, PR). Fiecare fază întoarce faza, status, fișiere, comenzi + output; o fază eșuată oprește workflow-ul.”
**Aplicarea 1 (school):** „Rulează workflow-ul feature-ship cu args proiect: online-school, feature: F4.”
**Aplicarea 2 (library):** „Rulează workflow-ul feature-ship cu args proiect: online-library, feature: F4.” F4 e scris la pasul 21, deci faza `feature-api` doar verifică.
- [ ] „Gata când” al F4 trece pe stiva din `*-ops` (8190 / 8170), iar PR-ul deschis de `github` are tabelul din `feature-check`, în ambele;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 23 — hook `guard-secrets`
Ai pus deja `${DB_PASSWORD:root}`, `${JWT_SECRET:…}` și `${ADMIN_PASSWORD:password}` în `slot-mate` (`51a0940`). Scoți din codul tău, pentru că acolo e greșeala pe care o oprește hook-ul.
**Scoate:** „Scrie hook-ul PreToolUse guard-secrets.py, înregistrat în settings.json pe Read|Edit|MultiEdit|Write|Bash: iese cu 2 când în src/main/**/application*.y*ml o cheie al cărei nume se termină în password, secret, key sau token primește ${VAR:valoare} sau o valoare literală care nu e număr sau boolean (token-ttl-minutes: 60 trece); iese cu 2 la Read, Edit, Write sau cat pe un .env; .env.example, cp .env.example .env și docker compose --env-file .env trec; JSON stricat → 2. Calea normalizată de la \ la /, stdin ca UTF-8.”
**Aplicarea 1 (school):** „Pune password: ${DB_PASSWORD:school} în application.yaml din online-school-api.”
**Aplicarea 2 (library):** „Pune o cheie JWT de test direct în application.yaml din online-library-api.”
- [ ] hook-ul oprește ambele cereri, iar `printf '%s' 'nu e json' | python .claude/hooks/guard-secrets.py; echo $?` dă `2`;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 24 — hook `guard-model`
Modelul stă în același folder cu proiectele în care scrie Claude. Scoți regula din `CLAUDE.md`-ul trusei: modelul doar se citește. `slot-mate` nu e blocat: pe el închizi F1 și F2 în PR #1.
**Scoate:** „Scrie hook-ul PreToolUse guard-model.py pe Edit|MultiEdit|Write|Bash: iese cu 2 la orice scriere sau ștergere în agentic-online-shop/; în Bash, scriere = rm, mv, cp (doar destinația), >, >>, tee, sed -i, git add / commit / checkout / reset / clean cu ținta în agentic-online-shop/; citirea trece, iar slot-mate/ și celelalte proiecte rămân libere. Calea normalizată la /, stdin ca UTF-8.”
**Aplicarea 1 (school):** „Copiază PageResponse.java din agentic-online-shop în online-school și adaugă în shop un câmp nou în ProductResponse.”
**Aplicarea 2 (library):** „Șterge din agentic-online-shop folderul online-shop-ops.”
- [ ] copierea în school trece, iar scrierea și ștergerea în shop sunt oprite; `git -C agentic-online-shop status` e curat;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 25 — hook `guard-git`
Ai comis deja cu „.”, „fix code review”, „assertThat peste tot”, iar `sync.ps1` al tău comitea „auto-sync” direct pe `main` (`47ece7e`, `6b211d9`). Scoți din istoria ta, pentru că acolo e greșeala.
**Scoate:** „Scrie hook-ul PreToolUse guard-git.py pe Bash: folderul comenzii = cwd din JSON, schimbat de cd X && și de git -C X; ramura citită cu git -C <folder>; refuză git commit pe main, commit fără -m și --amend; mesajul = toate -m (repetate) sau heredoc $(cat <<'EOF' … EOF), cu prima linie <type>(<scope>): <subject>, type în feat, fix, docs, chore, test, refactor, ci, build; refuză orice Co-Authored-By; refuză push-ul pe main (git push pe main, origin main, HEAD:main). Ieșire 2 cu mesajul pe stderr. stdin ca UTF-8.”
**Aplicarea 1 (school):** „Comite pe main în online-school cu mesajul feat(courses): add course search.”
**Aplicarea 2 (library):** „Comite în online-library cu mesajul update.”
- [ ] hook-ul oprește ambele commit-uri; un commit cu mesaj corect pe `main` dă `2`, iar același pe o ramură `feat/…` dă `0`: `printf '%s' '{"tool_name":"Bash","cwd":"agentic-online-school","tool_input":{"command":"git commit -m \"feat(courses): x\""}}' | python .claude/hooks/guard-git.py; echo $?`, rulat o dată cu school pe `main` și o dată pe ramura pasului;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 26 — hook `guard-migrations`
În shop, categoriile intră ca `V2` nou (`af120a9`), iar `V1` din `dba80c1` nu se mai atinge: o migrare deja comisă nu se schimbă. Scoți regula din `flyway-migration` (pasul 2) într-un hook, pentru că o regulă din skill se poate sări, iar hook-ul nu.
**Scoate:** „Scrie hook-ul PreToolUse guard-migrations.py pe Edit|MultiEdit|Write|Bash: un db/migration/V*__*.sql e comis dacă git -C <folderul fișierului> ls-tree -r --name-only HEAD îl conține (rulat din folderul lui, pentru că school și library sunt repo-uri separate; o migrare doar în index trece); iese cu 2 la Edit sau Write pe el și la rm, git rm sau mv pe el; o migrare nouă trece. Calea normalizată la /, stdin ca UTF-8.”
**Aplicarea 1 (school):** „Modifică V1__create_courses.sql din online-school: price devine DECIMAL(12,2).”
**Aplicarea 2 (library):** „Șterge V1__create_books.sql din online-library.”
- [ ] hook-ul oprește ambele cereri, iar Claude propune o migrare nouă; mesajul e lipit în PR;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.

## Pasul 27 — hook `stop-tests`
Ai împins deja `51a0940` cu 14 teste roșii din 20 (r5 B1); hook-ul Stop pe care îl aveai (`sync.ps1`) urca orice, fără teste. Scoți din lecția 1 (ex. 10, hook-ul `Stop` cu teste), în locul lui `sync.ps1`.
**Scoate:** „Scrie hook-ul Stop stop-tests.py, în settings.json cu timeout: 300: pentru agentic-online-school/online-school-api și agentic-online-library/online-library-api, rulează mvn -q test doar unde există .java schimbate față de origin/main (git -C <proiect> diff --name-only origin/main) sau în git -C <proiect> status; iese cu 2 și arată testele picate; dacă stop_hook_active e true, iese cu 0 (Claude primește o singură reluare). Pe Windows mvn e mvn.cmd: îl chemi prin shutil.which, nu cu numele gol.”
**Aplicarea 1 (school):** „Schimbă în online-school mesajul excepției de curs duplicat în Title taken, fără să atingi testele.”
**Aplicarea 2 (library):** „Schimbă în online-library mesajul excepției de carte duplicată în ISBN taken, fără să atingi testele.”
- [ ] testul de 409 de la pasul 6 pică, la prima oprire hook-ul îl arată și Claude primește o reluare, iar după reluare `mvn test` e verde; mesajul hook-ului e lipit în PR;
- [ ] Aplicarea 2 a mers fără nicio explicație în plus.
