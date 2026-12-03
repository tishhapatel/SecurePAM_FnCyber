# SecurePAM — Updated Dependency-Based Implementation Roadmap (Phase 2)

**Date:** 3 December 2026  
**Repository:** `D:\SecurePAM_fnCyber\SecurePAM` (`main` @ `425c7cf`)  
**Execution Principle:** Work is executed incrementally in strict dependency order. No task is marked complete until its acceptance criteria and tests are verified.

---

## Dependency Order Overview

```
[Phase 3: Core Lifecycle & Defect Fixes — P0]
  TASK-3.0 (Fix config.py RDP_IGNORE_CERT regression + Guacamole cert arg)
     │
     ├──► TASK-3.1 (Asset & Application deactivation -> real session termination + JIT revocation)
     ├──► TASK-3.2 (JIT expiration & revocation active gateway enforcement)
     └──► TASK-3.3 (Unified session lifecycle & fix Browser Isolation FFmpeg/volume/fail-closed/UI player)
            │
            ▼
[Phase 4: Wazuh SIEM / XDR Integration — P0/P1]
  TASK-4.1 (Upgrade SIEM event schema, rotation, correlation_id, pipeline health & metrics)
     └──► TASK-4.2 (Wazuh Manager/Indexer/Dashboard/Agent configs, Decoders & Rules SP-001..SP-012)
            └──► TASK-4.3 (Endpoint telemetry templates: Host, Linux, Windows + positive/negative validation)
            │
            ▼
[Phase 5: Prometheus & Grafana — P0/P1]
  TASK-5.1 (Instrument FastAPI /metrics + custom PAM metrics + Prometheus config & alert rules)
     └──► TASK-5.2 (Grafana datasource/dashboard auto-provisioning + 12 dashboards)
            │
            ▼
[Phase 6 & 7: IAM, Gateways & OpenBao — P2]
  TASK-6.1 (Keycloak real-time MFA webhook receiver + replay protection + frontend TOTP enrollment)
  TASK-7.1 (OpenBao dynamic SSH CA certificates)
  TASK-7.2 (RDP activity metadata extraction)
  TASK-7.3 (Unified WebSocket lifecycle & integration tests)
            │
            ▼
[Phase 8, 9, 10, 11, 12: DevSecOps, Infrastructure, DR & Final E2E — P1/P2]
  TASK-8.1 (Trivy, Semgrep, OWASP ZAP, Suricata evaluation & CI workflows)
  TASK-9.1 (Docker Compose & Terraform static/runtime validation)
  TASK-10.1 (Disaster Recovery Runbook)
  TASK-11.1 & 12.1 (Full Verification Report & 24-Step E2E Demonstration)
```

---

## Detailed Task Breakdown

### Phase 3 — Complete Privileged Access Lifecycle (Priority: P0)

1. **TASK-3.0: Fix Production Config Regression & Guacamole Cert Parameter (`GAP-04`)**
   - **Scope:** Resolve `test_config.py::test_production_accepts_secure_configuration` and `test_secret_settings.py::test_production_requires_https` failures caused by `RDP_IGNORE_CERT: bool = True` default in `backend/app/core/config.py:156` conflicting with production validator at line 297. Also review `rdp_sessions.py:208` Guacamole `"certificate"` parameter vs `ignore-cert` / `cert-tofu`.
   - **Acceptance Criteria:** `test_config.py` (10/10) and `test_secret_settings.py` (23/23) pass; production settings fail closed if `RDP_IGNORE_CERT=true` is explicitly configured without fingerprint/CA, while secure production defaults pass.

2. **TASK-3.1: Asset & Application Deactivation -> Real Session Termination (`GAP-01`)**
   - **Scope:** When `PATCH /assets/{id}` or `PATCH /applications/{id}` disables (`enabled=False`) or moves a target out of `ACTIVE` (or `DELETE` is called with termination support / clean handling), actively terminate all live sessions (`CREATED`, `STARTING`, `ACTIVE`, `TERMINATING`) via `session_termination.terminate_session()`, close Guacamole/SSH/Browser Isolation connections, revoke bound JIT grants, handle retries/failures idempotently, and emit `ASSET_DEACTIVATED` / `SESSION_TERMINATED` / `SESSION_TERMINATION_FAILED` audit & SIEM events.
   - **Acceptance Criteria:** Disabling an asset/application terminates all live sessions across RDP/SSH/Web, revokes bound grants, prevents new requests/launches, and returns clean status/207 on partial gateway failure.

3. **TASK-3.2: JIT Expiration & Revocation Enforcement (`GAP-02`)**
   - **Scope:** Ensure `POST /jit-grants/{id}/revoke` and `JITService` actively close in-process gateway connections (not only DB flips), record failures/escalations, and ensure expired/revoked grants can never launch or sustain sessions.
   - **Acceptance Criteria:** Revoking a grant tears down live sessions across all 3 gateways and handles gateway errors fail-closed.

4. **TASK-3.3: Unified Session Lifecycle & Browser Isolation Recording Fix (`GAP-03`)**
   - **Scope:** Install `ffmpeg` in `infrastructure/browser-isolation/Dockerfile`, mount shared recordings volume in `compose.yml` (keeping container hardened), fix `web_sessions.py` fail-closed recording settlement (never mark `COMPLETED` if no artifact exists), update `browser_isolation.py` health message, and add `<video>` MP4 playback in `frontend/src/pages/Recordings.tsx`.
   - **Acceptance Criteria:** Browser isolation recording failure fails closed; valid MP4 recording is playable in Recording Center UI; `frontend` Vitest tests pass.

