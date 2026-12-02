# PRIMAL GAPS — page 2 of 2

## Evolution Cycle Ownership Model

> **Note (Wave 49)**: Historical sections below preserve method counts and test
> numbers as they were at each Wave. Current state: 460 methods, 797+17 tests,
> 56 scenarios, 96 deploy graphs, 93 experiments. See summary at top of this file.

Every gap in the ecosystem belongs to exactly one layer of the evolution cycle.
When a gap is identified, it should be tagged with its owner layer. This prevents
ambiguity about who acts on what, and which gaps block downstream work.

### Sentinel-Stadial Model (May 11, 2026)

Primals are **sentinels** — the least composed, most climate-responsive entities
in the ecosystem. They feel shifts first and respond first. They are already in
their own **stadial cycle**, with primalSpring as their **external validation
gate**. This is analogous to how Cloudflare/Barrick are stadial gates for
downstream products.

```
L1 (Primals — sentinel-stadial)
  │ validated against
  ▼
L2 (primalSpring — stadial gate for primals)
  │ 445 registry, MethodGate enforcement, deploy graph coherence,
  │ UniBin certification, CompositionContext contracts
  │
  │ patterns flow downstream
  ▼
L3 (Springs — interstadial) → L4 (Products — interstadial) → L5 (Foundation)
```

The key distinction: **primals are ahead of the ecosystem**. They have shipped
their capabilities. primalSpring is the **pressure** that validates quality — any
primal not passing the gate creates upstream debt that blocks everything
downstream. The river delta and products are still interstadial, absorbing
primal capabilities into compositions and deployments.

### Layer 1: Upstream Primals — Sentinel-Stadial (13 core primals)

**Owner**: Individual primal teams (bearDog, songbird, toadStool, etc.)
**Scope**: Primal-internal code quality, capability correctness, IPC contracts
**Phase**: **Stadial** — capabilities shipped, responding to gate pressure
**Current**: **13/13 passing the primalSpring gate** on structural AND semantic
invariants (MethodGate, BTSP, Edition 2024, deny.toml, plasmidBin, content
transport parity). **Zero critical upstream gaps.** NestGate transport parity
resolved (Session 60, May 11). All downstream-surfaced debt resolved.
See "Downstream-Surfaced Primal Debt" section above for full audit findings.

**Stadial pressure on primals** (primalSpring as gate):
- 418-method canonical registry — drift is rejected
- MethodGate enforcement — **13/13 DONE**
- Deploy graph coherence — all primals must compose cleanly
- Guidestone certification — primals participate in spring gS levels
- Upstream crate extraction (stadial external) — wgsl-precision, proc-sysinfo
- Framework parity (stadial external) — Kokkos, LAMMPS, SciPy benchmarks

### Layer 2: primalSpring — The Stadial Gate

**Owner**: primalSpring team
**Scope**: Canonical capability registry (445 methods), deploy graph library,
composition validation, gap registry, `CompositionContext` API, two-tier
validation harness (Tier 1 Rust / Tier 2 Live IPC), guidestone certification,
atomic composition graphs, eukaryotic validation scenarios with shared helpers
**Role**: **Stadial gate for L1 primals.** The registry, MethodGate check,
graph coherence, and guidestone layers are the validation pressure that
primals must pass. Patterns validated here flow downstream to springs/products.
**Current**: 452 methods, 775 tests, zero local debt. All waves (1–40) complete:
- Wave 8: Compute trio composition — 9/9 DONE
- Wave 9: Domain contract sweep — 24 scenarios, 77 deploy graphs
- Wave 10: Phase 32 atomic model — all fragments v3.0.0
- Wave 11: Local debt resolution — CompositionContext migration, btsp.capabilities, 27 scenarios, 307/419 methods exercised (73%), Thread 10 seeded
- ~~PG-54~~ **DONE** (adaptive tick model shipped)
- ~~PG-63~~ **DONE** (Agg guidance already reconciled)

### Layer 3: River Delta — Interstadial (8 springs)

**Owner**: Individual spring teams
**Scope**: Domain science, spring-internal debt, barraCuda coupling, gS levels,
foundation seeding, plasmidBin release readiness
**Phase**: **Interstadial** — absorbing primal capabilities, pre-wiring compositions
**Current**: Post-interstadial targets all green (8/8 on 5 axes). Per-spring:

| Spring | Version | gS | Tier 4 | Open Gaps | LTEE | Next Target |
|--------|---------|:--:|:------:|-----------|------|-------------|
| wetSpring | V179 | **L5** | Done | 2 (PG-02,04 — deployment-only) | **Barrick SEALED** (7/7, USB to lithoSpore) | Tenaillon 2016, variant caller parity, L3 cross-tier |
| hotSpring | v0.7.0 | L6 | Done | Titan V FECS, K80 livepatch | **B2 DONE** + CAZyme FEL v0.7.0 | Node atomic, biomeGate LIVE, CAZyme lithoSpore handoff |
| neuralSpring | V159 | L5 | Done | Squirrel provider reg (upstream) | **B1 DONE** | NestGate weight persistence WIRED, Squirrel inference pipeline COMPLETE |
| airSpring | v0.10.0 | L4 | Done | ~~AG-005~~ **RESOLVED**. NestGate/Squirrel IPC wired | E3 queued | LTEE E3, gS L5+ |
| ludoSpring | V71 | L4 | Done | coralReef IPC (GAP-01) | **Tower atomic LIVE** (6/6) | MDA framework + BM-004/005 implemented. Foundation T9+T10 seeded |
| groundSpring | V141 | L4 | Done | coralReef IPC, PRNG Phase 2b | **B1-B4 DONE** | lithoSpore integration (B3+B4 INGESTED) |
| healthSpring | V64m | L5 | Done | ionic bridge (upstream) | B5 COMPLETE, Nest atomic COMPLETE | NestComposition facade, cell.toml deployed, Foundation T10 gap |

### Layer 4: Sovereignty Composition — Interstadial (projectNUCLEUS, gardens)

**Owner**: Product teams + primalSpring (schema ownership)
**Scope**: Membrane composition, content-aware routing, sovereignty parity,
calibrate-shadow-cutover protocol, darkforest alignment
**Phase**: **Interstadial** — shadow runs ACTIVE, sovereignty calibration underway

**primalSpring sovereignty track** (3 new scenarios):
- `membrane-composition` (Rust): structural validation of `graphs/membrane/tower_membrane.toml`
- `sovereignty-parity` (Both): routing config schema + live membrane boundary health
- `content-sovereignty` (Live): content pipeline through sovereign routing + SkunkBat audit

**primalSpring owns**:
- Canonical routing config schema: `config/routing_config_reference.toml`
- Membrane deploy graph: `graphs/membrane/tower_membrane.toml`
- 4-layer sovereignty validation (Layers 1-2 existing, Layers 3-4 new sovereignty track)

**Current** (projectNUCLEUS):
- Horizon 1: **COMPLETE** — external security, darkforest v0.2.1
- Horizon 2: **80%** — 2a done, 2b ready, 3a cell membrane live, 3b/3c upstream shipped, **H2-12 BearDog TLS shadow LIVE** (10ms vs 120ms tunnel), **DoT 10/10 FIXED**, tunnel baseline clarified
- Horizon 3: **20%** — H3-07/H3-08 unblocked, rest future
- Absorption targets: `composition.deploy(graph)`, Tier 4 rewiring, skunkBat in smaller compositions
- Forgejo as primary git host, membrane telemetry pipeline (`membrane_telemetry.sh`, `membrane_7day.toml`)

**Current** (lithoSpore/CATHEDRAL):
- **6/7 modules Tier 2 PASS** (51/51 checks). VM-validated via benchScale + agentReagents
  on fresh libvirt VM — different `hostname_hash` confirms geo-delocalized validation.
- ecoBin compliant: BLAKE3 `features = ["pure", "std"]`, zero C deps. `litho-core` library extracted (discovery, harness, stats).
- **14+ debt items resolved** across two CATHEDRAL sessions. Pillar 4 interstadial gate **EXCEEDED**.
- benchScale CLI now supports `--backend libvirt` (was hardcoded Docker). `russh` 0.58→0.60.
- agentReagents: new `lithoSpore-validation.yaml` template (Ubuntu 24.04, 2GB, musl-static).
- CATHEDRAL owns benchScale + agentReagents going forward.

**Upstream blockers (CATHEDRAL-exposed)**:

| ID | Blocker | Owner | Impact |
|----|---------|-------|--------|
| ~~UB-1~~ | ~~Songbird TURN client library~~ | songBird team | **SHIPPED** — Wave 205: `songbird-turn-client` crate, RFC 5766 TURN allocation + channel-bind + refresh. `primal.announce` wired. |
| ~~UB-2~~ | ~~BearDog FIDO2/CTAP2 support~~ | bearDog team | **SHIPPED** — Wave 103: `fido2.rs` handler, `beardog.fido2.discover`/`register`/`authenticate`. 126 methods, ctap2 feature gate. primalSpring `s_beardog_fido2` scenario validates. |
| ~~UB-3~~ | ~~genomeBin Tier 3 packaging for USB~~ | plasmidBin / primalSpring | **SHIPPED** — `stage_usb.sh` Tier 3 USB packaging implemented. |
| ~~UB-4~~ | ~~sporePrint pipeline wiring~~ | primalSpring / sporePrint | **SHIPPED** — `auto-refresh.yml` extended for `liveSpore.json` pipeline. |
| CC-2 | LTEE Guidestone handoff archived | primalSpring | File archived to `handoffs/archive/` — cross-reference added |

