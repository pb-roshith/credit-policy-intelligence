# Run Credit Dossier, Credit Policy Intelligence, and Data Manufacturing

## First-time setup on a new Windows laptop

Complete steps 1–6 once on each teammate's machine. After that, use the start and stop commands below.

### 1. Install prerequisites

- Python 3.14 (64-bit), with Python added to `PATH`.
- Node.js 24 LTS (includes npm).
- PostgreSQL 18 (includes the `psql`, `pg_restore` and `libpq` components). During installation, set and remember the password for the local `postgres` user.
- Windows Terminal, for the combined launcher.

Copy or clone the project source to the new machine, keeping `cd_cpi_server`, `cpi_server` and `dm_server` together. If copying manually, exclude the existing `.venv`, `node_modules`, `.env` and machine-local secret files. Open PowerShell in the folder containing `run.md` and `start_all.bat` (the project root). All commands below start from that folder unless stated otherwise.

Add `C:\Program Files\PostgreSQL\18\bin` to the Windows user `Path` environment variable (adjust it if PostgreSQL is installed elsewhere), then reopen PowerShell. The Dossier Python driver needs the PostgreSQL client library as well as the database server.

Check that the tools are available:

```powershell
python --version
node --version
npm.cmd --version
psql --version
pg_restore --version
Get-Command wt.exe
```

### 2. Install application dependencies

Copy and run this block in PowerShell from the project root. Stop and resolve any installation error before continuing. Create the virtual environments on the new machine, since they contain machine-specific paths.

```powershell
python -m venv .\cd_cpi_server\backend\.venv
.\cd_cpi_server\backend\.venv\Scripts\python.exe -m pip install -r .\cd_cpi_server\backend\requirements.txt -r .\cd_cpi_server\mcp\requirements.txt

python -m venv .\cpi_server\backend\.venv
.\cpi_server\backend\.venv\Scripts\python.exe -m pip install -r .\cpi_server\backend\requirements.txt

npm.cmd --prefix .\cd_cpi_server\frontend ci
npm.cmd --prefix .\cpi_server\frontend ci
npm.cmd --prefix .\dm_server\frontend ci
```

Data Manufacturing uses the CPI Python environment by default. The Dossier MCP uses the Dossier backend environment. There is no need to activate either environment because the launcher uses their Python executables directly.

### 3. Create and configure local environment files

Run this block to create all four `.env` files from the supplied templates. Existing files are preserved.

```powershell
$envFiles = @(
    'cd_cpi_server/backend/.env',
    'cd_cpi_server/mcp/.env',
    'cpi_server/backend/.env',
    'dm_server/backend/.env'
)
foreach ($file in $envFiles) {
    if (-not (Test-Path $file)) {
        Copy-Item "$file.example" $file
    }
    notepad.exe $file
}
```

Generate a shared service key and a report tokenization key in PowerShell. Copy the first output into `SHARED_DEAL_API_KEY` in **both** backend `.env` files. Copy the second into `REPORT_TOKENIZATION_KEY` in the Dossier backend `.env` file.

```powershell
.\cd_cpi_server\backend\.venv\Scripts\python.exe -c "import secrets; print(secrets.token_urlsafe(32))"
.\cd_cpi_server\backend\.venv\Scripts\python.exe -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
```

Edit and save these settings in the four files. Replace the placeholders with the teammate's actual credentials. Keep the other template settings, including the local CREATE DATABASE credit_policy_intelligence;
CREATE DATABASE cpi_credit_dossier_backend;
CREATE DATABASE cpi_credit_dossier_mcp;
CREATE ROLE credit_user_runtime NOLOGIN NOSUPERUSER NOBYPASSRLS;
\qports.

**`cd_cpi_server/backend/.env`**

```dotenv
APP_ENV=development
DATABASE_URL=postgresql+psycopg://postgres:DB_PASSWORD@127.0.0.1:5432/cpi_credit_dossier_backend
INITIAL_ADMIN_USER_ID=admin
INITIAL_ADMIN_PASSWORD=YOUR_ADMIN_PASSWORD
INITIAL_RELATIONSHIP_MANAGER_PASSWORD=YOUR_MANAGER_PASSWORD
INITIAL_CREDIT_ANALYST_PASSWORD=YOUR_ANALYST_PASSWORD
SHARED_DEAL_API_KEY=YOUR_SHARED_SERVICE_KEY
REPORT_TOKENIZATION_KEY=YOUR_REPORT_KEY
AI_PROVIDER=gemini
GEMINI_API_KEY=YOUR_GEMINI_API_KEY
GEMINI_MODEL=gemini-3.5-flash-lite
```