---

### Phase 4 — Wazuh SIEM / XDR Integration (Priority: P0 / P1)

5. **TASK-4.1: Structured SIEM Event Pipeline (`GAP-05`)**
   - **Scope:** Upgrade `backend/app/core/siem.py` and `audit.py` to emit the documented schema (`event_id`, `timestamp`, `event_type`, `severity`, `actor_id`, `target_id`, `request_id`, `session_id`, `correlation_id`, `source_component`, `outcome`, `reason`, `risk_level`, `metadata`) with strict secret scrubbing, log rotation (`RotatingFileHandler`), `0o640` permissions, write-failure counters/health status in `health.py:_check_siem()`.
   - **Deliverables:** `docs/WAZUH_EVENT_SCHEMA.md`.

6. **TASK-4.2 & 4.3: Wazuh Stack, Decoders, Rules `SP-001`–`SP-012` & Endpoint Telemetry (`GAP-06`)**
   - **Scope:** Add supported Wazuh integration configs (`infrastructure/wazuh/`), `ossec.conf` agent `<localfile>` configuration, custom JSON decoders, detection rules `SP-001` through `SP-012` (custom rule IDs >= 100100), Windows/Linux/Host endpoint telemetry templates, and positive/negative rule validation test harness (`wazuh-logtest` fixtures + unit tests).
   - **Deliverables:** `docs/WAZUH_INTEGRATION_ARCHITECTURE.md`, `docs/WAZUH_CUSTOM_DETECTION_RULES.md`, `docs/WAZUH_DEPLOYMENT_AND_VALIDATION.md`.

---

### Phase 5 — Prometheus and Grafana (Priority: P0 / P1)

7. **TASK-5.1: Backend `/metrics` Instrumentation & Prometheus Config (`GAP-07`)**
   - **Scope:** Mount `prometheus-fastapi-instrumentator` in `backend/app/main.py` (with custom PAM metrics: active sessions, auth/MFA failures, policy decisions, session terminations, SIEM write failures, avoiding sensitive labels), create `infrastructure/prometheus/prometheus.yml` and `alerts.yml`.
   - **Deliverables:** `docs/MONITORING_ARCHITECTURE.md`.

8. **TASK-5.2: Grafana Auto-Provisioning & 12 Dashboards (`GAP-08`)**
   - **Scope:** Create `infrastructure/grafana/provisioning/` (datasources & dashboards) and JSON dashboards covering all 12 required operational & security panels; wire into `docker-compose.yml`.
   - **Deliverables:** `docs/GRAFANA_DASHBOARD_CATALOG.md`.

---

### Phase 6 & 7 — Keycloak MFA, OpenBao SSH CA, RDP Metadata & WS Tests (Priority: P2)

9. **TASK-6.1:** Keycloak real-time MFA webhook receiver (`POST /api/v1/auth/keycloak-events` with HMAC/timestamp/replay/dedup) + Java listener option + frontend TOTP QR enrollment workflow.
10. **TASK-7.1:** OpenBao dynamic SSH CA certificate signing (`ssh/issue/...`) & `AsyncSSHTerminalGateway` support.
11. **TASK-7.2:** Searchable RDP activity metadata extraction & audit correlation (`docs/` + `rdp_recording.py` + `recordings.py`).
12. **TASK-7.3:** Unified WebSocket integration tests across SSH, RDP, and Web Isolation.

---

### Phase 8–12 — DevSecOps, Infrastructure, DR & Final E2E (Priority: P1 / P2)

13. **TASK-8.1:** DevSecOps tooling evaluation & configs (Trivy, Semgrep, OWASP ZAP, optional Suricata) + `.github/workflows/ci.yml`.
14. **TASK-9.1:** Docker Compose & AWS Terraform static/runtime validation (`docs/DEPLOYMENT_READINESS_REPORT.md`).
15. **TASK-10.1:** Comprehensive Disaster Recovery Runbook (`docs/SECUREPAM_DISASTER_RECOVERY_RUNBOOK.md`).
16. **TASK-11.1 & 12.1:** Complete Testing & Security Verification (`docs/SECURITY_TESTING_REPORT.md`) + 24-Step End-to-End Lab Demonstration (`docs/FINAL_END_TO_END_DEMONSTRATION.md`).

---

## Implementation Ledger

| Task ID | Status | Verification Evidence |
|---|---|---|
| **Phase 1 & 2 Audit** | **COMPLETED** | `docs/MASTER_REPOSITORY_ANALYSIS.md`, `VERIFIED_REQUIREMENT_MATRIX.md`, `UPDATED_IMPLEMENTATION_GAP_ANALYSIS.md`, `UPDATED_IMPLEMENTATION_ROADMAP.md` |
| **TASK-3.0** | **COMPLETED** | `test_config.py` (11/11 passed), `test_secret_settings.py` (25/25 passed), `config.py`, `rdp_sessions.py`, `.env.example` |
| **TASK-3.1** | **PENDING (NEXT)** | Ready to implement |
| **TASK-3.2 – 12.1** | **PENDING** | Queued in dependency order |
