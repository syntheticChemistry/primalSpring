# CHANGELOG ARCHIVE — page 2 of 5

- **sporePrint 15/15**: Zola front matter added to skunkBat, squirrel, sourDough;
  new validation-summary.md created for bingoCube. All primals now publish to primals.eco.
- **SP-1 RESOLVED**: sporePrint auto-refresh.yml content job auto-commits after
  spore-validate passes (same pattern as metric refresh). Falls back to PR on failure.
- **CM-3 RESOLVED**: `s_cross_gate_capability_call` scenario (45th) — structural
  relay channel validation, wire contract checks (capability.call/route/discover/resolve),
  live local-gate + cross-gate dispatch through biomeOS. 3 tests.
- PRIMAL_GAPS: sporePrint table 15/15, SP-1 resolved, CM-3 resolved, scenario count 45

### plasmidBin validate crate: serde-typed evolution (May 20)
- **Full refactor** of `plasmidBin/validate/` from toml::Value jelly to idiomatic Rust
- Edition 2021 → 2024, `#![forbid(unsafe_code)]`, regex dependency removed
- Serde Deserialize structs: `ManifestFile`, `PrimalEntry`, `AtomicDef`, `SpringEntry`,
  `ManifestMeta`, `ChecksumsFile`, `SourcesFile`, `SourceEntry`