**`cd_cpi_server/mcp/.env`**

```dotenv
APP_ENV=development
POSTGRES_HOST=127.0.0.1
POSTGRES_PORT=5432
POSTGRES_DB=cpi_credit_dossier_mcp
POSTGRES_USER=postgres
POSTGRES_PASSWORD=DB_PASSWORD
AI_PROVIDER=gemini
GEMINI_API_KEY=YOUR_GEMINI_API_KEY
GEMINI_MODEL=gemini-3.5-flash-lite
```

**`cpi_server/backend/.env`** (also used by Data Manufacturing)

```dotenv
APP_ENV=development
DATABASE_URL=postgresql://postgres:DB_PASSWORD@127.0.0.1:5432/credit_policy_intelligence
ADMIN_USER_ID=admin
ADMIN_PASSWORD=YOUR_ADMIN_PASSWORD
SHARED_DEAL_API_KEY=YOUR_SHARED_SERVICE_KEY
SHARED_DEAL_API_URL=http://127.0.0.1:8003
AI_PROVIDER=gemini
GEMINI_API_KEY=YOUR_GEMINI_API_KEY
GEMINI_MODEL=gemini-3.5-flash-lite
```

Use the same administrator password in both backend files for a fresh installation. Initial login passwords must satisfy the Dossier password policy (12–31 characters, including uppercase, lowercase, a number and a special character). In database URLs, percent-encode special characters in the PostgreSQL password, such as `@` as `%40`. In `POSTGRES_PASSWORD`, use the actual password. For example, a literal `@` stays `@` there.

If using Mistral, set `AI_PROVIDER=mistral` and fill in `MISTRAL_API_KEY` in all three AI configuration files instead. Use authorized provider credentials and keep the `.env` files private.

**`dm_server/backend/.env`**

For a clean installation, leave the three `*_SEED_DATABASE_URL` settings blank. For an installation with the existing deployment data, fill them in during step 5.

### 4. Create the PostgreSQL databases

Ensure PostgreSQL is running. Use Windows Services (`services.msc`) to start the PostgreSQL 18 service if necessary. Confirm the connection and open the SQL prompt:

```powershell
psql -h 127.0.0.1 -p 5432 -U postgres -d postgres
```

Enter the PostgreSQL password when prompted. At the `postgres=#` SQL prompt, run the following once on a fresh local PostgreSQL installation:

```sql
CREATE DATABASE credit_policy_intelligence;
CREATE DATABASE cpi_credit_dossier_backend;
CREATE DATABASE cpi_credit_dossier_mcp;
CREATE ROLE credit_user_runtime NOLOGIN NOSUPERUSER NOBYPASSRLS;
\q
```

If a database or role already exists, keep it and skip its creation statement. The application initializes its schemas and tables during startup.

### 5. Optional — restore the existing application data

Skip this step if the teammate needs a clean database. To reproduce the existing demo data, obtain the private deployment bundle, including `dm_server/backend/seed_table/cpi.dump`, `dossier.dump`, `mcp.dump` and the complete `dm_server/backend/seed_others/` directory (including the Gemini SQLite snapshot when using Gemini). The database dumps and some of these files are Git-ignored, so a Git clone alone will not contain them.

Use three empty databases created in step 4, before the first application startup. Update `dm_server/backend/.env` with their connection URLs:

```dotenv
CPI_SEED_DATABASE_URL=postgresql://postgres:DB_PASSWORD@127.0.0.1:5432/credit_policy_intelligence
DOSSIER_SEED_DATABASE_URL=postgresql://postgres:DB_PASSWORD@127.0.0.1:5432/cpi_credit_dossier_backend
MCP_SEED_DATABASE_URL=postgresql://postgres:DB_PASSWORD@127.0.0.1:5432/cpi_credit_dossier_mcp
```

