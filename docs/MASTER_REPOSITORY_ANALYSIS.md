# SecurePAM — Master Repository Analysis (Phase 1)

**Analysis Date:** 3 December 2026  
**Repository Path:** `D:\SecurePAM_fnCyber\SecurePAM`  
**GitHub Origin:** `https://github.com/tishhapatel/SecurePAM_FnCyber.git`  
**Upstream Remote:** `https://github.com/Anshulvairagade-exe/SecurePam.git`  
**Active Branch & Latest Commit:** `main` @ `425c7cf` (working tree clean at start of analysis)  
**Verification Standard:** Direct source-code inspection, AST/import tracing, configuration inspection, and live execution of unblocked test suites. Historical audit reports (`PROJECT_AUDIT_REPORT.md`, `IMPLEMENTATION_TODO.md`, etc.) were treated strictly as historical artifacts and re-verified against source code.

---

## 1. Actual Architecture Overview

SecurePAM is a self-hosted, risk-adaptive Privileged Access Management (PAM) platform divided into a **Control Plane** (FastAPI + PostgreSQL + Redis), **Data Plane Gateways** (Apache Guacamole/guacd for RDP, AsyncSSH for SSH, hardened Chromium/Xvfb/x11vnc/noVNC container for HTTP/HTTPS Browser Isolation), **Identity & Secrets Layers** (Keycloak OIDC + OpenBao KV v2), and **Security Operations / Observability** (PostgreSQL Audit Logs + JSONL SIEM file sink + partially configured monitoring stack).

```
                          ┌──────────────────────────────────┐
                          │   Browser (Operator / Admin)     │
                          │   React 18 + Vite SPA (:3000)    │
                          └───────┬──────────────────┬───────┘
                                  │ REST / WebSocket │ OIDC Auth Code
                                  ▼                  ▼
┌──────────────────────────────────────┐     ┌──────────────────────────────┐
│     FastAPI Control Plane (:8000)    │◄───►│   Keycloak 24 (:8080)        │
│  - Auth / Local DB RBAC              │JWKS │   - OIDC + TOTP MFA          │
│  - Policy Engine + Risk Engine       │&    │   - OTP Event Listener SPI   │
│  - Approvals + JIT Service           │REST │     (logs only; polled)      │
│  - Credential Checkout + Termination │     └──────────────────────────────┘
└───┬──────────┬──────────┬─────────┬──┘
    │          │          │         │
    ▼          ▼          ▼         ▼
┌────────┐ ┌───────┐ ┌─────────┐ ┌─────────────────────────────────────────┐
│Postgres│ │ Redis │ │ OpenBao │ │         Protocol Gateways               │
│  16    │ │   7   │ │ KV v2   │ │ 1. RDP: guacd (:4822) -> Windows RDP    │
│(22 tbl)│ │Tickets│ │(static  │ │ 2. SSH: AsyncSSHTerminalGateway -> Linux│
│        │ │RateLim│ │ secrets)│ │ 3. Web: browser-isolation (:6090)       │
└────────┘ └───────┘ └─────────┘ └─────────────────────────────────────────┘
    │
    ▼ (AuditLog + core/siem.py)
┌──────────────────────────────────────────────────────────────────────────┐
│ SIEM JSONL File Sink (SIEM_EVENT_LOG_PATH)                               │
│ [GAP: No Wazuh Manager/Agent/Decoders/Rules in repo; No /metrics route]  │
└──────────────────────────────────────────────────────────────────────────┘
```

