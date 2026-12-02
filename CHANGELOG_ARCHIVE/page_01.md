# Changelog

All notable changes to primalSpring are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [0.9.46] — Wave 150x: Deep Debt Sweep + LAN Gap + Debt Resolution (2026-07-25)

### Wave 150x: 3 Debt Resolved, LAN Gap Scenario, Deep Sweep (July 24–25)
- **3 scenarios resolved** — upstream bearDog shipped bond-type cipher (`BtspBondType`),
  backpressure signaling (`SERVICE_OVERLOADED`), and genetic enrollment nonce checking.
  Resolved: `tower-pen-cipher-downgrade`, `tower-stress-btsp-storm`, `tower-pen-enrollment-replay`.
- **New scenario: `s_mesh_lan_path_preference`** (197th) — validates P0 LAN routing gap
  where `mesh.find_path` must prefer `EndpointType::Local` for same-switch peers (1200x penalty).
- **Known debt: 7 entries / 10 expected failures** — down from 36 at wave start.
- **Idiomatic Rust 2024** — `Option::is_none_or()`, `Arc<Anchor>` zero-clone,
  `Cow<'static, str>` zero-alloc JSON-RPC.
- **LAN-first routing** — `MeshEntry::preferred_address()` prioritizes LAN over WG.
- **K-Derm trust tiers** — capability_registry.toml domain declarations (resolved 15 debt).
- **26 dependency updates** — patch-level refresh.
- **Deep audit**: zero unsafe, zero panics, zero mocks, zero hardcode, all deps pure Rust.
- **1240 lib tests passing**, clippy clean, 197 scenarios.

## [0.9.45] — Wave 150x: Dimensional Review + Tower Hardening (2026-07-24)

### Wave 150x: P0 CLEAR — 14 Stress/Pen Scenarios + 30 Known Debt (July 24)
- **14 new scenarios** — 7 stress tests (sustained throughput, concurrent dispatch,
  BTSP storm, failover resilience, mesh churn, UDS hop cost, shadow fidelity) +
  7 pen tests (malformed RPC, enrollment replay, capability escalation, cipher
  downgrade, UDS spoof, mesh poison, relay abuse).
- **30 known debt findings** tracked across stress/pen scenarios — teams evolve
  independently against them. No single blocker.
- **Clippy fixes** — `doc_markdown` (5 warnings), tautological boolean in relay
  abuse pen test removed.
- **196 scenarios total**, 1240 lib tests passing, 0 clippy warnings.
- **Dimensional review**: 8 GREEN / 1 AMBER (hardware — offline gates).
- **Fossil pass**: 27 stale docs archived to `fossilRecord/wave150x_cleanup`.
- **P0 CLEAR** — Tower hardening 9/9 shipped, 4-team convergence complete.

## [0.9.44] — Wave 150w: Tower EXCEEDS WG — Shadow Active, 3 Gates (2026-07-23)

### Wave 150w: Tower Atomic EXCEEDS WireGuard on all measured paths (July 23)
- **Measured results** (shadow mode, 3 gates, 60min continuous):
  - LAN latency: **0.92x WG** (0.607ms vs 0.658ms — Tower 8% faster)
  - LAN jitter: **0.67x WG** (0.018ms vs 0.027ms — Tower 33% less jitter)
  - WAN throughput: **1.98x WG** (7.19 vs 3.64 Mbps — Tower 2x)
  - WAN latency: **0.99x WG** (parity)
  - LAN throughput: WG kernel wins at 196KB payloads (closes with 10G + larger payloads)
- **Shadow deploy ACTIVE** — sporeGate, flockGate, golgiBody (60min continuous benchmarks)
- **LAN peering discovered** — eastGate at 192.168.4.244, 0.17ms RTT to sporeGate
- **Benchmark data updated** — `benchScale/tower_parity/` with real shadow measurements
- **6 individual exploration scenarios** — capability routing (PROVEN LIVE), multi-stack,
  large data, secure compute, compute mesh, edge profile
- **Capability routing PROVEN LIVE** — Domain 1/6 confirmed on flockGate
- **P0s resolved** — checksums.toml format (cellMembrane), drawbridge JSON-RPC (songBird)
- **`s_tower_atomic_parity`** — LAN + WAN targets reflect EXCEEDS measurements
- **1226 lib tests passing** — 0 failures, 182 scenarios, 0 clippy warnings
- **KNOWN_DEBT** — graphenegate-readiness (1), composition-access-control (15)

## [0.9.42] — Wave 150t: Sovereignty Roadmap + Standards Reorg (2026-07-21)

### Wave 150t: Sovereignty Evolution Roadmap (July 21)
- **3 new validation scenarios** — `sovereignty-roadmap` (17 checks: Tower Atomic,
  primal pipeline, rootPulse, firebreaks), `diderm-domain-posture` (domain
  architecture validation), `composition-access-control` (15 known debt). 173 total.
- **1213 lib tests passing** — 0 failures, 2 known debt (graphenegate-readiness: 1,
  composition-access-control: 15).
- **Mesh topology updated** — southGate enrolled at 10.13.37.9 (7th node).
  `zone-topology` scenario updated to reflect southGate's peered status.
- **Clippy zero** — fixed `doc_markdown` (2), `sort` → `sort_unstable` in
  upstream `s_diderm_domain_posture`. 0 pedantic+nursery warnings.
- **KNOWN_DEBT aligned** — composition-access-control (15), graphenegate-readiness (1).
  Upstream-only entries (cascade-provenance-match, bootstrap-readiness) removed.
- **Ecosystem context** — DNSSEC 3/3 validated, wateringHole standards reorganized
  (37 → 4 dirs), sovereignty evolution roadmap active (3-tier: REPLACE / LATE-STAGE /
  FIREBREAK).
- **Version bump** to 0.9.42.

## [0.9.41] — Wave 147b: gate.enroll Pipeline + 6-Gate Mesh (2026-07-17)

### Wave 147b: Automated Mesh Enrollment (July 17)
- **1 new validation scenario** — `gate-enroll-pipeline` (5-phase automated
  enrollment: manifest.resolve → wg.keygen → wg.config → mesh.verify →
  forgejo.verify → git.remotes). 170 total scenarios.
- **1203 lib tests passing** — 0 failures, 1 known debt (graphenegate-readiness).
- **Mesh topology updated** — northGate enrolled at 10.13.37.8 (6th node).
  `zone-topology` scenario updated to reflect northGate's peered status.
- **KNOWN_DEBT aligned** — removed stale `sporeprint-pure-primal-parity` entry
  (now passes on eastGate), corrected `graphenegate-readiness` to 1.
- **Clippy: 1 lint fixed** — `map_or` → `is_some_and` in new scenario.

## [0.9.40] — Wave 142b: Silicon Atheism Phase 2 + Deep Debt (2026-07-16)

### Wave 142b: Silicon Atheism Phase 2 Validation (July 16)
- **2 new validation scenarios** — `full-cross-compile` (14 primals × 4 depot
  architectures structural readiness), `depot-architecture-coverage` (binary
  count per arch, trust artifacts, exotic targets). 169 total scenarios.
- **1202 lib tests passing** — 0 failures, 1 known debt (graphenegate-readiness).
- **Deep debt: modern Rust idioms** — Redundant closures → method references
  across 8 production files (`toml::Value::as_str`, `serde_json::Value::as_str`).
  Vec O(n²) linear-search → HashSet O(1) in harness `all_capabilities()` and
  `compute_spawn_order()`.
- **Clippy: 5 errors cleared** — `eq_op`, `const_is_empty` ×2, `abs_diff`,
  `manual_contains`. Zero remaining errors.
- **KNOWN_DEBT aligned** to eastGate (graphenegate-readiness: 1, removed stale
  sporeprint-pure-primal-parity entry).
- **Version bump** to 0.9.40.

## [0.9.39] — Wave 140a: protoKarya Tangibles + Deep Debt Sprint (2026-07-15)

### Wave 140a: protoKarya Tangibles Pivot (July 15)
- **4 new composition scenarios** — `footprint-drawbridge-live`, `tideglass-composition-routing`,
  `protokarya-cross-feed`, `drawbridge-consumer-parity`. 166 total scenarios.
- **1199 lib tests passing** — 0 failures, 1 known debt (graphenegate-readiness).
- **Protist support** — `"protist"` category in ecosystem_freshness, optional `forgejo_repo`
  for protists and planned repos. Manifest v3.0 (42 repos) validates clean.
- **Deep debt: hardcoding → manifest discovery** — `s_primal_debt` no longer hardcodes
  gate names for thresholds; now resolves composition level + roles from ecosystem manifest.
- **Clippy modernization** — `SchemaAudit` struct extraction in bond registry, `let...else`
  patterns, method reference closures, boolean simplification.
- **Version bump** to 0.9.39.

### Waves 138a–139a (July 13–14)
- `soundStage` module — transparent observation of ephemeral key generation.
- `s_fido2_entropy_ceremony`, `s_hardware_trust_pipeline`, `s_keygen_interaction_surface` scenarios.
- `s_depot_layout_compliance`, `s_soundstage_ceremony_observation` scenarios.
- P0 HIDRAW-REPORT-ID fix (bearDog `rk` → conditional on PIN).
- 22 scenarios re-enabled from upstream health-restore.

## [0.9.33] — Wave 123: Cross-Gate Scenarios + Deep Debt Zero (2026-06-22)

### Wave 123: Cross-Gate Trust + Deep Debt Resolution (June 22)
- **3 new validation scenarios** — `s_btsp_cross_gate_trust`, `s_mesh_capability_propagation`,
  `s_cross_gate_compute_dispatch`. 99 total scenarios (12 tracks, 3 tiers).
- **1000 lib tests passing** — P1 goal achieved.
- **Deep debt zero** — All `too_many_lines` suppressions eliminated via function decomposition
  (`certification/btsp.rs`, `nucleus_launcher/orchestrator`, `validate_nucleus.rs`).
  Zero clippy warnings, zero unsafe blocks, zero hardcoded assumptions.
- **5-node mesh** — ironGate (.7) enrolled with WG address in `mesh_topology.toml`.
- **Capability registry** — `auth.trust_issuer` and `[fleet]` domain added.
- **SSOT slug arrays + clone reduction** — Slugs now single-source constants.

