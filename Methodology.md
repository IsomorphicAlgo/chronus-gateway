# Methodology — ChronusGateway-RS

A living record of **why** the project is built the way it is: major decisions, frameworks,
trade-offs, and the reasoning behind them. Append new entries as decisions are made; do not
silently rewrite history (mark superseded entries). Required reading + maintenance per the
contributor expectations in `README.md` (keep this file current when decisions change).

> **Status (2026-11-07): 1.0.0-rc.1.** Milestones **M1–M8**, the showcase track **S0–S4** and
> finalization **A** and **B.1–B.3** are complete. The 1.0 plan's Tranches 1–4 shipped as 0.3.0–0.6.0
> (**D-046**–**D-053**); Tranche 5 (evidence and release candidate) is **D-054**–**D-058**.
> Gates **CV-0** to **CV-5** are approved (CV-5, the HIL body-rate envelope, signed off by the
> owner on 2026-11-07).
> Open for 1.0.0: the fuzzing ledger reaching 24 h per target (`docs/FUZZING.md`), the 24 h soak on
> the release host (`docs/SOAK.md`), the owner's real-RF pass (`docs/RF_VALIDATION.md`), and a week
> of the rc on the public demo with no API change. Ephemerust **1.1** is published on crates.io and
> locked at 1.1.0.
> The tolerance register is now in the repository ([`docs/TRACEABILITY.md`](docs/TRACEABILITY.md),
> **D-057**). The planning documents that older entries cite (`BUILD_PLAN`, `TEST_PLAN`,
> `EXTENDED_COVALIDATION_PLAN`, `SHOWCASE_PLAN`, `PROJECT_FINALIZATION_PLAN`) are consolidated in
> the maintainer's local `PLANS.md` and are not part of this repository.

---

## Decision log

### D-001 — Language: Rust
**Decision:** Implement the gateway natively in Rust.
**Why:** The ground segment must process continuous high-rate downlinks under tight latency
without garbage-collection pauses (Java/Yamcs) or GIL contention (Python/cFS GS). Rust gives
memory safety + predictable, GC-free performance, matching the aerospace industry's move toward
memory-safe flight/ground software.
**Trade-off:** Compile-time strictness and no dynamic scripting; acceptable for a static,
high-assurance gateway.

### D-002 — Brand-new project (not an extension of Rusty_Server)
**Decision:** Start a clean repo rather than building onto Rusty_Server.
**Why:** Rusty_Server is a poll-cache-and-serve REST API for space-weather data; ChronusGateway
is a streaming, real-time ingestion + fan-out gateway. The reusable parts of Rusty_Server are
*patterns* (Tokio/Axum setup, config/error/logging layering, the Ephemerust path-dependency
integration), not its domain logic. A focused repo keeps the portfolio narrative clean.
**Credit:** Architectural inspiration from the owner's **Rusty_Server**.

### D-003 — Cargo workspace + centralized dependency versions
**Decision:** Use a Cargo workspace (`crates/*`) with `[workspace.dependencies]` and
`[workspace.package]`; first member is `crates/gateway` (binary + lib).
**Why:** Anticipates clean separation as the system grows (e.g. future `ccsds`/`validation`
crates) and keeps dependency versions and metadata defined once. Members opt in via
`field.workspace = true`.
**Trade-off:** Slightly more structure than a single crate up front; pays off as modules split.