**Composition gaps (foundation-exposed, primal ownership)**:

| Priority | Gap | Owner | Status |
|----------|-----|-------|--------|
| ~~1~~ | ~~Sandbox `working_dir` passthrough~~ | toadStool | **RESOLVED** — S263 workload spec |
| ~~2~~ | ~~Env var expansion in workload TOMLs~~ | toadStool | **RESOLVED** — S263 documented as pre-resolved |
| ~~3~~ | ~~GPU API alignment (`submit_and_map`)~~ | barraCuda / coralReef | **RESOLVED** — coralReef: `precision_advice`, `adapter`, `dispatch_hints` fields. barraCuda Sprint 71: `TENSOR_WIRE_CONTRACT.md` documenting 3-hop sovereign dispatch. |
| ~~4~~ | ~~Data dependency declaration in TOML~~ | toadStool / nestGate | **RESOLVED** — S263 `DataDependency` field |
| ~~6~~ | ~~Hex string acceptance (loamSpine/rhizoCrypt)~~ | loamSpine / rhizoCrypt | **RESOLVED** — rhizoCrypt S69 `parse_hash32`, loamSpine `serde_content_hash` |
| ~~7~~ | ~~sweetGrass TCP without BTSP~~ | sweetGrass | **RESOLVED** — v0.7.36 rejects raw JSON-RPC on TCP when `FAMILY_ID` set |
| ~~8~~ | ~~Cross-gate dispatch via songBird~~ | songBird / biomeOS | **RESOLVED** — songbird Wave 211: `capability.call` handler with local UDS + remote mesh TCP forwarding. routing="local" hop prevention. |

### Layer 5: projectFOUNDATION (sporeGarden/projectFOUNDATION)

**Owner**: projectFOUNDATION team + contributing springs
**Scope**: Public data anchoring, provenance validation, thread coverage
**Current**: 10 domain threads, 100+ data sources. CI thread-index validation functional.
Validation reality: Threads 2, 6, 7 fully validated; Thread 1 WCM (10/25 hashed, FN-1 partial).
FN-1 (BLAKE3 backfill) **IN PROGRESS** — 10/25 sources hashed (NCBI, UniProt, KEGG; 15 need manual fetch). FN-5 (CI validation + Rust elevation) **RESOLVED** — Phase B complete: full Rust workspace with 5 crates (`foundation-cli`, `foundation-core`, `foundation-fetch`, `foundation-ipc`, `foundation-validate`). Native BLAKE3 hashing, UDS IPC client, validation pipeline with comparison engine. Springs seeding:
- airSpring: Thread 6 (ag) — 36/36 targets validated
- hotSpring: Thread 2 seeded
- neuralSpring: Threads 5+7 documented, ready for contribution
- groundSpring: Thread 7 (Anderson) index fixed
- ludoSpring: Threads 9+10 seeded with expressions + targets
- healthSpring: Thread 10 (provenance) gap documented

### Gap Flow — Sentinel Model

```
L1 (Primals — sentinels, stadial-first)
  │
  │ validated against ↓
  │
L2 (primalSpring — stadial gate)
  │ 445 registry, MethodGate, deploy graphs, UniBin cert
  │
  │ patterns flow downstream ↓
  │
L3 (Springs — interstadial, absorbing primal capabilities)
  │ domain science, IPC rewiring, foundation seeding
  │
  │ compositions flow downstream ↓
  │
L4 (Products — interstadial, pre-wiring sovereignty)
  │ shadow runs, deployment, external-facing artifacts
  │
  │ data anchoring ↓
  │
L5 (projectFOUNDATION — knowledge layer, thread coverage)
```

Gaps propagate **upward** (springs expose primal gaps → primalSpring gates them
→ primals resolve). Patterns propagate **downward** (primals ship capabilities
→ primalSpring validates → springs absorb → products deploy).

---

## Fossilized Waves (6-12, May 2026) — ALL DONE

Waves 6-12 and Interstadial Exit Criteria have been fossilized.
All items were completed during May 2026. See `fossilRecord/` for full detail.

| Wave | Topic | Status |
|------|-------|--------|
| 6 | Targeted GuideStone (LTEE) | DONE — architecture + queue seeding |
| 7 | Contract Testing (semantic gates) | DONE — 7/7 items, NestGate transport parity |
| 8 | Compute Trio Composition (Node atomic) | DONE — 9/9 items, trio E2E |
| 10 | Phase 32 Atomic Model + Temporal Review | DONE — AtomicType alignment |
| 11 | Local Debt + Compute Trio Depth | DONE — CompositionContext migration |
| 12 | Deep Debt Sweep (safety, idiom, discovery) | DONE — zero panics, modern Rust |
| — | Interstadial Exit Criteria | CLEARED — April 16, 2026 |