Use the matching source encryption keys (where applicable) and authorized AI provider credentials for the restored data. Restored Dossier accounts retain their existing passwords. The services restore the snapshot automatically during startup. See the [snapshot restore guide](dm_server/backend/seed_table/README.md) for details.

### 6. Start all three applications

From PowerShell in the project root, run:

```powershell
.\start_all.bat
```

Wait for all seven server tabs to finish initializing, especially during the first database restore. Keep the tabs open. Open the application URLs in the table below. For a clean install, the Dossier initial `manager`, `analyst` and `admin` accounts use the passwords set in step 3. CPI and DM use the shared Dossier business accounts and the CPI administrator settings.

Check the three HTTP APIs from a separate PowerShell window:

```powershell
Invoke-RestMethod http://127.0.0.1:8003/api/health
Invoke-RestMethod http://127.0.0.1:8002/api/health
Invoke-RestMethod http://127.0.0.1:8005/api/health
```

If an API does not respond, inspect its named server tab for the startup error. If a server reports database authentication failure, check the local credentials in step 3 and the seed URLs if enabled.

## Start and stop all applications

For everyday use, ensure PostgreSQL is running, then run `.\start_all.bat` in
PowerShell from the project root or double-click `start_all.bat` in this folder. It opens
one Windows Terminal window with seven named Command Prompt tabs using the existing
Python environments and Node dependencies. Windows Terminal is required.
Keep the tabs open while using the applications. Double-click `stop_all.bat` to
stop all seven servers together, or press Ctrl+C in a tab to stop one server.
The self-contained `stop_all.bat` identifies this project's processes
on the seven server ports and stops their child processes too. Server tabs remain
open and can be closed afterward. PostgreSQL stays running.
If a port is already occupied, stop its existing server before starting again.

| Server                              | Port |
| ----------------------------------- | ---- |
| Credit Dossier MCP                  | 8004 |
| Credit Dossier backend              | 8003 |
| Credit Dossier frontend             | 8081 |
| Credit Policy Intelligence backend  | 8002 |
| Credit Policy Intelligence frontend | 5173 |
| Data Manufacturing backend          | 8005 |
| Data Manufacturing frontend         | 5174 |

| Application                      | Browser URL           |
| -------------------------------- | --------------------- |
| Credit Dossier                   | http://localhost:8081 |
| Credit Policy Intelligence (CPI) | http://localhost:5173 |
| Data Manufacturing (DM)          | http://localhost:5174 |

## Cross-tab CPI demo

The synthetic case is **CR-90001 — Harborline Aviation (Demo)**. To install it
in a development database with the published policy graph, run this from the
workspace root. Use the ID of an approved relationship manager account.

```powershell
.\cpi_server\backend\.venv\Scripts\python.exe cpi_server/backend/scripts/seed_cross_tab_demo.py --account sky
```

1. In **Credit Requests**, search for **CR-90001** and select the case. It is a
   $20M aircraft financing request with $40M in existing exposure. Open its
   policy mapping to show which policies and rules apply and why.
2. In **Compliance Review**, select **CR-90001** and open the saved assessment.
   Filter the findings to **1.2 Spread Grid**. The manufactured currency risk
   adjustment passes at **40 bps** against a **50 bps maximum**. The total
   spread breaches at **80 bps** against a **100 bps minimum**.
3. Click **View Request Exceptions** to see one workflow for each of the 13
   recorded breach findings. Open **EX-DEMO-HARBORLINE** for the spread
   floor. Sign in as a credit analyst and use **Approve**, then **Remediate**
   to demonstrate the path from **Pending Approval** to **Closed**.
4. Click **Simulate Request** in Compliance Review. Load **01 Original
   request**, **02 Reprice to 100 bps**, **04 Resize to USD 12M**, then
   **17 Combined remediation package**. Compare the risk changes and expand
   the original breach findings for the measured values. To experiment,
   change the terms or expand **Policy assumptions**, give the scenario a new
   name, and run it. The saved stress and approval-band cases show conditions
   that call for analyst review.
5. As the analyst, open **Portfolio Analytics** and refresh after workflow
   actions. The case contributes **$40M** to the USD **Aviation** and
   **US Northeast** concentrations and one open count per open workflow.
   Closing a workflow reduces each open count by one and records remediation
   in the trend.

