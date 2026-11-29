# PrepTrack — Learnings

Revision notes, one section per week. Each section ends with interview questions: answer them out loud without looking.

---

## Week 1 — Hello, server (29 Nov 2026)

### 1. Client and server
- **Client** asks, **server** answers. My Android apps were always the client. A **server** is a program that starts and then keeps running, **listening** for requests. It never "finishes" like a script, which is why `./gradlew run` looks stuck at ~80% EXECUTING.
- **localhost** = my own machine (address `127.0.0.1`). `http://localhost:8080` = "the program on my machine listening on port 8080".
- **Port** = a numbered "door" on a machine. Only **one process can listen on a port** at a time. Ktor's default is **8080** (macOS calls it `http-alt`). Normal HTTP is 80, HTTPS is 443.
- **`0.0.0.0`** in `Responding at http://0.0.0.0:8080` = listen on every network interface of the machine (localhost included).

### 2. HTTP request and response
**HTTP** (HyperText Transfer Protocol) is the agreed text format for requests and responses.

Request = **method** (GET, POST...) + **path** (`/health`) + **headers** + optional **body**.

Response, as seen with `curl -i`:
```
HTTP/1.1 200 OK                  <- status line: version + status code + reason
Content-Length: 15               <- header: body size in bytes (client knows where body ends)
Content-Type: application/json   <- header: HOW to read the body
                                 <- blank line = headers are over
{"status":"ok"}                  <- body: the data
```
- **Status codes:** 2xx success (200 OK), 4xx client's fault (404 Not Found = no route for that path), 5xx server's fault.
- **Content-Type** matters: without it Ktor sends `text/plain`, and clients (Retrofit, browsers) won't treat the body as JSON. *The body is the data; the Content-Type says how to read it.*
- **API contract** = the exact shape of my responses. JSON values are case-sensitive (`"ok"` ≠ `"OK"`). Changing the contract breaks apps already installed on users' phones.

### 3. Ktor project anatomy (from start.ktor.io)
- **start.ktor.io** = JetBrains' project generator (like Android Studio's New Project wizard; Spring's equivalent is start.spring.io). Basic **Routing** is built into `ktor-server-core`, so no plugin is needed for it.
- `main.kt`: the **entry point**. My project starts through **`io.ktor.server.netty.EngineMain`**, which reads port and modules from config, instead of hard-coding them with `embeddedServer(Netty, port = 8080)`.
- `Routing.kt`: maps **method + path → Kotlin function**, e.g. `get("/health") { ... }`. All routes go inside `routing { }`. Paths are case-sensitive and need the leading `/`.
- `application.yaml`: settings (port, modules) outside the code. YAML here; HOCON (`application.conf`) is the alternative format.
- `logback.xml`: configures **Logback**, the logging library (server equivalent of Logcat formatting).
- `gradle/libs.versions.toml`: **version catalog**, all library versions in one place, referenced as `libs.xxx`.
- `gradlew`: **Gradle Wrapper**, downloads the exact Gradle version the project needs.
- `src/test/kotlin/ServerTest.kt`: sample test (used in Week 4).
- Ktor plugins I saw but skipped: **Resources** = type-safe routing (URL as a Kotlin class, like type-safe Navigation Compose routes). **kotlinx.rpc** = RPC style (call a Kotlin function, the library sends it over the network) instead of REST.

### 4. Writing a route
```kotlin
get("/health") {
    call.respondText(
        text = """{"status":"ok"}""",          // raw string: no escaping of quotes
        contentType = ContentType.Application.Json,
        status = HttpStatusCode.OK             // 200, the default
    )
}
```
- `call` = the current request + response pair (`call.request` in, `call.respond...` out).
- `respondText` is a **suspend** function; the route block runs in a coroutine.
- Hand-written JSON is fragile. From Week 2: ContentNegotiation + kotlinx.serialization, `call.respond(dataClass)`.
- **A running server does not pick up code changes.** Edit → Stop → Run → curl. Development mode (`-Dio.ktor.development=true`, on when run from IntelliJ, off with `./gradlew run`) enables autoreload and detailed errors; never on in production.