### D-004 — Trait-based astrodynamics (Ephemerust now, nyx-space later)
**Decision:** The validation engine depends only on the `OrbitalPropagator` trait
(`crates/gateway/src/propagator.rs`), which returns a `TrackingState` (az/el/range/range-rate).
The default backend `EphemerustPropagator` wraps `ephemerust::look_angles`.
**Why:** Decouples the network/validation pipeline from any specific math library. Ephemerust
already provides exactly the primitives the co-validation engine needs — crucially
`range_rate_km_s` (line-of-sight velocity) for Doppler, plus azimuth/elevation/slant range for
look-angle checks. A clean seam lets a high-fidelity `nyx-space` backend drop in later without
touching ingestion, validation, or distribution code.
**Credit:** **Ephemerust** (owner's SGP4/astrodynamics crate, built atop the `sgp4` crate).
**Limits (measured, updated by D-041):** with Ephemerust **1.0** and the same TLE, look angles
agree with an independent IAU 2000 implementation (Skyfield) to **0.34 arcmin**, slant range to
**75 m** and range rate to **0.41 m/s** (≈ 0.6 Hz of Doppler at 437.5 MHz). Precession/nutation
are not a limit on this path (SGP4's TEME frame is already "of date"; TEME → ECEF by GMST is the
standard Vallado bridge); UT1 = UTC and no polar motion cost at most a few hundred metres — and
since D-043 the station can supply both, which brings the Skyfield residual down to **0.04″,
0.3 m and 0.7 mm/s**. The dominant error is now the **TLE itself** (~1 km at epoch, growing
~1–3 km/day in LEO), so the ±150 Hz Doppler bound is a statement about TLE freshness, not library
math (D-012, D-044). Precise orbit inputs no longer need a second library: the **OEM backend**
(D-045) is the second `OrbitalPropagator` implementation this seam was built for. A numerical
propagator such as `nyx-space` would only add value for orbit determination; note nyx-space is
AGPL-3.0, so it could only ever be an optional, separately licensed backend.
*History:* Ephemerust ≤ 0.7 carried an Earth-rotation sign error that biased range rate by up to
\|ω × r_station\| ≈ 0.31 km/s (≈ 450 Hz at 437.5 MHz). The demo was unaffected because the HIL
simulator derives its carrier from the same range rate, but real RF would have tripped bit 0 for
most of a pass.

### D-005 — Dependency source for Ephemerust: local path *(superseded by D-037)*
**Decision:** `ephemerust = { path = "../Ephemerust" }` (sibling checkout next to this repo).
**Why:** Tight local co-development; mirrors the proven approach used in Rusty_Server's
`EPHEMERUST_INTEGRATION_PLAN.md`. If third-party builds ever matter, switch to a pinned git `rev`
or a crates.io version (and update this entry).
**Reproducibility:** `0.x` crate — pin intentionally and bump deliberately on breaking minors.
**CI:** `.github/workflows/ci.yml` always clones **`IsomorphicAlgo/Ephemerust`** (not `github.repository_owner`) into a sibling directory so fork pull requests still resolve `../Ephemerust`; `actions/checkout@v5` tracks current GitHub runner guidance for the checkout action.

### D-006 — MSRV 1.89 (advisory), no forced toolchain pin yet *(edition + resolver updated by D-039)*
**Decision:** Set `rust-version = "1.89"` in `[workspace.package]`; GitHub CI uses the same
`dtolnay/rust-toolchain@stable` pin. Do **not** add a `rust-toolchain.toml` forcing a channel for now.
**Why:** **`nexosim` 1.x** (HIL / `chronus-hil-sim`) pulls **`smol_str` 0.3.6**, which declares
**rustc 1.89** as its minimum — building on 1.88 fails with Cargo’s MSRV check. Ephemerust remains
compatible at this floor. Forcing an exact channel that may not be installed would trigger surprise
downloads/build failures; add a pinned `rust-toolchain.toml` later if CI reproducibility demands it.

### D-007 — Async runtime: Tokio (multi-threaded)
**Decision:** Use Tokio (`features = ["full"]`) as the async runtime.
**Why:** It's the de-facto standard for high-throughput async networking in Rust and underpins
the planned UDP ingestion loop, broadcast channel fan-out, and Axum WebSocket distribution.
Propagators are `Send + Sync` so a single instance can be shared (`Arc`) across worker threads.

### D-008 — Linker: bundled `rust-lld` instead of MSVC `link.exe` (Windows)
**Decision:** `.cargo/config.toml` points the `x86_64-pc-windows-msvc` target at the toolchain's
bundled `rust-lld.exe` with `-C linker-flavor=lld-link`.
**Why:** On this dev machine the MSVC `link.exe` is blocked from writing freshly-linked
executables — build-script binaries (first hit: `num-traits`) fail deterministically with
`LNK1104` / "Access is denied", even with **Windows Defender stopped** and no process holding the
handle and the build dir writable. This is consistent with an EDR/application-control policy on
`link.exe` itself. `rust-lld` ships with the toolchain, isn't subject to that policy, and links
the identical artifacts; verified clean build + run.
**Alternatives:** A Defender/AV folder exclusion for the toolchain/target would also work but
requires admin. **Scope:** affects only the Windows MSVC target; non-Windows builds/CI unaffected.
**Brittleness:** the absolute path embeds `stable-x86_64-pc-windows-msvc`, which is stable across
`rustup update` (only changes if a specific toolchain version is pinned — see D-006). Update the
path if that changes.
**Amended in 1.0.0-rc.2:** the file is no longer committed. A committed absolute path to one
user's toolchain breaks every other Windows build, including the `x86_64-pc-windows-msvc` job in
`release.yml`, which would have failed at link time on the first tag. `.cargo/config.toml` is now
in `.gitignore` and stays on the owner's machine. On a machine with the same `link.exe`
restriction, create it locally:

```toml
[target.x86_64-pc-windows-msvc]
linker = "C:\\Users\\<you>\\.rustup\\toolchains\\stable-x86_64-pc-windows-msvc\\lib\\rustlib\\x86_64-pc-windows-msvc\\bin\\rust-lld.exe"
rustflags = ["-C", "linker-flavor=lld-link"]
```

Cargo reads it from the repository's `.cargo/` folder or from `%USERPROFILE%\.cargo\config.toml`.

### D-009 — Ingestion frame type and backpressure (Milestone 1)
**Decision:** `RawFrame.bytes` is an `Arc<[u8]>`; datagrams are fanned out on a **lossy**
`tokio::sync::broadcast` channel; the receive buffer is fixed at `max_datagram_size`; shutdown is
any `impl Future<Output=()>`.
**Why:**
- `Arc<[u8]>` makes the per-subscriber broadcast clone a refcount bump, not a payload copy, while
  avoiding a new `bytes` dependency (revisit `bytes::Bytes` at M2 if the parser benefits).
- A lossy broadcast satisfies the hard requirement that a slow consumer never stalls the socket:
  the oldest frames are dropped and laggards see `RecvError::Lagged`. Telemetry favors freshest
  data over guaranteed delivery of stale frames.
- A fixed buffer means no allocation is driven by attacker-controlled length (security rule 3).
  Oversized datagrams error on Windows (`WSAEMSGSIZE`, counted) and truncate on Unix; the loop
  stays in sync either way.
- A generic `Future` shutdown keeps the lib runtime-agnostic and trivially testable (oneshot in
  tests, `ctrl_c` in `main`) without mandating a particular cancellation crate in the library API.
**Update (M5–M6):** the binary uses `tokio_util::sync::CancellationToken` so Axum graceful shutdown
and the UDP ingest loop stop together; the `ingest::run` contract is still `impl Future<Output=()>`.
**Tested by:** `tests/ingest.rs` (order, shutdown, oversized, backpressure).

### D-010 — CCSDS parsing crate: `spacepackets` (resolves OD-A)
**Decision:** Use **`spacepackets` 0.17** (us-irs) for CCSDS Space Packet parsing, wrapped behind
the `ccsds` module so the rest of the gateway depends on our `TelemetryFrame`, not on the crate.
**Why:** It supports the full primary header plus secondary-header/PUS handling we will need for
real telemetry, is actively maintained, and parses with a clean `from_be_bytes` returning the
header and remaining slice. `space-packet` is Kani-verified but primary-header-only; an in-house
parser would duplicate well-tested work and own the correctness burden (against the project's security
posture). Keeping it behind the module boundary preserves the option to swap later.
**Frame representation:** `TelemetryFrame` retains the original `Arc<[u8]>` datagram and exposes
the packet data field via a zero-copy `payload()` borrow (no `bytes` crate needed — extends D-009).
**Validation:** length → decode → declared-vs-available → TM/TC; recoverable `CcsdsError` per case,
no panics or unbounded allocation on untrusted input.
**Tested by:** inline unit tests in `ccsds.rs` (golden bytes, round-trip, truncation, garbage, routing) plus a `proptest` case that random byte vectors never panic the parser (M6). The public `encode_synthetic_tm` helper is exercised by `chronus-hil-sim` (M7).

### D-011 — Station config + throttled tracking provider (Milestone 3)
**Decision:** A `StationConfig` (observer lat/lon/alt, nominal carrier frequency, `TleSource`,
recompute interval) with `validate()`/`resolve_tle_text()`; `EphemerustPropagator::from_station`;
and a `TrackingProvider` that wraps an `Arc<dyn OrbitalPropagator>` and **caches/throttles**
recomputation to the configured look-angle rate.
**Why:**
- Validation up front (range-checked lat/lon/altitude/frequency, non-empty TLE) turns bad config
  into clear errors rather than downstream `NaN`s — and keeps untrusted file input bounded.
- A throttle (default 10 ms ≈ 100 Hz) avoids redundant SGP4 propagation when many frames share a
  timestamp window; the cache is read under a short `Mutex` and the propagation runs **outside**
  the lock so concurrent clients never serialize on SGP4 work.
- `from_station` keeps TLE-source resolution (inline now, file load; CelesTrak deferred) in config,
  not in the network path.
**Determinism:** locked by a baseline regression test (range/az/el within tolerance of the
foundation smoke run) so propagation changes are caught.
**Tested by:** `config` unit tests (validation, file errors) and `propagator` tests (deterministic
state, counting-mock trait-swap + throttle).

### D-012 — Physics–Telemetry Co-Validation thresholds (Milestone 4; resolves OD-C)
**Decision:** Implement `validate::apply_physics_validation` with:
- **Doppler:** non-relativistic `f_expected = f_nominal − f_nominal × (v_m/s / c)` where
  `v_m/s = range_rate_km_s × 1000` (Ephemerust sign: positive = receding). Compare to optional
  `RfMetadata::measured_carrier_hz`; if `|measured − expected| > doppler_tolerance_hz`, set bit 0.
  Default tolerance **150 Hz** on `StationConfig` (`T-DOPPLER` in `TEST_PLAN.md`).
- **Elevation:** if `elevation_deg < minimum_elevation_deg`, set bit 1. Default threshold **0°**
  (strict: below mathematical horizon is anomalous). Negative thresholds allow a refraction mask.
- **Bit 2 (link budget, CV-1 / D-017):** optional `RfMetadata::measured_rx_power_dbm` (dBm) vs
  free-space \(P_{rx,\mathrm{pred}}\) from `StationConfig` synthetic `tx_power_dbm`, `tx_gain_dbi`,
  `rx_gain_dbi`, slant range, and carrier wavelength; if `|P_{rx,\mathrm{meas}} - P_{rx,\mathrm{pred}}| >`
  `link_budget_tolerance_db` (default **3 dB**, **T-RSSI**), set **`FLAG_LINK_BUDGET_ANOMALY`**
  (same value as legacy **`FLAG_RSSI_RESERVED`**). `None` measured power skips the check.
  **Charter:** bits 3–7 remain per **D-016** / `docs/EXTENDED_COVALIDATION_PLAN.md` (now in local `PLANS.md`).
- **`RfMetadata::measured_carrier_hz == None`:** Doppler check skipped (no bit 0); production SDR
  wiring comes with M5 or a side channel.
**Why OD-C is closed (re-justified by D-041):** propagation math now contributes ≈ 0.6 Hz at
437.5 MHz (Ephemerust 1.0 range rate within 0.41 m/s of an IAU 2000 reference, < 1 m/s of its own
d(range)/dt — **T-RANGERATE**). The ±150 Hz band is consumed first by **TLE age** — along-track
error turns into Doppler error near closest approach at roughly 25 Hz per km on a high LEO pass at
UHF, so the bound holds for TLEs up to a few days old — and then by ionosphere, receiver chain and
oscillator drift. *(The original justification cited Ephemerust's 0.25 km/s test tolerance; that
is ≈ 365 Hz at 437.5 MHz and was hiding a real ~0.31 km/s bias, see D-004 history.)*
**`TelemetryFrame`:** `raw` and `payload_len` are `pub(crate)` so `validate` unit tests can build
minimal frames without exposing internals on the public API.
**Tested by:** `validate` unit tests (Doppler, horizon, link budget / **T-RSSI**, combined flags,
NaN-safe skips, formula identity); see also **D-017**.

### D-013 — Web distribution stack + Open MCT JSON contract (Milestone 5; resolves OD-B)
**Decision:** Use **Axum** (`axum` 0.7 with `ws`) + `tower-http` tracing for HTTP and WebSocket.
Each downlink frame is one WebSocket **text** JSON object with `chronus_schema: "openmct.realtime.v1"`,
decoded TM fields (`apid`, `seq_count`, `physics_flags`, `received_at`, `source`), optional
look-angle / range fields when a propagator is configured, and `payload_base64` for the CCSDS
packet data field (adapter-friendly for Open MCT plugins or external bridges). Stub routes:
`GET /api/v1/chronus/openmct/dictionary`, `GET /api/v1/chronus/history` (empty list).
**Why:** Matches proven patterns from the owner's **Rusty_Server**; Axum integrates cleanly with
Tokio and the existing `broadcast::Sender<RawFrame>` fan-out. A versioned schema string keeps
clients forward-compatible.
**Metrics (M6):** `GatewayMetrics` + `GET /api/v1/chronus/metrics` (ingest snapshot + gateway counters
+ average processing latency).
**Tested by:** `tests/distribution.rs` (health, WebSocket JSON, second client after peer disconnect).

### D-014 — NeXosim HIL driver (Milestone 7; closes OD-D for single-spacecraft laptop scope)
**Decision:** Add workspace member **`chronus-hil-sim`** using **`nexosim` 1.x** (asynchronics): a
discrete-event `SpacecraftDemo` emits `TelemSample` (synthetic EPS / thermal / ADCS
scalars) on an `Output` port; a `ProtoUdpBridge` builds `UdpDownlinkBridge` with
`ProtoModel` so a `std::net::UdpSocket` lives in non-serialized `BridgeEnv` and sends `encode_synthetic_tm` datagrams (see `crates/gateway/src/ccsds.rs`) to the gateway UDP ingest. Binary `chronus-hil-sim` accepts `HOST:PORT` and frame count for manual
profiling against M6 metrics (`docs/HIL.md`).
**Why OD-D is closed at this scope:** one cooperating model + one I/O bridge matches the “single
simulated spacecraft on the laptop” gate; multi-node / rack-scale co-simulation is explicitly
out of scope until a future decision.
**Why NeXosim:** open-source DES aligned with the README portfolio narrative; MIT OR Apache-2.0
dual license fits the workspace `deny.toml` policy.
### D-015 — File-backed gateway configuration (Milestone 8)
**Decision:** Optional **TOML** file (`toml` 0.8) loaded at process start. Top-level tables `[ingest]`
and `[station]` are optional; omitted tables use the same defaults as pre-M8 binaries. When
`[station]` is present, exactly one of `tle_inline` (string) or `tle_file` (path) is required.
`ingest.bind_addr` and `ingest.http_bind` are parsed as `SocketAddr` strings. Discovery order:
`--config` / `-c` / `--config=` from argv, else `CHRONUS_GATEWAY_CONFIG`, else in-process defaults.
**Why:** Operations need bind addresses and station geometry without rebuilds; TOML is human-editable
and keeps the dependency surface small (serde already in-tree).
**Security:** `deny_unknown_fields` on the root document; bounded file read via `read_to_string` for
config only (TLE files remain subject to `max_datagram_size` on the UDP path, unchanged).
**Tested by:** `config::file` unit tests (parse, merge, ambiguous TLE, bad addr, missing file).

### D-016 — Extended co-validation charter (CV-0; `physics_flags`, `RfMetadata`, tolerances)
**Decision:** Freeze contracts for post-M4 co-validation work (**CV-1…CV-5** in
`docs/EXTENDED_COVALIDATION_PLAN.md`, now in local `PLANS.md`). This entry **supplements**
D-012; it does not change shipped Doppler/elevation behavior. **CV-1** implements bit 2; **CV-2** implements bit 3; **CV-4** implements bits 4–5; **CV-5** implements bit 6 per this charter.

**`physics_flags` (u8) — bit assignment**

| Bit | Mask | Semantics | Milestone |
|-----|------|-----------|-----------|
| 0 | `0x01` | Doppler anomaly (`FLAG_DOPPLER_ANOMALY`) | M4 (shipped) |
| 1 | `0x02` | Below minimum elevation (`FLAG_BELOW_HORIZON`) | M4 (shipped) |
| 2 | `0x04` | Link budget: measured received power vs **free-space** prediction; anomaly if \(\|P_{rx,\mathrm{meas}} - P_{rx,\mathrm{pred}}\| >\) **T-RSSI** | CV-1 (**shipped**) |
| 3 | `0x08` | Pointing: great-circle separation between measured and computed (az, el) \(>\) **T-POINT** | CV-2 (**shipped**) |
| 4 | `0x10` | EPS: decoded **abstract bus voltage (V)** vs toy linear map from Sun illumination + decoded TM (`FLAG_EPS_SUBSYSTEM_ANOMALY`) | CV-4 (**shipped**) |
| 5 | `0x20` | Thermal: decoded **panel °C** vs toy band from same illumination proxy (`FLAG_THERMAL_SUBSYSTEM_ANOMALY`) | CV-4 (**shipped**) |
| 6 | `0x40` | ADCS: HIL v1 \|`body_rate_deg_s`\| exceeds **T-BODYRATE** (`FLAG_ADCS_BODY_RATE_ANOMALY`) | CV-5 (**shipped**) |
| 7 | `0x80` | **Reserved** — do not assign without updating this table and `TEST_PLAN.md` | — |

If more than eight independent alarms are needed, add a **new** JSON field (e.g. `physics_flags_v2: u16`)
alongside the existing `physics_flags` for one release cycle; do **not** repurpose bits 6–7 silently.

**Measurement routing**

- **Ground / receiver chain** (SDR metadata, AGC-derived power if calibrated to a synthetic dBm
  contract, servo or encoder azimuth/elevation): optional fields on **`RfMetadata`** (sidecar to the
  UDP datagram path; same pattern as `measured_carrier_hz` today).
- **Spacecraft-reported** engineering scalars (battery temperature, array current, attitude
  quaternions for co-validation): decoded from the **CCSDS packet data field** using a **versioned
  synthetic layout** for HIL/tests — **`chronus.hil.tm.v1`** in the `hil_tm` module (**CV-3**, **D-020**); production spacecraft would need an
  explicitly documented mapping per mission — out of scope for the open generic gateway until
  declared.

**Explicitly out of scope for CV-1–CV-4 v1** (defer unless a future decision reopens)

- Ionospheric / tropospheric absorption, rain fade, multipath, polarization and pointing loss
  beyond the free-space + T-RSSI band.
- Full ECSS PUS / timecode (CUC/CDS) parsing for arbitrary missions.
- SPICE-grade ephemeris or body-fixed attitude from ops products; CV-4 uses **toy** sun geometry and
  synthetic TM only.
- Absolute calibration of real hardware RSSI to dBm (project stays on **synthetic** numeric contracts).

**Why:** Unblocks implementation without thrashing Open MCT JSON or the stable bitfield; keeps ITAR/EAR
posture (no real mission parameters) while matching the design paper’s roadmap in controlled slices.

### D-017 — Free-space link budget co-validation (CV-1)
**Decision:** Implement `validate::free_space_path_loss_db`, `validate::expected_rx_power_dbm`, and extend
`apply_physics_validation` with `Option<LinkBudgetStationParams>` (in `validate`) built from `StationConfig`
(`tx_power_dbm`, `tx_gain_dbi`, `rx_gain_dbi`, `link_budget_tolerance_db`; synthetic defaults). Set bit 2
when `RfMetadata::measured_rx_power_dbm` is `Some` and outside **T-RSSI** (see `TEST_PLAN.md`).
**Why:** Delivers the chartered CV-1 slice without atmosphere or cable models (v1); keeps the hot path
bounded and NaN-safe.
**Tested by:** `validate` link-budget unit tests and `config` validation for new station fields.

### D-018 — Antenna pointing residual co-validation (CV-2)
**Decision:** Extend `RfMetadata` with optional `measured_azimuth_deg` / `measured_elevation_deg`; add
`validate::angular_separation_deg` (ENU unit vectors, great-circle angle). `apply_physics_validation`
takes `pointing_tolerance_deg` (**T-POINT**, default **0.25°** from `StationConfig`); when both
measured angles are `Some` and finite, set bit 3 (`FLAG_POINTING_ANOMALY`) if separation **strictly exceeds**
the tolerance. Skip when either angle is missing, non-finite, or tolerance is not finite and positive.
**Why:** Encoder vs computed boresight check from the design roadmap without SPICE-grade attitude;
matches `TrackingState` azimuth (clockwise from north) / elevation (above horizon) convention.
**Tested by:** `validate` unit tests (`angular_separation_*`, pointing in/out of band, skip paths) and
`config` validation for `pointing_tolerance_deg`.

### D-019 — `cargo-deny` exceptions for transitive unmaintained advisories
**Decision:** List **RUSTSEC-2025-0141** (`bincode` 2.x) and **RUSTSEC-2024-0436** (`paste`) in
`deny.toml` `[advisories].ignore` with recorded reasons. Both are **unmaintained** (not vulnerability)
reports on transitive dependencies: **`nexosim`** → `bincode`, **`spacepackets`** 0.17 → `paste`.
**Why:** `cargo deny check` is a CI gate (M6); failing the build on advisories we cannot resolve without
forking or dropping HIL / CCSDS stacks would block all merges. Revisit when `nexosim` or `spacepackets`
publishes releases that remove these crates; remove ignores and re-run `cargo deny check`.

### D-020 — Synthetic HIL TM payload contract + decode (**CV-3** / `chronus.hil.tm.v1`)
**Decision:** Add `hil_tm` with fixed **24-byte** big-endian layout (magic **`CHI1`**, version byte,
zeroed reserved bytes, then `seq` + three `f32` demo scalars). `decode_hil_tm_v1` returns
`DecodedHilTmV1` or `HilTmV1DecodeError` with **no heap allocation** on the decode path.
`StationConfig` gains inclusive `hil_tm_v1_apid_min` / `hil_tm_v1_apid_max` (defaults **0x7B0…0x7BF**)
and `apid_allows_hil_tm_v1`. `chronus-hil-sim` emits this layout via `encode_hil_tm_v1_payload`.
**Why:** Fulfils CV-3 charter: bounded, versioned binary contract in the CCSDS data field so CV-4
subsystem checks do not reinterpret arbitrary bytes. APID band documents the synthetic lane vs
arbitrary TM.
**Tested by:** `hil_tm` unit tests (truncation, magic, version, reserved, round-trip) + `config`
validation + `chronus-hil-sim` integration decode on the ingest path.

### D-021 — Subsystem toy co-validation vs Sun proxy (**CV-4**) *(eclipse part amended by D-038)*
**Decision:** Extend `TrackingState` with `nadir_sun_illum_cos` ∈ \([0,1]\) ∪ \{NaN\}, computed in
`propagator` from SGP4 TEME position (via Ephemerust `propagate`) and the crate’s low-precision geocentric Sun direction
(`celestial::calculate_position` for `CelestialObject::Sun` — equator-of-date, **not** SPICE fidelity).
Toy nadir-fixed illumination: `max(0, −û_sat·û_sun)` with a **spherical WGS84 equatorial** ray–sphere test to zero the factor in Earth occultation. Expected HIL `eps_bus_voltage_v` and `thermal_panel_c` are linear in that factor using tunable `StationConfig` endpoints; **T-EPS** is enforced as ±10 % of the configured voltage span, **T-THERMAL** as ±10 K (`FLAG_EPS_SUBSYSTEM_ANOMALY`, `FLAG_THERMAL_SUBSYSTEM_ANOMALY`). WebSocket distribution decodes **chronus.hil.tm.v1** when the APID is in the HIL band and passes decoded values into `apply_physics_validation`. `chronus-hil-sim` recomputes the same factor and linear maps so synthetic passes stay self-consistent.
**Why:** Implements the CV-4 extension charter as a bounded, NaN-safe demo without flight hardware semantics.
**Tested by:** `propagator::nadir_sun_illumination_cos_is_deterministic`, `validate::hil_cv4_*`, `config::rejects_invalid_hil_cv4_tolerance`, existing HIL ingest tests.

### D-022 — HIL ADCS body-rate envelope (**CV-5**)
**Decision:** When **chronus.hil.tm.v1** is decoded on an allowed APID, compare \|`body_rate_deg_s`\| to a finite positive ceiling **`hil_body_rate_max_abs_deg_s`** on `StationConfig` (default **5 deg/s**, synthetic demo). Anomaly sets **`physics_flags` bit 6** (`FLAG_ADCS_BODY_RATE_ANOMALY`). Skip when the ceiling is non-finite or non-positive, or when the reported rate is non-finite — no propagator cross-check in v1 (not a gyro calibration claim).
**Why:** Uses the existing third HIL scalar for a minimal ADCS sanity flag without expanding the v1 payload; keeps the check independent of the Sun proxy (**CV-4**).
**Tested by:** `validate::hil_cv5_*`, `config::rejects_invalid_hil_cv4_tolerance` (includes invalid body-rate ceiling).

### D-023 — Operator user guide (`docs/USER_GUIDE.md`)
**Decision:** Maintain a **user-facing** guide separate from `README.md` (contributor/onboarding
focus) and from `BUILD_PLAN.md` / `TEST_PLAN.md` (stage-gate and QA contracts). The guide opens with
a **plain-language** introduction: UDP datagram as one telemetry frame, **CCSDS header as envelope**
vs **data field as letter**, split between **payload bytes**, optional **`RfMetadata`** (ground
measurements), and **orbit/station-derived physics**; **Starlink** only as a **public mental model**
for “dense proprietary TM,” explicitly **not** what Chronus decodes; **synthetic `chronus.hil.tm.v1`**
called out as a bounded demo. Subsequent sections are to track the same plan files so documentation
does not fork from tested behavior.
**Why:** Gives integrators and mission-style readers a single entry point without reading the crate
graph first; keeps ITAR/EAR posture clear (synthetic examples, public TLEs).
**Credit:** Guide tone and analogies authored for this repository (AI-assisted draft; owner review).

**Update (2026-06-05):** `docs/USER_GUIDE.md` expanded with **First run** (defaults, TOML, two-terminal
HIL smoke, health/metrics URLs) and **`physics_flags`** (bit table in operator language, `RfMetadata`
skip behavior, pointer to **T-\*** register).

### D-024 — Showcase & demo roadmap (`docs/SHOWCASE_PLAN.md`, `docs/Demo_Test.md`)
**Decision:** Track **demo/delivery** work (Docker/Compose spine, Open MCT or SPA dashboard, replay,
optional curated public fixtures) in **`docs/SHOWCASE_PLAN.md`** with **owner-gated** stages **S0–S4**
(same “do not chain milestones” discipline as `BUILD_PLAN` / `EXTENDED_COVALIDATION_PLAN`). Manual and
semi-automated acceptance lives in **`docs/Demo_Test.md`**. High-level checkboxes and counts hook into
**`TEST_PLAN.md`** under **Showcase tracks** — **not** mixed into M/CV automated test sections beyond
references.
**Why:** Separates **product correctness** (`cargo test`) from **showcase readiness** (reproducible
operator path, visuals, compliance evidence) without diluting physics gates.
**Compliance:** Synthetic-first demos; external fixtures only with provenance and owner sign-off per
**`AGENTS.md`**.

### D-025 — crates.io package vs showcase materials
**Decision:** Treat **crates.io** as shipping **library/binary source only** inside each member’s
**crate root** (`crates/gateway/`, `crates/chronus-hil-sim/`, **`crates/chronus-replay/`**). Showcase and booth assets (Compose,
Open MCT bridge, SPA, large fixtures) live at **workspace root** (e.g. `demo/`) or in a **separate
download** (GitHub Release zip or sibling repo) — never required inside the published tarball. All three
publishable crates set **`[package] exclude = ["demo", "showcase"]`** so those directory names are
dropped if mistakenly created under the crate folder.
**Why:** `cargo publish` only packages the crate directory; keeping demos out of `crates/*` avoids
bloat, accidental IP drift, and confusion for dependents who only need the gateway API/binary.
**Companion:** `docs/SHOWCASE_PLAN.md` (now in local `PLANS.md`) → *Crates.io vs showcase distribution*.

**Addendum (Showcase S1 — Docker):** [`demo/Dockerfile`](demo/Dockerfile) originally cloned
**IsomorphicAlgo/Ephemerust** at image build time to satisfy the D-005 sibling path. Since **D-037**
the image build resolves `ephemerust` from **crates.io** like every other dependency, pinned by the
committed `Cargo.lock` — the clone step and its `git` install are gone.

### D-026 — Showcase S2 demo dashboard (Vite + TypeScript)
**Decision:** Ship **Track B** first as [`demo/dashboard/`](demo/dashboard/) (Vite + TS) consuming the existing
`openmct.realtime.v1` WebSocket JSON. **Track A** (full NASA Open MCT wiring) stays a documented backlog under
[`demo/openmct/README.md`](demo/openmct/README.md).
**Why:** Gives a zero–Open-MCT-clone demo surface for portfolio and CI; keeps Node tooling isolated under `demo/`
per **D-025**. CI uses **Node 22 LTS** and runs `npm install && npm run build` to guard the bundle (Node **20** reached EOL **2026-04-30**; use a supported LTS for security fixes).

### D-027 — Showcase S3 UDP replay (`chronus-replay`)
**Decision:** Add workspace member **`chronus-replay`** — a small Tokio CLI that reads **synthetic** UDP payloads from a text fixture (**hex lines** or **JSONL** with `udp_hex`) and sends them to the gateway ingest socket, with **`--delay-ms`** pacing and **`--repeat`** for deterministic loops.
**Why:** Satisfies **SHOWCASE_PLAN** S3 “narrative polish” without capturing real RF: portfolio demos and screenshots can replay **the same bytes** every time. Keeps tooling in Rust next to `chronus-hil-sim`; fixtures live under **`demo/replay/`** (not inside publishable crate roots per **D-025**).
**Compliance:** Fixtures must be lab-generated only (`AGENTS.md`); no operational dumps.
**Dependencies:** **`clap`** (derive) added to `[workspace.dependencies]` for argv parsing.

### D-028 — Showcase S3 scripted HIL anomalies (`chronus-hil-sim`)
**Decision:** Extend **`chronus-hil-sim`** with optional **`HilScriptedAnomaly`** (kind + start frame + duration) applied inside [`SpacecraftDemo`](crates/chronus-hil-sim/src/lib.rs) before UDP send. CLI: **`--scripted-anomaly`** (`eps-voltage` \| `thermal` \| `body-rate`), **`--anomaly-after-frame`**, **`--anomaly-frame-count`**, plus **`--apid`**. Library entrypoint **`run_nexosim_udp_hil_with_script`**. Uses **`clap`** in the HIL binary (workspace dep).
**Why:** Delivers the SHOWCASE S3 “scripted fault” path using **only synthetic CV-4/CV-5** scalars already on the wire — no RF capture, no gateway fork — so operators get repeatable **`physics_flags`** bit **4–6** footage with one command.
**Limits:** Does not set Doppler / RSSI / pointing bits (**0–3**); those still require measured RF fields in [`RfMetadata`](crates/gateway/src/validate.rs) if we extend the ingest path later.

### D-029 — Secondary testing charter (mutation, feature matrix, Miri, Loom)
**Decision:** Charter **optional** depth checks in `TEST_PLAN.md` (now in local `PLANS.md`) under **Secondary testing plan**: [`cargo-mutants`](https://mutants.rs/), [`cargo-hack`](https://github.com/taiki-e/cargo-hack) when `[features]` exist, **`cargo miri`** on a scoped subset (library tests first), and **Loom** only if bespoke atomics/lock-free code appears. **`cargo test`** remains the **primary** stage-gate; secondary tools are **pre-release / periodic** until explicitly promoted to required CI.
**Why:** Strengthens confidence before crates.io and public discussion without inflating every PR’s latency or flaking on environment-specific Miri/mutants runs.
**CI:** Optional `workflow_dispatch` / scheduled jobs are listed in `TEST_PLAN.md`; promotion to required checks needs a new Methodology note.

### D-030 — Performance regression guard (Criterion baselines + optional bench workflow)
**Decision:** Document **local** Criterion **baseline save/compare** in `TEST_PLAN.md` (now in local `PLANS.md`) under **Performance regression guard (Criterion)**; keep PR CI at **`cargo bench --no-run`** (compile-only) per existing [`ci.yml`](.github/workflows/ci.yml). Add optional [`.github/workflows/bench.yml`](.github/workflows/bench.yml) on **`workflow_dispatch`** that runs **`cargo bench -p chronus-gateway`** and uploads the **HTML** report from **`target/criterion/report`** as an artifact.
**Why:** Gives the owner a repeatable **pre-release** comparison on a **reference machine** without turning noisy full benches into a merge blocker. Shared runners are unsuitable for strict regression thresholds.
**Credit:** **Criterion** ([user guide / book](https://bheisler.github.io/criterion.rs/book/criterion_rs.html)) — same crate as M6 benches.

### D-031 — Cross-target smoke (`x86_64-unknown-linux-gnu` publish shape)
**Decision:** Treat **`x86_64-unknown-linux-gnu`** on GitHub Actions **`ubuntu-latest`** as the **reference publish shape** for pre-crates.io verification. Document commands and pass criteria in `TEST_PLAN.md` (now in local `PLANS.md`) under **Cross-target smoke (Linux publish shape)**. The existing **`test`** job in [`.github/workflows/ci.yml`](.github/workflows/ci.yml) (`cargo test`, clippy, `cargo bench --no-run`, audit/deny, demo Compose + dashboard build) is the **canonical** recorded Linux build; optional local reproduction via **WSL2** uses the same triple without the Windows-only **`rust-lld`** linker override (**D-008**).
**Why:** Downstream consumers and crates.io CI overwhelmingly build on Linux; the owner’s MSVC **`link.exe`** policy is host-specific and must not be mistaken for publish requirements. One documented non-Windows target satisfies finalization plan **A.4** without adding a second mandatory workflow.
**Exit:** Green **`ci.yml`** `test` on `ubuntu-latest` before first publish; no extra artifact beyond CI run history.

### D-032 — Showcase S4 curated fixtures (ISS + AMSAT CCSDS tracks)
**Decision:** Add **`demo/fixtures/`** with two **owner-gated** tracks — **ISS** and **AMSAT** — each providing a **clean** CCSDS TM hex line plus a **robustness** companion (truncated, TC-on-TM-path, short, garbage) derived locally. Bytes follow **CCSDS 133.0-B** Space Packet layout (public standard + `spacepackets` educational cross-check); they are **not** operational ISS/AMSAT RF captures (ISS amateur APRS is AX.25; FUNcube uses custom FEC). Provenance, SHA-256, and compliance rows live in [`demo/fixtures/README.md`](demo/fixtures/README.md). Automated gate: [`crates/gateway/tests/s4_fixtures.rs`](crates/gateway/tests/s4_fixtures.rs); operator path: [`docs/DEMO.md`](docs/DEMO.md) Path E.
**Why:** Closes showcase **S4** with credible amateur-space **narrative** while staying inside AGENTS.md synthetic/open-standards posture; robustness pairs demo parser resilience without NeXosim.
**Credit:** CCSDS public Blue Books; [`spacepackets`](https://github.com/us-irs/spacepackets); [gr-satellites CCSDS README](https://github.com/daniestevez/gr-satellites) (GPL-3.0, pedagogical APID reference); AMSAT-UK CCSDS outreach pages.
**Gate S-4:** Owner approval **2026-06-19**.

### D-033 — Manual demo path maintenance (`DEMO.md` ↔ `Demo_Test.md`)
**Decision:** Record a **cross-walk table** in [`docs/Demo_Test.md`](docs/Demo_Test.md) mapping **`DEMO.md`** Paths **A–E** to showcase gates **S1–S4** and matching acceptance sections. Any change to demo commands, ports, or paths must update **both** files before a showcase or finalization gate closes.
**Why:** Satisfies finalization plan **A.5** — operators and gate reviewers use one runbook (`DEMO.md`) and one checklist (`Demo_Test.md`) that cannot drift.
**Exit:** Tranche **A** complete after **Gate S-4** and alignment table land.

### D-034 — README intro narrative (finalization Tranche B.1)
**Decision:** Lead [`README.md`](README.md) with plain-language **problem → three-step story** (fast CCSDS→JSON translator, Ephemerust “space map,” physics co-validation with Doppler and illumination-style checks). Move milestone/status density into a **Current status** table below the narrative. Align `chronus-gateway` `[package] description` in [`crates/gateway/Cargo.toml`](crates/gateway/Cargo.toml) with the one-line pitch for crates.io.
**Why:** GitHub and crates.io first impressions should explain *why* before *how*; technical accuracy (flags vs RF block, synthetic demo posture) preserved per `AGENTS.md`.
**Credit:** Narrative adapted from owner draft; Rusty_Server + Ephemerust attribution unchanged.

### D-035 — Acknowledgments audit (finalization Tranche B.2)
**Decision:** Restructure [`README.md`](README.md) § Acknowledgements into maintainer projects, first-class crates (with [crates.io](https://crates.io) links), Ephemerust-transitive deps, standards, dev/CI/demo tooling, and design-analysis-only crates. Expand [`Methodology.md`](Methodology.md) § Attribution to cover **every** workspace dependency (including **`nexosim`**, **`tokio-util`**, **`tracing-subscriber`**, **`tokio-tungstenite`**, **`tempfile`**) plus CCSDS/Open MCT and S4 pedagogical cites. Point [`crates/gateway/src/lib.rs`](crates/gateway/src/lib.rs) crate docs at README + Methodology. Fix broken `sgp4` markdown; correct NeXosim from “planned” to **M7 shipped**; Ephemerust GitHub URL casing.
**Why:** Satisfies **B.2** — no orphan dependency without documented rationale; crates.io-first links for publishable deps.
**Maintenance:** Re-run this cross-check when adding a workspace dependency or promoting a dev-tool to required CI.

### D-036 — Operator doc split (finalization Tranche B.3)
**Decision:** [`docs/USER_GUIDE.md`](docs/USER_GUIDE.md) is the **canonical operator surface** (install, first run, TOML, **`physics_flags`**). [`README.md`](README.md) carries the narrative and **one sentence** after **In short** pointing operators to the user guide; repeatable demo steps stay in [`docs/DEMO.md`](docs/DEMO.md) only. README **Current status** table labels USER_GUIDE as canonical — no duplicated first-run prose in README.
**Why:** Satisfies **B.3** — visitors get “why” on GitHub/crates.io first page, “how to run” in one maintained doc.
**Maintenance:** Change operator steps or alarm text in **USER_GUIDE** first; README links only.

### D-037 — Dependency source for Ephemerust: crates.io (supersedes D-005)
**Decision:** `ephemerust = "0.7"` from **crates.io** replaces the `path = "../Ephemerust"` sibling
checkout. CI (`ci.yml`, `bench.yml`) drops the "Checkout Ephemerust (upstream sibling)" steps —
`cargo` resolves the published crate like any other dependency.
**Why:** Ephemerust **0.6.0+** is published by the same maintainer, so the D-005 rationale (tight
local co-development before publication) no longer applies. A published pin simplifies CI, makes
third-party builds work with a plain `git clone && cargo test`, and is the honest showcase story —
the gateway consumes its maintainer's published crate. Local co-development remains possible at any
time with a temporary `[patch.crates-io]` entry.
**Reproducibility:** still a `0.x` crate: the `0.7` pin accepts compatible patches only (Cargo
treats 0.x minors as breaking); bump the minor deliberately and record it here.
*Superseded in part by D-041:* the pin is now `ephemerust = { version = "1", default-features = false }`.

### D-038 — CV-4 eclipse upgraded to conical umbra/penumbra (amends D-021)
**Decision:** `nadir_sun_illumination_cos` now uses **Ephemerust 0.7.0's `eclipse` module** —
`sun_vector_km` (geocentric Sun position with distance) + `shadow_state_from_vectors` (conical
apparent-disk-overlap test, Vallado §5.3) — instead of the in-house RA/Dec direction + ray–sphere
occultation toy, which is deleted. Mapping: **Sunlit** → full nadir-cosine factor, **Penumbra** →
factor × 0.5 (first-order partial solar disk; LEO crossings last seconds), **Umbra** → 0. The
nadir-fixed panel-cosine model and the D-021 linear voltage/thermal maps, tolerances, and flag bits
are unchanged.
**Why:** Upgrades the shadow check from proxy to physics with *less* gateway code, and keeps the
gateway and `chronus-hil-sim` self-consistent automatically — the HIL simulator calls the same
gateway function, so both sides of CV-4 moved together.
**Tested by:** existing `propagator::nadir_sun_illumination_cos_is_deterministic` and
`validate::hil_cv4_*` suites (no tolerance changes needed); Ephemerust's own eclipse unit,
integration, and doctest coverage backs the geometry.

### D-039 — Rust edition 2024 + MSRV-aware resolver + dependency currency pass
**Decision:** Migrate the workspace from **edition 2021** to **edition 2024** (matching
Ephemerust) and switch `[workspace] resolver` from `"2"` to `"3"` (MSRV-aware — Cargo selects
dependency versions compatible with `rust-version`). **MSRV stays 1.89** (D-006 rationale
unchanged; already above Ephemerust's 1.88 floor and edition 2024's 1.85 minimum), so the CI
toolchain pins, the Dockerfile base image, and consumer expectations are untouched. In the same
pass, bring dependencies to current majors: **axum 0.8** (`ws::Message::Text` now carries
`Utf8Bytes`), **tower 0.5**, **tower-http 0.7**, **base64 0.23**, **thiserror 2**, **toml 1**,
**spacepackets 0.18**, and dev-deps **criterion 0.8** (`std::hint::black_box` replaces the
deprecated re-export) and **tokio-tungstenite 0.30**, plus a full `cargo update` lockfile refresh.
**Why:** Keeps the gateway on the same edition as its astrodynamics backend and on maintained
dependency lines ahead of first publish; edition 2024's let-chains replaced four nested-`if`
pyramids in `validate`/`config` with flat `if let … && …` chains (clippy `collapsible_if` fixes),
and resolver v3 makes the declared MSRV an enforced contract instead of a hope.
**Migration evidence:** `cargo fix --edition` produced **zero** source changes (code was already
edition-2024 clean); rustfmt style edition 2024 applied. Verified green on stable (1.97.1):
`cargo test --workspace`, `cargo clippy --all-targets -- -D warnings`, `cargo bench --no-run`;
MSRV floor proven with `cargo +1.89 check --workspace --all-targets` on the real 1.89 toolchain.

### D-040 — Tranche R mission-readiness review: findings + accepted exceptions
**Decision:** Tranche R (Rust-strengths audit, `PROJECT_FINALIZATION_PLAN.md`) executed 2026-07-29.
Deliverable: [`docs/RUST_MISSION_READY.md`](docs/RUST_MISSION_READY.md) — the strength → code map
plus findings **F-1…F-5** (all hardening/observability polish, no design flaws; fixes scheduled
into Tranche C). Measured facts recorded here so later claims stay honest:
**zero `unsafe`** in all three crates; hot-path panic surface limited to two invariant-backed
sites (F-1 mutex-poison `expect`, F-5 constructor-guaranteed slice index); the single `Mutex`
(`TrackingProvider` throttle cache) holds only `Copy` reads/writes and computes SGP4 outside the
lock — **accepted** as a justified lock pending F-1 poison-tolerance; Criterion baseline
`chronus-0.1.x-2026-07-29` saved (`parse_telemetry` ≈ 17 ns, `apply_physics_validation` ≈ 15 ns).
**Why:** The review gate exists to convert "Rust is mission-ready" from marketing into an
auditable inventory with dispositions — same honesty bar as the tolerance register.
**Gate:** Approved 2026-07-29 — owner directed Tranche C execution; all five dispositions landed
in **0.1.2** (plan **C.0**), including `#![forbid(unsafe_code)]` on every crate root and the
scoped `clippy::unwrap_used` lint on the gateway library.

---

### D-041 — Ephemerust 1.0 adoption + Doppler / range-rate tolerances re-justified (amends D-004, D-012, D-037)
**Decision:** Depend on `ephemerust = { version = "1", default-features = false }` and ship the
workspace as **0.2.0**. Re-justify **T-DOPPLER** (±150 Hz, unchanged) and tighten
**T-RANGERATE** from 0.25 km/s to **1 m/s**, now enforced in this repo by
`propagator::tests::range_rate_matches_numerical_derivative_of_range`.
**Why:** A precision review (2026-10-11) compared Ephemerust 0.7 look angles against Skyfield for
the same TLE: pointing and range were excellent (≤ 0.5 arcmin, ≤ 70 m) but range rate was off by
up to 312 m/s at 48° N — up to ~456 Hz at 437.5 MHz, three times the Doppler band. Root cause was
in Ephemerust (Earth-rotation transport term added instead of subtracted, plus an observer
velocity subtracted for a station that is stationary in ECEF). Ephemerust 1.0 fixes it, adds a
committed Skyfield reference test (worst case 0.34′ / 75 m / 0.41 m/s) and a 1 m/s
finite-difference test, and makes `AstroError` and its result types `#[non_exhaustive]` (the
gateway's `diagnose` already matches with a wildcard). `default-features = false` drops
Ephemerust's CLI dependencies from the gateway build.
**Consequences:** no gateway code changes were needed; the sandbox and HIL demo are unchanged
(self-consistent before and after). With real RF, T-DOPPLER is now governed by TLE freshness;
the stale-TLE diagnostic was tightened to match: `CG-301` now warns (was *info* at 14 days) once
a TLE is more than **3 days** old (`diagnose::TLE_DOPPLER_DAYS`), naming the Doppler and pointing
checks as the ones at risk; `CG-302` still marks > 30 days as unusable for every check.
**Tested by:** full workspace suite against Ephemerust 1.0, plus the new T-RANGERATE test (fails
on Ephemerust 0.7, passes on 1.0).

### D-042 — Refraction in the pointing check (CV-2 / T-POINT)
**Decision:** The station model applies Ephemerust 1.1's standard-atmosphere refraction
(Sæmundsson; `refraction_pressure_hpa` default 1010, `refraction_temperature_c` default 10) to the
computed elevation, and the pointing check compares the measured antenna direction with this
**apparent** elevation (`TrackingState::apparent_elevation_deg`, `pointing_elevation_deg()`).
On by default (`station.refraction = true`). The horizon check (bit 1) stays **geometric**.
**Why:** An antenna tracking a signal points at the refracted direction: ~0.48° above geometric
at the horizon, ~0.39° at 1°, ~0.09° at 10°. Below ~4° elevation that exceeds the 0.25° T-POINT
tolerance, so a correctly pointed antenna would be flagged on every rise and set. Radio
refraction at UHF is somewhat larger than optical in humid air; the optical model is the
conservative standard and the pressure/temperature inputs scale it.
**Consequences:** `TrackingState` gains `apparent_elevation_deg` and becomes `#[non_exhaustive]`
with a constructor and `with_*` builders, so custom backends are future-proof. The Open MCT JSON
gains an additive `apparent_elevation_deg` field. The demo sandbox now simulates the antenna
tracking the apparent direction.
**Tested by:** `validate::pointing_uses_apparent_elevation_when_refraction_is_modelled`,
`StationModel` doctest, config round-trip tests.

### D-043 — Earth orientation parameters (UT1−UTC, polar motion)
**Decision:** `StationConfig` takes optional `ut1_minus_utc_s`, `polar_motion_x_arcsec` and
`polar_motion_y_arcsec` (IERS Bulletin A; default 0). Both backends rotate to the Earth-fixed
frame through Ephemerust 1.1's `frames` module with these values
(`Propagator::look_angles_with_eop`, `inertial_to_itrf`).
**Why:** UT1−UTC is up to ±0.9 s of Earth rotation (~0.4 km at the equator) and polar motion ~15 m;
small next to TLE error but first-order for an operator ephemeris (D-045), where the orbit
itself is good to metres. With Skyfield's own UT1 supplied, Ephemerust's look angles agree with
Skyfield to 0.04″ / 0.3 m / 0.7 mm/s (was 0.34′ / 75 m / 0.41 m/s).
**Guard rails:** values are validated as physically plausible (|UT1−UTC| ≤ 1 s, |x|,|y| ≤ 1″) so
milliseconds or milliarcseconds entered by mistake are caught with an explanation (`CG-119`).
Daily values are entered by hand for now; automatic Bulletin A ingestion is a 1.0-plan item.

### D-044 — TLE-age-aware Doppler tolerance (T-DOPPLER)
**Decision:** Opt-in (`doppler_tle_age_margin`, default off). The TLE backend estimates the
along-track error δs = `tle_error_km_at_epoch` + `tle_error_growth_km_per_day` × |age| (defaults
1 km and 2 km/day), converts it to a timing error δt = δs/|v|, and reports
`range_rate_uncertainty_km_s` = |ρ̈|·δt, with ρ̈ from a ±1 s central difference of range rate. The
Doppler check widens its band to `doppler_tolerance_hz + f₀·δρ̇/c`
(`validate::effective_doppler_tolerance_hz`); the band used is published per frame as
`doppler_tolerance_hz`.
**Why:** A fixed ±150 Hz either false-alarms on healthy passes from a few-days-old TLE (near
closest approach on a high LEO pass each km of along-track error is ~25 Hz at UHF) or, if widened
globally, loses sensitivity everywhere. Scaling by |ρ̈| widens the band only where the geometry
makes Doppler sensitive to timing, so a 2 kHz spoof is still caught.
**Validation:** `propagator::tle_age_uncertainty_matches_an_along_track_shift` shifts the ISS by
5 km along track over a day of passes from Everett and checks the predicted range-rate change
against the actual one to within 10 %. Cross-track and radial TLE errors are not modelled (they
are smaller and largely do not project onto range rate).
**Default off** because it changes alarm behaviour; recommended for any deployment fed with real
measured carrier frequencies.

### D-045 — CCSDS OEM ephemeris backend (second `OrbitalPropagator`)
**Decision:** New `oem` module: a CCSDS 502.0-B-3 **KVN** OEM parser (multiple segments,
`USEABLE_START/STOP_TIME`, covariance blocks skipped, optional accelerations), Lagrange
interpolation of degree `INTERPOLATION_DEGREE` (default 7) over the nearest states, frames
GCRF/ICRF, EME2000/J2000, TEME and ITRF*, time systems UTC/TAI/TT/GPS, and `OemPropagator`
implementing `OrbitalPropagator`. `station.oem_file` selects it (exclusive with the TLE keys);
`propagator::propagator_from_station` picks the backend. No extrapolation outside coverage.
**Why:** Operators exchange precise ephemerides as OEMs (orbit determination, on-board GPS). This
is the operator-data path the D-004 seam was designed for, and it needs no new dependency:
Ephemerust 1.1 provides the IAU 2006/2000B frame chain (validated against ERFA to 7 cm).
**Validation:** `tests/oem_backend.rs` — one ISS ephemeris written in all four frames and four
time systems (one with day-of-year epochs) reproduces astropy/ERFA ITRS states *between* samples
to ≤ 5.5 cm / 0.07 mm/s (1 mm for ITRF, interpolation only; the 5 cm is UT1−UTC drift over the 3 h
that astropy interpolates and the gateway holds constant), and tracks the same orbit as the TLE
backend (14 m, 0.02 m/s apart: WGS72 vs WGS84 SGP4 constants).
**Diagnostics:** `CG-127` (file unreadable), `CG-320` (format), `CG-321` (unsupported frame /
centre / time system), `CG-322` (outside coverage; also checked at startup).
**Not yet:** XML OEM, CCSDS OPM/OMM, covariance use (e.g. feeding D-044 from covariance), and
`TOD`/`MOD`/`TDR` frames.

### D-046 — API freeze preparation (Tranche 1 of the 1.0 plan; 0.3.0)
**Decision:** Fix the shape of the public API before it is frozen at 1.0, so that 1.x can add
fields, variants, checks and backends without breaking callers:

1. **`#[non_exhaustive]` on everything that will grow.** Errors and enums: `ConfigError`,
   `ConfigLoadError`, `CcsdsError`, `HilTmV1DecodeError`, `OemError`, `TrackingError`, `Severity`,
   `EphemerisSource`, and (so TOD/MOD frames and further time scales are 1.x minors) `OemFrame`,
   `OemTimeSystem`, `Listener`, `OverallStatus`. Structs: `RfMetadata` (now built with
   `RfMetadata::new()` + `with_*`), `OpenMctRealtimeMessageV1`, `GatewayMetricsSnapshot`,
   `IngestSnapshot`, `SharedGateway`, `ValidationContext`, `StationConfig` and its four groups.
2. **`ValidationContext` replaces the ten positional arguments of `apply_physics_validation`.**
   Station-level tunables are built once (`ValidationContext::from_station`, held by
   `SharedGateway`); the call is now `apply_physics_validation(&ctx, &mut frame, &state, rf)`. A new
   check adds a context field and a branch, not a signature change. HIL payload decoding moved
   inside the validator, driven by the context's APID range.
3. **Typed error at the propagator seam.** `OrbitalPropagator::tracking_state` and every backend
   constructor return `TrackingError { Config, Oem, Astro, Backend }` instead of `anyhow::Error`;
   `explain_tracking_error` matches on it. `anyhow` no longer appears in the gateway library's
   public API (the binary still uses it).
4. **`StationConfig` is grouped:** `site` (location, nominal carrier), `tracking` (ephemeris source,
   Earth orientation, refraction, TLE-age model), `tolerances` (check thresholds, link-budget
   model), `hil` (synthetic demo models). `EphemerisSource { TleInline, TleFile, OemFile }` replaces
   `TleSource` + `oem_file`, so "TLE and OEM at once" is unrepresentable. **The TOML `[station]`
   table is unchanged and stays flat**: the file format is the operator-facing contract and is not
   forced to mirror the in-memory grouping (`config::file` maps one onto the other).
5. **The `hil` cargo feature (off by default)** gates the toy EPS / thermal / body-rate checks
   (bits 4–6), `HilSubsystemCvParams`, the nadir-array Sun-illumination model
   (`nadir_sun_illumination_cos*`) and its per-frame cost. Without it `TrackingState::
   nadir_sun_illum_cos` is `NaN` and bits 4–6 are never set. The bit assignments, the
   `FLAG_*` constants, the `chronus.hil.tm.v1` decoder and `HilConfig` (so config files stay
   portable) are **not** gated. `chronus-hil-sim` and `chronus-demo-server` enable the feature;
   the demo Docker image builds the gateway with it. The `hil` API is outside the 1.x promise.
6. **`#![warn(missing_docs)]`** on the gateway library (clean; `clippy -D warnings` makes it a
   gate) and a **`cargo-semver-checks` CI job** comparing against the latest `v*` tag (the 0.2.0
   release commit until the first tag exists).

**Why:** A 1.0 promise is only credible if the types that will obviously change are already
shielded. Each item removes a specific way a routine 1.x addition would have been a breaking change
(a new error variant, a new RF field, an eleventh check argument, a new ephemeris source, a new
metrics counter), and the `hil` split keeps lab models out of what production users must depend on.
**Validation:** `cargo semver-checks` against the 0.2.0 release commit: with `--release-type
patch` it reports 5 major-change failures (the intended breaks), and with the 0.3.0 minor bump
the 0.x policy requires none; so the gate trips on an unintended break in a patch release and
passes on this deliberate one. Tests run in both configurations (`cargo test`, 253 tests;
`cargo test -p chronus-gateway`, 216 tests); one test asserts bits 4–6 stay quiet without `hil`.
**Frozen surface at 1.0 (candidate list, Tranche 5 confirms):** the `ccsds`, `config`, `diagnose`,
`hil_tm`, `http`, `ingest`, `metrics`, `oem`, `propagator`, `state` and `validate` modules as
shipped in 0.3.0, minus anything gated by `hil`. About 105 public items, of which 25 are
`#[non_exhaustive]` types (counted in `crates/gateway/src`). Re-exports at the crate root mirror
them.
**Deliberately still open (decide before 1.0):** plain-literal structs whose fields are part of the
contract today, `IngestConfig`, `RawFrame`, `TelemetryFrame`, `LinkBudgetStationParams`,
`StationModel`, `TleErrorModel`, `OemSegment`, `DecodedHilTmV1`, `Diagnosis`, `HealthReport`,
`HealthInputs`, `IngestStats` and `GatewayMetrics` (atomic counters). Each is either genuinely
complete, or should get `#[non_exhaustive]` plus a constructor in 0.4–0.6, since every field added
later is a breaking change for anyone who builds them with a literal.

### D-047 — Live receiver data and spacecraft time (Tranche 2 of the 1.0 plan; 0.4.0)
**Decision:** Make the three receiver-dependent checks (bit 0 Doppler, bit 2 link budget, bit 3
pointing) work in the shipped binary, and let physics run at the spacecraft's own time:

1. **`chronus.rf.v1`, a second-socket side channel, not a wrapper header.** One JSON object per UDP
   datagram carrying optional `carrier_hz`, `rx_power_dbm`, `az_deg`/`el_deg` and an optional
   timestamp `t`. A sidecar is a few lines in any language (a GNU Radio flowgraph, an SDR script, a
   rotator controller), the CCSDS packet stays untouched (so the wire contract that real downlinks
   and recordings already satisfy does not change), and unknown fields are ignored so v1 grows
   additively. Rejected: a header ahead of the Space Packet (breaks every existing sender and
   recording) and CBOR (smaller, but unreadable in a terminal and no gain at these rates).
2. **Correlation by time, nearest within a window (`rf.window_ms`, default 250 ms).** Samples go in
   a bounded in-memory store (`rf.capacity`, oldest evicted); a frame takes the sample nearest its
   *receive* time. Lookups are read-only, because every WebSocket client processes the frame itself
   (the per-client processing model is unchanged), so consuming a sample would give different
   clients different answers. Samples with no `t` are stamped on arrival, which removes the
   cross-host clock problem for the common case. A frame with no sample in range runs without the
   RF checks and is counted, never failed. Opt-in: no `rf.bind_addr` opens no socket and the store
   never matches or counts.
3. **Spacecraft time: CDS and CUC, implicit P-field, 6 bytes.** When `time.format` is set and the
   packet has a secondary header, the data field starts with the time code. Physics is evaluated at
   the **onboard time**; the receive time is the fallback. CUC is TAI-based, so
   `cuc_tai_minus_utc_s` (37) is subtracted as one constant: adequate for current data and
   documented as unsuitable for historical epochs. The time field is excluded from
   `TelemetryFrame::user_data()` so payload interpreters (the HIL decoder) still see their own
   bytes; `payload()` and the JSON `payload_base64` keep the whole data field, as before.
4. **`physics_flags_v2`, per D-016.** Bit 0 = time-tag skew (|onboard − receive| > `time.max_skew_s`,
   default 5 s), bit 1 = time code invalid (secondary header present but undecodable). Both fall
   back to receive time. Time findings go in the new field rather than bit 7 because bit 7 stays
   reserved and the time family will grow. The field is additive in the Open MCT message with
   `onboard_time`, `physics_time` and `rf_matched`; frames with either flag set count as anomalies.
5. **Lab mode is `max_skew_s = 0`.** A recording or a simulation is not "now": with the skew check
   off, the onboard time is trusted, so a stream is validated at its own mission time. This also
   settles an inconsistency in the HIL demo, which previously compared a 2020 simulation with a
   wall-clock-now propagation. Live deployments keep a positive skew limit, because a drifted or
   reset spacecraft clock otherwise shifts every Doppler and pointing prediction silently.
6. **Reference adapters, no radio required:** `chronus-replay` sends per-line `rf` objects (and can
   encode described packets with a time field) and `chronus-hil-sim` runs a simulated receiver that
   reports exactly what the gateway's own model predicts, with scripted Doppler, link-budget and
   pointing faults. `RfSampleV1::nominal_for` is that "perfect receiver" as library code, shared by
   the simulator and the tests. Receiver-fault runs are paced (20 ms/frame) because matching is by
   time.
7. **Config placement keeps the frozen API frozen.** `RfConfig` and `TimeConfig` are new
   `#[non_exhaustive]` fields on `StationConfig`, and the TOML gets optional top-level `[rf]` and
   `[time]` tables mapped onto them, so `IngestConfig` and `load_*` signatures are unchanged.
   Health: `CG-511` (no/unmatched samples), `CG-512` (invalid datagrams), `CG-129` (bad setting).

**Why:** Tranche 1 froze the shapes; the biggest remaining functional gap was that three of the
seven checks existed only for embedders. A deployment can now point a receiver at the gateway and
get Doppler, link-budget and pointing alarms without writing Rust, and recorded data can be
validated at the time it was recorded.
**Validation:** `cargo semver-checks` against the Tranche 1 head (0.3.0) reports no breaking
change: the release is purely additive. `crates/gateway/tests/live_rf_e2e.rs` starts the real
`chronus-gateway` binary, feeds it over UDP sockets, and asserts the exact `physics_flags` for
nominal data, each RF fault alone, all three together (`0x0D`), no sample, below horizon, and (with
`hil`) each subsystem fault and **all seven bits at once (`0x7F`)**; it also covers CDS and CUC,
skew, invalid time codes and the `rf` counters. `crates/chronus-hil-sim/tests/hil_rf_pipeline.rs`
drives the same through the NeXosim sim. Both are repeated runs without flakes. A manual run of
`chronus-replay` with `demo/replay/fixtures/rf_lab.jsonl` against the binary produced
`0x00 0x00 0x01 0x04 0x08 0x0d 0x00`. Tests: 316 workspace (262 without `hil`).
**Known limits:** no real receiver yet (that is the planned closing step of the 1.0 plan);
free-space synthetic link model; transmitted P-fields and other epochs are not decoded; the RF port
is unauthenticated (Tranche 4); a stream sent faster than a few milliseconds per frame cannot be
paired with its samples by time alone, which is why senders pace and put the sample first.
**Still open from D-046:** `TelemetryFrame` gained fields (its fields are crate-private to construct
but public to read) and the decision to mark it `#[non_exhaustive]` stands for 0.5-0.6.

### D-048 — CCSDS TM Transfer Frames and the single processing pipeline (Tranche 3; 0.5.0)
**Decision:** Accept real downlink framing, and process every packet exactly once:

1. **TM Transfer Frames (CCSDS 132.0-B-3) behind `[framing] mode = "tm_frames"`.** New `frames`
   module: primary header, secondary header and OCF (skipped, not interpreted), CRC-16 FECF
   (CCITT, `0x1021`, preset `0xFFFF`), master and per-virtual-channel frame counters, and packet
   extraction across frame boundaries driven by the First Header Pointer. Idle frames (`0x7FE`) and
   idle packets (APID `0x7FF`) are dropped. The coding-layer pieces a CADU stream needs are also
   there (CCSDS 131.0-B-4): the `1ACFFC1D` sync marker, searched as a byte stream so frames may be
   split across datagrams and junk is skipped, and the pseudo-randomizer
   `h(x)=x⁸+x⁷+x⁵+x³+1`. FEC decoding (RS, convolutional, LDPC) is **out of scope**: SDR decoders
   such as gr-satellites already emit decoded frames, and putting a soft-decision decoder in a
   network gateway would add a lot of code for no operator benefit. The settings are the link's
   managed parameters (`frame_length`, `asm`, `derandomize`, `fecf`, `spacecraft_id`,
   `virtual_channels`), validated at startup (`CG-134`, plus the `CG-136` warning when frames
   cannot fit a datagram).
2. **Reassembly is conservative.** A VC frame-counter gap, a pointer past the data field, or a
   pointer that disagrees with the packet lengths already in hand all drop the **partial** packet
   (counted as `packets_dropped`) and re-sync on the next pointer. A packet whose header version
   is not `000` means the stream is not on a packet boundary, and gets the same treatment. Memory
   per VC is bounded by one maximum packet (64 KiB) plus one frame; in ASM mode the stream buffer
   is bounded by one frame plus one datagram. After a CRC failure the marker search resumes one byte
   past the failed marker rather than past the frame, so a frame that was cut short cannot swallow
   the next good one.
3. **One pipeline task instead of per-client processing.** Before, each WebSocket client parsed
   and validated every datagram itself. Reassembly is stateful and history must record each
   message once, so neither fits that model. The new `pipeline` task subscribes to the ingest
   broadcast, deframes (in TM mode), runs parse → spacecraft time → receiver data → physics → JSON
   once per packet, records the result in history, and publishes it on `telemetry_tx`. WebSocket
   clients now only relay. Side effects: physics runs once per packet instead of once per client,
   telemetry is processed even with no dashboard connected, and `telemetry_frames_emitted`, the
   anomaly counters and the RF match counters are per packet. **Behaviour change for embedders:**
   a server built from `http::router` must also run `pipeline::spawn`. The public types are
   unchanged (new fields only on `#[non_exhaustive]` structs), so semver tooling does not see it;
   it is documented in the CHANGELOG instead.
4. **`vcid` in the realtime message** (additive). `chronus-replay --tm-frames` wraps any fixture in
   frames (flushed per line so receiver samples still line up in time).

**Why:** Tranche 3's first gap: a real front end delivers frames, not one packet per datagram.
Without this, any recording from an SDR toolchain had to be re-packetized by hand before the gateway
could read it.
**Validation:** a **cross-implementation check**, in the style of the Skyfield/ERFA cross-checks.
`demo/replay/fixtures/gen_tm_frames.py` is an independent Python encoder (table-driven CRC, its own
LFSR, its own frame builder, no shared code) that wrote `tm_frames_lab.hex`: 14 randomized CADUs
on three VCs, with OCF and secondary headers, packets spanning up to four frames, a header split
across a boundary, idle frames and packets, one bit error, junk, two CADUs in one datagram and one
CADU split over two. The Rust deframer must reproduce its `tm_frames_lab.expected.json` byte for
byte in delivery order, with exactly one CRC error, one VC gap and one dropped packet
(`tests/tm_frames_fixture.rs`). Unit tests use the standard check values (CRC `0x29B1` for
`"123456789"`, PN sequence `FF 48 0E C0 9A 0D 70 BC`, period 255) and cover interleaved VCs, lost
frames, bad pointers, filters, ASM re-sync and 2 000 random datagrams without a panic.
`tests/ground_segment_e2e.rs` streams the fixture over UDP into the real binary and checks the
WebSocket, the history API, metrics and `/status`.
**Known limits:** no FEC; AOS/USLP and VCA-SDU are not decoded; the sync marker must match
exactly; frames from a stream with packet-order or segment-length variations are not handled.

### D-049 — Open MCT history, dictionary and published JSON Schemas (Tranche 3; 0.5.0)
**Decision:**

1. **History is a bounded ring buffer with an optional JSON-lines file** (`[history] capacity`,
   default 10 000, maximum 500 000; `persist_path`). Each entry keeps the exact JSON text that was
   streamed plus the numeric values of the dictionary points, extracted once. The file is
   appended by a dedicated thread fed through a bounded channel (`try_send`, so a slow disk never
   blocks the pipeline; drops are counted), flushed after each batch, reloaded at startup (newest
   `capacity` lines, bounded line length, corrupt lines skipped and counted), and compacted back
   to `capacity` lines when it reaches twice that. JSON lines rather than a database: zero new
   dependencies, readable with `tail`, and the ring is the index. Querying is a linear scan of the ring,
   which is adequate at these sizes; an index can come later if profiling asks for one.
2. **`GET /api/v1/chronus/history`** (`chronus.history.v1`) filters on ground receipt time
   (milliseconds or RFC 3339, so Open MCT's own bounds can be passed through), APID and limit. When
   more match than the limit, the **newest** are returned with `truncated: true`, because a
   dashboard cares about the recent past. The response splices the stored JSON in rather than
   re-encoding it.
3. **One table of telemetry points (`openmct::POINTS`)** generates the dictionary
   (`chronus.openmct.dictionary.v1`, tutorial-style `measurements` with `range` and `domain`
   hints), the per-point history (`/openmct/history/{key}`, Open MCT datums) and, through the
   dictionary's `chronus_field`, the plugin's realtime projection. Adding a point is one row. The
   domain is **ground receipt time**, because Open MCT's realtime conductor follows the local
   clock, and a recording validated at its 2020 mission time would otherwise fall outside every
   window. The mission time is still in each message (`physics_time`, `onboard_time`).
4. **JSON Schemas (draft 2020-12) ship inside the crate** (`crates/gateway/schemas/`, embedded
   with `include_str!` so `cargo package` carries them) and are served at
   `/api/v1/chronus/schemas/{name}`. Fields added after a schema's first release are optional, so
   the schemas also describe older gateways. `jsonschema` (dev-dependency,
   `default-features = false`, no network resolution) validates real output against them.
5. **A real Open MCT, not a mock-up** (`demo/openmct/`): the prebuilt NASA Open MCT 4.3.1 from npm,
   served by Vite with a same-origin proxy (the gateway deliberately sends no CORS headers; that
   policy belongs to Tranche 4), plus a small plugin: object provider from the dictionary,
   historical provider, one shared WebSocket for every subscription, and red limits on the alarm
   bitfields.

**Why:** the exit criterion "Open MCT shows history after a page reload". A dashboard that loses
everything on reload is a demo, not a ground-segment tool.
**Validation:** unit tests on the ring (bounds, eviction, filters, newest-first truncation,
reload with corrupt and oversized lines, compaction) and the HTTP routes (bad parameters get a
`400` with a fix). `tests/schemas.rs` meta-validates each schema and validates real output, with
negative cases. `tests/ground_segment_e2e.rs` kills the real binary (`SIGKILL`, no graceful
shutdown), restarts it on the same file, and gets identical history back. Manually,
`demo/openmct/verify_history.py` (Playwright, headless Chromium) against Open MCT 4.3.1 showed
75 rows loaded from history, 90 after a live replay, and 90 again after a page reload, including
after a `kill -9` and restart of the gateway (screenshots in `docs/assets/`).
**Known limits:** the history domain is receipt time only; no server-side decimation for very
long ranges (the newest 10 000 points per request); history is per gateway process (no shared
store); the Open MCT demo needs Node 24 for `npm install` (Open MCT's declared engine).

### D-050 — Telecommand is out of scope for 1.x (Tranche 3; 0.5.0)
**Decision:** The gateway stays **telemetry-only** through 1.x: no uplink path, TC packets on the
telemetry port are rejected (`CG-404`), and the HTTP/WebSocket API stays read-only. Wording that
implied otherwise is gone: the crate description and the crate docs now say "CCSDS telemetry
gateway (the telemetry half of TMTC)". `docs/TELECOMMAND.md` records why and sketches a separate
2.x `chronus-uplink` track (safety case and owner sign-off first; command dictionary, COP-1 / CLTU,
authentication, two-person approval and an audit log before any exposure).
**Why:** commanding needs authentication, interlocks, a command database, the TC protocol stack
and a safety case. A partial version would be worse than none, and it would move the project
toward controlled-technology territory that `AGENTS.md` requires the owner to sign off
explicitly. Keeping 1.x downlink-only makes the security story simple: there is nothing to exploit
on the way up.
**Revisit:** only through the 2.x process in `docs/TELECOMMAND.md`. Multi-spacecraft ephemeris
routing (plan item 3.5) is likewise deferred to a 1.x minor.

### D-051 — Access control: tokens, origins, client cap, bind policy, UDP allow-lists (Tranche 4; 0.6.0)
**Decision:**

1. **Bearer tokens** (RFC 6750) guard every HTTP route except `GET /health`. Tokens come from
   `security.api_tokens_file` (one per line) and `CHRONUS_API_TOKENS`, never from the config
   itself, so config files can be shared and checked in.
   - At least 32 characters (`CG-138`); `--generate-token` makes 43 from the OS CSPRNG via
     `getrandom`, which was already in the dependency tree.
   - Compared in constant time against every configured token.
   - Browsers cannot set headers on a WebSocket, so `?access_token=` is accepted as well (RFC 6750
     §2.3). The HTTP trace span logs only the path, never the query.
   - Considered and rejected for now: mTLS (heavy for operators, and better done in the proxy)
     and per-user accounts (a 2.x concern alongside any uplink, D-050).
2. **The bind policy is enforced, not documented.**
   - The gateway refuses to start with a non-loopback `http_bind` and no token (`CG-137`).
     `allow_unauthenticated_remote = true` is the explicit escape hatch for an authenticating
     proxy.
   - The Docker demo opts out and now publishes its ports on loopback only.
3. **WebSocket `Origin` check** against cross-site WebSocket hijacking.
   - Allowed: pages from this computer, and requests with no `Origin` (non-browser clients, which
     tokens protect).
   - Otherwise only `allowed_origins` (`"*"` is allowed but warned about, `CG-141`).
   - Applied to the WebSocket only, because the HTTP API sends no CORS headers, so browsers
     already refuse cross-origin reads.
4. **Client cap** (`max_ws_clients`, default 64).
   - A slot is reserved before the upgrade and released by a guard. A failed upgrade therefore
     cannot leak a slot.
   - `ws_clients_connected` still counts subscribed clients only, which the end-to-end tests rely
     on.
5. **UDP source allow-lists** for the telemetry and RF ports.
   - CIDR lists; IPv4-mapped IPv6 senders are compared as IPv4.
   - Implemented in-house (about 40 lines plus tests) rather than adding an `ipnet` dependency.
   - Rejected datagrams are counted and the first is logged. This is a filter, not
     authentication: UDP has no way to carry a credential.
   - `ingest::run_filtered` and `rf::run_listener_filtered` are new; the existing functions keep
     their signatures.
6. **TLS by reverse proxy, not built in.**
   - rustls needs a C-compiled crypto backend (ring / aws-lc-rs). The owner's Windows build is
     already constrained (D-008), and certificate renewal is better left to Caddy or certbot.
   - `docs/DEPLOYMENT.md` gives Caddy and nginx configurations that pass `Authorization`,
     `Origin` and the WebSocket upgrade through.

**Why:** the plan's exit for 4.1. Before this, anything that could reach port 8080 could read
every frame and history, and any page in an operator's browser could open the WebSocket.
**Validation:**
- Unit tests: token loading, length limits and redaction, header and query extraction, origin
  normalization (scheme, host and port must all match; `null` and look-alike hosts refused),
  CIDR edge cases, the bind policy, and the 401 / `WWW-Authenticate` responses.
- `tests/security_ops_e2e.rs` runs the real binary and checks: 401 without or with a wrong
  token, 200 with one, 403 for a foreign origin, 503 at the cap and the slot freed on disconnect,
  a loopback UDP sender dropped by a `10.0.0.0/8` allow-list, and the matching counters in JSON
  and Prometheus.

### D-052 — Data freshness: file reload, IERS Earth orientation, optional fetch (Tranche 4; 0.6.0)
**Decision:**

1. **Reload files; don't fetch by default.**
   - Every `freshness.reload_interval_s` the gateway compares the modification time and size of
     the TLE/OEM file and `eop_file`. A change rebuilds the propagator, which is swapped into
     `TrackingProvider` (a new `replace` method; the cache is cleared and in-flight frames finish
     on the old one).
   - A file that fails to load keeps the previous data, is reported once (`CG-516`), and is
     retried when it changes again.
   - The gateway itself never opens an outbound connection. A scheduler refreshes the files:
     `deploy/fetch-data.sh` plus a systemd timer, validating downloads before replacing anything.
2. **IERS `finals2000A` parser.**
   - Fixed columns per the IERS format description: date, MJD, pole x/y, UT1−UTC with its I/P
     flag.
   - Each row's date is cross-checked against its MJD, so a file in a different layout is
     rejected rather than misread. Rows past the prediction horizon are skipped.
   - Values are linearly interpolated to the current instant; across a leap second (a jump of
     more than 0.5 s) the earlier day's value is used instead of interpolating through it.
   - Today's values replace the fixed `ut1_minus_utc_s` / `polar_motion_*` settings, and they
     are re-applied when the UTC day changes.
   - Outside the file the nearest end is used, and `CG-517` reports it.
3. **Optional `refresh` feature** wraps Ephemerust's bounded `net::fetch_tle_text`.
   - Limits: HTTPS, 2 MiB, 10 s connect, 30 s overall, no retries.
   - Interval at least 2 h (CelesTrak's published expectation); at startup it fetches only what
     is missing or stale.
   - `select_tle` keeps one named set, which is written atomically. A downloaded `finals` file
     must parse before it replaces the old one.
   - Off by default for the same reason TLS is (D-051). Without it, configured URLs produce a
     warning (`CG-140`) rather than silently doing nothing.
4. **Data age on `/status`** (a `data` object, added to the JSON without changing the
   `HealthReport` type), in the JSON metrics, and as Prometheus gauges in seconds. The TLE-age
   and OEM-coverage checks that used to run only at startup now run on every `/status`.

**Why:** the plan's exit for 4.2 ("status shows data age for TLE/EOP/OEM"). It also makes the
Tranche-1 Earth-orientation precision (D-043) maintainable: fixed values typed into a config go
stale by about a millisecond a day.
**Validation:**
- Unit tests: the column layout against the documented positions, MJD ↔ date conversions,
  interpolation, the leap-second rule, rejection of shifted, mismatched, unordered or
  out-of-range files and of HTML error pages, a day rollover, broken-file reload (old data kept,
  reported once, cleared after a fix), and both fetch paths against a loopback HTTP server
  (`--features refresh`, run in CI).
- The end-to-end test replaces the TLE file under a running binary and sees the new epoch, then
  sees `CG-516` for a broken file.
- `fetch-data.sh` was exercised with local files: a valid download, an error page, a missing
  source, and an up-to-date copy. It passes `shellcheck`.

**Known limits:**
- Change detection uses the modification time plus the size. A same-size rewrite within the
  filesystem's timestamp resolution could be missed; it is picked up on the next real change.
- No real IERS file could be fetched from the build environment, so the fixed-width parser
  follows the published column layout plus the internal MJD/date cross-check.
- **Real-data check (2026-11-07).** The owner supplied the IERS data centre's
  `finals2000A.daily.csv` (`demo/fixtures/iers/`), which led to a second, CSV reader. It finds
  columns by name and finds the UT1 flag as the `Type` column before `UT1-UTC`.
  - Tests check hand-copied values from the real file, and that the same rows re-expressed in the
    fixed-width layout parse identically.
  - `--check-config` on the real file printed UT1−UTC −0.0631669 s and pole 0.128846″ /
    0.320593″ at 21:17 UTC. Interpolating the file's 11-07 and 11-08 rows by hand gives the same
    values.

### D-053 — Operations: CLI, Prometheus, JSON logs, packaging (Tranche 4; 0.6.0)
**Decision:**

1. **`clap` command line for the binary** (it was already a workspace dependency):
   - `--config` / `CHRONUS_GATEWAY_CONFIG`;
   - `--check-config`: everything `run` does before opening sockets, then a summary; exit 0 / 2;
   - `--generate-token`;
   - `--log-format text|json` / `CHRONUS_LOG_FORMAT`;
   - `--help` and `--version`.

   SIGTERM is now handled like Ctrl-C, so `docker stop` and `systemctl stop` flush the history
   file. The library's `load_effective_gateway_config` is unchanged for embedders.
2. **Prometheus `/metrics`, hand-written** (text format 0.0.4). It is generated from the
   existing JSON snapshots, so new counters appear automatically; the levels are a short
   allow-list of gauges. It adds `chronus_health_status` and the data-age gauges, sits behind
   the token, and adds no dependency.
3. **JSON logs** via `tracing-subscriber`'s `json` feature.
4. **Packaging** (`deploy/`):
   - **Image.** A distroless, non-root image: glibc only, no shell, uid 65532, a volume for
     history. It refuses to start without a token.
   - **systemd.** A unit with `--check-config` as `ExecStartPre`, tokens via `LoadCredential=`,
     `StateDirectory=` and full sandboxing (`systemd-analyze security`: 1.1, "OK"). Alongside it:
     a sysusers file, a fetch timer and a production config.
   - **Release workflow.** On a `v*` tag it builds Linux, Windows and macOS archives with SHA-256
     sums and a smoke test, creates a GitHub Release, and pushes the image to GHCR.
   - **CI** gains a `refresh` test and clippy run, `shellcheck`, and an image build that checks
     the no-token refusal.
   - `deny.toml` now checks all features, and allows `CDLA-Permissive-2.0` (Mozilla's CA list,
     only in `refresh` builds).

**Why:** the plan's exits for 4.3–4.5 and the hardened-deployment page (`docs/DEPLOYMENT.md`).
**Validation:**
- `actionlint` passes on both workflows; `systemd-analyze verify` passes on the three units;
  `shellcheck` passes.
- The image's runtime stage was built and run locally on a stand-in base holding the same three
  libraries distroless/cc provides. Container registries were unreachable from the build
  environment, so the builder stage is first exercised by the new CI job. The local run checked:
  - the refusal without a token (`CG-137`, exit 2);
  - `--check-config` and `--generate-token`;
  - 401 / 200 on the API;
  - the history volume, writable as uid 65532;
  - JSON logs;
  - a graceful SIGTERM.
- Open MCT through the Vite proxy (which now injects `CHRONUS_TOKEN`) against a token-protected
  gateway: 330 rows live, 330 after a reload.

### D-054 — Coverage-guided fuzzing of every untrusted-input parser (Tranche 5.1; 1.0.0-rc.1)
**Decision:** A `cargo-fuzz` crate at `fuzz/` (excluded from the workspace, so `cargo build` and
`cargo test` never need nightly or libFuzzer) with one target per parser that sees bytes from
outside:

| Target | Input | Property checked besides "no panic, no hang, no leak" |
|---|---|---|
| `ccsds_packet` | one UDP datagram | payload within the datagram, 11-bit APID; CDS and CUC decoding keeps user data inside the payload |
| `tm_deframer` | structured: framing options + up to 64 datagrams (`arbitrary`) | every recovered packet has VCID < 8 and exactly its declared length |
| `packet_pipeline` | one datagram through `pipeline::handle_datagram` | the history ring never exceeds its capacity |
| `hil_tm_v1` | packet data field | anything accepted re-encodes to the same 24 bytes |
| `rf_datagram` | `chronus.rf.v1` datagram, and the bytes as a stream into `RfStore` | parse → encode → parse is stable; the store stays within capacity |
| `oem_text` | OEM (KVN) text | coverage start ≤ stop; interpolation inside coverage succeeds or errors |
| `eop_finals` | IERS finals (fixed width or CSV) | an accepted file is non-empty; interpolated UT1−UTC, x and y stay within ±1 (s, ″) |
| `config_toml` | gateway TOML | every rejection carries a `CG-` explanation; accepted configs run the startup checks |

`config::load_gateway_from_str` was added for the last one (the loader minus the file read). Seeds
come from the repository's own fixtures (`fuzz/make_seeds.py`, regenerated, not committed).
`.github/workflows/fuzz.yml` runs a 30 s smoke of each target on pull requests that touch
`crates/gateway/src`, a nightly 30 min per target that resumes from the corpus cached by the last
run, and manual runs of up to 21 000 s; crashes are uploaded as artifacts.
**Why:** the 1.0 plan's exit "24 h clean each". `proptest` (D-030) already threw random bytes at
two parsers inside `cargo test`; coverage guidance reaches states random bytes do not (a valid
ASM, a matching CRC, a TOML table that parses), and the property assertions turn silent
misbehaviour into a crash.
**Validation:** a first local pass of 600 s per target (about 850 million executions in all).
- **One real bug.** `rf_datagram` crashed after 3 million inputs: a 49-digit `rx_power_dbm`
  parsed one ULP off, because the production build of `serde_json` lacked `float_roundtrip`.
  Test builds had it through the `jsonschema` dev-dependency, which is why no unit test could
  see it. The feature is now set on the workspace dependency; there is a regression test, and
  the input is kept in `fuzz/regressions/` and seeded into every run.
- **One harness gap.** `tm_deframer` had no seed directory, which would also have failed the CI
  job; fixed.
- After the fix both reran for 600 s clean; the other six were clean the first time.
- The ledger is in `docs/FUZZING.md`.
**Known limits:** 24 h per target is accumulated across runs, not continuous; the ledger in
`docs/FUZZING.md` records each contribution. Fuzzing uses AddressSanitizer on x86_64 Linux only.

### D-055 — Soak and load driver; process memory on `/metrics` (Tranche 5.2; 1.0.0-rc.1)
**Decision:** A new unpublished crate `chronus-evidence` with the binary `chronus-soak`. It sends
CCSDS probe packets at a fixed rate from a dedicated OS thread; each data field carries a
sequence number and the send time in Unix nanoseconds. N WebSocket clients decode the probe from
every `openmct.realtime.v1` message and record the end-to-end latency (UDP in → parse →
co-validate → JSON → WebSocket out) in a log-linear histogram (64 sub-buckets per power of two,
≤ 1.6 % bucket width, percentiles rounded up so they never under-report). The driver samples the
gateway's memory and drop counters, and fits a least-squares memory slope over the second half of
the run. Thresholds (`--max-p99-ms`, `--max-loss`, `--max-rss-slope-mib-per-h`) make it a gate.
The gateway gains the standard `process_resident_memory_bytes` gauge (Linux, Windows, macOS,
through the `memory-stats` crate) so memory can be watched remotely, including on the public demo.
The pipeline's lag warning is summed over 10 s (`LAG_WARN_INTERVAL`). The owner's first 24 h run
on Windows showed one warning per lag event: the synchronous console write slowed the pipeline,
which lagged more, which logged more. The cloud runs logged to a file and hid it.
**Why:** the plan's exit "24 h at the design load with bounded RSS and p99 in the bench report".
Criterion (D-030) measures the hot path in isolation; this measures the whole process under
concurrent load, which is where a lagging client, an unbounded buffer or lock contention shows.
**Validation:** 10 min at the design load (10 000 pkt/s, 50 clients, default configuration) on a
2-vCPU VM shared by gateway, sender and clients:
- 6 000 000 packets in and 300 000 000 messages out, with zero loss and zero lag;
- latency p50 / p99 / p99.9 = 1.9 / 13.1 / 15.5 ms;
- memory 23.6 → 24.3 MiB peak, flat after the history ring filled.

At 1 000 pkt/s with 10 clients, p99 was 0.34 ms. Unit tests cover the histogram (contiguous
buckets, ≤ 1/64 width, never-low percentiles) and the slope; an integration test runs a probe
through the real `process_frame`. Results: `docs/SOAK.md`.
**Known limits:** sender, clients and gateway share one host, so the figures include the
driver's own CPU use; the 24 h run on the release host is recorded in `docs/SOAK.md` when done.

### D-056 — Real-RF Doppler validation tooling (Tranche 5.3; 1.0.0-rc.1)
**Decision:** Two tools and a procedure (`docs/RF_VALIDATION.md`):
1. `tools/rf/iq_carrier.py` (NumPy): raw IQ (cu8 / cs8 / cs16 / cf32, SigMF or gqrx-named files)
   → per-block Hann-windowed FFT peak with parabolic interpolation, a DC notch, an SNR gate and a
   tracking window → `chronus.rf.v1` lines. The same format the gateway's RF side channel takes.
2. `chronus-doppler`: predicts each sample with the gateway's own `propagator_from_station`,
   `expected_carrier_hz` and `effective_doppler_tolerance_hz`. It removes a constant offset (and
   optionally a linear drift) with a robust fit: medians first, then least squares on samples
   within three bands of that guess. It then judges the residuals, and computes a **shape gain**:
   the regression of the measured shift (offset removed) on the predicted shift.
   Pass = ≥ 95 % inside the band, |gain − 1| ≤ 0.05, ≥ 30 samples above 5°.
   `--predict-start` prints a predicted pass, for planning and for `tools/rf/synth_iq.py`, which
   builds synthetic IQ with a chosen ppm offset, drift and SNR.

**Why:** the receiver's oscillator (a few ppm, i.e. kHz at UHF) and the satellite's transmitter
offset are hardware constants that would swamp a ±150 Hz band; the physics claim is about the
*shape* and what remains after a constant. Reporting the fitted offset keeps that honest. The
gain test catches a wrong TLE, station or clock that an offset fit could otherwise absorb.
**Validation:** synthetic-IQ rehearsal (4.2 ppm receiver, 0.05 Hz/s drift, 0 dB SNR in a 32 kHz
band, an 89.6° pass): fitted −1837.5 Hz / −4.20 ppm / +0.050 Hz/s (exactly the injected values),
99.6 % of 1014 residuals inside ±150 Hz, p95 2.9 Hz, gain 1.0000; runs in CI. Unit tests cover
an offset receiver, drift, outliers and a 20 % wrong S-curve (caught by the gain).
**Open:** the owner's own capture (bonus step of the plan); results table in
`docs/RF_VALIDATION.md`. Only public amateur-satellite beacons; IQ and the station file stay
private.

### D-057 — In-repository tolerance register and requirements traceability (Tranche 5.4; 1.0.0-rc.1)
**Decision:** `docs/TRACEABILITY.md` replaces the tolerance register that lived in the
maintainer's local `TEST_PLAN.md` (D-033 era). It has thirteen register rows: every
`physics_flags` / `physics_flags_v2` bit, plus the model accuracies (T-RANGERATE, T-OEM, T-EOP)
and the FECF check. Three IDs are new: T-HORIZON, T-SKEW and T-TIMECODE name checks that had no
ID. Eighteen requirements map to 91 named tests, and an evidence-status table follows.
`tools/check_traceability.py` (CI) fails when a named test or path disappears, a `FLAG_*`
constant has no row, or code under `crates/` uses an undefined `T-` ID. Source comments that
pointed at `TEST_PLAN.md` or `docs/EXTENDED_COVALIDATION_PLAN.md` now point here.
**Why:** a tolerance that lives outside the repository cannot be reviewed with the code, and a
register that is not checked drifts; the check makes "add an alarm bit" impossible without
documenting it.

### D-058 — API freeze for 1.0 and the 1.x stability policy (Tranche 5.5; 1.0.0-rc.1)
**Decision:** Close D-046's open list:
- **`#[non_exhaustive]`:** `IngestConfig`, `RawFrame`, `TelemetryFrame`,
  `LinkBudgetStationParams`, `StationModel`, `OemSegment`, `Diagnosis`, `HealthReport`,
  `HealthInputs`, `IngestStats` and `GatewayMetrics`.
- **Constructors where callers build them:** `RawFrame::new`, `LinkBudgetStationParams::new`,
  `HealthInputs::new` + `with_addrs`, `StationModel::with_earth_orientation` /
  `with_refraction`. The others are built from `Default` or only by the gateway.
- **Stay plain:** `TleErrorModel` (a linear error model is complete; another model would be
  another type) and `DecodedHilTmV1` (mirrors the fixed v1 wire layout; v2 would be a new type).

`cargo semver-checks --release-type minor` against 0.6.0 reports exactly these eleven structs and
nothing else. The version becomes **1.0.0-rc.1**. `CHANGELOG.md` states the 1.x stability policy:
- **Covered:** the library modules, the four wire formats and the flag bits, routes, config keys,
  CLI and `CG-` codes.
- **Not covered:** the `hil` feature, demo and evidence crates, log text, MSRV.

`1.0.0` is this rc unchanged after a week on the public demo without an API change.
**Why:** each of those structs was one added field away from a breaking 1.x release; 1.0 is the
last moment to shield them for free.
**Gate CV-5:** implemented since 0.3.0; approved by the owner on 2026-11-07.

### D-059 — Inbound WebSocket limit and a Host check without tokens (1.0.0-rc.3)
**Decision:**
- `/telemetry/openmct` accepts at most **4 KiB** per inbound message or frame; a client that
  sends more is disconnected.
- With API tokens **off**, every protected route answers only requests whose `Host` is an IP
  address, `localhost` / `*.localhost`, or the host of an entry in `security.allowed_origins`
  (`"*"` disables the check). Others get `403` with a fix; the first is logged. `/health` is
  not checked. With tokens on there is no Host check.

**Why:** the stream is one-way, yet the WebSocket library's default let a client make the
gateway buffer 64 MiB per message. And the loopback, no-token mode that the bind policy allows
was open to DNS rebinding: a hostile page that re-points its own name at 127.0.0.1 could read
`/status` and `/history` through the operator's browser. The WebSocket was already safe (its
`Origin` is the attacker's site); the REST routes were not. Rebinding always arrives with the
attacker's name in `Host`, and it can never produce an IP literal, so IPs stay allowed.
**Alternatives:** a new `security.allowed_hosts` key (rejected for now: a new config key during
the rc, and the sites an operator would list are the ones already in `allowed_origins`);
checking `Origin` on REST routes (browsers omit it on same-origin GETs, which is what a rebound
page makes).
**API:** no public item changes. `host_allowed` is crate-private; the refusal counter is a
crate-private field of the `#[non_exhaustive]` `SecurityStats`, so it is not in the metrics
JSON yet (a candidate for 1.1). Behaviour changes for one setup: tokens off behind a proxy that
forwards the public host name (Caddy's default) now needs that site in `allowed_origins`.

## Open decisions (to resolve as milestones land)

- **OD-E — Multi-node / rack-scale co-simulation.** Backlog beyond the M7 laptop scope.

---

## Attribution

External works this project builds on or is inspired by. **Keep this table aligned** with
`[workspace.dependencies]` in the root `Cargo.toml`, `README.md` § Acknowledgements, and crate
docs when dependencies change (finalization **B.2**, **D-035**).

| Work | Role here | Source / License |
|------|-----------|------------------|
| **Ephemerust** (owner) | SGP4 propagation, look-angles, range-rate, Sun vector + conical umbra/penumbra eclipse model (**CV-4** illumination; **D-038**) | [crates.io `ephemerust`](https://crates.io/crates/ephemerust) `1.x`, `default-features = false` (**D-037**, **D-041**), MIT ([GitHub](https://github.com/IsomorphicAlgo/Ephemerust)) |
| **Rusty_Server** (owner) | Architectural inspiration (async/Axum/config patterns) | Maintainer sibling project; **D-002** |
| [`sgp4`](https://crates.io/crates/sgp4) | SGP4/SDP4 numerics (via Ephemerust) | crates.io, MIT/Apache-2.0 |
| [`spacepackets`](https://crates.io/crates/spacepackets) ([us-irs](https://github.com/us-irs/spacepackets)) | CCSDS Space Packet parsing (**M2**, **D-010**) | crates.io, Apache-2.0/MIT |
| [`nexosim`](https://crates.io/crates/nexosim) ([asynchronics](https://github.com/asynchronics/nexosim)) | HIL discrete-event sim (`chronus-hil-sim`, **M7**) | crates.io, MIT OR Apache-2.0 |
| [`tokio`](https://crates.io/crates/tokio), [`tokio-util`](https://crates.io/crates/tokio-util) | Async runtime, UDP ingest, graceful shutdown | crates.io, MIT |
| [`axum`](https://crates.io/crates/axum), [`tower`](https://crates.io/crates/tower), [`tower-http`](https://crates.io/crates/tower-http) | HTTP + WebSocket (**M5**, **D-013**) | crates.io, MIT |
| [`tracing`](https://crates.io/crates/tracing), [`tracing-subscriber`](https://crates.io/crates/tracing-subscriber) | Structured logging | crates.io, MIT |
| [`serde`](https://crates.io/crates/serde), [`serde_json`](https://crates.io/crates/serde_json), [`chrono`](https://crates.io/crates/chrono) | Serialization + timestamps | crates.io, MIT/Apache-2.0 |
| [`toml`](https://crates.io/crates/toml) | Gateway config file parsing (**M8**) | crates.io, MIT/Apache-2.0 |
| [`anyhow`](https://crates.io/crates/anyhow), [`thiserror`](https://crates.io/crates/thiserror) | Error handling | crates.io, MIT/Apache-2.0 |
| [`clap`](https://crates.io/crates/clap) | CLI (`chronus-replay`, `chronus-hil-sim`; **S3**, **D-028**) | crates.io, MIT/Apache-2.0 |
| [`base64`](https://crates.io/crates/base64), [`futures-util`](https://crates.io/crates/futures-util) | WebSocket JSON encoding | crates.io, MIT/Apache-2.0 |
| [`criterion`](https://crates.io/crates/criterion), [`proptest`](https://crates.io/crates/proptest) | Benchmarks + parser property tests (**M6**, **D-030**) | crates.io, MIT/Apache-2.0 |
| [`tokio-tungstenite`](https://crates.io/crates/tokio-tungstenite), [`tempfile`](https://crates.io/crates/tempfile) | Dev-only: WS integration tests; TOML config tests | crates.io, MIT |
| [`jsonschema`](https://crates.io/crates/jsonschema) ([Stranger6667](https://github.com/Stranger6667/jsonschema)) | Dev-only: validates gateway output against the published schemas (**D-049**) | crates.io, MIT |
| [`getrandom`](https://crates.io/crates/getrandom) | OS randomness for `--generate-token` (**D-051**) | crates.io, MIT/Apache-2.0 |
| [`ureq`](https://crates.io/crates/ureq), [`rustls`](https://crates.io/crates/rustls), [`webpki-roots`](https://crates.io/crates/webpki-roots) (via Ephemerust `network`) | Optional `refresh` feature: HTTPS fetch of TLE / Earth orientation data (**D-052**) | crates.io, MIT/Apache-2.0 (ring: Apache-2.0 AND ISC; webpki-roots: CDLA-Permissive-2.0) |
| **IERS** Bulletin A / `finals2000A` format | Earth orientation file (**D-052**); real `finals2000A.daily.csv` test fixture (IERS Rapid Service / Prediction Centre, USNO) in `demo/fixtures/iers/` | [iers.org](https://www.iers.org/) |
| **CelesTrak** GP data | Optional TLE source, used per its published fetch guidance (**D-052**) | [celestrak.org](https://celestrak.org/) |
| [Caddy](https://caddyserver.com/), [nginx](https://nginx.org/), systemd, distroless | Deployment references (**D-051**, **D-053**) — documentation and packaging only | Apache-2.0 / BSD-2-Clause / LGPL-2.1+ / Apache-2.0 |
| [`cargo-audit`](https://crates.io/crates/cargo-audit), [`cargo-deny`](https://crates.io/crates/cargo-deny) | CI supply-chain gates | crates.io |
| [`cargo-fuzz`](https://github.com/rust-fuzz/cargo-fuzz), [`libfuzzer-sys`](https://crates.io/crates/libfuzzer-sys) (LLVM libFuzzer), [`arbitrary`](https://crates.io/crates/arbitrary) | Coverage-guided fuzzing, `fuzz/` only (**D-054**) | MIT/Apache-2.0 (libFuzzer: Apache-2.0 WITH LLVM-exception) |
| [`memory-stats`](https://crates.io/crates/memory-stats) | `process_resident_memory_bytes` on Linux, Windows and macOS (**D-055**) | crates.io, MIT/Apache-2.0 |
| [`tokio-tungstenite`](https://crates.io/crates/tokio-tungstenite) | WebSocket clients of `chronus-soak` (**D-055**; also a dev-dependency above) | crates.io, MIT |
| [NumPy](https://numpy.org/) | `tools/rf/` FFT carrier tracking and synthetic IQ (**D-056**) — evidence tooling, not a dependency | BSD-3-Clause |
| [SigMF](https://github.com/sigmf/SigMF), gqrx and `rtl_sdr` recording conventions; [SatNOGS DB](https://db.satnogs.org/) | Recording formats `iq_carrier.py` reads; where to find active beacons (**D-056**) — cited, not used as code | CC-BY-SA-4.0 (SigMF spec) / GPL (tools, not vendored) / AGPL (DB, linked) |
| Vite | Demo dashboard bundler (Showcase **S2**) | [vitejs.dev](https://vitejs.dev/), MIT |
| [`cargo-mutants`](https://mutants.rs/), [`cargo-hack`](https://github.com/taiki-e/cargo-hack) | Optional secondary testing (**D-029**) | MIT |
| **CCSDS** Blue Books | Wire formats and protocols | [public.ccsds.org](https://public.ccsds.org/) |
| **NASA Open MCT** | Distribution UX reference; prebuilt 4.3.1 from npm runs the `demo/openmct/` page (**D-049**), unmodified | [nasa.github.io/openmct](https://nasa.github.io/openmct/), Apache-2.0 |
| [Playwright](https://playwright.dev/) (Python) | Headless check `demo/openmct/verify_history.py` (demo tooling, not a dependency) | Apache-2.0 |
| **CCSDS 132.0-B-3** (TM Space Data Link Protocol), **131.0-B-4** (TM Synchronization and Channel Coding) | Transfer frames, ASM, pseudo-randomizer (**D-048**) | [public.ccsds.org](https://public.ccsds.org/) |
| `sat-rs`, `nyx-space` | Design analysis only (not dependencies) | GitHub; see **D-001** |
| [astropy](https://www.astropy.org/) / [pyerfa](https://github.com/liberfa/pyerfa) (ERFA = IAU SOFA), [python-sgp4](https://pypi.org/project/sgp4/) | Generated the OEM test fixtures and their ITRS truth (`crates/gateway/tests/data/`; **D-045**) — test data only, not dependencies | BSD-3-Clause |
| **CCSDS 502.0-B-3** (Orbit Data Messages) | OEM format (**D-045**) | [public.ccsds.org](https://public.ccsds.org/) |
| **IERS Bulletin A** | Earth orientation inputs (**D-043**) | [iers.org](https://www.iers.org/) |
| [gr-satellites](https://github.com/daniestevez/gr-satellites) | Pedagogical CCSDS reference (**S4** fixtures) | GPL-3.0 (cited, not vendored) |

---

*Last updated: 2026-11-07.*