### Core Security Boundaries Observed in Code
1. **Identity != Authorization (`backend/app/core/deps.py`):** `get_current_user` validates the JWT (`DevTokenValidator` in `DEV_MODE`, `OIDCTokenValidator` RS256 JWKS in production), resolves `User.username` (dev) or `User.external_id` (prod), and `PermissionChecker` / `user_has_permission` enforces authorization strictly from PostgreSQL `roles`, `permissions`, and `user_roles`. Token-claimed roles (`realm_access`) are never consulted for authorization.
2. **Zero Raw Credential Exposure (`backend/app/services/credential_service.py`, `backend/app/secret_providers/`):** Secrets are checked out from `OpenBaoSecretProvider` (or `MockSecretProvider` in dev/test) inside an `async with credentials.checkout(db, checkout)` context block, passed directly to the gateway/handshake, and wiped via `Credential.wipe()`.
3. **One-Time WebSocket Connection Tickets (`backend/app/services/ssh_ticket.py`):** Generated with `secrets.token_urlsafe`, stored in Redis with 60s TTL bound to `(session_id, user_id, asset_id/application_id, request_id, jit_grant_id)`, sent by the client in the **first WebSocket frame** (never URL query params), and atomically consumed via Redis `GETDEL`.
4. **SSRF & Egress Isolation (`backend/app/core/ssrf.py`, `infrastructure/browser-isolation/daemon.py`):** Registered applications forbid loopback/link-local/metadata IPs. The browser isolation daemon resolves DNS once at session start, pins the IP, blocks private/loopback/metadata networks in `BLOCKED_ALWAYS`, enforces TLS (`CERT_REQUIRED` + optional SPKI pin + name-constrained private CAs via `trust_policy.py`), and proxies traffic only to the registered `(scheme, host, port)`.

---

## 2. Component & Technology Inventory

| Component | Path | Technologies / Versions | Actual Implementation State |
|---|---|---|---|
| **Backend API** | `backend/app/` | Python 3.10+, FastAPI 0.143.0, Starlette 1.7.0, SQLAlchemy 2.0.35 (asyncpg 0.32.0), Pydantic 2.9.2, Alembic 1.13.2 | 14 API router modules (79 REST/WS endpoints), 15 model files, 21 service modules. Compiles cleanly (`compileall` exit 0). |
| **Policy Engine** | `policy-engine/` | Standalone Python package `securepam-member5-policy-engine` v2.0.0 | Pure evaluator (`DENY > APPROVAL_REQUIRED > ALLOW`, default-deny), SQLAlchemy/JSON/Memory repos. Bridged in `backend/app/policies/evaluator.py` (though `PolicyEvaluator.evaluate_access` still runs its own local evaluation logic while exposing `to_engine_context()`). |
| **Risk Engine & Detector** | `backend/app/risk/engine.py`, `backend/app/services/risk_detector.py` | Pure Python deterministic scoring + DB finding collector | 10 configurable risk factors (`RISK_WEIGHT_*`), 9 deterministic Risk Centre rules (`MFA_FAILURES`, `LAUNCH_DENIALS`, etc.). |
| **Frontend SPA** | `frontend/src/` | React 18.3.1, TypeScript 5.6.2, Vite 5.4.7, Tailwind 3.4.12, TanStack Query 5.56.2, xterm 5.5.0, guacamole-common-js 1.5.0, @novnc/novnc 1.7.0, keycloak-js 26.2.4 | 19 pages, 14 components, 51 typed API wrappers. `typecheck`, `lint`, and 77/77 Vitest tests pass. |
| **Keycloak Extension** | `keycloak-extension/` | Java (Maven `pom.xml`), Keycloak EventListenerProvider SPI | `SecurePamOtpEventListenerProvider.java` logs `SECUREPAM_MFA_FAILURE` to Keycloak's Java logger. Does not push webhooks. |
| **Browser Isolation** | `infrastructure/browser-isolation/` | Alpine 3.20, Chromium, Xvfb, x11vnc, Python 3 asyncio daemon | Hardened compose (`read_only: true`, `cap_drop: [ALL]`, uid 1000). **Defect:** `daemon.py` invokes `ffmpeg` and writes to `/recordings/web`, but `Dockerfile` does not install `ffmpeg` and `compose.yml` has no `/recordings` volume mount. |
| **RDP Gateway** | `backend/app/services/rdp_gateway.py`, `infrastructure/guacamole/` | Apache Guacamole 1.6.0 / 1.5.5 (`guacd` + PostgreSQL) | Backend speaks Guacamole protocol directly over TCP to `guacd:4822`, records `.guac` streams, verifies SHA-256 on playback. |
| **SSH Gateway** | `backend/app/services/ssh_terminal_gateway.py`, `ssh_host_key.py`, `terminal_recorder.py`, `command_transcript.py` | AsyncSSH 2.24.1 | Live PTY relay over WS, fail-closed `SECUREPAM_KNOWN_HOSTS_PATH`, asciicast v2 recording + transcript extraction. |
| **Secrets Vault** | `backend/app/secret_providers/`, `infrastructure/openbao/` | OpenBao 2.7.1 / 2.0.0 KV v2, `httpx` async client, AWS Terraform (`awskms`) | Read-only app token + separate writer token; static KV v2 only (no dynamic SSH CA). |
| **SIEM / Wazuh** | `backend/app/core/siem.py`, `backend/app/api/v1/health.py` | JSONL file sink (`SIEM_EVENT_LOG_PATH`) | File append only. No Wazuh container/agent config, no decoders, no rules (`SP-001`..`SP-012`). `health.py:_check_siem()` hardcodes `"Wazuh not yet configured"`. |
| **Monitoring** | `docker-compose.yml` | Prometheus v2.51.0, Grafana 10.4.0 (`monitoring` profile) | `prometheus-fastapi-instrumentator` is in `requirements.txt` but **unused**; `/metrics` does not exist; `infrastructure/prometheus/` and `infrastructure/grafana/` do not exist. |