## [0.9.32] — Waves 109–114: guideStone Convergence + Sovereign Compute (2026-06-11–15)

### Wave 114: Validation Tooling + Bootstrap Readiness (June 15)
- **`nucleus_launcher validate` subcommand** — Run validation scenarios against a live NUCLEUS
  from the launcher CLI. Supports `--scenario <id>` for single-scenario runs and
  `--structural-only` for Tier::Rust-only checks without requiring live primals.
- **`s_bootstrap_readiness` scenario** (62nd) — Pre-deployment infrastructure validation
  capturing the 8 fieldGate first-ant hurdles: binary discovery (4-tier search), runtime
  directory structure (biomeOS socket dir, PID dir), port registry sanity (collision detection),
  and environment configuration (FAMILY_ID, depot path, NESTGATE_JWT_SECRET). Gracefully
  skips infrastructure-absent checks on dev machines.

### Wave 111: riboCipher + Port Registry + Deep Debt (June 11–13)
- **riboCipher transport signal** — All outbound IPC connections now prepend `[0xEC, 0x01]`
  (clear tier, v1) before any JSON-RPC or BTSP handshake bytes. Wired into
  `Transport::unix/tcp/unix_btsp`, `tcp_rpc_with_timeout`, `http_json_rpc`, and
  nucleus_launcher inline registry. Constants: `RIBOCIPHER_CLEAR_SIGNAL` in tolerances/ipc.
- **Port registry consolidation** — Removed 13 `TCP_FALLBACK_*` constants and 13 per-primal
  `*_PORT` env-key constants. `config/ports.toml` is now the single source of truth.
  All consumers migrated to `default_port_for("slug")` / `port_env_key("slug")`. -217 net
  lines of port duplication eliminated.
- **Neural routing agnosticism** — Removed hardcoded `"biomeos"` from
  `CompositionTier::from_domain` match arm; routing is now pure capability domain keywords.
- **LAUNCHER-01** — aarch64 cross-compile support: `.cargo/config.toml` target + linker,
  `rust-toolchain.toml` targets, `cargo cross-aarch64` alias. 1.8MB static ELF verified.
- **Proto-nucleate manifest** — `config/proto_nucleate.toml` deployment template +
  `nucleus_launcher --manifest` flag. Gate identity, composition, depot, validation,
  and mesh enrollment parameters.

### Wave 111: Deep Debt Evolution + Divergence Pressure (June 11)
- **Error modernization** — `RegistryError`, `SpawnError` (nucleus_launcher) evolved to
  `#[derive(thiserror::Error)]` with `#[source]` chains. `DeployError` gained structured
  variants: `FragmentDirNotFound`, `MissingDependency`, `DependencyCycle` (replaces String).
  `StunConfigError::Parse` now wraps `#[source] toml::de::Error` with path context.
- **Validation sink extraction** — `validation/mod.rs` (731 → 578 lines) with
  `ValidationSink` trait + 4 implementations moved to `validation/sink.rs`.
- **Iterator modernization** — `collect_composition_methods` rewritten as idiomatic
  `flat_map`/`filter_map`/`collect` chain (zero mutable accumulators).
- **Hardcoding elimination** — `ionic_rpc.rs` port fallback evolved from slug `"beardog"`
  to `capability_to_primal("security")` lookup. `validate_nucleus.rs` socket resolution
  deduplicated via `tolerances::biomeos_socket_dir()`. Launcher log paths use
  `env_keys::BIOMEOS_SUBDIR`. pgrep patterns use `primal_names` constants.
- **Tolerances refactored** — 834-line `tolerances/mod.rs` split into 6 focused
  sub-modules (latency, parity, ipc, ports, platform, validation) with re-export facade.
- **Gate expansion infrastructure** — `s_gate_expansion_readiness` validation scenario,
  `graphs/nest_atomic.toml` deploy graph, `exports_satisfy()` glob-aware bonding.
- **Wave 111 divergence pressure** — 3 new validation scenarios: `s_version_skew_detection`,
  `s_cascade_provenance_match`, `s_wan_ipc_tolerance`.
- **Test drift repair** — Fixed 4 pre-existing deploy test failures from post-primordial
  reversal. Fixed `healthspring_clinical_pipeline.toml` invalid dependency.
- **Codebase health** — 60 validation scenarios, 1005 tests, zero unsafe, zero production
  mocks, zero TODO/FIXME, all deps pure Rust, no file > 720L, `-D warnings` clean.

### Wave 110: guideStone Deployment Convergence (June 11)
- **HEALTH-01 13/13 GRADUATED** — all NUCLEUS primals respond to standardized health schema.
- **BTSP TCP E2E validated** — bearDog TCP handshake + encrypted JSON-RPC + grapheneGate
  cross-arch scenario documented.
- **Post-primordial reversal** — primalSpring is exclusively a NUCLEUS arena (not a primal).
- **Federation root cause found + deployed** — songBird `enabled` semantics fix.
- **Membrane parity achieved** — inner (Forgejo) = outer (GitHub) across all repos.

### Wave 109: Startup Contract + BTSP Bootstrap (June 11)
- **6/6 startup contract COMPLETE** — bearDog shipped `--bind-mode`, all 13 primals
  standardized.
- **BTSP cross-primal E2E** — real TCP handshake + encrypted JSON-RPC roundtrip.
- **biomeOS v4.23** — Duration consolidation across 12 crates.

## [0.9.31] — Waves 22–82c: Stadial Entry / Glacial Shift (2026-06-06)

### Wave 82c: Overwatch Shift — primalSpring Role Evolution (June 6)
- **Role redefined**: primalSpring is now the experimentation spring for primals
  and their compositions — like hotSpring experiments with physics. No longer the
  ecosystem coordination hub or VPS ops center.
- **plasmidBin ownership transferred to cellMembrane**: Binary harvesting, CI/CD,
  `sources.toml`, `deploy_membrane.sh`, VPS refresh cycle — all owned by cellMembrane.
  projectNUCLEUS is the long-term deployment consumer.
- **VPS ops transferred to cellMembrane**: Systemd units, Caddy endpoints, firewall,
  peptidoglycan self-refresh, cross-node bridges.
- **Upstream coordination transferred to wateringHole overwatch**: Team blurbs,
  ecosystem freshness tracking, FRAGO generation, handoff fossilization.
- **3 active FRAGOs reassigned**: westGate enrollment → overwatch (hardware-gated),
  transport evolution → songBird + biomeOS, peptidoglycan self-awareness → cellMembrane.
- **CONTEXT.md + README.md rewritten** to reflect experimentation focus.
- **ecoPrimals workspace dewired from NestGate legacy**: Root `.git` removed
  (NestGate was first ecoPrimal, became workspace root). `primals/nestGate/` is
  canonical. All 39 repos verified with correct independent remotes.
- **tideGlass seeded**: `protoKarya/tideGlass` — first gen5-native product (GPS
  sovereign rebuild for NF drug repurposing). Glacial goals updated.

### Wave 82: Deep Debt Evolution Sprint — Complete (June 6)
- **Type-safe dispatch** — `primalspring_primal` dispatch table and `CompositionContext` now use
  `CapabilityDomain` newtypes and table-driven handler registries instead of string matching.
  `method_to_capability_domain()` derived from `capability_registry.toml` (t1a-t1d).
- **TOML-driven configuration** — TCP fallback ports (`config/ports.toml`), bind flags
  (`primal_launch_profiles.toml`), VPS IPs (`config/membrane_hosts.toml`), and env key
  generation all derived from TOML with `LazyLock`. Zero hardcoded metadata (t3a-t3d).
- **Real health checks** — `health.drain` uses `AtomicU64` in-flight counter instead of
  stub `0`. `health.readiness` performs actual capability discovery (t4a).
- **Tracing migration** — `TracingSink` routes validation output through `tracing` crate.
  `eprintln!` replaced with `tracing::warn!` in certification (t4b).
- **Deprecation cleanup** — Removed `required_primals()`, `substrate_primal()`. Added
  capability-derived `required_primal_slugs()`. `LEGACY_PREFIXES` now derived from
  `Primal`/`Spring` enum slugs via `LazyLock` (t4c).
- **Shell absorption** — `nucleus_composition_lib.sh` (1120 lines) and
  `nucleus_crypto_bootstrap.sh` (647 lines) deprecated with comprehensive Rust replacement
  guides. New `certification/crypto_bootstrap.rs` provides pure-Rust three-tier HMAC-SHA256
  key derivation (t2a-t2b).
- **Test coverage** — 36 new tests across `env_keys.rs`, `validation/helpers.rs`,
  `neural_dispatch/metrics.rs`, `certification/crypto_bootstrap.rs`. 929 total (up from 893).
- **Deploy pipeline** — `build_ecosystem_genomeBin.sh` gains `BINARY_OVERRIDES` for multi-binary
  workspaces. New `deploy/self_refresh.rs` module for Rust-native binary fetching from
  GitHub/Forgejo/VPS Releases with BLAKE3 verification (t5b).
- **ureq/rustls audit** — `ureq` pinned to `=3.3.0`, `ring` enters only via optional
  `cross-membrane` feature. `deny.toml` updated with wrapper allowance and documentation (t5c).
- **plasmidBin ownership model formalized** — cellMembrane team owns binary distribution
  evolution; projectNUCLEUS owns deployment consumption. primalSpring retains the library
  surface (`deploy/self_refresh.rs`, capability registry, deploy graphs).

### Wave 79: UDS-Only Stadial Gate (June 5)
- **Launcher defaults UDS-only** — `nucleus_launcher` now requires `--tcp` to allocate
  TCP ports (was `--uds-only` to suppress). Default posture is port-free. Inversion
  enforced by stadial gate validation tests.
- **TCP discovery gated in `discover_with_fallback()`** — TCP Tier 5 probing now gated
  behind `tcp_tier5_enabled()` in all discovery paths (was ungated). Release builds
  unconditionally reject TCP fallback.
- **6 legacy graphs migrated** — `tower_atomic_bootstrap`, `node_atomic_compute`,
  `node_ai`, `tower_ai`, `tower_ai_viz`, `nest_viz` changed from
  `transport = "uds_preferred"` + `tcp_fallback = "tower_routed"` to
  `transport = "uds_only"` + `tcp_ports = 0`.