The seed command preserves existing workflow status and saved scenarios on
repeat runs.

## Interactive assessment graph

For a saved review, open **Compliance Review**, choose a credit request,
and click **Open graph**. Use the policies and rule list to focus a path.
Select a rule for its source clause, threshold, observed value, and rationale.
The **Exceptions** filter shows rules with registered exceptions. For
Harborline Aviation, choose **CR-90001**.

The **ABC Steel Limited** sample runs without a database or sign-in. With
the CPI frontend running, open [the standalone sample](http://localhost:5173/assessment-graph.html).
It is also available under **Risk Knowledge → Policy Knowledge Graph**
through **Open assessment graph sample**. The sample shows a BBB rating
passing the India Lending Policy and 4.2x leverage breaching the Metal
Sector Policy's 3.5x limit.

Run the export script after changing the Python sample:

```powershell
.\cpi_server\backend\.venv\Scripts\python.exe cpi_server/backend/scripts/export_assessment_graph_sample.py
```

## Optional dedicated Data Manufacturing Python environment

The combined launcher uses the CPI Python environment by default. To give DM its own environment, run the following from the workspace root. The launcher uses it when present.

```powershell
Push-Location dm_server/backend
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
Pop-Location
```

## Start services individually

Start PostgreSQL first. In a separate PowerShell terminal for each service, start from the workspace root and change to the directory in the table before running the command. Press Ctrl+C in that terminal to stop the service.

| Service          | Directory                  | Command                                                                                                                                                                  |
| ---------------- | -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Dossier MCP      | `cd_cpi_server/mcp`      | `../backend/.venv/Scripts/python.exe server.py`                                                                                                                        |
| Dossier backend  | `cd_cpi_server/backend`  | `./.venv/Scripts/python.exe -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8003`                                                                             |
| Dossier frontend | `cd_cpi_server/frontend` | `npm.cmd run dev`                                                                                                                                                      |
| CPI backend      | `cpi_server/backend`     | `./.venv/Scripts/python.exe -m uvicorn main:app --reload --host 127.0.0.1 --port 8002`                                                                                 |
| CPI frontend     | `cpi_server/frontend`    | `npm.cmd run dev`                                                                                                                                                      |
| DM backend       | `dm_server/backend`      | `../../cpi_server/backend/.venv/Scripts/python.exe -m uvicorn main:app --reload --reload-dir . --reload-dir ../../cpi_server/backend/app --host 127.0.0.1 --port 8005` |
| DM frontend      | `dm_server/frontend`     | `npm.cmd run dev`                                                                                                                                                      |

If you created a dedicated DM environment, use `./.venv/Scripts/python.exe` in the DM backend command. Local API docs are at http://127.0.0.1:8003/docs for Dossier and http://127.0.0.1:8002/docs for CPI. Dossier MCP listens at http://127.0.0.1:8004/sse.

## Shared AI provider

CPI, Dossier and Dossier MCP use the shared provider at `cd_cpi_server/backend/ai_runtime.py`. From that backend directory, run its tests with `./.venv/Scripts/python.exe -m unittest discover -s tests -p test_ai_runtime.py`.

AI generation supports `AI_PROVIDER=gemini` or `AI_PROVIDER=mistral`. Set the
same provider in the CPI backend, Dossier backend, and Dossier MCP `.env` files.
Gemini uses `GEMINI_API_KEY` and `GEMINI_MODEL=gemini-3.5-flash-lite` through
the official `google-genai` Python SDK. Install each service's requirements
after updating, then restart all three Python services. `.env.example` contains
placeholders; keep real keys in the ignored `.env` files.

Temporary Gemini capacity failures (including HTTP 503) use the SDK's bounded
retry policy: six total attempts, with exponential backoff starting at two
seconds and capped at sixteen seconds, plus jitter. Each Python server process
allows at most two simultaneous Gemini requests, including retries. Persistent
provider overload still requires trying again later; the configured model is
preserved.

Gemini agent definitions, conversations, and source documents are stored in
the ignored `.ai-data/gemini.sqlite3` file at the repository root. Both backends
and MCP must share this file; `GEMINI_STORE_PATH` can override its location.
Back it up with the application data. Gemini receives the attached documents
as context; it does not use Mistral's hosted retrieval or Observability judges.
CPI restores its policy library from local PDFs on first use. For Dossier,
re-manufacture the company data pack and re-sync existing deals after switching
providers; re-upload documents stored only in the previous provider. Keep the
original Mistral key configured if you plan to switch back later.

## Credit Dossier

For intranet deployment, use the [production data protection configuration](cd_cpi_server/backend/deploy/README.md).
The commands below are for local development.

The administrator dashboard lists recent security and operational alerts. An
alert is raised when an account is locked or when, within ten minutes, the API sees
five failed sign-ins from one source, three administrator access denials for one
account, or five server errors. Repeated alerts of the same type and scope are
suppressed for ten minutes. Alert records remain in the audit trail, and the
application logs the alert code and event ID for monitoring. The dashboard loads
alerts when opened and provides a refresh button. External notification delivery
requires a deployment monitoring integration.

### Provision the Dossier databases

Follow [step 4 of first-time setup](#4-create-the-postgresql-databases) to create
the two Dossier databases alongside the CPI database. The Dossier backend and
MCP initialize their own tables at startup. For existing data, use the snapshot
restore in step 5 before starting the services.

### Manufacture Data

Sign in as a relationship manager or credit analyst and select **Manufacture Data**.
Enter the company name, industry, and geography, then start the job. The page displays
PDF generation, Mistral uploads, PostgreSQL table seeding, and the final result.

Both Python requirements files must be installed in the backend environment because
the backend uses that interpreter to launch the manufacturing process.

### Restore the static deployment snapshot

Fill in the three PostgreSQL URLs in `dm_server/backend/.env` and start the services
normally. Each service [restores its database automatically](dm_server/backend/seed_table/README.md)
when the target is empty and connects the saved document records to the
[deployment files](dm_server/backend/seed_others/README.md).

## Credit Policy Intelligence

For local HTTP development, set `APP_ENV=development` in `backend/.env`
and configure a local administrator password. Process environment variables
take precedence over that file.

### Production operational controls

Set `APP_ENV=production` and provide a unique administrator password and
the shared identity API key through deployment secrets. Terminate HTTPS at the
ingress, set `SESSION_COOKIE_SECURE=true` and `ENABLE_HSTS=true`, and set
`CORS_ORIGINS` to the exact HTTPS frontend origins. Use HTTPS for the shared
identity API when it runs on a separate host. Loopback HTTP is supported for
a service on the same host. CPI validates these settings before initializing
the database and serves interactive API documentation only in development.

Use a deployment secret store with encryption at rest for `DATABASE_URL`,
`ADMIN_PASSWORD`, `SHARED_DEAL_API_KEY`, and the configured AI provider key.
Inject each secret as an environment variable or use its `_FILE` setting to
point to a read-only mounted secret outside the application directory.
Production ignores these secret settings from `backend/.env`.

Serve the frontend over HTTPS and route its API calls to an HTTPS endpoint.
Set `VITE_API_URL` for a separate HTTPS API origin or route `/api` through the
frontend's HTTPS origin. Production rejects requests that reach the API as
HTTP. When TLS terminates at ingress, configure it to set
`X-Forwarded-Proto` from the incoming connection and configure Uvicorn to trust
forwarded headers only from the ingress addresses. Keep the backend port
private and route health checks through HTTPS.

Place a web application firewall at the public ingress. Apply managed web
attack rules and source-based limits to the authentication routes. Use
network firewall rules so only the ingress can reach the backend and only
authorized services can reach PostgreSQL. Verify these rules in the target
environment before recording the infrastructure controls as implemented.

Configure the frontend and API ingress to offer TLS 1.2 and 1.3 only. For
production PostgreSQL, set `sslmode=verify-full`,
`ssl_min_protocol_version=TLSv1.2`, and `gssencmode=disable` in
`DATABASE_URL`. Configure the trusted CA and use the database hostname on
its certificate. Outbound HTTPS to the shared identity service also uses
TLS 1.2 or newer with certificate verification.

Forward the CPI backend logs to the deployment's monitoring system and match
`CPI_SECURITY_ALERT` to route warnings to the operations team. Within a
60-second observation window, CPI warns on five rejected sign-in or password
reset requests, five access denials, or three rate-limit violations from one
source IP. It also warns on five server failures across sources. Counts are
local to each backend process.

See the [Error code book](cpi_server/docs/error-code-book.md) for logged codes and operator actions.

Enable optional AI graph fallback with `POLICY_GRAPH_LLM_FALLBACK=true`.
For a separately mounted deployment file bundle, set `CPI_SEED_DIR` to the absolute
path of `seed_others`.

Inject `DATA_ENCRYPTION_KEY` from the production secret store, or inject
`DATA_ENCRYPTION_KEY_FILE` with the path to a read-only mounted secret outside
the application directory. Grant access to the service identity. Production
ignores these key settings from `backend/.env`. Generate a
Fernet key with `python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"`
in a secure administrative session. Use the same key across backend instances
and retain it for restores. New canonical credit records and AI trace inputs,
outputs, and error messages are encrypted with AES-256-GCM before PostgreSQL
writes. Older plaintext and Fernet-encrypted values remain readable. Keep PostgreSQL volumes and backups
encrypted to cover existing rows and other application tables.

See the [Data protection design and approval record](cpi_server/docs/data-protection-design.md)
for the protection decisions and sign-off evidence.

### Integrated policy extraction

Open **Policy Intelligence > Policy Rule Library**, select a policy and click
**Extract Rules**. The risk schema, taxonomy, ontology and NetworkX graph run in
the existing backend. There is no Risk Knowledge tab or technical stage panel.
The library shows **Completed** when extraction and quality review finish without
failures. Partial results retain their saved rules and show **Completed with errors**
with a retry action. Retry keeps the same job, skips successful policy documents,
and reuses source-validated batches while refreshing their vocabulary mappings.
Clause failures and unresolved mappings remain available in backend records.

Source-backed rules and eligible taxonomy/ontology items are approved
using the `system:auto-approval` actor, with audit history. Numeric source
validation is retained. Approved rules are available to compliance assessments automatically without
a separate activation step; the latest eligible version is used. Zero-result extraction
shows the failed stage or worker error with a retry action. Long-running AI calls
keep the job heartbeat active; model timeouts and temporary service errors receive
bounded retries. Automatically approved rules still receive advisory quality review.

After updating, run `backend/.venv/Scripts/python.exe -m pip install -r backend/requirements.txt`
from `cpi_server` once to install workbook/upload dependencies, then restart the
same backend/frontend processes. Migration `006_risk_knowledge.sql` is applied by
the existing database bootstrap. More details are in
[backend/docs/risk-knowledge/README.md](cpi_server/backend/docs/risk-knowledge/README.md).

### Installation and runtime permissions

Install Python packages into the project virtual environment and run the
service under a dedicated OS identity. Production startup rejects root on
Unix and an elevated administrator token on Windows. Use `backend/.env` for local
development credentials. An administrator password must be configured.

When using automatic restore, CPI runs database setup with the seed connection
and uses the runtime connection to serve requests. For an independently
provisioned database, run
`python -c "from app.database import initialize_database; initialize_database()"`
from `cpi_server/backend` with database bootstrap credentials when installing
or upgrading the schema. Provision any server-level roles required by the
database platform first. Grant a separate runtime role only the application
access it needs, including membership in `credit_user_runtime` for account-scoped
operations. Production startup rejects runtime credentials with PostgreSQL
administration privileges.

For a standalone relationship rebuild after direct catalog edits, run
`python -m app.scripts.map_policy_relationships` from the backend directory.

#### Component and operation privileges

| Component or operation                               | Required access                                                                                                                                                                                                                                                                          |
| ---------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Frontend delivery                                    | Read access to the built static files. Browser users access protected records through the authenticated API.                                                                                                                                                                             |
| Backend service                                      | Read deployed code, configuration, and mounted secrets. Grant write access only to directories used for uploads, generated outputs, and enabled knowledge exports.                                                                                                                       |
| Database bootstrap                                   | Schema, object, and role administration required by the installation or migration. Run separately using the deployment identity.                                                                                                                                                         |
| Database runtime                                     | Connect to the application database and grant access to the application objects used by the service. Grant membership in `credit_user_runtime` for account-scoped work. Production startup rejects PostgreSQL superuser, database creation, role creation, and replication privileges. |
| Account-scoped data                                  | Executes under `credit_user_runtime` with PostgreSQL row-level security. An analyst's delegated access to canonical credit data is read-only.                                                                                                                                          |
| Shared policy and authorized cross-account workflows | The backend checks the user role and operation before using its service database connection. Grant that connection only the shared and cross-account object access these workflows require.                                                                                              |
| Account administration                               | Administrator permission is required for account approval and unlock, password policy changes, and audit log access.                                                                                                                                                                     |
| Exception workflow                                   | Relationship managers can create exceptions and manage their own. Credit analysts can approve and manage authorized exceptions.                                                                                                                                                          |
| External integrations                                | The backend service identity reads the shared API credential and the configured AI provider credential. Apply access controls for each credential in the deployment secret store.                                                                                                        |

Validate the actual OS permissions, service identity, database grants, and
secret access in the target environment. The table describes application
access requirements. Effective infrastructure privileges depend on deployment.

#### Privileged account management

This policy covers application administrators, PostgreSQL installation roles,
and infrastructure superusers for Credit Policy Intelligence. The application
owner and security owner must approve the policy before it is adopted.

- Grant privileged access to named custodians after the application or
  infrastructure owner approves the business need. Record the approver,
  permitted scope, custodian, and expiry where applicable.
- Use the dedicated, non-administrative service identity for routine operation.
  Use PostgreSQL installation privileges only during authorized installation
  or migration, and revoke temporary access when the work ends.
- Keep administrative credentials in the approved deployment secret store.
  Use named, individually logged vault access for the built-in administrator
  credential and change it when a custodian leaves or exposure is suspected.
- Review privileged access on the organization's approved schedule and after
  role changes. Revoke access promptly when it is no longer required.
- For emergency use, record the incident, custodian, reason, and actions.
  Review the use afterward and rotate exposed credentials. Retain the access
  approvals and audit records under the organization's retention policy.

For each periodic review, the application and infrastructure owners should
reconcile application administrator custodians, database administrator roles,
and infrastructure superusers against current access approvals. Include vault
access to the built-in administrator credential. Record each decision to
retain, reduce, or revoke access, link any remediation ticket, and track it
through closure. Keep completed reviews in the approved access-review system.

| Review date | Reviewer | Account or custodian | System and privileges | Decision and evidence | Next review due |
| ----------- | -------- | -------------------- | --------------------- | --------------------- | --------------- |

## Data Manufacturing

Open **http://localhost:5174**. API: **http://localhost:8005**.

Sign in with the same approved account used by CPI and Credit Dossier. Login styling, registration, password recovery, account approvals and security rules use the existing shared implementation. DM has separate `dm_session` / `dm_csrf` cookies and application-scoped session rows: signing in/out of DM does not terminate a CPI session.

DM owns the Data Manufacturing page and exposes credit-request, borrower-exposure-history, exception, policy-control and policy-document generation. CPI retains its other pages and the generated-data registers. Generation writes to the same account-protected data store used by CPI; no data migration or duplication is needed. Control generation remains additive.

Database, identity and AI settings are shared from `cpi_server/backend/.env`. This avoids duplicating credentials. An optional `DM_CORS_ORIGINS` environment override controls DM origins. Frontend overrides are documented in `dm_server/frontend/.env.example`; the defaults are API 8005 and CPI 5173.

The shared CPI backend services and frontend login/style components remain common libraries. Both application folders must remain siblings in this workspace. DM does not mount CPI assessment, graph or portfolio routes. CPI no longer mounts the `/api/data-manufacturing` routes or displays the Data Manufacturing page.

The View Credit Requests, View Exceptions, View Controls Register and View Policy Library actions open the appropriate CPI page in a new tab. CPI login remains independent.

### Verification

```powershell
# From dm_server/backend
../../cpi_server/backend/.venv/Scripts/python.exe -m unittest discover -s tests -v
# From dm_server/frontend
node --test tests/*.test.mjs
npm run build
```
