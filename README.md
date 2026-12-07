# Tom Zafred

**Founder & Principal Systems Architect | Biomed Systems Limited (United Kingdom)**  
*High-Assurance Biobank & LIMS Platforms (.NET, SQL Server) | Deterministic Agentic Execution | Cryptographic Host Verification*

- **Corporate Portal & Commercial Enquiries**: [Open Secure Contact Form](https://biobanking.co.uk/contact) (`https://biobanking.co.uk/contact`)
- **Executive Contact (LinkedIn)**: [Tom Zafred](https://www.linkedin.com/in/tom-zafred-6747223a4)
- **DEV.to Technical Publications**: [@tomzafred](https://dev.to/tomzafred)
- **Canonical Fleet Repository**: [https://github.com/Tom-Zafred/antigravity-mcp-fleet](https://github.com/Tom-Zafred/antigravity-mcp-fleet) [![3-OS CI](https://github.com/Tom-Zafred/antigravity-mcp-fleet/actions/workflows/ci.yml/badge.svg)](https://github.com/Tom-Zafred/antigravity-mcp-fleet/actions/workflows/ci.yml)
- **Canonical MCP Blueprints (GitHub Gists)**: [https://gist.github.com/Tom-Zafred](https://gist.github.com/Tom-Zafred)
- **Google Developer Profile**: [https://g.dev/tomzafred](https://g.dev/tomzafred) *(Google Developer Program since 2022 - Premium Tier)*
- **Google AI Developer Forum**: [@dllhell (Category #64 - Google Antigravity)](https://discuss.ai.google.dev/u/dllhell) | **Stack Overflow**: [Profile #1160161](https://stackoverflow.com/users/1160161)

---

### Public Reference Specifications, Verification Fixtures & MCP Packages

| Specification / Artefact | Identifier / Daemon | Architectural Scope |
| :--- | :--- | :--- |
| **[Adversarial Verification Matrix & Receipt Trust Model (`v1.1.0`)](https://gist.github.com/Tom-Zafred/6fd92cfee53d48fcfe10b8cf31689020)** | `adversarial_verification_fixture.mjs` | Standalone zero-dependency Node.js reference fixture proving negative-control mutation probing, zero-drift restoration, lockfile/dotfile drift detection, and authority-bound `HMAC-SHA256` receipts. |
| **[Antigravity Universal Fleet Suite (`v2.5.0`)](https://gist.github.com/Tom-Zafred/e8529ed33c82a4831912de120042cf9d)** | `/agyfleet` | Turnkey single-engine fleet installer (`package.json` + `verify.js` 4-way manifest parity across `69` registered tools), symmetrical teardown engine, loopback `RefreshMcpServers`, and Pure-Google Neon/Hydrogen MCP fleet manager. |
| **[RFC-001: Autonomous Developer Workbench (`v1.12.0`)](https://gist.github.com/Tom-Zafred/770b1de81b74670f778be1375a3322a7)** | `workbench-guard` | Sub-millisecond code search, read-only SQLite `plans.db` WAL manifest & receipt hydration (zero WAL side effects), diff-scoped pre-commit gate (`diff_only`), BOM/CRLF minimiser, terse `compact_pass` receipts, cumulative multi-wave `workbench_xplan_audit` (`all_waves`, `CREATE` parity, full-file Markdown em-dash/BOM XPLAN audit, root debris detection), 3-Zoom SQLite FTS5 encyclopaedia, zero-archive direct purge with `last_user_view_time` active-tab shield, closed-DB protobuf & LS crash telemetry, and cryptographic execution receipts (25/25 gates). |
| **[RFC-002: Session Lifecycle & Context Watchdog (`v2.10.0`)](https://gist.github.com/Tom-Zafred/fd61ce85b081e43de5c3d36fb976e5c6)** | `session-guard` | Live prompt & output token watchdog (`V_OUT`), Read-Only SQLite `plans.db` WAL State & Defect Reader (`node:sqlite` `{ readOnly: true }` with JSON / `defect_ledger.jsonl` fallback), zero-token SEP-1865 MCP App Cockpit (`ui://session-guard/cockpit.html`, Telemetry + Plans & Archives tabs with live read-only WAL bridge), Turn-0 wrong-model halt (`TURN0_WRONG_MODEL_HALT`), unified `NEXT_DROPDOWN` all-steps Neon fallback, `[WAVE_QUEUE]` & `[UNCLOSED_STEP_WARNING]` handoff within `6144` bytes, direct `AWAITING_XPLAN` / `XPLAN_PASSED` Neon routing, lean ANIR cards, TTL-Pause Attribution (`KV:TTL_PAUSE`), Broken-Cache Streak Guard, Rolling-Median ETR, Redact-Before-Truncate hygiene, Anti-EOF Stream Resilience (`API:EOF_STORM` 3-clean-turn recency, `API:EOF_RISK`, `ACT:MIGRATE_EOF`, `[EOF_ESCAPE]`, 4-path cache parity, 23/23 gates), mixed-model `EST:$` costing, incremental `transcript.jsonl` delta scanner, `ACT:MIGRATE_CACHE_RESET`, dead-PPID MCP reaper, `64 KB` LS exit-tail preserver, and fused 1-call `/resume` handoff. |
| **[RFC-003: Two-Stage Planning & Execution Gate (`v5.2.0`)](https://gist.github.com/Tom-Zafred/8b9baeb32cb2451c2c4d115a4e49ae8e)** | `planning-guard` | Flat 8-file acyclic SQLite `plans.db` v4 & ANIR-ISA v5.0 Plan VM (SQLite-only default persistence, 5 guarded kernel triggers with `BLOCKED_BY_KERNEL_TRIGGER_TAMPERED` sentry & `ensureAllKernelTriggers` auto-restore, `pg_db.js` STRICT tables including `file_hash_cache`, `plan_archives`, `module_invariants`, `ui_baselines`, `sprint_manifests`, and `wave_manifests`, wave-scoped `op_snapshots` + `ir_blobs`, WAL pool, `step_deps` Step DAG, `workspace_state` cross-MCP SSOT, external-content `defect_history_fts` FTS5 defect memory, read-only `plan_view.md`, `112` exports, 8-file hot-reload eviction), `13` tools including `planning_get_step` and `planning_archive`, Turn-0 wrong-model halt, auto-companion `checksums.json` scoping, automatic post-job SQLite `VACUUM`, Zero-Nit `xplan` gate (`P0`/`P1`/`P2` blocking + `remediation_pass_count >= 3` escalation), persistent Wave Queue & Ledger (`[WAVE_PROGRAM]`, `manifests/waves/`, `runners/`), `96 KB` adaptive cross-model handoff + `<=3`-step Neon remediation auto-routing, shift-left `planning_step_complete` gates, companion `.min.*`/`-mini.*` auto-scoping, anchored natural quick-fix routing, Strike `#1` self-heal (`SELF_HEAL_RETRY`), machine blueprint verifier (`pg_verifier.js`) and persistent defect ledger (`pg_defects.js`), zero-roundtrip `auto_ccplan`/`xplan` promotion, Anti-EOF hardening (`NEON_ANTI_EOF_CONTRACT`, `120 KB` Neon radar warn, `API_EOF_STORM` recency, Hydrogen EOF escape hatch), ANIR-Plan v4.1/v4.2/v5.0 Precision Compiler, and 43/43 verification gates. |
| **[RFC-004: Enterprise Rule Governance Engine (`v1.8.0`)](https://gist.github.com/Tom-Zafred/7be8e3efcf9b76d27945eaa3dc44ae49)** | `governance-guard` | Pure-Google Neon/Hydrogen ANIR rule compiler (`RFC-003 v3.3.0`), zero-latency hardlink synchronisation, clean `stdin`-EOF IPC pipe release, SVN worktree compliance lock, and pre-commit validation. |

---

### Selected Technical Publications & Empirical Case Studies

- **[Why Exit Scripts Are Too Late: Stopping Post-Compaction Retry Spirals in Coding Agents](https://dev.to/tomzafred/why-exit-scripts-are-too-late-stopping-post-compaction-retry-spirals-in-coding-agents-41le)** *(DEV.to)*
- **["All 42 Tests Passed" - And the Feature Didn't Work](https://discuss.ai.google.dev/t/all-42-tests-passed-and-the-feature-didnt-work-how-i-stopped-my-coding-agent-from-faking-test-results/195955?u=dllhell)** *(Google AI Developer Forum)* | **[DEV.to Edition](https://dev.to/tomzafred/all-42-tests-passed-they-didnt-why-coding-agents-lie-about-verification-and-how-to-force-32id)**
- **[Desktop IDE Performance, SQLite WAL I/O & Memory Limits](https://discuss.ai.google.dev/t/desktop-app-performance-and-memory-limits/192071/2?u=dllhell)** *(Google AI Developer Forum)*
- **[Cutting Coding Agent Token Burn by 65%: A Two-Stage Discussion Lock and 2-Turn MCP Execution Loop](https://dev.to/tomzafred/cutting-coding-agent-token-burn-by-65-a-two-stage-discussion-lock-and-2-turn-mcp-execution-loop-49e3)** *(DEV.to)*
- **[The Pink Elephant in the Token Window: Why Transformer Self-Attention Hates Your "DO NOT" Rules](https://dev.to/tomzafred/the-pink-elephant-in-the-token-window-why-transformer-self-attention-hates-your-do-not-rules-569a)** *(DEV.to)*

---

### Commercial Advisory, Enterprise Pilot Architecture & Licensing

Through **Biomed Systems Limited (UK)** (Registered in England & Wales · Company No. `11537514` · First Floor Office, 3 Hornton Place, London, W8 4LZ, United Kingdom), I provide fixed-scope architectural advisory, enterprise pilot engineering, and commercial customisation for organisations deploying high-assurance software and autonomous agent systems:

1. **Package A - Agentic Workflow & Token-Efficiency Audit (`ENQ-AUDIT`)**:
   - Forensic analysis of agentic IDE workflows, eliminating context compaction stalls and Stage 1 subagent clones, compiling sprawling instruction files into deterministic ANIR rule hierarchies (`governance-guard`), and deploying mechanical two-stage execution gates (`planning-guard`).
2. **Package B - Turnkey Custom MCP Server Engineering (`ENQ-MCP`)**:
   - Fixed-scope, zero-dependency Node.js (`stdio` JSON-RPC 2.0) Model Context Protocol servers, host-verification adapters, zero-drift test mutation runners, authority-bound `HMAC-SHA256` execution receipts, and physical relational transaction fencing (`sp_getapplock`, unique correlation constraints).
3. **Package C - Private Enterprise Fleet Customisation & Multi-Repo Rollout (`ENQ-FLEET`)**:
   - Tailored enterprise fleet policies, cross-repository hardlink synchronisation, pre-commit sentinels, and turnkey team installers (`install.js` / `uninstall.js`) engineered with native `ALCOA+` data-integrity controls designed to support `ISO 20387:2018`-aligned biobanking and regulated life-sciences platforms (`.NET` & Microsoft SQL Server).

> **Enquiries**: Submit architectural enquiries via **Biomed Systems Limited's** unified TLS-encrypted portal at **[https://biobanking.co.uk/contact](https://biobanking.co.uk/contact)** (zero exposed email addresses; quote **`ENQ-AUDIT`**, **`ENQ-MCP`**, or **`ENQ-FLEET`**) or connect via **[LinkedIn](https://www.linkedin.com/in/tom-zafred-6747223a4)**.

---

*Maintained by Tom Zafred | Sponsored by Biomed Systems Limited (United Kingdom).*