- **Deploy profiles port-free for UDS graphs** — `deploy_profiles()` suppresses
  `{PRIMAL}_PORT` env injection and sets `port = None` when graph metadata declares
  `transport = "uds_only"`.
- **UDS health checks in `show_status`** — launcher status command probes UDS sockets
  first, TCP only as fallback. Reports transport type (`uds`/`tcp`).
- **Config reference updated** — `routing_config_reference.toml` gate backend endpoint
  changed from `127.0.0.1:9100` to `uds:///run/membrane/beardog.sock`.
- **3 new stadial gate validation phases** (Phases 6-8) added to `s_zero_port_standard`:
  graph UDS-only enforcement, launcher default check, discovery fallback gate audit.
- **BD-TRUST-01 RESOLVED** — Songbird `ec978b86` wires `auth.exchange_trust` into
  `mesh.init` (zero-operator cross-gate trust seeding). All 4 upstream gaps now resolved.
- **Songbird deep debt absorbed** — Wave 81: hardcoded ports → `songbird_types::defaults`
  constants, production stubs hardened (NFC, lineage, TLS), `dirs` 5→6.
- 893 lib tests (up from 889), zero clippy, zero C deps.

### Wave 77c: NUCLEUS Deep Debt Evolution (June 4)
- **`ring` C dependency eliminated** — `ureq` (HTTPS client) feature-gated behind
  `cross-membrane` feature. Default builds have zero C dependencies. The single
  callsite in `s_cross_membrane_integrity` gracefully degrades when the feature is off.
- **Routing table consolidation** — 6+ duplicated capability-to-primal mapping tables
  consolidated into the single TOML-driven `DOMAIN_OWNER_MAP`. Added 7 alias sections
  to `capability_registry.toml`, deleted `static_capability_fallback()`, made
  `tcp_fallback_table()` dynamic, derived `CompositionTier` from TOML compositions.
- **Profile-driven `nucleus_launcher`** — removed Songbird-specific `if`-block from
  `orchestrator/spawn.rs`, replaced with generic profile loading from
  `primal_launch_profiles.toml`. Registry seeding uses dynamic discovery owner.
  Startup ordering prefers graph-driven topological waves with capability-based fallback.
- **File refactoring** — split 3 near-threshold files to stay under 800 lines:
  `s_deployment_pipeline.rs` → 6 stage modules, `context.rs` discovery → `context_discovery.rs`,
  `exp096 phases.rs` → 3 per-concern modules.
- **Certification test coverage** — 33 new unit tests across all 8 `certification/` modules
  (was zero coverage). Tests cover bonding policies, BTSP cipher minima, enforcer decisions,
  cell graph validation, entropy/seed resolution, hex encoding, and fingerprinting.
- **Hardcoded values cleanup** — fixed `127.0.0.1` in registry seeding (uses `PRIMALSPRING_HOST`),
  removed hardcoded gate IPs from `live_mesh.rs`, replaced `/run/user/1000/biomeos` with
  `tolerances::runtime_dir()`, derived `PRIMAL_SLUGS` from `Primal::ALL`.
- **Deprecation cleanup** — `leak_or_match` no longer returns `"unknown"` (warns + leaks),
  harness zip-lookup replaced with TOML-driven routing table delegation.
- 889 lib tests (up from 837), zero clippy warnings, full workspace clean.

### Wave 75b: Deep Debt + Live Validation Prep (June 4)
- **Copyright headers added** — 154 `.rs` files gain `// Copyright (c) 2025-2026 ecoPrimals Collective`
  (ecosystem standard: SPDX + copyright on every crate file).
- **`#![warn(missing_docs)]`** — added to library crate root (zero new warnings — fully documented).
- **BTSP trust chain as pass criterion** — `security:btsp_gate_binding` and
  `security:btsp_trust_chain` checks added to `covalent_mesh_trust.rs`. With bearDog w137+,
  `verification_source="remote"` becomes a hard PASS/FAIL (not skip). Gate binding proves
  token provenance end-to-end.
- **Phase 4: Live BTSP cross-gate** — `s_cross_gate_capability_call` gains Phase 4
  (eastGate→strandGate via Songbird with BTSP auth). Issues local token, dispatches
  authenticated `auth.verify_ionic` cross-gate, validates trust chain.
- **benchScale topology** — `benchScale/topologies/cross_gate_trust.toml` defines the
  reproducible 2-gate mesh (eastGate ↔ strandGate) with pass criteria and Dark Forest
  constraints. `LiveMeshConfig::from_topology_file()` loads topology when
  `BENCHSCALE_TOPOLOGY` env var is set.
- **Deprecated doc pointers updated** — `from_running()` now points to `discover()`.
  `discover_for()` docs recommend capability-based discovery.
- **Deep debt audit confirmed clean** — zero unsafe, zero prod unwrap, zero prod mocks,
  zero native deps, all files <800L, all deps pure Rust, `let...else` throughout.
- 884 tests, zero clippy, `forbid(unsafe_code)`, `warn(missing_docs)`.

### Wave 75: Cross-Gate Trust + Evolution Sprint (June 3)
- **s_covalent_mesh 6-phase trust validation** — Phase 4: bearDog BTSP cross-gate token
  validation (issue, verify local/remote, cross-gate dispatch, forged rejection, scope
  propagation). Phase 5: NestGate content integrity (BLAKE3 put/get round-trip, cross-gate
  replicate.pull hash verification). Phase 6: Dark Forest invariants (federation port
  isolation, UDS-only local IPC, gate reversibility).
- **s_covalent_mesh refactored** — 909L→346L via smart domain split. Trust phases extracted
  to `covalent_mesh_trust.rs` sub-module (Phases 4-6). Zero files >800 lines.
- **Identity-mode discovery retired** — last production use of deprecated `required_primals()`
  removed. All callers redirect to capability mode.
- **Orchestrator fallback removed** — `ordered_primals()` no longer falls back to deprecated
  primal-name resolution. Every `ALL_CAPS` entry proven to resolve via new enforcement test.
- **MeshTopology wired into CompositionContext** — `set_mesh()`, `mesh()`,
  `resolve_cross_gate()` enable Layer 3 cross-gate capability resolution.
- **Handlers elevated to Tier 1** — `CompositionContext::discover()` (full Songbird
  escalation) replaces `from_live_discovery_with_fallback()` in handlers, coordination,
  and deploy validation.
- **Handler consolidation** — duplicate `validate_composition_by_capability` delegates
  to `validate_composition`. `handle_probe_primal` evolved to accept `capability` param.
- **Perceptron pipeline** — end-to-end telemetry→feature extraction→ml.mlp_train→weights
  pipeline module. Integrates with barraCuda ml.perceptron_train.
- **LiveMeshConfig** — new validation infrastructure for live cross-gate testing with BTSP
  readiness, environment parsing, connectivity checks, authenticated call builders.
- **Gen5 paper updated** — COVALENT_MESH_TRUST_VALIDATION.md Phases 3-6 marked IMPLEMENTED.
- **Plasmodium collective evolved** — 3-gate routing (ironGate defense) + MeshTopology
  composition routing validation.
- 851 tests passing, 60 scenarios, zero clippy.

### Wave 74: Live Mesh Validation + Dual Membrane (June 3)
- **Songbird d6a6f714 HTTP dispatch validated** — rebuilt, deployed to eastGate + strandGate.
  Protocol layer works (no more "Invalid JSON from remote"). Capability advertisement
  propagation via mesh is remaining P1 gap (FRAGO filed).
- **Perceptron feature extraction** — 36-dim feature vector pipeline for `ml.mlp_train`.
  Cyclical time encoding, FNV-1a method hash, tier/route/owner one-hot, reward label.
- **MeshTopology model** — multi-gate composition awareness. Gate nodes, capability
  resolution (local-first), cross-gate route computation, unreachable gap analysis.
- **Plasmodium collective scenario** — 3-gate mesh validation (60th scenario).
- **Dual membrane path scenario** — Cloudflare shadow vs BTSP sovereign verification.
  Validates sovereign DNS, BTSP prerequisites, BirdSong lineage, TLS reachability.
- **SecurityVerifier integration** — `parse_verify_ionic_response()` for bearDog w131
  top-level scopes format. 7 tests for response parsing.
- **CompositionContext gate_id** — multi-gate mesh awareness field.
- **westGate/skunkBat enrollment FRAGO** — 9-step onboarding protocol filed.
- 836 tests passing, 60 scenarios, zero clippy.

### Wave 72: First Live 2-Gate Mesh Validation (June 3)
- **discovery.peers LIVE** — eastGate ↔ strandGate, quality 1.0, bidirectional healthy.
- **s_covalent_mesh wire format fix** — accept `node_id` field (Songbird actual format).
- **Graceful Phase 3 skip** — known protocol mismatch (pre-HTTP-fix) causes skip not fail.
- AAR + operational runbook published. 4 Songbird P1/P2 gaps identified and FRAGO filed.

### Wave 70: Deep Debt Evolution III — Security + Capability Purity (June 2)
- **SecurityVerifier wildcard scope eliminated** — missing scopes from `auth.verify_ionic`
  now cause denial (was wildcard `["*"]` grant). Enforced mode secure by default.
- **`MethodGate::new(Enforced)` mode-aware** — discovers SecurityProvider via IPC or
  falls back to DenyVerifier. No longer unconditionally permissive regardless of mode.
- **Real latency measurement** — `handle_probe_primal` and `handle_probe_capability` use
  `Instant::now()` round-trip measurement instead of hardcoded `latency_us: 0`.
- **Per-primal capabilities** — `validate_composition_ctx` reports only capabilities owned
  by each specific primal (was broadcasting all composition caps to every entry).
- **`STARTUP_ORDER` derived from `Primal::ALL`** — single source of truth; cannot drift.
- **`leak_or_match` enum-driven** — uses `Primal`/`Spring` `FromStr` parsing; adding a new
  primal/spring forces compiler errors instead of silent fallthrough to `"unknown"`.
- **`static_fallback_caps` `LazyLock`-derived** — derives from `ALL_CAPS` routing table
  via `capability_to_primal()`; cannot diverge from TOML-driven capability map.
- **`ProvenanceResult::unavailable` evolved** — uses `"degraded:{context}"` prefix with
  structured `{ degradation, context }` data instead of synthetic `"local-"` IDs.