- Typed `ports.env` parser: port assignments, composition lists, niche definitions
- Cross-validation drift now FAIL (was silent WARN that didn't affect exit code)
- Atomics false-pass bug fixed (no longer counts pass when inner refs fail)
- `types.rs` module: `Report`, `MIN_PRIMALS`, `is_valid_blake3_hex()`
- 21 unit tests (was 1): fixture TOML/env data, bad hashes, bad repos, port conflicts
- Cross-validation correctly catches `sourdough` drift (in manifest, no checksums/sources)
- Version bumped to 0.2.0

### Stale Socket Blurb Absorption Sweep + plasmidBin Hardening (May 18)
- Pulled all 14 primals and verified stale socket blurb absorption
- **13/14 absorbed**: bearDog, biomeOS, coralReef, loamSpine, nestgate, petalTongue,
  rhizoCrypt, skunkBat, songbird, sourDough, squirrel, sweetGrass, toadStool
- ~~**1 gap**: barraCuda~~ **RESOLVED** — `transport.rs` `remove_file` at both bind sites +
  legacy symlink cleanup. **14/14 primals stale-socket-clean.**
- toadStool S264: full audit response — 6/6 bind sites clean, CLI daemon + DisplayServer
  gaps fixed, 9,028 tests, 0 clippy warnings
- R9 (biomeOS) + R10 (songbird) marked **ABSORBED** — CHANGELOGs confirm socket hygiene
- R11 (PID files) **deprioritized** — consumer-side connect-probe provides equivalent liveness
- plasmidBin manifest aligned: sweetGrass → 0.7.37
- Version drift noted: sourDough Cargo.toml=0.1.0 vs docs=0.3.0 (their debt),
  rhizoCrypt 0.14.0-dev (pre-release suffix)
- **plasmidBin `stop_gate.sh`**: now cleans stale sockets from `biomeos/`, `ecoprimals/`,
  `/tmp/biomeos/` after killing primal processes (prevents stale socket accumulation)
- **plasmidBin `start_primal.sh`**: pre-start cleanup removes stale socket at `--socket`
  path before primal binds (prevents `EADDRINUSE` after crashes)
- Upstream blurbs updated: main blurb has full absorption table, barraCuda-specific
  blurb shipped to `BARRACUDA_STALE_SOCKET_GAP_MAY18_2026.md`

### Stale Socket Detection + Consumer-Side Fix (May 18 AM)
- **wetSpring production observation**: 50+ stale biomeOS sockets, 100+ stale songbird sockets
  in `/run/user/1000/biomeos/` and `/tmp/` — no listener process, `ConnectionRefused` on connect
- Added `socket_is_alive()` connect-probe (50ms timeout) replacing `path.exists()` in all
  6 discovery tiers: `discover_primal`, `discover_by_capability`, `NeuralBridge::discover`,
  manifest discovery, socket registry scan, capability-named socket scan
- Added `DEAD_SOCKET_CACHE` (process-level negative cache) — dead sockets never re-probed
  in the same session, eliminating repeated ~100ms costs for stale socket directories
- Updated `CAPABILITY_BASED_DISCOVERY_STANDARD.md` v1.3.0 (§5-6: connect-probe liveness,
  startup directory cleanup, PID file pattern)
- Updated `DEPLOYMENT_VALIDATION_STANDARD.md` (stale socket hygiene section)
- Added upstream asks: R9 (biomeOS cleanup), R10 (songbird cleanup), R11 (PID files),
  R12 (plasmidBin doctor.sh)
- Upstream blurb: `STALE_SOCKET_CLEANUP_UPSTREAM_MAY18_2026.md`
- plasmidBin `doctor.sh`: stale socket detection section added (fuser + python3 fallback),
  scans `$XDG_RUNTIME_DIR/biomeos/` and `/tmp/biomeos/`, reports live/stale counts,
  JSON output includes `sockets_live`/`sockets_stale` — R12 RESOLVED locally
- 39 IPC tests pass (16 discover + 11 capability + 12 neural_bridge)

### Next Wave Prep + wateringHole Fossilization Pass (May 18 AM)
- Prepped Waves 23–27 in ECOSYSTEM_EVOLUTION_CYCLE:
  - Wave 23: wetSpring E2E study completion (Barrick 2009 live, Tenaillon 264 queued)
  - Wave 24: Shadow run execution (TLS/NAT/content/auth parity proofs)
  - Wave 25: Primal-spring pairing for stadial depth
  - Wave 26: 2 remaining composition gaps + 2 biomeOS signal items
  - Wave 27: projectFOUNDATION thread saturation
- Fossilized 23 handoffs across primalSpring and infra wateringHole:
  - primalSpring: Wave 20 lithoSpore audit, Wave 21 garden evolution (both absorbed)
  - infra: 3 wetSpring upstream asks (all implemented), 8 primal stadial gate responses
    (all absorbed), 10 pre-Wave 22 spring/garden handoffs (all superseded)
- Living handoffs reduced to 6 (2 primalSpring coordination + 4 infra active science)
- Updated wateringHole README with fossilization record
- Updated INTERSTADIAL_EXIT_CRITERIA to v1.8 (plasmidBin v5.5.0, Wave 22 absorbed)

### Wave 22: Stadial Gate Push Review (May 18 AM)
- Pulled and reviewed all 13 primals + sourDough (bearDog/songbird still evolving)
- All 3 wetSpring upstream asks IMPLEMENTED:
  - rhizoCrypt S69: dag.partial_dehydrate with PartialDehydrateResponse
  - biomeOS v3.60: braid.partial_update + braid.complete signal graphs + stability_tiers.toml
  - toadStool S263: compute.fan_out with substrate filter + DAG session wiring
- 5/7 composition gaps RESOLVED:
  - toadStool: working_dir passthrough, env var expansion, data dependency declaration
  - sweetGrass v0.7.36: TCP/BTSP gap closed (reject raw JSON-RPC when FAMILY_ID set)
  - rhizoCrypt S69 + loamSpine: hex string acceptance
- Major version bumps: toadStool 0.2.0, coralReef 0.2.0, skunkBat 0.2.0, sweetGrass 0.7.36,
  biomeOS v3.60, barraCuda Sprint 70 (75 methods)
- nestGate: version scheme documented as intentional (4.7.0-dev internal / 0.1.0 API)
- squirrel: 38 methods registered, stadial hardened (envelope, primal.announce, TCP env)
- petalTongue: checksums.toml created, 55 methods, health triad per mode (web + JSON-RPC)
- loamSpine: 23/23 stadial checklist PASS, 40 methods, btsp_gate tests
- sourDough: v0.3.0 in docs but workspace Cargo.toml still 0.1.0 (drift persists)
- Updated PRIMAL_GAPS.md: composition gaps table, upstream-blocked items R6/R8 resolved
- Updated stadial blurb and Wave 22 evolution doc with resolution status
- bearDog Wave 105: ring/rustls deny.toml policy reconciled (ring allowed only via rustls),
  ACME_TLS_INTEGRATION_PATH.md design doc authored, stadial checklist re-verified
- songbird Wave 207-208: btsp.capabilities + network.btsp token, primal.announce, aws-lc-sys
  banned, capabilities.list envelope enriched, dead feature cleanup, test file splits
- biomeOS v3.61: composition.status pipelines (content + compute readiness), enrichment
  module split, NucleusMode::Full (13 primals), braid signals fully wired (16 signal graphs),
  spore.instantiate route, ResourceEnvelope enforcement on capability.call
- plasmidBin manifest v5.4.0→v5.5.0: toadStool 0.1.0→0.2.0, coralReef 0.1.0→0.2.0 (A++),
  sweetGrass 0.7.27→0.7.36, primalSpring note updated (456 methods, 43 scenarios)
- All 13/13 primals stadial-gate absorbed — 2 composition gaps remaining (GPU API, cross-gate)

### Wave 22: Stadial Gate Primal Blurb (May 17 PM)
- Created WAVE22_STADIAL_GATE_PRIMAL_BLURB: final debt sweep for all 13 primals
  to reach stadial readiness
- Low-debt group (7): bearDog, songbird, squirrel, petalTongue, loamSpine,
  barraCuda, skunkBat — checklist-only
- Focused sections (6): nestGate (version drift), sweetGrass (manifest + TCP/BTSP),
  rhizoCrypt (dag.partial_dehydrate), biomeOS (braid signals + version scheme),
  toadStool (compute.fan_out + 3 composition gaps), coralReef (version alignment)
- 7 open composition gaps catalogued with owners and priorities
- Stadial pairing preview: Tower→cellMembrane, Compute→wetSpring, Provenance→lithoSpore

### Wave 22: Upstream Primal Evolution + wetSpring Sovereign Pipeline (May 17 PM)
- Removed duplicate `primals/beardog/` clone (kept `bearDog/` as canonical)
- Removed `primals/nestGate/` stub directory (kept `nestgate/` as full repo)
- Created WAVE22_UPSTREAM_PRIMAL_EVOLUTION_MAY17_2026.md: per-primal hardening
  checklist, manifest drift summary, stadial pairing preview
- Identified version drift: nestGate (0.1.0 vs 4.7.0-dev), sweetGrass (0.7.27 vs 0.7.35),
  biomeOS (0.1.0 vs v3.59), sourDough (0.3.0 vs 0.1.0)
- Identified bearDog rustls/ring feature flag audit need
- Ingested wetSpring sovereign pipeline handoff (Exp382): live trio composition,
  ferment transcript braids for Barrick 2009, SRA tiered caching via NestGate
- Registered 4 new methods from wetSpring upstream asks (452→456):
  `dag.partial_dehydrate` (rhizoCrypt), `braid.partial_update` + `braid.complete`
  (sweetGrass/biomeOS signals), `compute.fan_out` (toadStool)
- Updated Wave 22 blurb with per-primal upstream ask references
- Fixed stale nestGate claim in PLASMIDBIN_PUSH_AUTOMATION_STANDARD

### wateringHole Audit, Fossilization, and Infrastructure Playbook (May 17 PM)
- Fossilized 6 primalSpring handoffs to archive (DOWNSTREAM_INTERIM, WAVE20_DELTA,
  PRIMAL_BLOCKED_ASKS, CATHEDRAL_SPLIT, GARDEN_EVOLUTION, WAVE20_DEBT_RESOLUTION)
- Fossilized 2 infra wateringHole docs (DOWNSTREAM_EVOLUTION_MAY2026,
  SPRING_NUCLEUS_AUDIT_MAY2026) to new `archive/` folder
- Fixed 427/418→452 method count across 5 infra wateringHole docs
  (PRIMAL_VS_SOVEREIGNTY_GOALS, INTERSTADIAL_EXIT_CRITERIA, DARK_FOREST_GLACIAL_GATE,
  ECOSYSTEM_EVOLUTION_CYCLE, NUCLEUS_SPRING_ALIGNMENT)
- Fixed 12→13 primal count across 5 infra wateringHole docs (DESKTOP_NUCLEUS,
  DEPLOYMENT_VALIDATION, PLASMIDBIN_PUSH, PRIMAL_SPRING_GARDEN_TAXONOMY,
  NUCLEUS_SPRING_ALIGNMENT)
- Updated SOVEREIGNTY_STANDARDS.md: added operational reality section acknowledging
  GitHub-first ops vs declared Forgejo primary, cross-referenced REPO_MEMBRANE_BOUNDARY
- Updated GLOSSARY.md: added cellMembrane entry, skunkBat to ecoPrimals roster,
  sporeGarden products (projectNUCLEUS, projectFOUNDATION, lithoSpore, cellMembrane),
  dual Git host framing
- Created INFRASTRUCTURE_RECREATION_AND_OUTAGE_PLAYBOOK.md in gen4/architecture:
  cold-start rebuild from bare metal, 6 outage simulation scenarios with acceptance criteria
- Updated gen4/architecture/README.md: full 18-doc index organized into three clusters
  (Sovereignty/Infrastructure, Validation/Lifecycle, Operations/Resilience)
- Updated gen4/README.md: expanded architecture tree listing to include all 18 docs
- Updated ECOSYSTEM_EVOLUTION_CYCLE.md: date May 17, v1.8.0, current state with
  cellMembrane operational, 452 methods, interstadial exit cleared
- Updated INTERSTADIAL_EXIT_CRITERIA.md: added outage simulation readiness table,
  infrastructure sovereignty posture table, expanded cross-references

### projectNUCLEUS Infrastructure Review (May 17 PM)
- Removed stale `gardens/sporeGarden/` clone (duplicate projectNUCLEUS under wrong directory name)
- Audited all `.env` files across ecosystem (28 files in 17+ repos) — all sensitive
  files (squirrel API keys, JWT secrets) properly gitignored, no contamination risk
- Created `infra/wateringHole/REPO_MEMBRANE_BOUNDARY.md` — full repo classification
  (inner-only/dual-push/outer-only) with contamination risk matrix, Forgejo migration
  path, and push policy enforcement guidance
- Documented cellMembrane decision: recommend Forgejo-only when operationally stable,
  GitHub private acceptable as transitional state
- Added Validation Gate Matrix to `projectNUCLEUS/specs/EVOLUTION_GAPS.md` — maps 11
  validation systems to 7 sovereignty phase transitions (H2-01→H2-20, H3-03→H3-04)
  with pre-transition, shadow, cutover, and post-cutover gates for each
- Added validation cadence table (continuous 15-min → daily → weekly → per-cutover)
- Confirmed no Forgejo remote conflicts in any local clone (all origin → github.com)
- Verified cellMembrane `.gitignore` covers all sensitive patterns (.age, .pem, id_*, .key, tokens)

### Post-Absorption Delta Spring Audit (May 17 PM)
- All 7 delta springs absorbed lithoSpore audit blurb and self-evolved:
  - **wetSpring V177**: Exp381 breseq pipeline executing (Barrick 2009, 3/7 clones done),
    first ferment transcript braid exported, `primals_reached` trio output, 43 niche caps
  - **airSpring v0.10.0**: 3 new cross-tier parity validators (autocorrelation, gamma_cdf,
    soil_moisture_topp), 57 capabilities (53 stable, 4 evolving), trio `primals_reached` bug fix
  - **hotSpring**: 6 new experiments (199-204), VBIOS interpreter live HW validation,
    oracle data cleaned, compute parity greenboard 10/10, 22 scenarios
  - **healthSpring V64x**: Stability tiers (15/41/2), B5 cross-tier parity 8/8 bit-identical,
    degradation behavior doc, 57 scenarios, 1,018 tests
  - **neuralSpring V168**: Stability tiers on 37 caps, degradation doc, 739 tests, 10 scenarios
  - **ludoSpring V76**: Schell Lenses + CPU/GPU parity, cross-tier parity doc, 982 tests
  - **groundSpring V145**: Degradation behavior doc, niche metadata fix, 1,123 tests
- Updated CROSS_SPRING_PARITY_SCORECARD.md with latest test counts and evolution highlights
- Updated LTEE_PAPER_QUEUE_TRACKER.md with wetSpring Exp381 breseq progress
- Updated CONTEXT.md glacial checkpoint with post-absorption status
- **Gap identified**: hotSpring only spring missing `docs/DEGRADATION_BEHAVIOR.md`

### lithoSpore Audit Absorption (May 17 PM)
- **R1: Degradation behavior documented** in `CompositionContext` module docs —
  per-capability table (dag, spine, braid, visualization, discovery, orchestration,
  crypto, compute) with unreachable behavior and consumer impact.
- **R2: Method stability tiers** added to `capability_registry.toml` — `stability`
  field (`stable/evolving/internal`) on all 12 deployed-consumer domains (health,
  capabilities, lifecycle, coordination, discovery, ipc, visualization, dag, spine,
  event, entry, braid, primal). Downstream consumers (lithoSpore) depend on stable names.
- **R3: Trio transaction semantics** documented in `PROVENANCE_TRIO_INTEGRATION_GUIDE.md`
  — partial completion states table, 5 consumer rules, lithoSpore reference implementation.
- **R4: UDS socket ownership** documented in `CAPABILITY_BASED_DISCOVERY_STANDARD.md`
  — ownership table (primal sockets vs songBird discovery.sock vs biomeOS biomeos.sock),
  stale socket detection, crash recovery.
- **Cross-tier parity pattern** absorbed into `VALIDATION_TIERS.md` — new Tier 3
  section (provenance-backed validation), parity checking section for dual-language
  implementations.
- **Ferment transcript pattern** cross-referenced in `DOWNSTREAM_PATTERN_GUIDE.md`
  with priority dataset table (Tenaillon 2016, Barrick 2009 for wetSpring).
- Updated CONTEXT.md, PRIMAL_GAPS.md, CROSS_SPRING_PARITY_SCORECARD.md,
  LTEE_PAPER_QUEUE_TRACKER.md, wateringHole/README.md with lithoSpore audit findings.

### Schema Standardization (Phase A)
- **primal.list canonical schema**: Added `primal.list` to capability_registry.toml
  (452 methods total). Defined canonical response shape: `{ "primals": [...], "count": N }`
  with per-entry required keys (`name`, `socket`) and optional (`pid`, `capabilities`,
  `status`, `version`).
- **capability.list normalization**: Fixed unibin `capability.list` handler to match both
  `capabilities.list` and `capability.list` post-normalization. Standardized response to
  `{ "capabilities": [...], "count": N, "primal": "..." }`.
- **New scenario: schema-standard**: Validates registry presence, local capability.list
  shape, live biomeOS capability.list schema, and live biomeOS primal.list schema. Probes
  skip gracefully when biomeOS lacks primal.list.

### E2E Validation (Phase A)
- **New scenario: nest-commit-live**: Full `nest.commit` signal pipeline validation
  (dehydrate → sign → store → commit → attribute). Graph structural validation,
  registry alignment, capability reachability, live dispatch with pre-v3.57 skip
  tolerance, and nest.store baseline comparison.

### Thread 10 Workload (Phase A)
- **--provenance-dir flag**: `primalspring validate --provenance-dir <path>` writes
  `results.json` and `provenance.toml` to the specified directory, compatible with
  projectFOUNDATION's provenance folder convention.
- **thread10_provenance.sh**: Runner script that invokes `primalspring_unibin validate`
  and writes provenance artifacts to `foundation/validation/primalSpring/<date>/`.

### Upstream Asks (Phase B)
- **PRIMAL_BLOCKED_ASKS_MAY16_2026.md**: Comprehensive handoff documenting 5 priority
  tiers of primal-blocked gaps (toadStool sandbox, barraCuda/coralReef GPU, ionic bridge,
  provenance trio usability, biomeOS schema standardization) with expected fix shapes,
  blocked springs, and cross-references to PRIMAL_GAPS.md and the parity scorecard.

### LTEE Tracking (Phase C)
- **LTEE_PAPER_QUEUE_TRACKER.md**: Status document covering 8 papers across 4 springs.
  All reproductions complete or at Tier 2+. 7 lithoSpore modules wired (75/75 checks).
  Remaining work: B5 module promotion, B7 Tier 3, B1-ML Rust elevation.

### Updated
- **CONTEXT.md**: Wave 20, 452 methods, 43 scenarios. Glacial Checkpoint updated.
- **Scenario count**: 41 → 43 (EXPECTED_SCENARIO_COUNT updated in mod.rs)
- **Registry count**: 451 → 452 (primal.list added)

## Wave 19: Pattern Evolution — Downstream Absorption (2026-05-16)

### Pattern Evolution (absorbing downstream garden patterns)
- **tcp_fallback_table ↔ ALL_CAPS alignment**: Added `content` (NestGate) and
  `orchestration` (biomeOS) to tcp_fallback_table — Tier 5 TCP discovery now
  covers all ALL_CAPS entries. 3 new cross-tests enforce alignment.
- **announce_or_register**: `niche::register_with_target` now tries `primal.announce`
  (biomeOS v3.57+) first, falling back to legacy 3-call pattern. Matches the
  ecosystem-endorsed pattern (`SIGNAL_ADOPTION_STANDARD.md`).
- **DiscoveryPath telemetry**: `CompositionContext` now tracks how each capability
  was discovered (Songbird, LocalDiscovery, TcpFallback, Harness, Injected).
  New `discovery_path()` and `discovery_paths()` APIs for telemetry and
  liveSpore-style provenance (mirrors lithoSpore v1.0.0 pattern).
- **Graph↔registry cross-tests**: 20 new compile-time tests validate all 14 signal
  graphs + 6 fragment graphs against capability_registry.toml (lithoSpore pattern).
- **Signal graph structural parity**: `s_signal_dispatch_parity` now embeds all 14
  signal graph TOMLs and validates signal_tier + signal_name match SIGNALS table,
  plus all node capabilities are registered.
- **Zero-port known debt reduced**: 2→1 (BIOMEOS_PORT gap resolved; remaining is
  intentional NestGate/SweetGrass alias collisions).
- **Test count**: 709→710 (net +26 new tests, -1 resolved known debt)

## Wave 18: Local Debt Resolution + Downstream Interim (2026-05-16)

### Changed
- **handlers.rs**: Rewired 3 deprecated RPC handlers (`handle_composition_health_by_capability`,
  `handle_tower_squirrel_health`, `handle_validate_composition_by_capability`) from
  `validate_composition_by_capability` + `PrimalClient` to modern `validate_composition_ctx`
  + `CompositionContext`. Zero `#[allow(deprecated)]` blocks remain in handlers.
- **exp107**: `phase_health` migrated from `probe_primal(name)` to `ctx.health_check(cap)`
  per capability domain. Removed `probe_primal` import entirely.
- **exp004**: `phase_composition_parity` migrated from `probe_primal` aggregate latency to
  timed `ctx.call(cap, "health.liveness")` loop. Removed `probe_primal` import.
- **experiments/README.md**: Updated Phase 60 test counts (680→700), removed stale
  `probe_primal` references, fixed deployment matrix cell count (43→44).
- **deployment_matrix.toml**: lithoSpore cell notes updated (6/7→7/7 modules, 51→75 checks).
- **README.md**: Added 13 undocumented tools to tools table (24/24 now listed), test count
  reconciled (700 markers), deployment matrix cell count (43→44).
- **wateringHole/README.md**: River Delta primalSpring test count reconciled (767→700).

### Reconciliation (May 16 PM)
- **UB-1 narrative reconciled**: CONTEXT.md, UPSTREAM_PATTERN_ESCALATION, DOWNSTREAM_PATTERN_GUIDE,
  CROSS_SPRING_PARITY_SCORECARD all now reflect UB-1 SHIPPED (was inconsistent across docs).
- **Phase 32 airSpring AG-005** marked RESOLVED in scorecard (inference wired).
- **Thread 3+8** status reconciled: CATHEDRAL_SPLIT_SPRING_GUIDANCE updated from
  "Needs expression" to "SEEDED (V64)" matching scorecard.

### Garden Evolution Review (May 16 PM)
- **lithoSpore v1.0.0**: ScopeManifest, liveSpore.json provenance journal, capability-first
  discovery, scope-driven validation, 6 THREAD_INDEX entries, sporePrint CI, CLI integration
  tests. Absorbable: scope-driven manifest pattern, graph↔registry cross-tests, DiscoveryPath
  telemetry, #[path = "tests.rs"] extraction pattern.
- **projectNUCLEUS V3**: 55 Rust tests, 3-tier discovery cascade, 7 gate TOMLs with [science]
  metadata, signal_executor.sh, tower_agent.toml (agentic graph), 4 new specs. Absorbable:
  discovery cascade reference, gate [science] routing contract, signal_executor bridge.
- **esotericWebb V8**: 357 tests, 24 capabilities, signal-first provenance (nest_store/
  nest_commit with direct fallback), startup primal.announce, lifecycle handlers. Absorbable:
  consumer signal-first bridge pattern, capability↔registry cross-test, announce_self template.
- **projectFOUNDATION**: 184 targets (146 validated), 29 workloads, per-spring validation
  folders, primal_ipc.sh/target_compare.sh, 6 CPU parity benchmarks, CI gates. Absorbable:
  Thread 10 workload contract, validation export convention, CompositionContext integration
  roadmap for foundation_validate elevation.

### Temporal Note
Delta springs are still absorbing pre-CATHEDRAL-split evolution blurbs. primalSpring has
resolved its local deprecated-API debt and prepared downstream product integration surfaces
for lithoSpore and projectFOUNDATION in the temporal interim.

## Wave 17: Neural API Signal Elevation (2026-05-16)

### Added
- **`CompositionContext::dispatch(signal_id, params)`** — unified signal
  dispatch that takes `"tier.name"` identifiers matching `composition_tools.toml`
  (e.g., `"nest.store"`, `"tower.publish"`). Splits on `.`, validates tier,
  delegates to `signal()`. This is the primary consumption API for the
  semantic collapse pattern.
- **`CompositionContext::announce(primal_id, methods, socket)`** — atomic
  registration replacing the legacy 3-call pattern (`method.register` +
  `capability.register` + `lifecycle.register`). Falls back to
  `method.register` for pre-v3.57 biomeOS.
- **2 new validation scenarios** (39 → 41):
  - `s_signal_dispatch_parity` (BiomeosDeploy/Live): dispatches all 14
    atomic signals through `dispatch()`, validates biomeOS acceptance and
    response shapes against `composition_tools.toml` expected keys. Surfaces
    upstream gaps as `-32601` failures.
  - `s_primal_announce` (BiomeosDeploy/Both): validates `primal.announce`
    registry presence, wire format schema per `PRIMAL_ANNOUNCE_PROTOCOL.md`,
    `ctx.announce()` API, and live biomeOS registration + `primal.info`
    visibility.
- **Signal dispatch phases** in existing scenarios:
  - `s_provenance_trio_pipeline` Phase 6: validates `nest.store` via
    `ctx.dispatch()` when biomeOS is available.
  - `s_atomic_signals` Tier 2b: dispatches all 14 signals through `dispatch()`
    API during live validation.
- **`wateringHole/SIGNAL_ADOPTION_STANDARD.md`** — migration guide for
  springs: `ctx.call()` → `ctx.dispatch()`, `method.register` →
  `ctx.announce()`, signal inventory, spring archetype examples
  (compute/provenance/content-heavy), fallback behavior.

### Fixed
- **GAP-GS-015**: `ALL_CAPS` and `BTSP_EXTRA_CAPS` now re-exported from
  `composition/mod.rs`, unblocking groundSpring (and other springs) from
  workspace-level `cargo check`.

### Changed
- `docs/DOWNSTREAM_PATTERN_GUIDE.md`: new "Signal Consumption" section (§5)
  documenting semantic collapse pattern, available APIs, signal inventory,
  migration path, and downstream product implications. Updated method count
  (441 → 451).
- `wateringHole/handoffs/UPSTREAM_PATTERN_ESCALATION_MAY15_2026.md`: added
  signal adoption expectations for primals — must respond to capabilities
  in signal graphs, run `s_signal_dispatch_parity` to confirm.
- Documentation sync: 41 scenarios across ARCHITECTURE.md, README.md,
  CONTEXT.md, wateringHole/README.md, PRIMAL_GAPS.md.

## Wave 16: Playbook Debt Resolution (2026-05-16)

### Added
- **4 new validation scenarios** (35 → 39) driven by projectNUCLEUS validation
  playbook artifact mapping:
  - `s_provenance_trio_pipeline` (AtomicComposition/Live): full `nest.store`
    signal pipeline — `content.put` → `dag.event.append` → `spine.seal` →
    `braid.create`. Validates playbook Artifact 1 (Provenance Trio).
  - `s_ferment_transcript` (AtomicComposition/Live): NFT lifecycle —
    `dag.session.create` → N × `dag.event.append` → `dag.dehydration.trigger`
    → `certificate.mint` (ferment_transcript). Validates playbook Artifact 2.
  - `s_loam_certificate_lifecycle` (AtomicComposition/Live): certificate
    lifecycle — `spine.create` → `spine.seal` → `certificate.mint` →
    `certificate.verify` → `certificate.get`. Validates playbook Artifact 3.
  - `s_beardog_fido2` (Security/Both): FIDO2/CTAP2 IPC surface — registry
    presence + live discover/register/authenticate error shapes. Validates UB-2.
- **10 new registry methods** (441 → 451):
  - `[fido2]`: `beardog.fido2.authenticate`, `beardog.fido2.discover`,
    `beardog.fido2.register` (BearDog Wave 103)
  - `[primal]`: `primal.announce`, `primal.info` (Songbird Wave 205)
  - `[genetic]`: `genetic.ceremony_init`, `genetic.ceremony_finalize`,
    `genetic.derive_key`, `genetic.entropy_contribute` (playbook Artifact 4/7)
  - `[certificate]`: `certificate.verify` (playbook Artifact 3)

### Changed
- **`graphs/compositions/nest_store.toml`** — aligned with playbook naming:
  `event.append` → `dag.event.append` (fully-qualified), `session.commit` →
  `spine.seal` (canonical provenance step per playbook).
- **`PRIMAL_GAPS.md`** — UB-1 (Songbird TURN) and UB-2 (BearDog FIDO2) marked
  SHIPPED. UB-3/UB-4 also marked SHIPPED. Method count 441 → 451, scenario
  count 35 → 39. NUCLEUS validation playbook referenced as gap-discovery
  framework.
- **Documentation sync**: `ARCHITECTURE.md`, `README.md`, `CONTEXT.md`,
  `wateringHole/README.md` all updated with new counts.

## Wave 15.2: UB-3/UB-4 Resolution (2026-05-15)

### Changed
- **UB-3 RESOLVED**: `plasmidBin/stage_usb.sh` ships USB staging — exports
  all primal binaries + metadata into self-contained directory for lithoSpore
  Tier 3 USB assembly. Also fixed `fetch.sh` `detect_arch()` triple mismatch.
- **UB-4 RESOLVED**: sporePrint `auto-refresh.yml` now ingests `liveSpore.json`
  from guideStone repos, copies to `static/lab/guidestone/`, optionally runs
  `litho verify`. New content page at `content/guidestone/live_spore_feed.md`.
- **Escalation handoff** updated with resolution status for UB-3 and UB-4.
- **`wateringHole/README.md`** — primal debt table updated to reflect resolved items.

## Wave 15.1: Upstream Pattern Escalation (2026-05-15)

### Added
- **`wateringHole/handoffs/UPSTREAM_PATTERN_ESCALATION_MAY15_2026.md`** — full
  inventory of downstream-evolved patterns needing upstream adoption. Three
  tiers: primal blockers (UB-1..4 — Songbird TURN, BearDog FIDO2, genomeBin USB,
  sporePrint pipeline), canonicalization targets (discovery chain, Bash-to-Rust,
  lib.rs dispatch, cross-platform matrix), and spring adoption actions.

### Changed
- **`wateringHole/README.md`** — added "Downstream-Surfaced Primal Debt" table
  (5 primal blockers with priority and requester) and "Patterns to Absorb" table
  (6 downstream-evolved patterns). Handoff index updated.
- **`docs/DOWNSTREAM_PATTERN_GUIDE.md`** — added "Upstream Pattern Escalation"
  section with cross-link to handoff and glacial-push leverage assessment.

## Wave 15: Sovereignty Layer 4 Evolution (2026-05-15)

### Added
- **Sovereignty validation track** — 10th track (`Track::Sovereignty`) with 3 new
  scenarios (32 → 35 total):
  - `s_membrane_composition` (Tier::Rust): 4-pillar structural validation of
    `graphs/membrane/tower_membrane.toml` — graph metadata, tower node
    completeness, bonding policy, telemetry contract.
  - `s_sovereignty_parity` (Tier::Both): routing config schema validation
    (backend types, trust tiers, telemetry) + live membrane boundary health
    checks (Tower primal liveness, biomeOS capability.discover).
  - `s_content_sovereignty` (Tier::Live): content pipeline through sovereign
    routing — BLAKE3 round-trip, sovereign backend resolution, trust-tier
    alignment, SkunkBat audit correlation.
- **`graphs/membrane/tower_membrane.toml`** — VPS membrane deploy graph: Tower
  boundary (BearDog + Songbird + SkunkBat) + NestGate cache-only mode. 3-channel
  architecture (Signal/Relay/Surface), `composition_model = "membrane"`,
  `secure_by_default = true`, telemetry contract with shadow mode and cutover gates.
- **`config/routing_config_reference.toml`** — canonical content-aware routing
  schema owned by primalSpring. 4 backend types (`btsp_tunnel`, `local_filesystem`,
  `songbird_p2p`, `http_proxy`), 10 routing rules, 4 trust tiers (covalent/ionic/
  metallic/weak), cache/cost/telemetry sections. Downstream membrane deployments
  (e.g. projectNUCLEUS) must conform to this schema.

### Changed
- Sovereignty Validation Patterns section added to `DOWNSTREAM_PATTERN_GUIDE.md`
  with 4-layer model table, membrane composition docs, routing schema docs, and
  calibrate-shadow-cutover protocol reference.
- Layer 4 in `PRIMAL_GAPS.md` reframed from "Downstream Products" to "Sovereignty
  Composition" with concrete primalSpring validation artifacts.
- Membrane composition diagram and sovereignty track added to `ARCHITECTURE.md`.
- Scenario/track counts updated across all root docs, CONTEXT, wateringHole README,
  CROSS_SPRING_PARITY_SCORECARD, VALIDATION_TIERS.

## [Unreleased] — Wave 12: Deep Debt Sweep + Safety (2026-05-14)

### Changed
- **Zero panics in production**: `panic!("OS entropy unavailable")` in
  `certification/entropy.rs` and `bin/primalspring_guidestone/entropy.rs` replaced
  with `Option<String>` graceful fallback. `.expect("Phase 3 keys required")` in
  `ipc/transport.rs` → `.ok_or(IpcError::ProtocolError)`. Harness HKDF expects
  → silent fallbacks.
- **Discovery-first**: hardcoded `/tmp/ecoprimals` → `ipc::discover::resolve_socket_dir()`
  (env-first). `BearDogVerifier::discover()` now tries `discover_by_capability("security")`
  before conventional fallback. Hardcoded `x86_64-unknown-linux-musl` arch →
  `current_target_triple()` compile-time dispatch.
- **Idiomatic Rust**: `Vec<&String>` → `Vec<&str>` in certification/btsp.rs.
  `JsonRpcError` and `UnknownPrimal` → `#[derive(thiserror::Error)]`.
  `DeployError::Parse(String)` → `Parse { context, source: toml::de::Error }`.
- **Deprecated bridge removed**: `composition/btsp.rs` `upgrade_btsp_clients` migrated
  from `#[expect(deprecated)]` `family_seed_from_env()` to
  `mito_beacon_from_env().key_bytes()`.

### Added
- **`ipc::discover::resolve_socket_dir()`** — canonical env-first socket directory
  resolution: `$ECOPRIMALS_SOCKET_DIR` → `$XDG_RUNTIME_DIR/ecoprimals` →
  `<temp_dir>/ecoprimals`.
- **`current_target_triple()`** — compile-time target triple dispatch for fingerprint
  verification across x86_64, aarch64, armv7.

## [Unreleased] — Wave 10: Zero-Port Standard + Pipeline Fix (2026-05-14)

### Added
- **`s_zero_port_standard` scenario** — validates Tier 5 TCP opt-in (off by default),
  port SSOT consistency (tolerances ↔ tcp_fallback_table), no port collisions, and
  deployment matrix alignment (UDS-only default, TCP deprecated). 3 unit tests.
- **`PRIMALSPRING_TCP_TIER5` env var** — gates Tier 5 TCP port probing in `discover()`.
  Zero-port Tower Atomic standard: UDS-only is the default, TCP is opt-in for containers.
- **`tcp_fallback_table()` re-exported** from `composition` module for scenario access.
- **plasmidBin CI carry-forward** — `auto-harvest.yml` now copies forward unchanged
  binaries from the previous release, preventing incomplete releases for partial builds.

### Fixed
- **NestGate/Squirrel port swap** — `validate_local_lab.sh`, `validate_remote_gate.sh`,
  and `pixel_cross_arch_lab.sh` had NestGate=9300 and Squirrel=9500 (swapped vs the
  Rust SSOT in `tolerances/mod.rs`). Fixed to NestGate=9500, Squirrel=9300.
- **`ports.env` sync** — plasmidBin `ports.env` aligned to match `tolerances/mod.rs`:
  NestGate→9500, Squirrel→9300, rhizoCrypt→9601, sweetGrass→9850, skunkBat→9140,
  petalTongue→9900. Organized by atomic tier.

### Changed
- **Tier 5 TCP discovery** now opt-in in `CompositionContext::discover()`. Previous
  behavior: always probed well-known ports. New behavior: skipped unless
  `PRIMALSPRING_TCP_TIER5=1`. `from_live_discovery_with_fallback()` is unaffected.
- **Scenario count**: 24 (was 23). Method coverage: 302/418 (73%).
- **Test count**: 618 lib tests (616 passed + 2 ignored), 11 doc-tests, 10 integration.

## [Unreleased] — Wave 9: Domain Contract Sweep + Zero Local Debt (2026-05-11)

### Added
- **`s_domain_contract_sweep` scenario** — 7-phase contract test covering secrets,
  bonding, defense, discovery, provenance, spine/ledger, and network domains. Exercises
  `secrets.store`, `secrets.retrieve`, `bonding.status`, `defense.status`, `defense.events`,
  `discovery.discover`, `discovery.protocols`, `provenance.session.create`,
  `provenance.event.append`, `session.create`, `session.state`, `network.nat_type`,
  `network.stun` with proper SKIP/FAIL on connection or method-not-found.
- **`domain_contract_sweep.toml` deploy graph** — 7-phase graph validating health and
  capabilities across bearDog, biomeOS, skunkBat, songbird, rhizoCrypt, loamSpine.
- **Storage auth boundary gate tests** — `nestgate_storage_list_returns_opaque_hashes`
  and `nestgate_storage_list_content_addressed` validate BLAKE3 content-addressing and
  no metadata leakage from `storage.list`.
- **Adaptive composition tick model (PG-54)** — `nucleus_composition_lib.sh` now supports
  three tick modes: `fixed` (backward-compatible), `adaptive` (scales between TICK_MIN
  and TICK_MAX based on activity), and `event` (no polling). Domain scripts set
  `TICK_MODE`/`TICK_MIN`/`TICK_MAX` and call `tick_sleep`/`tick_mark_active`/`tick_mark_idle`.

### Changed
- **PG-63 confirmed RESOLVED** — all 4 Agg guidance references already aligned.
- **NestGate `storage.list` auth scoping** — validated as low-risk by design (opaque
  BLAKE3 hashes). Gate tests confirm no metadata leak. BTSP scoping remains Phase 2b stretch.
- **`PRIMAL_GAPS.md`** — PG-54, PG-63, NestGate `storage.list` all marked RESOLVED.
  Wave 9 contract domain sweep added. Coverage 288/413 → 301/413 (72%).
- **`CROSS_SPRING_PARITY_SCORECARD.md`** — Section 12 (Wave 9) added, primalSpring metrics
  updated to 22 scenarios, 77 graphs, 72% method coverage.

### Status
- **Zero local debt** — all LOW/deferred items resolved
- **Zero critical upstream gaps** — NestGate transport parity resolved
- **Compute trio** continuing in parallel (W8-07/08/09 upstream)
- **Ready to hand back to projectNUCLEUS**

## [Unreleased] — NestGate Transport Parity Resolution + Zero Upstream Debt (2026-05-11)

### Changed
- **NestGate `content.*` transport parity — RESOLVED** (Session 60). All 8 `content.*`
  methods wired on all 4 transport surfaces. `lifecycle.status` added. This was the last
  critical L1 upstream debt item — unblocks projectNUCLEUS Pillars 1-3, petalTongue
  `backend=nestgate`, and sovereign content pipeline.
- **Wave 7 fully closed**: W7-05 (`content.resolve` for petalTongue) and W7-07
  (NestGate transport parity verification) both marked DONE. All 7/7 Wave 7 items closed.
- **`PRIMAL_GAPS.md`** — NestGate critical section updated from CRITICAL to RESOLVED,
  petalTongue debt marked RESOLVED, L1 status updated to "zero critical upstream gaps."
- **`CROSS_SPRING_PARITY_SCORECARD.md`** — W7-05 and W7-07 marked DONE.
- **`wateringHole/README.md`** — ecosystem state updated: NestGate critical gap removed,
  Pillar 1 gate marked MET, L1 ownership updated to CLEAN, projectNUCLEUS marked ready
  for re-ingestion. primalSpring test count 680 → 687.
- **NestGate Session 60 handoff** created in wateringHole.

### Status
- **L1 Primals**: CLEAN — 13/13 structural + semantic, zero critical gaps
- **primalSpring local**: Zero debt (2 LOW deferred: PG-54, PG-63)
- **Compute trio**: Continuing in parallel (upstream teams: W8-07/08/09)
- **Ready to hand back downstream to projectNUCLEUS**

## [Unreleased] — Wave 8: Compute Trio Composition — Node Atomic Evolution (2026-05-11)

### Added
- **`docs/COMPUTE_TRIO_EVOLUTION.md`** — architecture document defining the HOW/WHERE/WHAT
  domain split (coralReef/toadStool/barraCuda), IPC contracts (`shader.compile.wgsl`,
  `compute.dispatch.submit`), 6-phase ember/glowplug absorption path into toadStool,
  sovereign dispatch E2E path, degradation tiers, and upstream handoff matrix (W8-01).
- **`s_compute_triangle` scenario evolved** to 5-phase sovereign dispatch contract test:
  Phase 1 discovery, Phase 2 coralReef `shader.compile.capabilities`, Phase 3 toadStool
  `compute.capabilities`, Phase 4 barraCuda `tensor.create` + `stats.mean` round-trip,
  Phase 5 sovereign E2E (`shader.compile.wgsl` → `compute.dispatch.submit` response
  shape validation). SKIP on connection error, FAIL on method error (W8-02).
- **Compute trio gate tests** in `server_ecosystem_compose.rs` — 4 new `#[ignore]` gate
  tests: Gate 1 (coralReef `shader.compile.capabilities`), Gate 2 (toadStool
  `compute.capabilities`), Gate 3 (barraCuda `stats.mean` round-trip), Gate 4 (sovereign
  E2E compile+dispatch). Validates trio composition, not individual primals (W8-04).
- **`compute_trio_smoke.toml` deploy graph** — 6-phase compute trio smoke test: coralReef
  health → toadStool health → barraCuda health → shader capabilities → compute
  capabilities → stats.mean round-trip. All via `by_capability` routing (W8-05).
- **gen4 sovereign compute thesis sketch** in
  `whitePaper/gen4/architecture/SOVEREIGN_COMPUTE_TRIO_SKETCH.md` — connects compute trio
  to HOW/WHERE/WHAT composition pattern, warm-catch as sovereignty pattern, era-agnostic
  compute (SM35-SM120 + GFX10 + Akida), budding/absorption model (W8-06).

### Changed
- **`PRIMAL_GAPS.md`** — added "Wave 8: Compute Trio Composition" section with 9 items
  (6 DONE locally, 3 OPEN upstream). primalSpring test count updated to 687.
- **`CROSS_SPRING_PARITY_SCORECARD.md`** — added Section 11 "Compute Trio Composition
  (Wave 8)", primalSpring graph count 75 → 76, scenario count 20 → 21, test count
  683 → 687, total ecosystem deploy graphs 120 → 121.
- **Inverse drift audit** (W8-03): compute/tensor/shader domains show 5 remaining
  uncovered methods (aliases/admin), all critical dispatch path methods exercised.

### Metrics
- **687 tests** (workspace, lib+tests), **76 deploy graphs**, **21 scenarios**,
  **413 registered methods** (120/413 uncovered by inverse drift — 5 fewer than Wave 7
  baseline due to new compute trio test coverage).
- Wave 8: **6/9 items DONE** locally, 3 OPEN upstream (toadStool absorption,
  coralReef cleanup, barraCuda E2E wiring).

## [Unreleased] — Wave 7: Contract Testing — Semantic Gate Evolution (2026-05-11)

### Added
- **`content` capability domain** wired in `composition/routing.rs` — `ALL_CAPS` and
  `capability_to_primal("content") → "nestgate"`. Unblocks `CompositionContext.call("content", ...)`
  for all downstream consumers (W7-01).
- **`s_nestgate_content_pipeline` scenario** — live contract test for NestGate `content.*`
  methods: `content.put` → `content.get` round-trip (BLAKE3 hash match), `content.exists`,
  `content.list`, `content.resolve`. SKIP on connection error, FAIL on method error or
  data mismatch (W7-02).
- **Content Gate tests** in `server_ecosystem_compose.rs` — 3 new `#[ignore]` gate tests:
  Content Gate 1 (put returns hash), Content Gate 2 (get round-trip), Content Gate 3
  (list includes stored hash). Mirrors existing `storage.store/retrieve` gates (W7-03).
- **`content_pipeline_smoke.toml` deploy graph** — minimal NestGate content pipeline
  smoke test: health → `content.put` → `content.get` → `content.list`, all via
  `by_capability = "content"` (W7-04).
- **`tools/check_method_coverage.sh`** — inverse drift detection: reports methods
  registered in 413-registry but never referenced in scenarios, tests, or graphs.
  Currently 125/413 uncovered. Supports `--domains` (grouped output) and `--warn-only`
  (advisory exit 0). CI-gatable with non-zero exit on gaps (W7-06).
- **gen4 contract testing thesis sketch** in
  `whitePaper/gen4/architecture/CONTRACT_TESTING_THESIS_SKETCH.md` — connects Wave 7 to
  gen4 "wire format IS the contract" thesis, NFT pipeline implications, transport parity
  matrix pattern, and future per-domain contract suite priorities.

### Changed
- **`PRIMAL_GAPS.md`** Wave 7 items W7-01 through W7-04 and W7-06 marked **DONE**.
  "primalSpring Validation Gap" section updated to reflect fixes. Lesson section
  updated with new Wave 7 coverage and remaining gaps.
- **`CROSS_SPRING_PARITY_SCORECARD.md`** — added Section 10 "Contract Testing (Wave 7)",
  primalSpring graph count updated to 75, test count to 683.
- primalSpring deploy graph count: 74 → **75** (+ `content_pipeline_smoke.toml`).
- primalSpring scenario count: 20 → **21** (+ `s_nestgate_content_pipeline`).

### Metrics
- **683 tests** (workspace, lib+tests), **75 deploy graphs**, **21 scenarios**,
  **413 registered methods** (125 uncovered by inverse drift check — first baseline).
- Wave 7: **7/7 items DONE** — W7-05 and W7-07 closed after NestGate Session 60 shipped transport parity.

## [Unreleased] — UniBin eukaryotic evolution (2026-05-09)

### Added
- **Certification engine** absorbed from guidestone — **8 layers** wired into the
  UniBin / library certification path (replacing ad-hoc guidestone-only orchestration
  for packaged validation).
- **20 validation scenarios** absorbed from experiment crates into
  `ecoPrimal/src/validation/scenarios/` as library modules, callable from
  **`primalspring_unibin validate`** alongside existing harness flows.
- **UniBin CLI** — `primalspring_unibin` (crate `primalspring`) consolidated
  first-class subcommands: **`certify`**, **`validate`**, **`serve`**, **`status`**,
  **`version`** (single entry surface for certification, scenario validation,
  observability, and build identity).

### Changed
- **Deprecation annotations** — all **29** bare `#[allow(deprecated)]` sites now
  carry explicit `reason = "..."` (or were migrated), eliminating undocumented
  suppressions across experiments and library call sites.
- **Prokaryotic experiment sources fossilized** under
  `fossilRecord/experiments_prokaryotic_may2026/` — snapshots of the 20 absorbed
  experiment crate sources before scenario extraction (paired with README mapping
  to scenario module names).

### Metrics
- **`cargo test --workspace --lib --tests`** (2026-05-09): **680** tests
  (**632** passed + **48** ignored). **`cargo test -p primalspring --lib --tests`**:
  **664** tests (**616** passed + **48** ignored).

## [Unreleased] — Phase 60+ INTERSTADIAL: Experiment Evolution + Fossilization (2026-05-09)

### Changed
- **Interstadial experiment rewire** — all 89 experiments (85 pre-existing + 4 later-term)
  rewired to modern `CompositionContext` pattern. Old APIs replaced:
  `discover_primal` / `discover_by_capability` → `ctx.has_capability()`,
  `PrimalClient::connect()` → `ctx.call(cap, method, params)`,
  `AtomicHarness` → `CompositionContext::from_live_discovery_with_fallback()`,
  `neural_api_healthy()` → `ctx.has_capability("orchestration")`.
  All experiments now use `v.section()` phased structure with extracted `fn phase_*()`.
  All at version 0.9.25 with provenance date 2026-05-09.
- **Fossil record** — pre-interstadial experiment sources archived to
  `fossilRecord/experiments_pre_interstadial_may2026/` (85 experiment source snapshots).
- **Experiment catalog** updated to 89 experiments, 20 tracks, added `later_term` category
  (exp108–111) and `phase_60_interstadial` timeline entry.

### Metrics
- **89 experiments**, **20 tracks**, **`primalspring` 664 tests** (616 passed + 48 ignored),
  **workspace 680** lib+integration tests (632 passed + 48 ignored, measured 2026-05-09),
  **0 clippy warnings** on scoped targets.
- All experiment crates at version **0.9.25**.
- **85 pre-interstadial experiment source snapshots** in
  `fossilRecord/experiments_pre_interstadial_may2026/` (distinct from the 20-entry
  prokaryotic scenario fossil under `experiments_prokaryotic_may2026/`).

## [Unreleased] — Phase 60+: Deep Debt Closure + Graph Hygiene + Integration Refactor (2026-05-09)

### Changed
- **Integration test decomposition** — `server_ecosystem.rs` (1,106L → 498L) and
  `server_ecosystem_compose.rs` (807L → 411L) split into domain-focused modules:
  `server_ecosystem_songbird.rs` (Songbird IPC, 309L), `server_ecosystem_genetics.rs`
  (three-tier genetics, 327L), `server_ecosystem_overlay.rs` (graph-driven overlays, 407L).
  All test files now under 500 LOC. Zero test loss (counts reconciled to
  **664** `primalspring` package / **680** workspace lib+integration, 2026-05-09).
- **`CompositionContext::discover()`** now materializes biomeOS as an `orchestration`
  client — `orchestration` added to `ALL_CAPS` in `routing.rs`.
- **`validate_all`** filter broadened to include `primalspring-trio*` crates alongside
  `primalspring-exp*` experiments.
- **`cargo coverage`** alias wired in `.cargo/config.toml` (was documented in README
  but previously required manual `cargo llvm-cov` invocation).

### Fixed
- **`lib.rs` `#![cfg_attr(test, allow(...))]`** migrated to
  `#![cfg_attr(test, expect(..., reason = "..."))]` — zero `#[allow]` without reason
  in entire codebase.
- **`by_capability` consistency** — guideStone node in `proto_nucleate_template.toml`
  now has `by_capability = "coordination"` matching all other primal nodes.
- **`shader_compile` → `shader`** in 7 deploy graphs (4 cell graphs, 2 pipelines,
  1 spring deploy template) — aligned with canonical fragments (`node_atomic.toml`,
  `nucleus.toml`) and `routing.rs`.
- **`SECURITY.md`** banned crate count corrected (14 → 18, matching `deny.toml`).
- **`capability.list`** added to `LOCAL_CAPABILITIES` in `niche.rs` alongside
  `capabilities.list` — both singular and plural forms now registered with biomeOS.

### Metrics
- **664 tests** in `primalspring` (**616** passed + **48** ignored, measured 2026-05-09),
  **680** workspace lib+integration (**632** + **48** ignored),
  **0 clippy warnings**, **0 unsafe blocks**.
- All integration test files under 500 LOC. All library source files under 700 LOC.
- `cargo deny check`: advisories ok, bans ok, licenses ok, sources ok.

## [Unreleased] — Phase 60: Upstream Absorption + Deep Debt + Registry Evolution + Security Gate (2026-05-07/08)

### Added
- **Method Gate (JH-0)** — pre-dispatch capability authorization pattern for JSON-RPC
  dispatchers. Classifies methods into Public (health, identity, capabilities) and Protected
  (everything else). Two enforcement modes: Permissive (log, allow — default) and Enforced
  (reject with `-32001 PERMISSION_DENIED`). Ecosystem standard documented in
  `wateringHole/METHOD_GATE_STANDARD.md`.
  - `ipc/method_gate.rs` — `MethodAccessLevel`, `CallerContext`, `MethodGate`, `classify_method`
  - `ipc/protocol.rs` — `PERMISSION_DENIED` (-32001), `UNAUTHORIZED` (-32000), `NOT_READY` (-32002)
  - `ipc/error.rs` — `PermissionDenied { method, reason }` variant with `is_permission_denied()`
  - `server.rs` — `dispatch_request_gated` wrapper wired into connection handler
  - `auth.check`, `auth.mode`, `auth.peer_info` — new introspection methods
  - `guidestone/layers/btsp.rs` — Layer 1.6 validation: method gate wiring, mode, whitelist
  - `tools/check_method_gate.sh` — CI validator (advisory-only)
- **Capability registry expansion** — 290 → 389 registered methods across 82 domains.
  New domains: `content.*` (NestGate CAS), `viz.*` (petalTongue), `beacon.*`/`lineage.*`/`tls.*`
  (BearDog), `math.*`/`rng.*` (barraCuda), `ionic.*`/`tools.*` (primalSpring), `auth.*`
  (primalSpring gate introspection), plus `crypto.did_from_key`, `network.beacon_exchange`,
  `storage.list_blobs`/`storage.blob_exists`.
- **Graph validator spring-domain exclusion** — `check_graph_methods.sh` rewritten with
  `--strict` mode. Spring-domain capabilities (91 advisory) separated from primal drift (0).
  Zero false positives in default mode.
- **All 14 upstream sovereignty gaps absorbed** — PT-1→PT-5 (petalTongue), NG-1→NG-4 (NestGate),
  RP-1→RP-5 (biomeOS+LoamSpine+BearDog), PG-60 (rhizoCrypt), PG-62 (toadStool) all resolved
  by primal teams. Registry and gap docs updated to reflect closures.

### Changed
- **Deep debt evolution** — `primalspring_primal` binary modularized (762L → 5 modules),
  probe cache generalized, profile registry centralized, `blake3` pure Rust, deploy warnings,
  2 experiments refactored (exp096: 1352L→547L, exp105: 1327L→510L).
- **PRIMAL_GAPS.md** — comprehensive update: 14 sovereignty gaps marked RESOLVED, barraCuda
  shader absorption and `stats.entropy` marked RESOLVED per handoff. JH-0 marked **IN PROGRESS**.
- `check_graph_methods.sh` — spring-domain exclusion filter for 91 advisory methods.
- Guidestone evolved: Layer 1.6 (Method Gate) added after Layer 1.5 (BTSP Escalation).
- Version bumped to **0.9.25**.

### Fixed
- **Zero unsafe code** — `SeedConfig` + `OnceLock` in `env_keys.rs` replaces
  `unsafe { env::set_var }`. All 8 library reader sites migrated to
  `resolve_family_id()` / `resolve_family_seed()`. The `#[expect(unsafe_code)]`
  annotation and last `unsafe` block eliminated from guidestone `main.rs`.
- PT-09 (petalTongue BTSP Phase 2) and PT-13 (NestGate CAS backend) marked RESOLVED
  in PRIMAL_GAPS.md per petalTongue v1.6.6 handoff.

### Absorbed (May 8 — upstream JH-0 adoption waves)
- **13/13 primals adopted JH-0 MethodGate** — full ecosystem coverage:
  - Wave 1 (7): BearDog W93, ToadStool S229, barraCuda S54, biomeOS v3.46,
    coralReef I94, skunkBat, primalSpring (reference).
  - Wave 2 (6): NestGate, Songbird, rhizoCrypt, loamSpine, sweetGrass, petalTongue.
  - ToadStool fixed `-32006`→`-32001`; coralReef added `GateDenied` phase for correct wire code.
  - 3 primals extract bearer tokens: barraCuda (`_auth.bearer`), biomeOS (`_bearer_token`),
    petalTongue (`with_token_from_params`).
- **barraCuda Sprint 54** shipped `ode.step` + `ml.esn_predict` (Path A stateless). GAP-11 16/18.
- **BearDog Wave 94** (JH-1): `identity.create`, `auth.issue_ionic`, `auth.verify_ionic` —
  Ed25519-signed ionic tokens with scope patterns, expiry, JTI. **JH-1 RESOLVED**.
- **barraCuda Sprint 55** (GAP-11 closure): `ml.mlp_train` (Path A, SGD backprop) +
  6 `nautilus.*` session methods (Path B, server-side state). **GAP-11 FULLY CLOSED (18/18)**.
- Registry expanded 369 → 389 (+ionic tokens, +nautilus, +mlp_train, +ode.step, +esn_predict,
  +streaming chunks, +composition.reload, +crypto.contract.*, +auth.issue_session,
  +security.audit_log).
- **BearDog W97** (JH-4): `auth.issue_session` (purpose presets, TTL hours). Cross-family
  contract signing: `crypto.contract.propose/countersign/verify`. 14,883+ tests. **JH-4 RESOLVED**.
- **skunkBat** (JH-5 Phase 2): All 7 event kinds instrumented (gate, threat, defense, BTSP,
  lifecycle). `capabilities.list` L3 fixed. 363 tests. Local audit complete.
- **biomeOS v3.48** (JH-2 complete): `timeout_ms` enforced on forwarding, `_resource_envelope`
  forwarded to downstream. **JH-2 RESOLVED**. 7,919 tests.
- **ToadStool S232** (JH-2 complete): Full envelope enforcement (`mem_mb`, `cpu_cores`,
  `max_timeout_ms`) on all dispatch paths incl. pipeline stages + `shader.dispatch`.
  `CallerContext` propagated through pipeline. `-32004 RESOURCE_EXHAUSTED`. **JH-2 RESOLVED**.
- **rhizoCrypt S63**: DID semantic alignment — `signer_did`/`attester_did` type rename with
  wire compat `#[serde(rename)]`. DID gap **RESOLVED**.

### Metrics
- **664 primalspring-package tests** (**616** passed + **48** ignored, 2026-05-09 rebaseline),
  **0 clippy warnings**, **0 primal drift**.
- **211/211** source method strings validated, **389** registered, **353** graph refs checked.
- **89 experiments** (after later-term exp108–111 landed; **85** at this sprint’s start),
  **74 deploy graphs**, **18 checksummed files**.
- **Zero DEBT/TODO/FIXME/HACK markers** in production code.

## [Unreleased] — Phase 59: Foundation Absorption + Security Hardening + projectNUCLEUS Phase 2a (2026-05-06)

### Milestone
- **Foundation layer absorption**: primalSpring as "validation pressure" for
  `sporeGarden/foundation`. Graph schema extended (`fallback`, `purpose`),
  structural checks evolved (fallback consistency, provenance trio requirement
  for validation graphs), foundation validation graph in catalog.
- **exp107_foundation_validation**: 8-phase Rust experiment validating the full
  foundation sediment pipeline through live IPC (structural → discovery → health →
  provenance → storage → compute → ledger → attribution).
- **Discovery Escalation Hierarchy**: 5-tier mechanism (Songbird → biomeOS Neural
  API → UDS → socket registry → TCP probing) implemented in `CompositionContext`.
- **projectNUCLEUS Phase 59 handback resolved**: 5 gaps (checksums, operation nodes,
  bonding policy, dag/provenance taxonomy, sweetGrass port).
- **fieldMouse reclassified** as deployment class (biomeOS chimera for edge/IoT).

### Added
- `notebooks/` directory with 5 public notebooks following the wetSpring exemplar pattern:
  - `01-composition-validation.ipynb` — flagship: deploy graphs, bonds, profiles, discovery
  - `02-benchmark-comparison.ipynb` — Rust vs Python timing, energy, guidestone phases
  - `03-ecosystem-evidence.ipynb` — 85 experiments, gap resolution, security timeline
  - `04-cross-spring-connections.ipynb` — primal consumption matrix, ecosystem flows
  - `05-btsp-security-deep-dive.ipynb` — per-primal posture, convergence arc, discovery
- `notebooks/NOTEBOOK_PATTERN.md` — pattern doc for other springs to replicate.
- `experiments/results/*.json` — 6 frozen validation data files for notebook reproducibility.
- `GraphNode.fallback: Option<String>` for graceful degradation (`"skip"`).
- `GraphMetadata.purpose: Option<String>` for composition intent (`"validation"`, `"foundation"`).
- `graphs/compositions/foundation_validation.toml` — 12-node NUCLEUS for sediment pipeline.
- `experiments/exp107_foundation_validation/` — foundation validation via IPC.
- `wateringHole/FOUNDATION_ABSORPTION_MAY06_2026.md` — downstream handoff.
- Structural checks: `fallback="skip"` requires `required=false`; validation-purpose
  graphs require provenance trio capabilities (`dag`, `ledger`, `attribution`).

### Changed
- `downstream_manifest.toml`: hotSpring `depends_on` now includes provenance trio
  (`rhizocrypt`, `loamspine`, `sweetgrass`) — was missing, reported by hotSpring V0.6.32 handoff.
- `NOTEBOOK_PATTERN.md`: corrected Matplotlib Agg guidance — do NOT set `matplotlib.use('Agg')`
  (breaks inline rendering in JupyterHub/nbconvert CI). Tracks PG-63 upstream conflict.
- `PRIMAL_GAPS.md`: absorbed 6 new gaps (PG-60–PG-65) from hotSpring handoff — rhizoCrypt
  silent timeout, barraCuda `stats.entropy`, toadStool timeout sensitivity, sporePrint rendering
  pipeline, Matplotlib Agg conflict, method string drift CI recommendation.
- PG-65 RESOLVED: `config/capability_registry.toml` (208 methods, per-domain ownership) +
  `tools/check_method_strings.sh` CI script validates all method strings in source against
  the registry. Zero drift at ship. Pattern available for other springs to absorb.
- Capability taxonomy: `"provenance"` removed from `ALL_CAPS` and TCP fallback table;
  preserved as routing alias to `"dag"`. 8 graph TOMLs standardized to `by_capability = "dag"`.
- `CompositionContext::discover()` as canonical entry point with escalation hierarchy.
- Module splits: `deploy/validation.rs` (structural checks), `coordination/probes.rs`.
- `PrimalDeployProfile.bind_flag` — per-primal bind address CLI flag knowledge (PG-55).
- `GraphMetadata.bind_policy` — composition-level bind intent (`"localhost"`, `"lan"`, `"any"`).
- 661 tests (613 passed + 48 ignored), 85 experiments (19 tracks), 74 deploy graphs (metrics at Phase 59 ship; rebaselined 2026-05-09: 664 package / 680 workspace lib+integration).

### Security (projectNUCLEUS Phase 2a handback — ALL RESOLVED)
- **PG-55 RESOLVED**: All 13 primals now default to `127.0.0.1`. Songbird, ToadStool,
  skunkBat, biomeOS, petalTongue shipped `--bind`; sweetGrass defaults bare `--port`
  to localhost. biomeOS nucleus forwards `--bind`.
- **PG-56 RESOLVED**: NestGate BTSP method-level auth gating. 10-method exempt whitelist.
- **PG-57 RESOLVED**: skunkBat multi-dimensional baseline (rate + volume + port diversity).
- **PG-58 RESOLVED**: Songbird `--bind` for HTTP, `--listen` for IPC (documented).
- **PG-59 RESOLVED**: sweetGrass `--http-address` and `--port` formats documented.
- **Positive**: All primals survived input fuzzing (7 malformed JSON-RPC each).
  No crashes, no hidden admin methods. Rust serde provides strong default resilience.
- Bind flag table in `docs/NUCLEUS_IPC_METHOD_MAP.md` — 13/13 OK.
- `tools/regenerate_checksums.sh` — automated BLAKE3 checksum generation.

