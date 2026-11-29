# ChronusGateway-RS

**A fast Rust gateway that turns satellite telemetry into trusted, web-ready data, and checks every frame against real orbital physics.**

[![CI](https://github.com/IsomorphicAlgo/chronus-gateway/actions/workflows/ci.yml/badge.svg)](https://github.com/IsomorphicAlgo/chronus-gateway/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

**[Live sandbox](https://demo.chronusgateway.com)** · **[Website](https://chronusgateway.com)** · [Operator guide](docs/USER_GUIDE.md) · [Changelog](CHANGELOG.md)

![The live sandbox with a thermal fault injected: the "Below horizon" and "Thermal" alarms are lit, and the charts show reported panel temperature jumping to 80 °C while physics expects about 20 °C](docs/assets/thermal.png)

*The live sandbox mid-demo. A visitor has injected a panel-overheating fault; the gateway flags it because the reported temperature disagrees with what the spacecraft's orbital position allows.*

---

## Try it

**In your browser:** open the **[live sandbox](https://demo.chronusgateway.com)**. You get a private, time-accelerated simulated spacecraft. Pick a fault (fake a Doppler shift, claim full solar power while in Earth's shadow, point the antenna the wrong way) and watch the matching alarm light up. Nobody else sees your faults.

**On your machine** (Rust 1.89+):

```bash
# The hosted sandbox, locally: http://127.0.0.1:8080
STATIC_DIR=demo/sandbox cargo run --release -p chronus-demo-server

# Or the real UDP gateway, fed by the synthetic spacecraft simulator:
cargo run -p chronus-gateway --features hil                    # terminal 1 (`hil` = the synthetic EPS/thermal/body-rate checks)
cargo run -p chronus-hil-sim --release -- 127.0.0.1:7301 2000  # terminal 2
```

Full runbooks: [`docs/DEMO.md`](docs/DEMO.md) (native, Docker, replay, fixtures) and [`docs/PUBLIC_DEMO.md`](docs/PUBLIC_DEMO.md) (hosting the sandbox yourself).

---

## What it does

Imagine a satellite circling Earth, constantly whispering raw binary to a ground station. ChronusGateway-RS is the **translator and sanity-checker** for those whispers. It ingests CCSDS Space Packets or TM Transfer Frames over UDP, validates them against physics computed in real time, and streams clean JSON to mission-control dashboards, including [NASA Open MCT](https://nasa.github.io/openmct/), with history a dashboard can reload from.

### 1. Fast translator

An async, non-blocking core (Tokio) handles ingestion, parsing, and WebSocket fan-out so frames never pile up. It reads one Space Packet per datagram, or the **TM Transfer Frames** a real downlink uses: sync-marker search, derandomization, CRC checks, virtual channels, and packets that span frames ([`docs/TM_TRANSFER_FRAMES.md`](docs/TM_TRANSFER_FRAMES.md)). A single pipeline processes each packet once, and each packet becomes one `openmct.realtime.v1` JSON message.

### 2. Built-in space map

A live orbital engine, [**Ephemerust**](#ephemerust), tracks where the spacecraft is, how fast it is moving, and how it looks from your ground site: azimuth, elevation, range, and range-rate, updated on each frame. The orbit comes from a TLE or, when the operator has one, a precise **CCSDS OEM ephemeris** (GCRF, EME2000, TEME or ITRF). Optional Earth orientation data (UT1−UTC, polar motion) and atmospheric refraction put the computed direction where a real antenna points.

### 3. Physics as a sanity check

Instead of trusting every field on the wire, the gateway runs **Physics–Telemetry Co-Validation**: what the packet claims is compared to what physics allows, and any disagreement sets a bit in `physics_flags` on that frame, so operators and automation see a mismatch rather than a silent pass.

| Bit | Alarm | Raised when |
|----:|-------|-------------|
| 0 | Doppler | the measured carrier differs from the range-rate prediction by more than the tolerance (150 Hz default, optionally widened by the TLE's age) |
| 1 | Below horizon | the spacecraft is below your minimum elevation |
| 2 | Link budget | received power disagrees with the free-space prediction (3 dB default) |
| 3 | Pointing | measured antenna direction differs from the computed, refraction-corrected look angle (0.25° default) |
| 4 | EPS voltage | reported bus voltage disagrees with the sun-illumination model (`hil` feature) |
| 5 | Thermal | reported panel temperature disagrees with the sun-illumination model (`hil` feature) |
| 6 | Body rate | reported body rate exceeds the attitude ceiling, 5 °/s default (`hil` feature) |
| 7 | Reserved | |

Bits 0, 2 and 3 compare physics with what the **receiver** measured, which a CCSDS packet cannot carry. Point a receiver sidecar (or `chronus-replay` / `chronus-hil-sim`) at the gateway's optional **`chronus.rf.v1`** UDP port and they run in the shipped binary; without it they are skipped. With a **spacecraft time code** configured, physics is evaluated at the packet's onboard time and time-tag problems are reported in a separate `physics_flags_v2` field. See [`docs/RF_SIDE_CHANNEL.md`](docs/RF_SIDE_CHANNEL.md).

### 4. Mission control with history

The gateway generates an **Open MCT telemetry dictionary**, keeps **recent history** (in memory, optionally in a file that survives restarts), and serves it in Open MCT's own format. Every message format has a published **JSON Schema**. [`demo/openmct/`](demo/openmct/) is a real NASA Open MCT wired to all of it ([`docs/OPENMCT.md`](docs/OPENMCT.md)):

![NASA Open MCT plotting the elevation of a lab ISS pass, loaded from the gateway's history after the gateway was killed and restarted](docs/assets/openmct-elevation-history.png)

The gateway is **telemetry-only**: it has no uplink path and never transmits ([`docs/TELECOMMAND.md`](docs/TELECOMMAND.md)).

### 5. Ready to deploy

It can be put on a network without a hand-built proxy setup ([`docs/DEPLOYMENT.md`](docs/DEPLOYMENT.md)):
- **API tokens**, a WebSocket `Origin` check, a client cap, and UDP sender allow-lists. It also
  **refuses** to serve an unauthenticated API to the network.
- **Data that stays current.** TLE, OEM and IERS Earth-orientation files are reloaded while
  running, and `/status` shows their age.
- **Monitoring.** Prometheus `/metrics` and JSON logs.
- **A real command line:** `--check-config` and `--generate-token`.
- **Packaging.** A distroless non-root container image, a sandboxed systemd unit, and release
  binaries for Linux, Windows and macOS.
- **A stable 1.x contract.** From 1.0 the library API, wire formats, routes, config keys and
  diagnostic codes only change in a major release; the
  [stability policy](CHANGELOG.md#stability-policy-for-1x) lists exactly what is covered.

**The shadow check.** A packet claims "full solar power" while the propagator says the spacecraft is in Earth's shadow. The frame is flagged.

**The Doppler check.** A moving satellite shifts the carrier frequency you should see at the antenna. The gateway computes the non-relativistic shift from range-rate and your nominal carrier $f_0$:

```math
\Delta f = -f_0 \, \frac{\mathbf{v}_{\mathrm{rel}} \cdot \mathbf{r}_{\mathrm{rel}}}{c \, \lVert \mathbf{r}_{\mathrm{rel}} \rVert}
```

A static or wrong-frequency spoof does not line up with the live orbital solution, so it is flagged. Bit semantics and tolerances are specified in [`Methodology.md`](Methodology.md) (D-016) and the [`validate`](crates/gateway/src/validate.rs) module docs.

---

## Ephemerust

[**Ephemerust**](https://github.com/IsomorphicAlgo/Ephemerust) ([crates.io](https://crates.io/crates/ephemerust)) is the physics engine behind the gateway: a Rust astrodynamics library built on SGP4.

- **Look angles** (azimuth, elevation, slant range) from any ground site.
- **Range-rate**, the input to the Doppler check.
- **A conical umbra/penumbra eclipse model**, the input to the shadow check and the EPS/thermal sun-illumination model.

The gateway reaches it through an `OrbitalPropagator` trait, so the network and validation pipeline never depend on a specific math library. Ephemerust (version 1.x) drives the default TLE backend, and the same boundary hosts the second backend, which reads operator OEM ephemerides through Ephemerust's IAU 2006/2000B frame chain; a numerical propagator such as `nyx-space` could drop in the same way. Ephemerust's satellite math is tested against an independent IAU 2000 reference (Skyfield): under an arcminute in pointing and under half a metre per second in range-rate, about 0.6 Hz of Doppler at 437.5 MHz. Rationale: [`Methodology.md`](Methodology.md) (D-001, D-004, D-037, D-041 to D-045).

---

## The sandbox

The [hosted sandbox](https://demo.chronusgateway.com) is a separate crate, [`chronus-demo-server`](crates/chronus-demo-server/), that gives every browser tab its own simulated spacecraft.

- **Same pipeline.** Each frame is encoded to real CCSDS bytes, then parsed, co-validated and serialized by the same code path as the UDP gateway (`http::process_frame_with_rf`). Only the UDP hop is replaced by an in-process hand-off.
- **Private and time-accelerated.** A session has its own simulated clock (60× by default, so one ISS orbit takes about 92 seconds) and its own gateway state. It starts a few minutes before an overhead pass, so the spacecraft rises almost immediately.
- **Eight scenarios,** each perturbing exactly one thing: nominal, shadow-power claim, Doppler spoof, pointing error, weak signal, bus-voltage fault, overheating, and tumbling.
- **Safe to expose.** No UDP socket and no uploads. Global and per-IP session caps, an `Origin` allow-list, a hard session lifetime, tiny inbound messages, a command rate limit, and scale-to-zero hosting on Fly.io.
- **Data is synthetic.** Public ISS element set and toy subsystem models only.

The landing page lives in [`site/`](site/) and is deployed to [chronusgateway.com](https://chronusgateway.com) with GitHub Pages. See [`docs/PUBLIC_DEMO.md`](docs/PUBLIC_DEMO.md) for deploy, DNS and operations.

---

## Architecture

```
Raw RF / SDR ──▶ Async UDP ingestion ──▶ Processing pipeline (one task, each packet once)
 (UDP)            (Tokio)                  TM frame deframer ─▶ CCSDS parser ─▶ Physics-Telemetry
                                                                                Co-Validation engine
 chronus.rf.v1 ──▶ receiver-data store ────────────────────────────────────────────▲      │
                  OrbitalPropagator trait ◀── range-rate / look-angles ───────────────────┤
                  (Ephemerust: TLE or OEM)                                                ▼
                                         History ring (+ file) ◀── openmct.realtime.v1 JSON
                                               │                                          │
                         HTTP: history, dictionary, schemas        Axum WebSocket fan-out
                                               └──────────────▶ NASA Open MCT ◀───────────┘
```

- **Asynchronous core.** A Tokio runtime drives non-blocking UDP ingestion and a pool of WebSocket connections, scaling to many concurrent telemetry channels and operator screens.
- **Trait-based astrodynamics.** Physical-state computation sits behind the `OrbitalPropagator` trait, decoupling the pipeline from any one math library.
- **Secure by default.** Loopback-only out of the box. Exposing the API to the network needs a
  token or an explicit opt-out, and the gateway never opens an outbound connection unless it is
  built with `refresh` and told to fetch.
- **Plain-English diagnostics.** Every failure explains itself: what happened, the likely cause, and how to fix it (`CG-*` codes in [`diagnose.rs`](crates/gateway/src/diagnose.rs)).

The reasoning behind these and other choices is recorded in [`Methodology.md`](Methodology.md).

---

## Testing

Testing is a first-class deliverable. Counts below are for the full workspace, which builds the gateway with its `hil` feature (the synthetic EPS/thermal/body-rate demo models). **432 tests, all passing**, in a layered suite: inline unit tests, integration tests over loopback UDP and in-process WebSockets, a NeXosim hardware-in-the-loop simulator, runnable doctests, and physics co-validation tests with explicitly documented tolerances.

| Layer | Count | Where |
|-------|------:|-------|
| Unit tests | **328** | inline `#[cfg(test)]` modules across the workspace |
| Integration tests | **46** | `crates/gateway/tests/`: UDP ingest, WebSocket distribution, public fixtures, JSON Schema validation of real output, a frame stream cross-checked against an independent encoder, and the **real binary** driven over UDP with receiver data and transfer frames, killed and restarted, attacked with missing tokens, foreign origins, DNS-rebinding host names, oversized WebSocket messages, too many clients and disallowed senders, and fed data files that change under it. `crates/chronus-hil-sim/tests/`: HIL soak and fault-injection runs against the real ingest and RF paths. `crates/chronus-demo-server/tests/`: real WebSocket clients. `crates/chronus-evidence/tests/`: the soak probe through the real processing path |
| Doctests | **58** | runnable examples in the public API docs |
| Benchmarks | Criterion | [`parse_validate.rs`](crates/gateway/benches/parse_validate.rs): the parse and validate hot paths |
| Fuzzing | 8 targets | [`fuzz/`](fuzz/): coverage-guided, property-asserting; ledger in [`docs/FUZZING.md`](docs/FUZZING.md) |
| Soak / load | `chronus-soak` | 10 000 pkt/s to 50 WebSocket clients: zero loss, p99 13 ms, flat memory ([`docs/SOAK.md`](docs/SOAK.md)) |

**What the tests assert, not just that they pass:**

- **Physics tolerances are explicit.** Doppler, link budget, pointing, and subsystem checks each have documented tolerances, with tests on both sides of the boundary.
- **Errors are tested for what they tell the operator.** Each `CG-*` diagnostic has tests for its cause and suggested fix. A latitude of -122.3 is recognised as a swapped latitude/longitude, and a port conflict suggests the next free port and the `netstat`/`lsof` command to find the culprit.
- **The sandbox is checked end to end.** Nominal telemetry raises no alarm over a full orbit; every fault scenario raises exactly its documented `physics_flags` bit; one visitor's fault never reaches another's session; the per-IP cap, `Origin` allow-list and session time limit are enforced over real WebSockets.
- **Every untrusted-input parser is fuzzed.** Eight coverage-guided `cargo-fuzz` targets (packets, time codes, transfer frames, the whole pipeline, receiver data, HIL payloads, OEM, IERS files, the TOML loader) assert round trips and bounds, not just "no panic". They run nightly in CI and accumulate toward 24 hours each ([`docs/FUZZING.md`](docs/FUZZING.md)); `proptest` covers the same parsers inside `cargo test`.
- **Every tolerance and alarm is traceable.** [`docs/TRACEABILITY.md`](docs/TRACEABILITY.md) is the tolerance register (one row per alarm bit and model accuracy) and maps each requirement to named tests; CI fails if a referenced test disappears or an alarm bit has no row.
- **Load, memory and real radio are measured, not assumed.** `chronus-soak` drives the gateway at a fixed packet rate with dozens of WebSocket clients and reports p99 latency and the memory trend ([`docs/SOAK.md`](docs/SOAK.md)). `chronus-doppler` judges a real satellite pass recorded on an SDR against the Doppler tolerance ([`docs/RF_VALIDATION.md`](docs/RF_VALIDATION.md)); a synthetic-IQ rehearsal of that chain runs in CI.
- **Frame decoding is cross-checked.** A lab CADU stream written by an independent Python encoder must decode, byte for byte, to the packets that encoder says it sent, including the one a deliberately corrupted frame destroys.
- **Security is tested from the outside.** The end-to-end suite starts the shipped binary and
  checks the 401s, 403s and 503s, and the dropped UDP senders. `--check-config` must refuse an
  unauthenticated network bind and a weak token.
- **Formats are pinned by schema.** Real gateway output is validated against the published JSON Schemas, and malformed documents must fail.

**CI gates** ([`ci.yml`](.github/workflows/ci.yml)) on every push and pull request: `cargo test` (the whole workspace, the gateway alone without the `hil` feature, and the optional `refresh` feature), `clippy -D warnings` in all three configurations, `shellcheck`, a build of the production container image, benchmark compilation, a Docker Compose spec check, the demo dashboard build, a `cargo-semver-checks` job that compares the public API against the last release, the traceability check, the RF-validation rehearsal, plus supply-chain checks with `cargo audit` and `cargo deny`. [`fuzz.yml`](.github/workflows/fuzz.yml) smoke-fuzzes parser changes on pull requests and fuzzes every target nightly.

```bash
cargo test --workspace          # everything above (432 tests)
cargo test -p chronus-gateway   # the production configuration, without the `hil` demo models (359 tests)
cargo bench -p chronus-gateway  # Criterion benchmarks
```

Manual acceptance for the demo paths is in [`docs/Demo_Test.md`](docs/Demo_Test.md).

---

## Repository layout

```
chronus-gateway/
├── Cargo.toml              Workspace manifest (edition 2024, MSRV 1.89)
├── fly.toml                Fly.io config for the public sandbox
├── gateway.example.toml    Example config for `chronus-gateway --config`
├── deploy/                 Production Dockerfile, systemd units, data-fetch script, production config
├── crates/
│   ├── gateway/            The gateway library + binary: ingest, TM frames, CCSDS parser,
│   │                       physics co-validation, history, Axum/WebSocket, diagnostics;
│   │                       schemas/ holds the published JSON Schemas
│   ├── chronus-hil-sim/    NeXosim synthetic spacecraft → UDP, with scripted faults
│   │                       and a simulated receiver (chronus.rf.v1)
│   ├── chronus-replay/     Replay hex/JSONL CCSDS datagrams (and receiver data) into the gateway
│   ├── chronus-demo-server/ Per-visitor sandbox server (not published to crates.io)
│   └── chronus-evidence/   1.0 evidence tools: chronus-soak (load/soak), chronus-doppler
│                           (real-RF Doppler residuals); not published
├── fuzz/                   cargo-fuzz targets for every untrusted-input parser + seed builder
├── tools/                  check_traceability.py; rf/: SDR recording → carrier track, synthetic IQ
├── demo/
│   ├── sandbox/            The visitor page served by the hosted sandbox
│   ├── dashboard/          Vite + TypeScript live view of a running gateway
│   ├── openmct/            NASA Open MCT + Chronus plugin (dictionary, history, realtime)
│   ├── fixtures/, replay/  ISS + AMSAT-themed, golden, receiver-data and TM-frame fixtures
│   ├── Dockerfile, docker-compose.yml   Local demo stack
│   └── Dockerfile.public   Image for the public sandbox
├── site/                   Landing page (GitHub Pages → chronusgateway.com)
├── docs/                   USER_GUIDE, DEPLOYMENT, RF_SIDE_CHANNEL, TM_TRANSFER_FRAMES, OPENMCT, TELECOMMAND,
│                           TRACEABILITY, FUZZING, SOAK, RF_VALIDATION, DEMO, PUBLIC_DEMO, HIL, Demo_Test
└── Methodology.md          Decision log: the reasoning behind major choices
```

Publishing `chronus-gateway` or `chronus-hil-sim` to [crates.io](https://crates.io) uploads only the source under `crates/<name>/`, so demo assets stay out of dependents' builds ([`Methodology.md`](Methodology.md) D-025).

---

## Building and running

Rust **edition 2024**, MSRV **1.89**. All dependencies, including [Ephemerust](https://crates.io/crates/ephemerust), resolve from crates.io, so a plain clone-and-build works:

```bash
cargo build                                    # compile the workspace
cargo run -p chronus-gateway                   # UDP ingest 127.0.0.1:7301 + HTTP/WebSocket 127.0.0.1:8080
cargo run -p chronus-gateway -- --config gateway.example.toml
cargo run -p chronus-hil-sim --release -- 127.0.0.1:7301 2000        # synthetic spacecraft (gateway first)
cargo run -p chronus-replay -- --file demo/replay/fixtures/golden_tm.hex --repeat 2
```

To exercise the Doppler, link-budget and pointing checks, enable the receiver side channel (`[rf]` and `[time]` in the config, see [`docs/RF_SIDE_CHANNEL.md`](docs/RF_SIDE_CHANNEL.md)) and replay the bundled recording, which carries receiver measurements and three deliberate faults:

```bash
cargo run -p chronus-replay -- --file demo/replay/fixtures/rf_lab.jsonl --rf-dest 127.0.0.1:7302 --delay-ms 200
```

To feed CCSDS **TM Transfer Frames** instead of bare packets, set `[framing]` (see [`docs/TM_TRANSFER_FRAMES.md`](docs/TM_TRANSFER_FRAMES.md)) and replay the bundled CADU stream, or wrap any fixture with `--tm-frames`:

```bash
cargo run -p chronus-replay -- --file demo/replay/fixtures/tm_frames_lab.hex --delay-ms 20
```

For **NASA Open MCT** with history, run `npm install && npm run dev` in [`demo/openmct/`](demo/openmct/) and open `http://127.0.0.1:5174`.

Add a scripted fault to the simulator to see the CV-4/CV-5 alarms (bits 4–6):

```bash
cargo run -p chronus-hil-sim --release -- 127.0.0.1:7301 500 \
  --scripted-anomaly eps-voltage --anomaly-after-frame 40 --anomaly-frame-count 25
```

Connect any WebSocket client to `ws://127.0.0.1:8080/telemetry/openmct`, or open the [dashboard](demo/dashboard/). Check health at `http://127.0.0.1:8080/api/v1/chronus/status`, recent telemetry at `/api/v1/chronus/history`, and Prometheus metrics at `/metrics`. `chronus-gateway --help` lists the options; `--check-config` validates a config without starting anything. Settings can come from TOML (`--config`, or `CHRONUS_GATEWAY_CONFIG`; the CLI wins when both are set), and `RUST_LOG=debug` turns on verbose tracing. Default bind addresses are loopback-only.

---

## Documentation

| Topic | Doc |
|-------|-----|
| **Operators**: install, run, read `physics_flags` | [`docs/USER_GUIDE.md`](docs/USER_GUIDE.md) |
| **Hardened deployment**: tokens, TLS proxy, data refresh, Prometheus, Docker, systemd | [`docs/DEPLOYMENT.md`](docs/DEPLOYMENT.md) |
| Receiver data (`chronus.rf.v1`) and spacecraft time | [`docs/RF_SIDE_CHANNEL.md`](docs/RF_SIDE_CHANNEL.md) |
| CCSDS TM Transfer Frames / CADUs | [`docs/TM_TRANSFER_FRAMES.md`](docs/TM_TRANSFER_FRAMES.md) |
| Open MCT: dictionary, history, JSON Schemas | [`docs/OPENMCT.md`](docs/OPENMCT.md) |
| Why there is no telecommand (uplink) | [`docs/TELECOMMAND.md`](docs/TELECOMMAND.md) |
| **Tolerance register** and requirements → tests | [`docs/TRACEABILITY.md`](docs/TRACEABILITY.md) |
| Fuzzing: targets, how to run, the 24 h ledger | [`docs/FUZZING.md`](docs/FUZZING.md) |
| Soak / load results (latency, memory) | [`docs/SOAK.md`](docs/SOAK.md) |
| Checking the Doppler alarm against a real satellite pass | [`docs/RF_VALIDATION.md`](docs/RF_VALIDATION.md) |
| Demo runbook: native, Docker, dashboard, replay | [`docs/DEMO.md`](docs/DEMO.md) |
| Hosting the public sandbox (Fly.io + custom domain) | [`docs/PUBLIC_DEMO.md`](docs/PUBLIC_DEMO.md) |
| HIL profiling | [`docs/HIL.md`](docs/HIL.md) |
| Demo acceptance checks | [`docs/Demo_Test.md`](docs/Demo_Test.md) |
| Config file | [`gateway.example.toml`](gateway.example.toml) |
| Decision log | [`Methodology.md`](Methodology.md) |
| Version history | [`CHANGELOG.md`](CHANGELOG.md) |

---

## Acknowledgements

Full dependency rationale lives in [`Methodology.md`](Methodology.md) § Attribution.

- **[Ephemerust](https://crates.io/crates/ephemerust)**: SGP4 look-angles, range-rate, and the conical umbra/penumbra eclipse model (published crate; same maintainer).
- **[`sgp4`](https://crates.io/crates/sgp4)**: SGP4/SDP4 numerics, used through Ephemerust.
- **[CCSDS](https://public.ccsds.org/)** and **[NASA Open MCT](https://nasa.github.io/openmct/)**: the open packet standard the gateway ingests and the mission-control UX the JSON targets.

| Crate | Role |
|-------|------|
| [`spacepackets`](https://crates.io/crates/spacepackets) | CCSDS Space Packet primary-header parsing |
| [`nexosim`](https://crates.io/crates/nexosim) | Discrete-event HIL spacecraft driver |
| [`tokio`](https://crates.io/crates/tokio), [`tokio-util`](https://crates.io/crates/tokio-util) | Async runtime, UDP ingest, shutdown |
| [`axum`](https://crates.io/crates/axum), [`tower`](https://crates.io/crates/tower), [`tower-http`](https://crates.io/crates/tower-http) | HTTP + WebSocket distribution, static files |
| [`tracing`](https://crates.io/crates/tracing), [`tracing-subscriber`](https://crates.io/crates/tracing-subscriber) | Structured logging |
| [`serde`](https://crates.io/crates/serde), [`serde_json`](https://crates.io/crates/serde_json), [`chrono`](https://crates.io/crates/chrono), [`toml`](https://crates.io/crates/toml) | JSON telemetry, timestamps, config |
| [`anyhow`](https://crates.io/crates/anyhow), [`thiserror`](https://crates.io/crates/thiserror), [`clap`](https://crates.io/crates/clap) | Errors and CLIs |
| [`criterion`](https://crates.io/crates/criterion), [`proptest`](https://crates.io/crates/proptest), [`tokio-tungstenite`](https://crates.io/crates/tokio-tungstenite), [`jsonschema`](https://crates.io/crates/jsonschema) | Benchmarks, parser fuzzing, WebSocket tests, schema validation |
| [`cargo-audit`](https://crates.io/crates/cargo-audit), [`cargo-deny`](https://crates.io/crates/cargo-deny) | Supply-chain CI |
| [`cargo-fuzz`](https://github.com/rust-fuzz/cargo-fuzz), [`libfuzzer-sys`](https://crates.io/crates/libfuzzer-sys) (LLVM libFuzzer), [`arbitrary`](https://crates.io/crates/arbitrary) | Coverage-guided fuzzing (`fuzz/`) |
| [NumPy](https://numpy.org/) | SDR recording → carrier track (`tools/rf/`, evidence tooling only) |
| [Vite](https://vitejs.dev/), [NASA Open MCT](https://github.com/nasa/openmct) 4.3.1 | Demo dashboard bundler; the Open MCT demo (Apache-2.0, unmodified from npm) |

---

## License and compliance

Licensed under the MIT License; see [`LICENSE`](LICENSE) (also shipped inside each published crate).

This project is built strictly on open international standards (CCSDS) and is published openly under the Public Domain and Fundamental Research exclusions of ITAR/EAR. All demo data is synthetic or public. See [`Methodology.md`](Methodology.md) for compliance, attribution, and security expectations.