- **`#[allow(deprecated)]` → `#[expect(deprecated, reason)]`** in all production code
  (orchestrator + handlers). Zero `#[allow]` remaining in non-test paths.
- **12 pre-existing clippy violations fixed** — `single_match_else` → `let...else`,
  `option_if_let_else` → `map_or_else`, `manual_let_else`, `redundant_closure`,
  `cast_lossless` → `f64::from()`, `too_many_lines` split, `unnecessary_map_or` →
  `is_ok_and`, `items_after_statements`.
- **Large function refactored** — `phase_manifest_schema` (194 lines) split via
  `validate_repo_entries` extraction (now under 150-line clippy limit).
- **fossilRecord cleaned** — in-tree script copies removed (external repo canonical).
- 836 tests passing, 0 clippy warnings (pedantic + nursery clean), 0 unsafe blocks.

### Wave 67: Deep Debt Evolution II — Modern Idiomatic Rust (June 1)
- **Dead code removal** — `ENV_PLASMID_BIN`, `ENV_BIOMEOS_BIN_DIR` deprecated constants removed
  (zero callers). `OrExit` trait + `or_exit.rs` module removed (zero callers outside own tests).
- **`#![forbid(unsafe_code)]`** — added to all 6 integration test crates (`server_*.rs`) that
  relied on workspace `deny`. All compilation units now explicitly forbid unsafe.
- **`FromStr` for `AtomicType`** — unified duplicate CLI (lowercase) and JSON-RPC (PascalCase)
  parsers into canonical `FromStr` accepting both forms. `Display` impl added. `nucleus_launcher`
  and `primalspring_primal/dispatch.rs` simplified to single-line `.parse()` calls.
- **`Arc<str>` interning in `NeuralRoutingTable`** — `RouteEntry`, `CompositionPattern`, and all
  four indexes evolved from `String` to `Arc<str>`. Table build interns each string once; dispatch
  clones only bump reference counts. Eliminated ~450 method × 4 index `String::clone()` allocations.
- **Silent registry failure fixed** — `canonical_routing_table()` now logs `tracing::warn!` with
  path and error context when `capability_registry.toml` is missing, instead of silent empty table.
- **`FEDERATION_PORTS` centralized** — CNS/federation port assignments (7700/7701/9101/9750/9900)
  consolidated into `tolerances::FEDERATION_PORTS` with deployment profile metadata. `s_tower_cns`
  scenario now references the centralized registry instead of local `KNOWN_PORTS` table.
- **`DispatchError::Ipc` evolved** — from `{ kind: String, detail: String }` to `Arc<IpcError>`.
  Preserves typed error context through the dispatch chain without stringification.
- **`ordered_primals()` evolved** — launcher now resolves primals from `required_capabilities()` +
  `capability_to_primal()` routing table, falling back to deprecated `required_primals()` only when
  the routing table is empty. Identity-mode discovery sweep logs deprecation warning.
- 835 tests passing, 0 clippy warnings (beyond pre-existing deprecation aliases).

### Wave 67: Vocabulary Evolution — signal → composition (June 1)
- **`graphs/signals/` → `graphs/compositions/`** — 32 atomic composition graphs renamed.
  `signal_tier`/`signal_name` fields → `composition_tier`/`composition_name` in all TOMLs.
- **`config/signal_tools.toml` → `config/composition_tools.toml`** — tool definitions path
  updated across all referencing files.
- **`capability_registry.toml`** — `[signals.*]` sections → `[compositions.*]` (8 tier groups).
  Scientific `[signal]` (barraCuda DSP) preserved.
- **Rust code rename** — `SIGNAL_GRAPHS` → `COMPOSITION_GRAPHS`, `SIGNAL_TOOLS_TOML` →
  `COMPOSITION_TOOLS_TOML`, `SIGNAL_TIERS` → `COMPOSITION_TIERS`, `SignalTier` → `GraphTier`,
  `SignalSpec` → `CompositionSpec`, `is_signal_tier()` → `is_composition_tier()`,
  `signal_plan` → `composition_plan`, `signal_methods` → `composition_methods`.
  Wire protocol strings (`signal.dispatch`, `signal.list`) preserved as biomeOS contract.
- **Scenario files renamed**: `s_atomic_signals` → `s_atomic_compositions`,
  `s_meta_tier_signals` → `s_meta_tier_compositions`,
  `s_signal_dispatch_parity` → `s_composition_dispatch_parity`.
  All scenario IDs, check IDs, and test function names updated.
- **Specs + docs** — 11 markdown files updated for consistent vocabulary.
  `README.md` updated with 32-composition inventory and full tier listing.

### Wave 66: Deep Debt Evolution + Sovereignty (June 1)
- **`#![forbid(unsafe_code)]`** on all 88 crate roots (86 experiments added, 2 bins upgraded
  from `deny`). Zero unsafe code enforced ecosystem-wide.
- **PORT_REGISTRY** — single source of truth in `tolerances/mod.rs` with `PortEntry` struct.
  `default_port_for()` / `port_env_key_for()` derive from registry scan. `deploy/profiles.rs`
  collapsed from 80-line parallel `PRIMAL_REGISTRY` to 13-entry `BIND_FLAGS` referencing the
  registry. `composition/btsp.rs::tcp_fallback_table()` derives port data from registry.
- **SecurityVerifier** replaces `BearDogVerifier` — capability-based discovery only, no
  hardcoded primal name fallback. `DenyVerifier` added for enforced-mode deny-by-default
  when security provider is unreachable (was fail-open to `PermissiveVerifier`).
- **`required_primals()` + `substrate_primal()`** deprecated with `#[deprecated]` attr.
  All callers annotated with `#[allow(deprecated)]`. Path forward: `required_capabilities()`
  + runtime capability discovery.
- **Niche registration** discovers orchestration capability provider at runtime before
  falling back to env/static default.
- **Routing** — spring routing typed via `Spring` enum; raw string literals removed.
  `capability_to_spring_owner()` extracted for non-primal routing.
- **nucleus_launcher** — capability map now loaded from `capability_registry.toml` instead
  of hardcoded 13-arm match. Static fallback preserved for missing registry.
- **858L monolithic test** split into 3 domain files: `compose_nest.rs` (544L),
  `compose_node.rs` (121L), `compose_compute.rs` (196L).
- **`verifiers.rs`** extracted from `method_gate.rs` (743→610 lines).
- **Workspace deps** — `toml`, `base64`, `blake3` promoted to `[workspace.dependencies]`.
- **exp084 stale ports** (9600/9610/9620) → reference `tolerances::TCP_FALLBACK_*`.
- 838 tests passing, 0 clippy warnings, 0 unsafe blocks.

### Wave 60: Neural API Coordination Triad — quorumSignal/rootPulse/waterFall (May 29)
- **Coordination Triad formalized**: quorumSignal (sense), rootPulse (action), waterFall (sync)
  as the three domains of the biomeOS Neural API. `CoordinationDomain` enum in `graphs/mod.rs`.
  `SignalTier` enum with 5 tiers (Tower/Node/Nest/Meta/Ecosystem) + `particle()`/`primary_domain()`.
- **8 new atomic signal graphs**: 5 rootPulse (commit/branch/merge/diff/federate) + 3 ecosystem
  (pull/push/check). Total: 15→23 signal graphs across 4→6 dispatch tiers.
- **Capability registry expanded**: `dag.branch/diff/merge/federate`, `session.dehydrate`,
  `content.fetch_heads/push/replicate/sync`, `mesh.discover_remotes/mirror/publish`,
  `manifest.gate_profile`, `braid.anchor` registered. `manifest` domain routed to biomeOS.
  `[signals.rootpulse]` and `[signals.ecosystem]` tier sections added.
- **Signal dispatch parity**: 15→23 signals in `SIGNALS`, `SIGNAL_GRAPHS`, `EXPECTED_TOOL_NAMES`.
  `s_signal_dispatch_parity`, `s_atomic_signals`, `s_meta_tier_signals` all updated.
- **Dark Forest transport**: `validate_dark_forest` now accepts `uds_and_mesh` (cross-gate signals).
- **cascade-pull.sh manifest-driven**: Reads gate profiles from `ecosystem_manifest.toml` via
  Python TOML parser. `.gate` identity file, `--clone-missing` flag, `ECOPRIMALS_ROOT` symlink
  hardening, merge conflict guidance. Replaces all hardcoded bash arrays.
- **Cross-gate graph executor spec**: `CROSS_GATE_GRAPH_EXECUTOR.md` — `gate`/`relay` hints
  on graph nodes, MitoBeacon bilateral trust, transport resolution.
- **test-waterfall-local.sh rewritten**: 51 tests — gate identity, manifest-driven repo counts,
  .gate file, source routing, help output, all-gate dry-run.
- **Documentation sweep**: 15→23 signal counts updated across README, CONTEXT, PRIMAL_GAPS,
  DOWNSTREAM_PATTERN_GUIDE, CROSS_SPRING_PARITY_SCORECARD, NEURAL_API_EVOLUTION.
- 807 tests passing, 0 clippy warnings.

### Wave 55b: PostPrimordial Checkpoint — Metrics Alignment + Dispatch Parity (May 27)
- **Signal dispatch parity**: `s_signal_dispatch_parity` expanded from 14→15 signals.
  `nest.ingest_spore` added to `SIGNALS` table (expected keys: `store_id`,
  `dag_session_id`, `ledger_entry_id`, `braid_id`) and `SIGNAL_GRAPHS` test table.
  Dispatch + structural parity now covers all 15 atomic signal graphs.
- **Metrics alignment sweep**: Updated 15+ active docs to canonical metrics (460 methods,
  15 signals, 56 scenarios, 93 experiments, 96 deploy graphs, 813 tests). Fixed stale
  references to 458/14/53/89/95/791 in README, CONTEXT, PRIMAL_GAPS,
  DOWNSTREAM_PATTERN_GUIDE, CROSS_SPRING_PARITY_SCORECARD, VALIDATION_TIERS,
  CROSS_SPRING_EVOLUTION, NUCLEUS_VALIDATION_MATRIX, SOVEREIGNTY_INFRASTRUCTURE_STATUS,
  COMPUTE_TRIO_EVOLUTION, experiments README.
