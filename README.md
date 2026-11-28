# CodeComprehension — AI Code Reviewer & Coding Mentor

> **"Understand your code. Don't just fix it."**

CodeComprehension is an educational, production-grade AI code reviewer and coding mentor built with a **Python Flask app-factory backend** and a custom developer interface. It prioritizes developer learning over passive code generation through progressive hints, deterministic static analysis, true containerized sandbox isolation, and clear algorithmic insights with zero hardcoded outputs.

The project has two parts:

| Part | What it is | Tools |
| :--- | :--- | :--- |
| **A. The Application** | The AI code reviewer and coding mentor | Python, Flask, SQLite, HTML/CSS/JavaScript, Gemini, OpenAI |
| **B. The DevSecOps Pipeline** | Automated build, scan, test and deployment | Git, Jenkins, Docker, Trivy, Kubernetes, kubectl |

---

## 📑 Table of Contents

1. [Key Architecture & Capabilities](#-key-architecture--capabilities)
2. [Technology Stack](#️-technology-stack)
3. [Project Structure](#-project-structure)
4. [Environment Configuration Reference](#-environment-configuration-reference)
5. [Installation & Running](#-installation--running)
   - [Option 1: Local Python](#option-1-run-locally-with-python)
   - [Option 2: Docker](#option-2-run-with-docker)
   - [Option 3: Jenkins + Kubernetes](#option-3-full-devsecops-path-jenkins--kubernetes)
6. [DevSecOps Pipeline](#-devsecops-pipeline)
7. [Kubernetes Deployment](#️-kubernetes-deployment)
8. [Automated Testing](#-automated-testing--anti-hardcoding-suite)
9. [API Endpoint Reference](#-api-endpoint-reference-apiv1)
10. [Troubleshooting](#-troubleshooting)
11. [Limitations & Future Work](#️-limitations--future-work)
12. [Documentation](#-documentation)

---

## 🌟 Key Architecture & Capabilities

```mermaid
graph TD
    Client["Browser UI (Vanilla JS & CSS)"] -->|HTTP / JSON + CSP + Rate Limiting| FlaskApp["Flask Application Factory (app.py)"]
    
    subgraph Core Engine
        FlaskApp --> Redactor["Secret Redactor (analyzer/secret_redactor.py)"]
        FlaskApp --> StaticAST["Static & AST Analyzers (Python AST / Heuristic Outline)"]
        FlaskApp --> AIProviders["AI Provider Layer (Offline / Gemini / OpenAI)"]
        FlaskApp --> DB["SQLite WAL + PRAGMA user_version (database.py)"]
    end
    
    subgraph Execution Security
        FlaskApp --> Sandbox["Docker Isolated Containers (tmpfs /work, --network none, --read-only, cap-drop ALL)"]
    end
```

### 1. Server-Enforced Progressive Hint Progression
- Prevents instant spoiler answers. Students are guided progressively:
  - **Hint 1: Gentle Clue** (directs attention to the logical block)
  - **Hint 2: Directional Guidance** (narrows down edge cases and variable state)
  - **Hint 3: Strong Hint** (concrete algorithmic adjustment)
- **Anti-Bypass Security Gate**: The `/api/v1/solution` endpoint enforces server-side validation against the review database. Attempting to retrieve a solution prematurely returns `HTTP 403 Forbidden` (`HINTS_INCOMPLETE`). Skipping hint levels returns `HTTP 400 Bad Request`.

### 2. Multi-Stage Static & AST Analysis
- Deterministic inspection across Python, C++, C, Java, and JavaScript.
- Identifies syntax errors (with exact line/column indicators), undefined variables, off-by-one loops, negative array initialization bugs, dangerous mutable defaults, and unsafe dictionary lookups.
- Python is analyzed via native Python `ast`. Non-Python languages (C, C++, Java, JavaScript) use a labeled heuristic structural outline (`structure_type: "heuristic_structural_outline"`) and are never fed into Python's AST parser.

### 3. Genuinely Isolated Docker Sandbox Execution
Untrusted user code runs strictly inside ephemeral, unprivileged Docker containers. The Flask backend **never executes submitted code in the host process**.

#### Language Matrix & Pinned Container Images

| Language | Pinned Docker Tag | Compiler / Runtime | Compile Timeout | Run Timeout | Memory Bound | Isolation Features |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Python** | `python:3.12-alpine` | CPython 3.12 | N/A (interpreted) | 5.0s | 128MB | cgroups, tmpfs `/work`, network none |
| **JavaScript** | `node:18-alpine` | Node.js 18 V8 | N/A (interpreted) | 5.0s | 128MB | cgroups, tmpfs `/work`, network none |
| **Java** | `eclipse-temurin:17-jdk-alpine` | OpenJDK HotSpot 17 | 10.0s | 5.0s | 256MB | cgroups, tmpfs `/work`, network none |
| **C** | `gcc:13.2.0` | GCC 13.2 (`gcc -O2`) | 10.0s | 5.0s | 128MB | cgroups, tmpfs `/work`, network none |
| **C++** | `gcc:13.2.0` | G++ 13.2 (`g++ -O2 -std=c++17`) | 10.0s | 5.0s | 128MB | cgroups, tmpfs `/work`, network none |

#### Sandbox Security Architecture & Deliberate Trade-offs
Containers are launched with strict Linux isolation primitives:
- `--network none` (inbound and outbound networking completely blocked)
- `--read-only` (container root filesystem is 100% read-only)
- `--user 1000:1000` (non-root execution; unprivileged UID)
- `--cpus 1.0` and `--memory 128m` (strict compute and memory bounds)
- `--pids-limit 32` (fork-bomb and thread exhaustion prevention)
- `--cap-drop ALL` and `--security-opt no-new-privileges` (all kernel capabilities stripped)
- **Filesystem & Execution Trade-off**: Rather than mounting host directories into the container (which exposes host filesystem permissions and paths), execution uses an in-container RAM tmpfs:
  `--tmpfs /work:rw,exec,nosuid,size=32m,uid=1000,gid=1000,mode=1777` with `--workdir /work`.
  Source code is injected via base64 decoding directly inside the container tmpfs. While `exec` is permitted on `/work` so that native compilers (`gcc`, `g++`, `javac`) can compile and execute their output binaries in memory, the root filesystem remains strictly read-only, capabilities are dropped, networking is disabled, and the container is automatically destroyed after execution (`--rm`).

#### Docker Availability & Error Semantics
- **Program execution errors** (e.g. syntax errors, segfaults, runtime exceptions, timeouts) return **HTTP 200** with an informative `status` field (`COMPILE_ERROR`, `RUNTIME_ERROR`, `TIMEOUT`, `SUCCESS`).
- Only **system unavailability** (Docker daemon is stopped or unreachable) returns **HTTP 503** (`UNAVAILABLE`).
- When Docker is unavailable, static code review, AST inspection, bug detection, and AI mentoring remain **100% functional**. The system never silently executes untrusted code on the host server.
- **Inside a Docker container or Kubernetes pod the sandbox shows `UNAVAILABLE`**, because the pod has no access to a Docker daemon. Run the app locally with Docker Desktop (Option 1) to use the sandbox.

### 4. Real Execution Traces & Test Verification
- **Visualizer**: Generates execution frames by running instrumented traces inside the Docker sandbox. Zero hardcoded sample arrays (e.g. `[3, 2, 4]`). When a code pattern cannot be traced or Docker is unavailable, it returns `{"supported": false, "reason": "..."}`.
- **Test Generator**: Dynamically extracts real function signatures from user code, runs generated test cases inside Docker, and tags each case with `PASS`, `FAIL`, `RUNTIME_ERROR`, `TIMEOUT`, or `UNVERIFIED`.
- **Optimizer**: Identifies bottlenecks (e.g. O(n²) nested scans to O(n) hash maps), preserves user function names and parameter lists, ties suggestions to line numbers, and validates behavioral equivalence inside Docker.

### 5. Secret Detection & User Privacy Redaction
- Scans user-submitted source code for cloud API keys (OpenAI, AWS, GitHub tokens), database connection URIs, private keys, and hardcoded passwords.
- Automatically redacts sensitive strings before analysis, AI queries, and SQLite persistence.

### 6. Pluggable AI Provider Layer
- Conforms to the `ReviewProvider` abstract interface:
  - **Offline Provider**: Fast, deterministic, rule-based mentor engine requiring zero API keys and no internet connection. Clearly identifies its rule-based attribution.
  - **Google Gemini Provider**: Live cloud LLM mentoring via Google Gemini API with low temperature (0.15), timeouts, and Pydantic schema validation.
  - **OpenAI Provider**: Live cloud LLM mentoring via OpenAI GPT-4o-mini with structured JSON outputs.
- The active engine is chosen by `DEFAULT_AI_PROVIDER` (default `offline`). Providing an API key alone does **not** switch the engine; set `DEFAULT_AI_PROVIDER=gemini` or `openai` as well.

### 7. SQLite Persistence with Schema Migrations
- Managed via `get_db()` context manager with atomic transaction commits, rollbacks, and automatic connection closing.
- Uses Write-Ahead Logging (`PRAGMA journal_mode = WAL;`) and `PRAGMA busy_timeout = 5000;`.
- Versioned migrations tracked via `PRAGMA user_version`.
- Paginated review history with single-item deletion and bulk history wipe (`DELETE /api/v1/history`).

---

## 🛠️ Technology Stack

**Application**
- **Backend**: Python 3.12 / 3.13, Flask 3.1, Werkzeug 3.1, Gunicorn (production server)
- **Rate Limiting**: Flask-Limiter
- **Data Validation & Settings**: Pydantic 2.14, Pydantic Settings
- **Configuration**: python-dotenv
- **Execution Sandbox**: Docker CLI (ephemeral Alpine and Temurin containers)
- **Database**: SQLite3 with WAL mode
- **AI Engines**: Offline rule-based, Google Gemini 2.5 Flash, OpenAI GPT-4o-mini
- **Testing**: Pytest, Pytest-Cov
- **Frontend**: HTML5, Vanilla CSS3 (Dark Developer HUD Theme), Vanilla JavaScript (ES6+)

**DevSecOps**

| Tool | Purpose |
| :--- | :--- |
| **Git / GitHub** | Version control and source hosting |
| **Jenkins** | Declarative CI/CD pipeline automation; stores API keys as Credentials |
| **Docker** | Packages the app as the image `ai-code-reviewer` (multi-stage build, non-root user, healthcheck) |
| **Trivy** | Scans the image for HIGH and CRITICAL vulnerabilities |
| **Kubernetes (Docker Desktop)** | Runs the app as a Deployment (2 replicas) behind a NodePort Service |
| **kubectl** | Creates the Secret, applies manifests, restarts the deployment, port-forwards |
| **GitHub Actions** | CI workflow (lint, tests, Docker build) in `.github/workflows` |

---

## 📂 Project Structure

```
CodeComprehension/
├── app.py                 # Flask app factory, home page and /healthz
├── wsgi.py                # Gunicorn entry point
├── config.py              # Settings (Pydantic), production safety checks
├── database.py            # SQLite storage and migrations
├── extensions.py          # Rate limiter
├── requirements.txt       # Python dependencies
├── routes/                # API endpoints (review, execution, history, visualization)
├── analyzer/              # AST, bug detection, complexity, optimizer, sandbox, secret redactor
├── ai/                    # AI providers (offline, gemini, openai) and factory
├── templates/             # index.html (frontend page)
├── static/                # CSS and JavaScript
├── tests/                 # Pytest suite
├── Dockerfile             # Builds the ai-code-reviewer image
├── .dockerignore
├── Jenkinsfile            # Five-stage DevSecOps pipeline
├── k8s/
│   ├── deployment.yaml    # Deployment: 2 replicas, probes, Secret env vars
│   └── service.yaml       # NodePort Service (30005 -> 5000)
├── .github/workflows/     # GitHub Actions CI
├── docs/                  # Project report (PDF)
├── .env.example           # Template for local settings
└── README.md
```

---

## 📋 Environment Configuration Reference

Copy `.env.example` to `.env` to configure settings (never commit `.env`):

| Variable | Default | Description |
| :--- | :--- | :--- |
| `SECRET_KEY` | *(Generated ephemeral key in dev)* | Flask session secret. **Required in production and must be at least 16 characters.** |
| `FLASK_ENV` | `development` | Environment mode (`development`, `production`, `testing`). The Docker image sets `production`. |
| `FLASK_DEBUG` | `false` | Enables/disables debug mode. Default is secure `false`. |
| `HOST` | `127.0.0.1` | Network interface to bind (use `0.0.0.0` in Docker only). |
| `PORT` | `5000` | Port for the HTTP server. |
| `DATABASE_PATH` | `codecomprehension.db` | Path to the SQLite database file. |
| `DEFAULT_AI_PROVIDER` | `offline` | Mentor engine: `offline`, `gemini`, or `openai`. |
| `GEMINI_API_KEY` | `""` | Optional Google Gemini API key. |
| `OPENAI_API_KEY` | `""` | Optional OpenAI API key. |
| `EXECUTION_BACKEND` | `docker` | Sandbox mode: `docker`, `disabled`, or `local_dev_unsafe` (forbidden in production). |
| `EXECUTION_TIMEOUT` | `5.0` | Timeout threshold for code execution in seconds. |
| `MAX_CODE_LENGTH` | `50000` | Maximum character length allowed for submitted code. |
| `MAX_STDIN_LENGTH` | `10000` | Maximum character length for program STDIN input stream. |
| `MAX_CONTENT_LENGTH` | `1048576` | Maximum HTTP payload size (1 MB). |
| `RATELIMIT_DEFAULT` | `100 per minute` | Global rate limit. |
| `RATELIMIT_REVIEW` | `20 per minute` | Rate limit for review analysis endpoint. |
| `RATELIMIT_EXECUTE` | `15 per minute` | Rate limit for sandbox execution. |

---

## 🚀 Installation & Running

Prerequisites: **Git**, **Python 3.12 or 3.13**, and **Docker Desktop** (for Options 2 and 3, and for the sandbox in Option 1).

```bash
git clone https://github.com/HarshiniChebrolu/CodeComprehension.git
cd CodeComprehension
```

### Option 1: Run locally with Python

Best for development and for using the Docker sandbox.

**1. Pull the pinned sandbox images** (needed to run code in all supported languages):
```bash
docker pull python:3.12-alpine
docker pull node:18-alpine
docker pull eclipse-temurin:17-jdk-alpine
docker pull gcc:13.2.0
```

**2. Create a virtual environment and install dependencies:**
```bash
python -m venv venv
# Linux / macOS:
source venv/bin/activate
# Windows:
venv\Scripts\activate

pip install -r requirements.txt
```

**3. Configure the environment:**
```bash
# Linux / macOS:
cp .env.example .env
# Windows:
copy .env.example .env
```
Generate a cryptographically secure key:
```bash
python -c "import secrets; print(secrets.token_hex(32))"
```
Paste it into `.env` as `SECRET_KEY`.

**4. Run the development server:**
```bash
python app.py
```
Open **http://127.0.0.1:5000** in your browser.

### Option 2: Run with Docker

**1. Build the image:**
```bash
docker build -t ai-code-reviewer .
```

**2. Run the container:**
```bash
docker run -p 5000:5000 \
  -e SECRET_KEY=replace-with-a-long-random-string-16plus \
  -e EXECUTION_BACKEND=disabled \
  -e DEFAULT_AI_PROVIDER=offline \
  ai-code-reviewer
```
(On Windows Command Prompt, put the command on one line or replace `\` with `^`.)

**3. Open** **http://localhost:5000** and check health at **http://localhost:5000/healthz**.

Why these variables:

| Variable | Reason |
| :--- | :--- |
| `SECRET_KEY` | The image runs in production mode, which refuses to start without a key of at least 16 characters. A missing key is the most common reason the container stops immediately. |
| `EXECUTION_BACKEND=disabled` | The default `docker` mode needs a Docker daemon, which is not available inside a container. Review, hints and visualisations still work; only the run-code sandbox is off. |
| `DEFAULT_AI_PROVIDER=offline` | Uses the built-in engine, so no API key is needed. |

To use Gemini instead, add `-e GEMINI_API_KEY=<your key> -e DEFAULT_AI_PROVIDER=gemini`.

Useful Docker commands:

| Command | Usage |
| :--- | :--- |
| `docker images` | List images |
| `docker ps -a` | List all containers |
| `docker logs <container>` | Show container output (first place to look for errors) |
| `docker stop <container>` | Stop a container |
| `docker rm -f <container>` | Remove a container |

### Option 3: Full DevSecOps path (Jenkins + Kubernetes)

**1. Prerequisites:** Docker Desktop with **Kubernetes enabled**, Jenkins, Trivy and kubectl installed on the same machine. Verify:
```bash
docker --version
kubectl get nodes
trivy --version
```

**2. Start Jenkins** from an elevated Command Prompt so it inherits your user environment (PATH, Docker Desktop access and kubeconfig). Running Jenkins as a Windows service uses the Local System account, which cannot see these:
```bat
set PATH=%PATH%;C:\Program Files\Docker\Docker\resources\bin
java -jar "C:\Program Files\Jenkins\jenkins.war" --httpPort=8080
```
Open **http://localhost:8080**.

**3. Add Jenkins credentials** (Manage Jenkins → Credentials → Global → Add Credentials → *Secret text*). Use these exact IDs:

| Credential ID | Value |
| :--- | :--- |
| `GEMINI_API_KEY` | Your Gemini API key |
| `OPENAI_API_KEY` | Your OpenAI API key |
| `SECRET_KEY` | A random string of **16 or more** characters |

**4. Create the pipeline job:** New Item → *Pipeline* → under Pipeline choose **Pipeline script from SCM**, SCM **Git**, enter this repository's URL, branch `main`, and Script Path `Jenkinsfile`.

**5. Run:** click **Build Now** and watch the Pipeline stage view.

**6. Verify the deployment:**
```bash
kubectl get pods
kubectl get svc
```
Expect 2 pods in `Running` status.

**7. Open the app.** On Windows Docker Desktop the NodePort is not reachable from localhost, so tunnel to the service and keep this terminal open:
```bash
kubectl port-forward svc/code-comprehension-service 30005:5000
```
Then browse to **http://localhost:30005**.

---

## 🔁 DevSecOps Pipeline

```mermaid
graph LR
    A["Git"] --> B["Jenkins"]
    B --> C["1. Checkout Code"]
    C --> D["2. Build Docker Image"]
    D --> E["3. Trivy Security Scan"]
    E --> F["4. Container Smoke Test"]
    F --> G["5. Deploy to Kubernetes"]
    G --> H["CodeComprehension Web App"]
```

The pipeline is defined as code in the root **`Jenkinsfile`** (declarative pipeline) and is read by Jenkins from Git (*Pipeline script from SCM*).

| # | Stage | What it does | Command |
| :--- | :--- | :--- | :--- |
| 1 | **Checkout Code** | Downloads the latest source from Git | `checkout scm` |
| 2 | **Build Docker Image** | Packages the app into the image `ai-code-reviewer` | `docker build -t ai-code-reviewer .` |
| 3 | **Security Scan (Trivy)** | Scans the image for HIGH and CRITICAL vulnerabilities and prints them in the build log | `trivy image --severity HIGH,CRITICAL --exit-code 0 ai-code-reviewer` |
| 4 | **Run Container Smoke Test** | Starts a temporary container (`code-reviewer-test`) on port 5000, waits about 5 seconds, then stops it | `docker run --rm -d -p 5000:5000 ...` then `docker stop` |
| 5 | **Deploy to Kubernetes** | Recreates the Secret `api-secrets`, applies the manifests and restarts the deployment | `kubectl create secret`, `kubectl apply -f k8s/`, `kubectl rollout restart` |

### Security built into the pipeline
- **Secrets never live in source code.** Jenkins reads `GEMINI_API_KEY`, `OPENAI_API_KEY` and `SECRET_KEY` from its Credentials store (`withCredentials`) and injects them into the Kubernetes Secret `api-secrets`. Pods read them as environment variables.
- **Trivy** scans OS packages and Python dependencies of every image build.
- **Hardened image:** multi-stage build, non-root user (`uid 1000`) and a `HEALTHCHECK` on `/healthz`.
- **Application safeguards:** Docker sandbox, secret redactor, rate limits, input limits, and a mandatory strong `SECRET_KEY` in production.

---

## ☸️ Kubernetes Deployment

| Resource | Name | Key settings |
| :--- | :--- | :--- |
| Deployment | `code-comprehension-deployment` | 2 replicas, image `ai-code-reviewer:latest`, `imagePullPolicy: IfNotPresent`, liveness and readiness probes on `/healthz` |
| Service | `code-comprehension-service` | Type NodePort, `nodePort 30005` → `targetPort 5000`, selector `app: code-comprehension` |
| Secret | `api-secrets` | `GEMINI_API_KEY`, `OPENAI_API_KEY`, `SECRET_KEY` (created by Jenkins Stage 5) |

**Traffic flow:**
```
Browser → localhost:30005 → kubectl port-forward → Service (30005 → 5000) → Pod 1 / Pod 2 → Gunicorn → Flask app
```

To use a cloud AI engine in the cluster, add this under `env:` in `k8s/deployment.yaml` (the keys alone do not switch the engine):
```yaml
        - name: DEFAULT_AI_PROVIDER
          value: "gemini"
```

Useful commands:

| Command | Usage |
| :--- | :--- |
| `kubectl get pods` | List pods and their status |
| `kubectl get svc` | List services and ports |
| `kubectl describe pod <pod>` | Detailed info and events, for debugging |
| `kubectl logs <pod>` | Show the app logs |
| `kubectl rollout restart deployment code-comprehension-deployment` | Restart pods with the latest image or Secret |
| `kubectl rollout status deployment code-comprehension-deployment` | Wait until the rollout finishes |
| `kubectl delete pod <pod>` | Delete a pod (Kubernetes recreates it, showing self-healing) |

---

## 🧪 Automated Testing & Anti-Hardcoding Suite

Run the complete Pytest suite including the zero-hardcoding verification suite:
```bash
python -m pytest tests/ -v
```

The test suite validates:
1. `tests/test_no_hardcoding.py`: Static scans across all engine files for canned badges, differential review validation, deterministic score repeatability, single-line mutation sensitivity, and language mismatch validation.
2. `tests/test_hints_progression.py`: Server-side hint unlocking, sequential enforcement, and 403 solution gate.
3. `tests/test_security_sandbox.py`: Non-root execution, dropped capabilities, no-network enforcement, and host process isolation.
4. `tests/test_extended_services.py`: Visualizer traces, AI providers, SQLite history wipe, and containerized executions.

The first test run during the DevSecOps work reported **40 tests: 32 passed, 5 failed, 3 skipped**. The failures traced back to the defects listed under [Troubleshooting](#-troubleshooting) and were fixed before the pipeline was built.

---

## 📡 API Endpoint Reference (`/api/v1/`)

All endpoints are versioned under `/api/v1/` with legacy aliases under `/api/` for backwards compatibility.

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/healthz` | System health, database connection, and sandbox status. |
| `GET` | `/api/v1/languages` | Dynamic registry of supported languages and container readiness. |
| `POST` | `/api/v1/review` | Full coordinated code review pipeline (syntax, AST, complexity, tests, optimization, hints). |
| `POST` | `/api/v1/hint` | Request progressive hint (levels 1, 2, 3 in strict sequence). |
| `POST` | `/api/v1/solution` | Reveal solution (enforces level 3 completion; returns 403 if incomplete). |
| `POST` | `/api/v1/execute` | Execute code in containerized sandbox with custom STDIN. |
| `POST` | `/api/v1/visualize` | Generate step-by-step trace frames in Docker sandbox. |
| `GET` | `/api/v1/history` | Paginated review history from SQLite database. |
| `DELETE` | `/api/v1/history` | Bulk delete all review history records. |
| `DELETE` | `/api/v1/history/<id>` | Delete single review record by ID. |

---

## 🩺 Troubleshooting

### Problems met during setup and how they were solved

| Problem | Cause | Solution |
| :--- | :--- | :--- |
| Jenkins could not run `docker`, `kubectl` or `trivy` | Jenkins ran as a Windows service (Local System account) and could not see the user PATH, the Docker Desktop pipe or the kubeconfig | Start Jenkins from an elevated Command Prompt so it inherits the user environment |
| Pods in `CrashLoopBackOff` / `CreateContainerConfigError` | `SECRET_KEY` missing or shorter than 16 characters, and variable names in `deployment.yaml` not matching the keys in `api-secrets` | Store a `SECRET_KEY` of 16+ characters in Jenkins credentials, map it with `--from-literal=SECRET_KEY`, and align the names |
| `ERR_CONNECTION_REFUSED` on NodePort 30005 | On Windows Docker Desktop the NodePort is not reachable on localhost | Use `kubectl port-forward svc/code-comprehension-service 30005:5000` |
| Docker container stops immediately | Production mode requires `SECRET_KEY` | Pass `-e SECRET_KEY=<16+ chars>` (see Option 2) |
| Sandbox shows `UNAVAILABLE` | The container or pod has no Docker daemon | Set `EXECUTION_BACKEND=disabled`, or run locally with Docker Desktop (Option 1) |
| Cloud AI keys set but offline engine is used | `DEFAULT_AI_PROVIDER` defaults to `offline` | Set `DEFAULT_AI_PROVIDER=gemini` or `openai` |

### Code defects fixed before building the pipeline

| Defect | Location | Cause |
| :--- | :--- | :--- |
| Syntax error | `analyzer/bug_detector.py` | Extra closing parenthesis; module failed on import |
| Duplicate endpoints | `routes/review.py` | `/hint`, `/solution` and `/explain` were defined twice |
| Missing function call | `analyzer/bug_detector.py` | An undefined helper function crashed scoring |
| Missing config | `config.py` | `MAX_STDIN_LENGTH` was missing, so the execute endpoint failed |
| API mismatch | `routes/review.py` | Inconsistent hint progression status codes (400 vs 403) |

---

## ⚠️ Limitations & Future Work

**Application limitations**
1. **No External Network Access**: The sandbox blocks all network access (`--network none`). Submissions that attempt to connect to remote APIs or download external packages will fail safely.
2. **Standard I/O Only**: The sandbox supports standard input (STDIN), standard output (STDOUT), and standard error (STDERR). Graphical user interfaces (GUI, Tkinter, OpenGL, X11) and audio output are not supported.
3. **Non-Python AST Heuristics**: C, C++, Java, and JavaScript syntax and control structures are parsed via regex-based structural outline heuristics. Full compiler intermediate representations (e.g. Clang AST) are not bundled in the Flask process.
4. **Execution Time Limits**: Submissions that exceed `EXECUTION_TIMEOUT` (default 5.0 seconds) are terminated with `TIMEOUT` status to prevent resource starvation.
5. **Sandbox inside containers**: The Docker sandbox needs a Docker daemon, so it is unavailable inside the container or Kubernetes pods.
6. **Per-pod database**: SQLite lives inside each pod, so history is not shared between replicas and is lost when a pod is replaced. A persistent volume or a server database (for example PostgreSQL) would fix this.

**Pipeline limitations and planned improvements**
- Trivy runs with `--exit-code 0`, so findings are reported but do not fail the build. Planned: fail the build on CRITICAL findings (`--exit-code 1`).
- The smoke test only starts and stops a container. Planned: add an HTTP check against `/healthz`, and pass dummy keys instead of real ones.
- Add `kubectl rollout status` so the pipeline waits for the rollout to finish.
- Kubernetes Secrets are only base64-encoded by default. Planned: enable encryption at rest.
- Push the image to a registry (for example Docker Hub) for a real cloud deployment; the image currently exists only on the local machine.
- The pipeline uses Windows `bat` commands, so it needs a Windows agent with Docker, kubectl and Trivy installed.

---

## 📄 Documentation

- **Project report:** [`docs/CodeComprehension_DevOps_CaseStudy.pdf`](docs/CodeComprehension_DevOps_CaseStudy.pdf)
- **Source code, Dockerfile, Jenkinsfile and Kubernetes manifests:** this repository

Distributed under the MIT License. Built with ❤️ to help programmers truly understand, test, optimize, and debug their code.