### 5. Netty: the engine under Ktor
Before my route runs, someone must: open a **socket** (the OS's handle for a network connection) and **bind** it to port 8080, accept **TCP connections** (reliable two-way byte streams), read raw bytes, **parse** them into an HTTP request, write the response back as bytes, and do it for thousands of connections at once. **Netty** (a battle-tested Java networking library) does all of that.
```
client --bytes over TCP--> Netty (sockets, HTTP parsing) --> Ktor (plugins, routing) --> my get("/health")
```
- Ktor calls this the **engine**, and it is **swappable**: Netty (default), **CIO** (Ktor's pure-Kotlin engine), Jetty, Tomcat. Routes don't change.
- Analogy: **Netty : Ktor = OkHttp : Retrofit**.
- **Event loop model:** old servers used **thread-per-request** (each connection gets a thread, ~1 MB each, idle while waiting, so 10k clients = 10k threads = crash). Netty uses a few **event-loop threads** (~2 × CPU cores) with **non-blocking I/O** ("don't wait, tell me when data is ready"); one thread juggles many connections.
- Analogy: the event loop is like Android's **main thread Looper**. **Never block it.** Ktor runs handlers in coroutines so slow work doesn't freeze the loop (Week 4).

### 6. Debugging lessons from today
- **`java.net.BindException: Address already in use`** = another process already owns port 8080 (here: a leftover server from another terminal). My code was fine (`Application started` was printed before the crash); the environment was the problem.
- Reading a stack trace: **read the first line (exception type + message) first**, then look for frames from my code or the framework's startup (`EngineMain.main`), and skim library internals.
- Find who owns a port: `lsof -i :8080` (list open files; network connections count as files). `LISTEN` = the server owning the port. Lines like `localhost:56825->localhost:http-alt` are **clients** connecting from a temporary **ephemeral port**. Stop it with `kill <PID>` (PID = process id), or `kill -9 <PID>` to force.
- **Exit codes:** `0` success, `1` general error, `128 + signal` = killed by a signal. `143` = SIGTERM (15, what `kill` sends), `130` = SIGINT (2, Ctrl+C), `137` = SIGKILL (9, common in Docker/Kubernetes when out of memory). Gradle reports any non-zero exit as "BUILD FAILED".
- `%` at the end of curl output = zsh saying "no trailing newline", not part of the response.
- Habit: **after a change, first confirm the change is actually live** (restart, one server only) before doubting the logic. My 404 was a typo in the path.
- Run the server **one way at a time** (IntelliJ ▶ *or* terminal), or the second one hits BindException.

### 7. Git for this project
- **`.gitignore`**: commit source, never generated or personal files: `build/`, `.gradle/`, `.kotlin/`, `.idea/`, `*.iml`, `.DS_Store`.
- `git remote add origin <url>`: a **remote** is a named link to another copy of the repo; `origin` = my GitHub copy.
- `git push -u origin main`: `-u` sets **upstream** tracking, so later a plain `git push` works.
- When creating the GitHub repo for an existing local project, don't tick "Add README/.gitignore" (it causes a conflict on first push).
- Three places in git: **working directory** (real files) → **staging area / index** (`git add`) → **commit history** (`git commit`).
- `.gitignore` syntax: one pattern per line; `name/` = folders only; `/name` = repo root only; `*` = any chars except `/`; `**` = any depth; `!pattern` = exception (later lines win); `#` = comment.
- `.gitignore` only affects **untracked** files. Already staged? `git rm -r --cached .` (removes from the index only; without `--cached` it deletes from disk) then `git add .`. Check a rule with `git check-ignore -v <path>`.
- Commit `gradlew` + `gradle/wrapper/` (so anyone can build without installing Gradle); ignore the `.gradle/` cache.
- A branch only exists after the first commit (`src refspec main does not match any` = nothing to push yet).
- `git commit --amend` rewrites the last commit; only for commits **not yet pushed**.
- Config levels: system < global (`~/.gitconfig`) < local (`.git/config`). `git config user.email "..."` without `--global` = this repo only (personal identity here, company identity everywhere else).
- **Two GitHub accounts on one Mac:** one SSH key per account + a `Host` alias in `~/.ssh/config` (`Host github.com-personal`, `HostName github.com`, `IdentityFile ...`, `IdentitiesOnly yes`). Remote URL: `git@github.com-personal:<owner>/<repo>.git`. Test with `ssh -T git@github.com-personal`. An unknown alias falls through to DNS → "Could not resolve hostname".
- SSH auth: server holds the **public key**, sends a challenge, my machine signs it with the **private key** (never leaves the machine). Only ever share the `.pub` file.

### Interview questions (answer out loud)
1. What happens on the server side when a request hits `http://localhost:8080/health`? *(port → Netty accepts the connection and parses HTTP → Ktor routing matches method + path → handler → response: status line, headers, body)*
2. What is the difference between a framework and an engine in Ktor? Why is the engine swappable?
3. How can one server handle 10,000 concurrent connections? *(event loop + non-blocking I/O instead of thread-per-request; coroutines so waiting doesn't hold a thread; look up "C10k problem")*
4. Why do services expose a `/health` endpoint? *(load balancers and Kubernetes poll it; no 200 → stop sending traffic and restart)*
5. Your service won't start in production. How do you debug it? *(read the root exception, separate code from environment: port, config, DB; check ports with lsof/netstat)*
6. REST vs RPC/gRPC? *(REST: URLs are nouns, HTTP methods are verbs, JSON, easy to cache and debug. gRPC: call functions, binary Protobuf, faster, typed schema, common between internal services)*
7. What does exit code 137 mean in a container?
8. How does SSH key authentication work, and why is it safer than a password?