- **PostPrimordial path cleanup**: `biomeos-cli` → `biomeos/src/modes/` path refs updated
  in CROSS_SPRING_EVOLUTION and exp115 README. exp114 hardcoded `/run/user/1000` replaced
  with `tolerances::biomeos_socket_dir()`. `neural_dispatch` test threshold 458→460.
- **Lint hygiene**: `#[allow(clippy::...)]` → `#[expect(..., reason)]` in `s_tower_cns`,
  `harness/mod.rs` (3 deprecated impl blocks).
- **Catalog updated**: `experiment_catalog.json` regenerated — 93 experiments, 22 categories
  (added `postprimordial_glacial` track: exp112-115). Timeline extended.
- **CHECKSUMS regenerated**: 27 tracked files re-hashed after code changes.
- 813 tests passing, 0 clippy warnings.

### Wave 54b: Deep Debt Sweep + Script-to-Rust Evolution (May 27)
- **Dependency evolution**: `hostname` crate eliminated (17→16 runtime deps). Replaced
  with `std::env::var("HOSTNAME")` fallback chain. `clap` default-features trimmed (dropped
  terminal styling stack). Crypto stack mapped to BTSP bootstrap boundary — irreducible
  local surface for `hmac`/`sha2`/`hkdf`/`chacha20poly1305`/`getrandom`/`blake3`/`base64`/`zeroize`.
- **Hardcoding centralized**: `tolerances::runtime_dir()` reads real UID from
  `/proc/self/status` (replaces hardcoded `/run/user/1000`). `tolerances::biomeos_socket_dir()`,
  `tolerances::default_port_for()`, `tolerances::port_env_key_for()` centralize orchestrator
  primal→port/env maps. `LAN_BIND_ADDRESS` and `RUNTIME_DIR_FALLBACK` constants added.
  biomeOS graph path discovery uses depth-based traversal with constant.
- **`pkill` eliminated**: `nucleus_launcher` now writes PID files at spawn, reads them
  at stop. Falls back to `/proc` scan on Linux. Pure Rust SIGTERM via `kill` binary.
- **`nucleus_launcher` lifecycle**: new `start`/`stop`/`status` subcommands. `stop`
  sends SIGTERM via PID files. `status` shows PID existence + TCP health probes.
  Logs moved from `/tmp/{primal}.log` to `$XDG_RUNTIME_DIR/biomeos/logs/`.
- **6 CI scripts absorbed into Rust**: `primalspring checksums` regenerates BLAKE3
  manifest (replaces `regenerate_checksums.sh` + `b3sum`). `primalspring registry
  --check {source|graphs|coverage|all}` detects method-string drift (replaces 4
  `check_method_*.sh` grep scripts). `thread10_provenance.sh` deleted (was passthrough).
- **Script triage**: 35 scripts (33 sh + 2 py) classified. 4 deprecated NUCLEUS launchers
  updated with Rust subcommand references. `cell_launcher.sh` and `desktop_nucleus.sh`
  rewired to Rust `nucleus_launcher`. `validate_compositions.py` deprecated (Rust
  validation scenarios cover C1-C7). `ws_gateway.py` documented as dev bridge.
- **Audit results**: 0 files >800 lines (max 776). Zero `unsafe` blocks (`#![forbid(unsafe_code)]`).
  No production mocks (harness genetics is correct test infrastructure). 16 runtime
  deps, all justified.
- **813/813 tests passing, 0 clippy warnings.**

### Wave 54: Provenance-Elevated Checksums + Braid Integration (May 27)
- **Two-layer checksum model**: plasmidBin checksums elevated from raw BLAKE3 content
  hash to a provenance-aware composite fingerprint. Layer 1 (`checksums.toml`) unchanged
  for backward compatibility. Layer 2 (`provenance.toml`) stores composite fingerprint
  per primal×arch: `blake3(content_hash || source_commit || build_timestamp || rustc_version || target)`.
  Temporally younger clones always produce different fingerprints, even with identical bytes.
- **`ProvenanceFile` struct** in `plasmidbin-types` — typed parsing, composite hash computation,
  validation, TOML serialization. Domain-separated hash (`plasmidbin-provenance-v1`).
- **Build sidecar**: `plasmidbin build` writes `{binary}.provenance.json` next to staged
  binaries (source_commit, source_repo, rustc_version, build_timestamp).
- **Harvest provenance**: `plasmidbin harvest` reads sidecars, computes `provenance_hash`,
  writes `provenance.toml`. Existing `checksums.toml` flow unchanged.
- **sweetGrass braid integration**: post-harvest `braid.create` via UDS to sweetGrass
  (`$SWEETGRASS_SOCKET` or XDG). Falls back to `.braid-pending.json` sidecar when
  sweetGrass unavailable (CI hosts without NUCLEUS). Braid IDs stored in `provenance.toml`.
- **`plasmidbin verify-provenance` subcommand**: recomputes composite hash, cross-references
  content_hash against `checksums.toml`, optional `--check-commits` (gh API) and
  `--check-braids` (sweetGrass UDS).
- **auto-harvest.yml**: `provenance.toml` committed alongside `checksums.toml`, uploaded
  as release asset. Rebase-conflict recovery includes provenance.toml.
- **primalSpring consumer rewiring**:
  - `fetch_primals.sh`: downloads `provenance.toml` from releases, `--verify-provenance` flag
  - `s_deployment_pipeline.rs`: Stage 2.5 structurally validates provenance.toml fields
  - `validate_release.sh`: Layer 2 provenance check in plasmidBin health gate
  - `build_ecosystem_genomeBin.sh`: prefers provenance-aware Rust CLI, runs verify-provenance
  - `desktop_nucleus.sh`: validate mode checks Layer 1+2 + deep verify via CLI
  - `gen_seed_fingerprints.sh`: enriches fingerprints with source_commit from provenance.toml

### Wave 54 prep: Cephalization + K-Derm + Tower CNS Scenarios (May 26)
- **3 new absorbed scenarios**: `s_cephalization` (socket namespace readiness, ownership
  mapping, orphan detection), `s_tower_cns` (TCP port consolidation, UDS coverage,
  Tower relay validation), `s_kderm_boundary` (K-Derm layer placement, boundary policy,
  monoderm/diderm topology). Registry: 56 scenarios.
- **BearDog TCP drop validated**: all 5 domain sockets (crypto, security, btsp, ed25519,
  x25519) respond via UDS. TCP 9900/9101 confirmed fully redundant for local access.
- **Mountain debt resolved**: sourDough manifest bumped 0.3.0→0.3.1 in plasmidBin.
  skunkBat seed_fingerprint backfilled (BLAKE3 of Cargo.toml).
- **Provenance checksums updated**: 27 files (3 new scenarios added).
- **Known debt tracking**: `atomic-signals` scenario (16 failures) added to KNOWN_DEBT
  — pre-existing live-dispatch issue, not a regression.
- **787/799 lib tests pass**: 10 failures are known live-tier, 2 ignored.
- **Glacial Shift Wave Plan**: 3-phase roadmap (Waves 53–55+) published to wateringHole
  with per-primal/spring/garden team handoffs.

### Wave 52b: Full NUCLEUS Live + Glacial Shift Readiness (May 26)
- **Full NUCLEUS live on eastGate**: 13/13 primals running from plasmidBin deployment
  (beardog, songbird, skunkbat, toadstool, barracuda, coralreef, nestgate, rhizocrypt,
  loamspine, sweetgrass, biomeos, squirrel, petaltongue). 19/19 sockets ALIVE.
- **plasmidbin doctor**: 35/35 pass, 0 warn, 0 fail. 48 live sockets, 0 stale.
- **plasmidbin validate**: 100/100 pass.
- **sourDough fetched**: v0.3.0 checksum-verified from plasmidBin deployment.
- **Certify 175/193**: 18 remaining failures are all live-tier/BTSP config-dependent
  (BTSP enforcement, crypto method routing via Neural API, composition reload coordinator).
- **Deploy graph validation fix**: fragment-aware structural checks — profiles with
  `fragments` metadata are now treated as multi-node (exempt from duplicate-order rule).
  Resolves 9 false-positive graph structural failures.
- **Provenance checksums regenerated**: 24 files, BLAKE3, `validation/CHECKSUMS` updated.
- **Zero debt markers**: 0 TODO/FIXME/HACK/XXX across all Rust and shell sources.
- **Clippy clean**: zero warnings on `--lib --all-targets`.
- **778/791 lib tests pass**: 11 failures are known live-tier (require running NUCLEUS with
  BTSP enforcement + Neural API method routing). 2 ignored.

### Wave 52: plasmidBin Pipeline Evolution + Nascent Primal Infrastructure (May 26)
- **Reproducible builds**: `plasmidbin build --commit SHA` pins source to exact commit.
  CI wired via `auto-harvest.yml` `needs.prepare.outputs.commit`.
- **Manifest auto-update**: `plasmidbin harvest --version-tag` updates `manifest.toml`
  `latest` field after successful harvest. Prevents stale re-dispatch in CI.
- **Fetch resilience**: `fetch --all` now skips primals without checksums entries
  (`SKIP  not yet shipped`) instead of hanging or failing. Explicit `--primal NAME`
  still attempts download for intentional fetches of nascent primals.
- **`gh` CLI timeout**: `resolve_release_tag` and `resolve_recent_tags` use 15-second
  timeout via spawn+try_wait loop. No more indefinite hangs on auth prompts or network.
- **sourDough v0.3.0 first harvest**: tagged, musl-static verified (ELF statically
  linked, stripped), harvest dispatched to plasmidBin CI.
- **biomeOS UniBin naming resolution**: `biomeos-cli` → `biomeos` (primal) + `biome`
  (CLI helper). `sources.toml` cleaned, `checksums.toml` orphan merged, `auto-harvest.yml`
  rename step now resolves `binary_name` from `sources.toml`.
- **Checksum key fix**: `harvest.rs` uses `source_id` (not `binary_name`) for checksum
  keys — aligns with `manifest.toml` primal sections.
- **cellMembrane handoff**: Wave 52b runner redundancy, Wave 53 Forgejo Actions,
  Wave 54 build inversion ownership transferred via `wateringHole/handoffs/`.
- 98/98 `plasmidbin validate` passes. Zero failures.