---

## 3. Module Dependencies, Data Flow & Session Lifecycle

### 3.1 Access Request -> Policy -> Risk -> Approval -> JIT Flow
1. `POST /api/v1/access-requests` -> `AccessDecisionService.create_request()` (`backend/app/services/access_decision.py`).
2. Loads enabled, non-deleted `Asset` or `Application`; checks protocol match.
3. Evaluates target policy via `PolicyEvaluator.evaluate_access()` (`backend/app/policies/evaluator.py`). Note: if `policy is None` or disabled, falls back to conservative default (`allowed=True, approval_required=True, mfa_required=True, max_duration=30`).
4. Evaluates deterministic risk via `evaluate_risk()` (`backend/app/risk/engine.py`) with `RiskContext(now, source_ip, prior_request_count)`.
5. Decision Matrix (`_decide`):
   - Policy `allowed=False` -> `DENIED`.
   - Risk `CRITICAL` + no policy -> `DENIED`; with policy -> `APPROVAL_REQUIRED`.
   - Risk `HIGH` -> `APPROVAL_REQUIRED`.
   - Risk `LOW`/`MEDIUM` -> `APPROVED` if `auto_approve` and not `approval_required`, else `APPROVAL_REQUIRED`.
6. If `APPROVED`, calls `JITService.grant()` (clamped to `min(requested_duration, policy_max)`), sets request `ACTIVE`, and writes `AuditLog` + `RiskEvent` + `siem.emit()`.
7. If `APPROVAL_REQUIRED`, creates `Approval(status="PENDING")`. In `backend/app/api/v1/approvals.py` and `access_decision.py`, `SelfApprovalError` prevents the requester from approving/rejecting their own request (`403 Forbidden`).

### 3.2 Privileged Session Lifecycle (Across Protocols)
1. **Launch (`POST /sessions/rdp/launch`, `/sessions/ssh/launch`, `/sessions/web/launch`):**
   - Checks RBAC (`sessions:create`), target enabled/active, user's own `ACTIVE` request, `JITService.grant_for_request()`, gateway availability, recording storage writability (for SSH/RDP), and concurrency limit (`acquire_slot()`).
   - Creates `Session(status="STARTING")` and `Recording(status="PENDING")` if recording required.
   - Checks out credential via `CredentialService.checkout()` (SSH/RDP) or calls `BrowserIsolationGateway.launch()` (Web).
   - Issues single-use 60s Redis ticket and returns `ticket` + `ws_url`.
2. **WebSocket Handshake & Live Relay (`/rdp/{id}/ws`, `/ssh/{id}/ws`, `/web/{id}/ws`):**
   - Receives `{"type": "auth", "ticket": ...}` in first frame; atomically consumes via `SSHTicketService.consume_ticket()`.
   - Re-validates `User`, `Asset`/`Application`, `AccessRequest`, `JITGrant`, and recording prerequisites.
   - Connects upstream (`guacd`, `AsyncSSHTerminalGateway`, or `x11vnc` RFB), starts recording, transitions session to `ACTIVE`.
   - Runs a 1-second monitor loop checking DB `Session.status`, `JITGrant`, `AccessRequest`, `User`, and `Asset`/`Application` (`_authorization_problem` / `jit_auth_monitor`).