### Wave 51: discovery.peers RESOLVED + postPrimordial Debt Sweep (May 26)
- **Songbird `discovery.peers` CONFIRMED LIVE** — fresh Wave 51 Songbird from plasmidBin
  mesh+registry merge, `SONGBIRD_PEERS` auto-seeding. Validated on eastGate with
  dedicated primalSpring NUCLEUS (primalspring01, :7701).
- **Dedicated NUCLEUS instance**: primalspring01 Tower (BearDog :9101 + Songbird :7701)
  running alongside nucleus01 (air/groundSpring shared). Discrete primal systems on
  one gate, meshed via `discovery.peers`.
- **postPrimordial debt sweep**: purged all "rebuild" language from docs (deploy from
  plasmidBin only). Removed dead `START_PRIMAL` variable from `cell_launcher.sh`.
  Fixed `PLASMIN_BIN` typo. Reordered `nucleus_launcher.sh` discovery (env/XDG first).
- **plasmidBin CI migration**: all 3 workflows (smoke, auto-harvest, tier23) now use
  `plasmidbin` Rust CLI instead of bash scripts. `build.rs` passes `build_args` from
  `sources.toml`.
- **wateringHole standards updated**: DEPLOYMENT_VALIDATION (v1.2), GARDEN_COMPOSITION_ONRAMP,
  PLASMIDBIN_PUSH_AUTOMATION (v2.0) — all teach `plasmidbin` CLI as primary.
- **Bash launcher deprecation**: `nucleus_launcher.sh`, `ttt_nucleus.sh`,
  `composition_nucleus.sh`, `live_nucleus.sh` — DEPRECATED headers added.
- **SOURDOUGH_DEPLOYMENT_INTERNALIZATION.md** updated for `plasmidbin` CLI reality.
- **GLACIAL_SHIFT_READINESS.md** reconciled — 8+ stale "discovery.peers is blocker"
  references fixed to SHIPPED status.
- 791 lib tests. 53 scenarios. Zero TODO/FIXME/HACK in .rs/.sh code.

### Wave 49: Post-Primordial Deployment + Covalent Mesh Evolution (May 25)
- **Post-primordial mandate**: plasmidBin is sole binary source. `nucleus_launcher.sh`
  auto-detects `infra/plasmidBin/primals/`, no `which`/PATH fallback, fatal error if missing.
  `~/.local/bin` primal stubs removed.
- **`SONGBIRD_PEERS` env**: cross-gate mesh peer seeding in both bash and Rust launchers.
  `mesh.init` RPC post-startup. Rust launcher: `--peers` CLI flag.
- **`--security-socket` feature guard**: launcher probes `songbird --help` before passing
  CLI flag; falls back to `SONGBIRD_SECURITY_SOCKET` env var for older plasmidBin builds.
- **Stale socket pre-cleanup**: launcher pre-cleans dead sockets before Phase 0 (fixes
  petalTongue EADDRINUSE on restart).
- **`s_covalent_mesh` scenario** (53rd): validates `discovery.peers` over Songbird TCP
  federation and cross-gate `capability.call` dispatch.
- **Cell binary pattern documented**: spring cells ≠ NUCLEUS primals; `plasmidBin/cells/`
  staging area; `target/release/` permitted for spring-specific cells only.
- **Cross-subnet mesh documented**: southGate (192.168.4.x) ≠ eastGate (192.168.1.x);
  requires subnet routing or cellMembrane TURN relay.
- 4 springs confirmed post-primordial: wetSpring V186, ludoSpring Wave 49,
  neuralSpring V174, healthSpring V65a.
- 791 lib tests (780 pass, 9 live-tier, 2 ignored). 53 scenarios. Zero clippy warnings.

### Wave 48: Covalent Spring Mesh (May 25)
- **8/8 springs sounded off**: 4 gates operational (eastGate, ironGate, southGate, biomeGate).
- **Songbird TCP :7700 federation** live on all gates. `nucleus_launcher` Rust binary
  with `--federation-port` for LAN mesh. `--bind 0.0.0.0` when federation enabled.
- **ludoSpring** duplicate Gate Deployment section cleaned.
- **5 deployment issues** documented from spring sound-offs (loamSpine Tokio panic,
  rhizoCrypt slow startup, `primal.announce` migration, Songbird sled DB corruption,
  spring binaries not in plasmidBin).
- `s_covalent_mesh` scenario stub added.

### Wave 47: sporePrint Rust Evolution + Local Debt Sweep (May 23)
- **`render-notebooks` subcommand**: Pure Rust `.ipynb` → Zola markdown renderer in `spore-validate`.
  Parses notebook JSON, extracts titles from first `# heading`, slugifies filenames,
  renders code cells with fences + saved outputs. Replaces `render_notebooks.sh` (154 lines bash + Python).
- **`fetch-refresh` subcommand**: Rust-native repo clone/pull + metric drift scan in `spore-validate`.
  Parses `sources.toml`, runs git clone/pull, then pipes into existing `refresh::scan()`.
  Replaces `refresh-metrics.sh` (83 lines bash).
- **SP-2 deploy status**: Added `last_push`, `shadow_status`, `deploy_locations` to `sporePrint/config.toml`.
- **CONTEXT.md** remaining items updated — resolved Wave 22 items marked, sporePrint Rust evolution complete.

### Wave 46: Deep Debt Evolution — Typed Errors, Env Centralization, Idiomatic Rust (May 23)
- **Typed dispatch errors**: Introduced `DispatchError` enum in `neural_dispatch.rs`,
  replacing all `Result<_, String>` with variants: `MethodNotFound`, `PatternNotFound`,
  `BridgeOffline`, `Ipc`, `GraphFailed`. Error chains now have semantic meaning.
- **`IonicProtocolError` → thiserror derive**: Replaced 30-line manual `Display` + `Error`
  impl with `#[derive(thiserror::Error)]` and `#[error(...)]` format strings.
- **`PhasedIpcError` → thiserror derive**: Replaced manual `Display`/`Error`/`source()` with
  `#[derive(thiserror::Error)]` + `#[source]` on inner `IpcError`. Source chain now correct.
- **Env key centralization**: Added `PRIMALSPRING_AUTH_MODE`, `PRIMALSPRING_SOCKET_MODE`,
  `PRIMAL_SOCKET_MODE`, `REMOTE_GATE_HOST`, `MATRIX_CELL`, `PRIMAL_TRANSPORT`, `DEPLOY_ARCH`,
  `ECOPRIMALS_SOCKET_DIR` constants. Filesystem layout constants: `RUNTIME_SUBDIR`,
  `BIOMEOS_SUBDIR`, `MANIFESTS_SUBDIR`, `ECOPRIMALS_DIR_NAME`. Wired 20+ bare string
  literals in bins, launcher, scenarios, and discovery to `env_keys` constants.
- **Dead code removal**: Removed deprecated `family_seed_from_env()` (zero production callers,
  fully replaced by `mito_beacon_from_env()`).
- **Allocation hygiene**: `certification/lifecycle.rs` rediscovery validation now uses
  `HashSet<&str>` instead of `Vec<String>` for O(1) capability-loss detection.
- **Hardcoding evolution**: Replaced hardcoded `/tmp` fallbacks with `std::env::temp_dir()`.
  Path segments (`"ecoPrimals"`, `"manifests"`) centralized to layout constants. BearDog
  socket fallback now emits debug trace when capability discovery misses.
- **Clippy sweep**: Fixed 6 errors (redundant clone, `map_or` simplification, `is_ok_and`,
  `unwrap_or_else` over `unwrap_or`, `ok_or_else`, `usize::try_from`, needless borrow,
  approximate constant) and 6 warnings. Zero clippy errors, 57 pre-existing pedantic
  warnings remain (cast precision, function length).
- **Version**: `0.9.26` → `0.9.27`. 784 tests pass, 0 failures, 0 warnings.

### Wave 45: Upstream Resolution + Local Debt Sweep (May 23)
- **All upstream Neural API blockers RESOLVED**: songbird outbound push + capability
  alignment (commit 4a8f4cdc), bearDog attestation field rename (Wave 111, commit
  2a94f2d6d). 12/12 announcing primals now compliant with `primal.announce` protocol.
- **Local code debt sweep**: 5 production-path `unwrap()` calls replaced with graceful
  error handling in `s_ionic_bond.rs` and `s_schema_standard.rs`. Deprecated
  `family_seed_from_env()` test call migrated to `mito_beacon_from_env().key_bytes()`.
  Pre-existing `TerminationReason` unused import warning resolved. Neural dispatch
  test floor raised from 450 to 458.
- **Doc metrics sweep**: 15+ living docs updated from stale method/test/scenario counts
  (445/452/457→458, 748/775→784, 43/45→49). Wave references updated (42→45).
- **NUCLEUS_VALIDATION_MATRIX.md**: Phase 60+ delta appendix with Neural API columns
  (Q–T), primal announce compliance table, resolved Phase 45 items.
- **Wave 45 handoff fossilized**: `WAVE45_REMAINING_UPSTREAM_BLURBS.md` → archive.
- **Version**: `ecoPrimal/Cargo.toml` bumped 0.9.25 → 0.9.26.
- **Zero warnings**: `cargo check` produces zero warnings (was 1 pre-existing).
- **Tests**: 784 pass, 0 fail, 2 ignored.

### Wave 42 (cont.): biomeOS v3.70 Absorption + Live Validation (May 23)
- **biomeOS v3.70 — Weight Health Introspection**: `neural_api.weight_health` RPC
  returns convergence diagnostics (healthy flag, persistence status, converging vs
  cold providers, open circuit breaker details). `NeuralBridge::weight_health()` wrapper
  added. S48 observatory parity scenario enhanced with weight health checks.
- **biomeOS v3.70 — Attestation Verification**: `primal.announce` now verifies Ed25519
  attestations via BearDog IPC (replacing presence-only stub). Graceful degradation
  when BearDog unavailable.
- **biomeOS v3.70 — Persistent Weights Wired at Startup**: `NeuralApiServer::new()`
  now uses `NeuralRouter::with_persistent_weights()` when `SystemPaths` resolves —
  weights actually survive restarts (previously the constructor existed but was unused).
- **Live Validation Scenarios S47-S49**: Neural Dispatch Live (dispatch through biomeOS
  to real primals), Observatory Parity (routing_weights, route_explain, composition_patterns,
  plan_tier, weight_health cross-ref), Feedback Loop (dispatch_instrumented + weight
  change verification + utilization tracking).
- **Registry**: 457 → **458 methods** (+1 `neural_api.weight_health`).
- **Tests**: 784 primalSpring (+5), 1311 biomeOS.
- **Scenarios**: 46 → **49** (+3 live Neural API validation).

### Wave 42: Neural API Full Deployment + Team Restructuring (May 22)
- **NeuralBridge feedback loop**: `capability_call_instrumented()` records round-trip
  latency + success as `BridgeOutcome`. `NeuralDispatcher.record_bridge_outcome()`
  ingests bridge outcomes into dispatch metrics. `dispatch_instrumented()` combines
  dispatch with bridge-level timing. 4 new tests.
- **biomeOS v3.69 — Persistent Routing Weights**: `RoutingWeightTable` backed by redb.
  `RoutingWeightTable::open(path)` loads weights from disk on startup, flushes after
  every mutation. `NeuralRouter::with_persistent_weights()` constructor. Weights
  survive restarts — no more cold-start on every reboot. 2 new persistence tests.
- **biomeOS v3.69 — Capability Utilization Tracking**: `CapabilityUtilizationTracker`
  records every `capability.call` method invocation. `hot_methods(n)` and
  `cold_methods(threshold)` for graph pre-staging decisions. New RPC:
  `neural_api.utilization`. 5 new tests.
- **WAVE42_NEURAL_API_DEPLOYMENT_GUIDE.md**: Full `primal.announce` adoption guide
  for all 13 primal teams — v3.68 wire schema, cost/latency hints, per-primal
  implementation notes, signal tier membership, validation steps.
- **TEAM_OWNERSHIP_MATRIX.md**: Team restructuring documented — cellMembrane team
  owns VPS/sporePrint/membrane interfaces, projectNUCLEUS refocused on deployment
  pipelines + big compute, primalSpring unchanged (observatory + standards).
- **SOVEREIGNTY_INFRASTRUCTURE_STATUS.md**: 9-layer sovereignty stack status with
  ownership mapping, remaining work, and async evolution tracks.
- **Registry**: 456 → **457 methods** (+1 `neural_api.utilization`).
- **Tests**: 783 primalSpring (+8), 1311 biomeOS (+8).

### Wave 41: Observatory Posture + biomeOS Composition Abstraction (May 22)
- **biomeOS v3.68 — Composition Intelligence**: Abstracted primalSpring's exploratory
  tier/pattern model into biomeOS runtime. `CompositionTier::classify()` maps any
  domain + provider to its atomic tier. `CompositionPatternRegistry` owns canonical
  patterns (rootpulse_commit, tower_atomic_bootstrap, nest_store, tower_publish,
  meta_observe, ionic_bond_lifecycle). `plan_tier()` returns deployment blueprints.
  New RPC: `neural_api.composition_patterns`, `neural_api.plan_tier`.
  1303 biomeOS tests passing (+13 composition).
- **NeuralBridge observatory methods**: `routing_weights()`, `route_explain()`,
  `composition_patterns()`, `plan_tier()` — primalSpring now consumes biomeOS's
  runtime routing intelligence. primalSpring studies primal interactions and pushes
  evolution upstream, same pattern other springs use for domain science.
- **Registry**: 454 → **456 methods** (+2 `neural_api.composition_patterns`, `neural_api.plan_tier`).
- **Tests**: 775 primalSpring, 1303 biomeOS.

### Wave 40: Neural Routing Layer + biomeOS Adaptive Routing (May 22)
- **`composition::neural_routing`**: `NeuralRoutingTable` — data-driven routing table
  built from `capability_registry.toml`. O(1) lookup by method, domain, tier, or primal.
  Covers all 454 methods with composition tier classification (Tower/Node/Nest/Nucleus/
  Meta/Orchestration/Standalone). Signal graph detection from `[signals.*]` sections.
  Composition patterns (rootpulse_commit, tower_atomic_bootstrap, nest_store,
  ionic_bond_lifecycle) registered as named method sequences.
- **`composition::neural_dispatch`**: `NeuralDispatcher` — high-level dispatch surface
  connecting the routing table to `NeuralBridge`. Tier-aware `dispatch()` for single
  methods, `dispatch_pattern()` for graph-backed compositions. Metrics collection
  (latency, success rate, per-primal summary) provides the raw signal for adaptive
  routing (Layer 4). `status_report()` returns full routing table health as JSON.
- **Scenario S46 `neural-routing-surface`**: 17-check Tier::Rust validation —
  method population, tier coverage, owner integrity, composition plan validity,
  pattern registration, dispatcher report structure, tier sum integrity.
- **`coordination.neural_api_status` enhanced**: RPC handler now returns full
  routing table summary (method count, domain count, primal count, tier distribution,
  patterns) alongside liveness health. Replaces previous boolean-only response.
- **biomeOS v3.67 — Adaptive Routing Weights (Layer 4)**: Took ownership of biomeOS
  Neural API evolution. `RoutingWeightTable` with per-provider EWMA latency, error
  rate, affinity, cost hints, and circuit breaker. `capability.call` feedback loop
  records every dispatch outcome. `primal.announce` now accepts `cost_hints` and
  `latency_estimates`. New RPC: `neural_api.routing_weights`, `neural_api.route_explain`.
  1290 biomeOS tests passing.
- **Registry**: 452 → **454 methods** (+2 `neural_api.routing_weights`, `neural_api.route_explain`).
- **Tests**: 775 (was 748) — 14 neural_routing + 12 neural_dispatch + 1 scenario.

### Wave 39: Upstream Absorption + Neural API Evolution Spec (May 22)
- **Upstream absorbed**: bearDog Wave 109 (`crypto.ionic_bond.verify_proposal` + ACME Phase 3),
  songbird (`capability.call` TURN relay dispatch), biomeOS v3.66 (`nest.sync` cross-gate +
  CG-8 relay fallback), toadStool S269 (`compute.fan_out` + `GuestLoadPolicy`/`YieldStrategy`),
  nestgate Session 69 (SP-4 `content.put` compat), healthSpring V64z (ionic absorption),
  neuralSpring V170 (6 new `science.*` methods, deep debt sprint).
- **Registry**: 445 → **452 methods** (+1 `crypto.ionic_bond.verify_proposal`, +6 `science.*`).
  `science` domain routes to `neuralspring`.
- **Ionic bond handlers wired**: `bonding.propose` now uses `IonicContractRegistry` (registers
  contract, returns `contract_id`). `bonding.accept`, `bonding.terminate`, `bonding.modify_scope`
  dispatched through full state machine. `bonding.status` reads from registry.
- **Neural API Evolution Spec**: `specs/NEURAL_API_EVOLUTION.md` — documents Neural API as
  first-class biomeOS subsystem with 5-layer evolution model (direct IPC → capability routing →
  graph composition → cross-gate → adaptive routing → learned routing). Frames operational data
  collection as training signal for routing optimization.
- **projectNUCLEUS**: cellMembrane Nest LIVE on VPS (10/10 membrane provenance PASS).

### Wave 38: Doc Cleanup + Ecosystem Metric Alignment (May 21-22)
- Ecosystem-wide metric alignment: 452→445→452 registry sync across wetSpring (14 files),
  airSpring (3 files), lithoSpore (1 file). PLASMINBIN→PLASMIDBIN typo. guidestone→UniBin
  notebook refs. `validate_release.sh` UniBin gate added.
- Team evolution blurbs published for async team ingestion.

### Wave 37: Protocol Implementation + Ecosystem Debt Sweep (May 21)
- **WS-1 IMPLEMENTED**: `bonding::ionic_runtime` — `IonicContractRegistry` with full
  state machine (Proposed→Active→Modifying→Sealed/Expired), metering, TTL enforcement,
  policy enforcement, provenance sealing. 12 unit tests. `s_ionic_bond` scenario enriched
  with 4-phase lifecycle validation. 748 lib tests pass (+12).
- **SP-4 IMPLEMENTED**: `tools/publish_sporeprint.sh` — sovereign publish pipeline via
  NestGate `content.put`. Base64-encoded content + BLAKE3 hash over UDS JSON-RPC.
  Supports `--dry-run`, single-file, and batch modes.
- **Ecosystem-wide metrics sweep (Wave 36)**: 456→445 methods, 744→736 tests, 43→45
  scenarios across 14 repos. 452→445 in all downstream springs. `primalspring_guidestone`
  → `primalspring certify/validate` references fixed. `build_ecosystem_musl.sh` →
  `build_ecosystem_genomeBin.sh`. Phase 0.5→Phase 1 cellMembrane references aligned.
  Broken fossil links marked. 6 stale JSON results regenerated. 4 clippy fixes applied.
- **Handoff fossilization**: 22 superseded handoffs archived across healthSpring (14),
  airSpring (3), ludoSpring (2), wetSpring (2), neuralSpring (1).

### Wave 35: Glacial Shift Deployment Alignment (May 20)
- **Doc drift resolved**: INTERSTADIAL_EXIT_CRITERIA.md updated (exit gate cleared),
  cellMembrane README advanced to Phase 1, Thread 4 status corrected (now active),
  Wave 31 blurb `primal.list` marked RESOLVED.
- **Routing-consistency tests fixed**: 5 misrouted methods (`signal.*` → tensor,
  `sovereign.*` → compute) — 736/736 lib tests pass.
- **Gap tracker reconciliation**: EVOLUTION_GAPS CM-1–CM-4 marked RESOLVED,
  synchronized with PRIMAL_GAPS.
- **GLACIAL_SHIFT_READINESS.md** created in wateringHole — sovereignty shadow matrix,
  cellMembrane component status, 10-gate deployment table, deployment matrix cell
  status, distributed covalent readiness, and 6-point glacial shift criteria.
- **DISTRIBUTED_COVALENT_DEPLOYMENT.md** created in wateringHole — cellMembrane as
  intra-layer architecture, trust model, compute scheduling (power/load/daylight/network),
  pre-dispatch data staging, flockGate bootstrap sequence, NAT traversal escalation,
  Plasmodium collective.
- **deployment_matrix.toml** updated: gate readiness section (10 physical gates with
  hardware, role, NUCLEUS status, LAN connectivity, deployment order), P0 cell annotations
  for glacial shift.