3. **Teardown & Termination:**
   - Explicit termination (`POST /sessions/{id}/terminate` or `/users/{id}/sessions/terminate-all`) calls `session_termination.terminate_session()` which sets `TERMINATING`, waits up to 8s for gateway registry removal, settles recording (up to 30s), revokes grant if admin-terminated, and audits.
   - **Verified Gap:** `PATCH /assets/{id}` and `PATCH /applications/{id}` do **not** invoke `terminate_session()` when disabling a target; `DELETE /assets/{id}` / `DELETE /applications/{id}` reject with `409 Conflict` when active sessions exist instead of cleanly terminating or handling them.

---

## 4. Database Architecture & Migrations

- **ORM Models (`backend/app/models/`):** 15 files defining `users`, `user_roles`, `roles`, `permissions`, `role_permissions`, `assets`, `applications`, `policies`, `access_requests`, `approvals`, `jit_grants`, `vault_refs`, `sessions`, `session_events`, `recordings`, `audit_logs`, `risk_events`, `risk_findings`, `app_settings`, and `notifications` (**unused**).
- **Alembic Migration Chain (`backend/migrations/versions/`):**
  `f54df7d869ad` (initial) -> `f293f013e366` (phase 3) -> `4a0d91a07728` (phase 4) -> `235fd5fdd69a` (phase 5 vault_refs) -> `b7c1d2e3f4a5` (app_settings) -> `c3d4e5f6a7b8` (start_path & tls_pin_sha256) -> `d4e5f6a7b8c9` (risk_findings, HEAD).

---

## 5. Known Blockers, Regressions & Disconnected Integrations

1. **Production Config Regression (`backend/app/core/config.py:156, 297`):** `RDP_IGNORE_CERT` defaults to `True`, causing `Settings(ENVIRONMENT="production", ...)` to raise `SettingsError` unless `RDP_IGNORE_CERT=False` or `RDP_CERT_FINGERPRINT` is explicitly set. **Direct evidence:** `tests/test_config.py::test_production_accepts_secure_configuration` and `tests/test_secret_settings.py::test_production_requires_https` both **FAIL** right now when executed with pytest.
2. **Broken Guacamole Cert Fingerprint Parameter (`backend/app/api/v1/rdp_sessions.py:208-209`):** Passes `"certificate": settings.RDP_CERT_FINGERPRINT` to `guacd`, whereas Guacamole 1.5/1.6 does not accept a `certificate` parameter (`cert-tofu` / `ignore-cert` are the Guacamole RDP args; see `test_rdp_gateway.py:33-37` `ARGS` list).
3. **Browser Isolation Recording Disconnect:** `Dockerfile` lacks `ffmpeg`; `compose.yml` lacks a shared `/recordings` volume and uses `read_only: true`; `web_sessions.py:401` marks missing recordings as `COMPLETED`; `Recordings.tsx` has no MP4 video player; `browser_isolation.py:118` health text still says `"recording is not implemented"`.
4. **Disconnected Monitoring Stack:** `prometheus-fastapi-instrumentator` unused; no `/metrics` endpoint; `infrastructure/prometheus/prometheus.yml` and `infrastructure/grafana/` missing despite `docker-compose.yml` referencing them.
5. **Missing Wazuh Integration:** Only a basic JSONL writer (`core/siem.py`) exists; no decoders, rules, agent configs, or pipeline health monitoring.
6. **Windows Sandbox / Local Infrastructure Blocker:** Docker CLI is absent from PATH. Windows sandbox denies cross-process/loopback TCP sockets (`WinError 10013`), blocking live PostgreSQL/Redis tests, `policy-engine/tests/test_api.py` (AnyIO socketpair), and `asyncio` loop creation in `backend/tests/`.
7. **Unused / Unimplemented Modules:** `Notification` model (`models/notification.py`) has no delivery service or UI; `STANDARD_PROXY` web access mode is unimplemented (refused with `ACCESS_MODE_NOT_ISOLATED`); no CI/CD workflows (`.github/workflows/` absent).