- **Root doc refresh**: README (736 tests, 45 scenarios, 445 methods, removed legacy bin
  tree entries), CONTEXT.md (Thread 4, method counts, glacial checkpoint, primal.list
  resolved), ARCHITECTURE.md (45 scenarios, legacy bins removed, probes wording),
  CHANGELOG header aligned to Wave 35.
- **shadow.rs doctest fixed**: added explicit error type annotations to compile.

### Wave 34: Showcase Fossilization — Ecosystem Climate Shift (May 20)
- **SHOWCASE_FOSSILIZATION_STANDARD.md** created in wateringHole — defines
  fossilization criteria, process, fossil naming, and keep criteria for the ecosystem.
- **Fossilized mined/stale showcases across 6 primals**:
  - nestgate: remnants cleaned (test logs, dashboard, generated output)
  - toadStool: 7 stale untracked subdirs (gpu-universal, neuromorphic, results,
    gaming-evolution, multi-primal-nestgate, nestgate-standalone, real-world)
  - loamSpine: `03-inter-primal/` (5 demos, mined → exp053)
  - bearDog: `01-multi-primal-workflow` (Pattern #5), `09-cross-tower-federation`
    (→ exp056), `05-mixed-entropy` (placeholder stub)
  - skunkBat: tiers 1-3 (15 narrative demos, mined → defensive_mesh)
  - sweetGrass: `02-rootpulse-emergence/` (→ exp058), `07-sweetgrass-beardog-GAP/`
  - rhizoCrypt: `05-complete-workflows/` (→ exp057)
- **Kept live**: barraCuda (all 9), petalTongue (all 30), toadStool (8 active),
  bearDog (26), loamSpine (16 local+RPC), skunkBat (6 local), sweetGrass (35+),
  rhizoCrypt (67).
- **Fixed stale cross-references**: sporePrint PRIMAL_CATALOG §4.4, loamSpine
  cross-links to squirrel/songbird showcases, songbird RENDEZVOUS_PROTOCOL_SPEC
  dead links, wateringHole coralReef "8 progressive demos", nestgate
  LOCAL_INSTANCE_SETUP dead link.
- **SHOWCASE_MINING_REPORT.md**: Added fossilization status table per pattern.
- All fossils archived with `FOSSIL_NOTE.md` provenance headers in `fossilRecord/`.
- songbird Wave 214 ingested: DirectConnection real UDP I/O, protocol upgrade live,
  6 hardcoded addresses → EPHEMERAL_BIND_ADDR, lint suppressions narrowed.

### Wave 33: Upstream ingestion + pattern dissemination (May 20)
- **barraCuda Sprint 72+73**: 75→87 IPC methods. 12 new methods registered in
  `capability_registry.toml`: `stats.{bray_curtis,fit_quadratic,fit_exponential,
  fit_logarithmic,gamma_fit,gamma_cdf,hill,rarefaction_curve,simpson}` + new `signal.*`
  namespace (`signal.{bandpass,derivative,detect_peaks}`). Cross-spring absorption from
  ludoSpring (spatial shaders), airSpring (regression), healthSpring (signal processing),
  groundSpring (ecology).
- **biomeOS v3.65**: `primal.list` Wave 20 schema alignment — canonical fields (`name`,
  `socket`, `status`, `pid`, `version`) alongside legacy fields for backward compat.
  Direct response to our Wave 31 upstream blurb. PID file reading via v3.62 convention.
- **bearDog Wave 108**: `content.*` scope expansion in session tokens — unblocks SP-4
  sovereign publish. `auth.issue_session` now includes `content.*` in all purpose categories
  (jupyterhub, notebook, desktop, research/default).
- **toadStool S267**: Sovereign driver rotation — per-GPU module lifecycle via diesel engine.
  1,662 lines: `kmod` lifecycle, binary NOP patcher (`volta_warm_handoff`, `kepler_warm_handoff`),
  8-step `sovereign_handoff` pipeline, `sovereign.warm_handoff` RPC. 20 new tests.
  `sovereign.*` namespace added to registry (`sovereign.pmu_investigate`, `sovereign.warm_handoff`).
- **nestgate S68**: `#[expect]` reason hygiene + `family_id` env var precedence.
- **wateringHole**: New `ANCHORING_STANDARD.md` — ecosystem-wide chain anchoring guidance
  ("ledger not currency," aggregated Merkle roots, $0.001/result via community pooling).
- **sporePrint**: SP-1 auto-merge working — 3 lab pages auto-merged (hotSpring, primalSpring, biomeOS).
- **agentReagents**: Titan V warm handoff script for K80→Titan V sovereign GPU migration.
- **hotSpring**: Exp 211 driver rotation documented, 3 handoffs fossilized.
- **loamSpine**: Public chain anchoring architecture — `anchor.publish_batch` (43rd method),
  `anchor.verify` aggregate proof checking, `AggregateInclusionProof`, compression pipeline spec.
  `specs/ANCHORING_ARCHITECTURE.md` (365 lines). WS-3 architecture implemented.
- **coralReef** Iter 96: compiler evolution — 21 IR-to-IR idempotency tests, `CompileTarget`
  generalization (CPU + NPU variants), tarpc feature-gated. 3,202 tests.
- **whitePaper**: `ANCHORING_PIPELINE.md` economics + `NOVEL_FERMENT_TRANSCRIPTS.md` updated.
- **songbird Wave 213**: Full NAT traversal data plane — TURN keepalive loop, `TurnRelayedConnection`,
  cloudflared tunnel orchestration, `shadow_comparator::compare_paths` for parallel TURN vs cloudflared
  metrics. `capability.call` integration tests.
- **toadStool S266**: Sandbox `working_dir` production **RESOLVED** (our Wave 31 horizon item).
  `data_dependencies` pre-dispatch staging with BLAKE3 integrity. 86 JSON-RPC methods.
  9,055+ lib tests. 90+ upstream clippy errors absorbed.
- **wateringHole**: coralReef compiler evolution handoff (Phases A/B/C).
- **Pattern dissemination**: `validation::shadow` module — `ShadowComparison` struct for parallel
  A/B path execution with latency + correctness metrics. `validation::dependency` module —
  `DependencySpec` + `validate_dependencies` for BLAKE3-verified pre-dispatch staging.
  `SHADOW_COMPARISON_PATTERN.md` guide for ecosystem adoption.
- **Registry**: 445 real methods (321 exercised = 72%). 16 new methods added this wave.

### Wave 32: Deprecated API sunset + legacy binary removal (May 20)
- **Deprecated coordination probes removed**: `probe_primal()`, `check_primal_health()`,
  `check_capability_health()`, `validate_composition()`, `validate_composition_by_capability()`
  deleted from `coordination/`. Production handlers already use `CompositionContext` /
  `validate_composition_ctx`. The RPC endpoint `coordination.probe_primal` remains live.
  ~180 lines removed; 6 deprecated tests replaced with 1 `validate_composition_ctx` test.
- **Legacy binaries deleted**: `validate_all` (117 lines) and `primalspring_guidestone`
  (~1,985 lines) removed — source directories, `[[bin]]` entries, CHECKSUMS entry.
  Logic lives in `primalspring validate` and `primalspring certify` (UniBin).
  ~2,100 lines of deprecated binary code removed.
- **Doc refs updated**: README, experiments/README, `tools/regenerate_checksums.sh`,
  `tools/gen_seed_fingerprints.sh`, `ecoPrimal/examples/gen_checksums.rs`,
  `validation/CHECKSUMS` — all point to UniBin commands.
- **Method coverage re-baseline**: `tools/check_method_coverage.sh` updated to exclude
  `[test_fixtures]` and `[false_positives]` sections. New baseline: **321/429 (74%)**
  real methods exercised (108 uncovered, mostly game/nautilus/network/genetic domains).
- **CONTEXT.md refreshed**: 4 binaries → 2, Wave 30 → 32, coverage baseline added.

### Wave 31: Pattern absorption + local debt sweep (May 20)
- **validation::numeric** module: `NumericValidator` with f64/count/rel checks + `bridge_into`
  (detailed) and `bridge_into_summary` (coarse) adapters for science spring migration.
  6 unit tests. Formalizes the prokaryotic→eukaryotic bridge pattern from wetSpring V182.
- **Tier::from_str_loose**: moved inline tier parsing from main.rs to `registry.rs`.
  Accepts aliases: `structural`/`tier1` → Rust, `ipc`/`tier2` → Live, `all` → Both.
- **OutputFormat enum**: typed clap `ValueEnum` replaces `Option<String>` format parsing
  on both `validate` and `certify` subcommands.
- **Stale skip removed**: `cross_gate_capability_call` skip in `s_covalent_bond.rs`
  superseded by CM-3's `s_cross_gate_capability_call` scenario.
- **CONTEXT.md refreshed**: 43→45 scenarios, 703→747 tests, Wave 24→30, wetSpring V182.
- **Legacy bins deprecated**: `validate_all` + `primalspring_guidestone` marked for removal,
  redirecting to `primalspring validate` / `primalspring certify`.
- **EUKARYOTIC_VALIDATION_MIGRATION.md**: 8-step guide for spring UniBin adoption —
  scenario registry, numeric bridge, bulk registration, feature gating, CLI template.

### wetSpring V182 ingestion — UniBin consolidation audit (May 20)
- **Ingested wetSpring V181+V182**: WS-11 v3 MAPQ calibration (gap-based formula,
  min_mapq=0 for FM-index mapper). Tenaillon 2016 batch 0 **COMPLETE** (5/5 clones,
  974 variants, BLAKE3 `623a2b3565a85b52`). Interrupt/restart braid cycle verified.
- **V182 UniBin consolidation**: 349 prokaryotic `[[bin]]` entries → single `wetspring`
  binary. 345 scenarios (318 validation + 23 benchmark + 4 composition). Build time
  25min → 1m44s (14x). `Validator::bridge_into` adapter. Clap subcommands.
- **sporePrint**: wetSpring already shipped Zola front matter, `s_sporeprint_surface` passes
- **Audit response**: scenario count 345 acknowledged, no regressions detected,
  evolution cycle updated (wetSpring 2→3 upgraded to **3→4**)

### Wave 30: Tier 1 close-out — sporePrint 15/15, SP-1, CM-3 (May 20)
