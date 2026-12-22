# Acceptance criteria and verification plan — midi-synapse

**Status:** [P] Candidate criteria pending owner review. **No scenario in this document has been executed or passed.** A scenario becomes [T] only when its environment, procedure, observation and reproducible evidence are recorded.

## Preserved initial scenarios

These AC-001 through AC-009 identifiers predate the technical decisions. Their wording is consolidated to remain consistent with DEC-001 through DEC-023; they remain candidate scenarios.

### AC-001 — MIDI input
**Given** a compatible MIDI keyboard connected by a supported transport, **when** the user grants MIDI permission and starts capture, **then** the host receives recognizable MIDI messages without microphone audio. PoC 1 narrows this to the FP-10, USB MIDI, Linux and Chrome/Chromium.

**Trace:** FR-001, FR-002, FR-012, FR-013; DEC-001, DEC-012, DEC-013, DEC-015.

### AC-002 — Session capture
**Given** an active capture session, **when** MIDI messages arrive, **then** they are associated with that session in deterministic arrival order with original timing information and permitted raw data preserved.

**Trace:** FR-003, FR-013, FR-014; DEC-006, DEC-015, DEC-017.

### AC-003 — Continuous capture
**Given** a session in the capturing state, **when** the user plays over time, **then** events continue to be captured without initiating each note separately and without waiting for an AI service.

**Trace:** FR-004, FR-005; DEC-006, DEC-009, DEC-022.

### AC-004 — Pause and resume
**Given** a capturing session, **when** the user pauses, **then** played events are not added to the recorded capture until explicit resume; pause intervals remain identifiable, original timestamps remain immutable and compacted time is derivable.

**Trace:** FR-006, FR-014; DEC-010, DEC-017.

### AC-005 — Autonomous local operation
**Given** a supported host and granted MIDI permission, **when** the network, MCP bridge or AI client is unavailable, **then** the local capture workflow continues without an online service or midi-synapse account.

**Trace:** FR-005, FR-009, FR-019; DEC-009, DEC-011, DEC-022.

### AC-006 — Temporary retention
**Given** an unsaved session, **when** its validated 24-hour deadline is reached, **then** it is immediately unavailable and is purged locally when the application can execute. Active capture is protected; finalization and abandonment use their respective deadline origins.

**Trace:** FR-008, FR-016; DEC-008, DEC-016, DEC-019.

### AC-007 — Optional saving
**Given** a temporary session, **when** the user explicitly saves it, **then** it moves to the local permanent library without automatic expiry and remains independently exportable and user-deletable.

**Trace:** FR-007, FR-016, FR-017; DEC-005, DEC-019, DEC-020.

### AC-008 — Optional account
**Given** a first-time user, **when** they perform basic local MIDI capture, **then** no midi-synapse account or paid external API is required.

**Trace:** FR-001, FR-009, FR-011; DEC-003, DEC-007, DEC-011.

### AC-009 — Future bidirectional readiness
**Given** the architecture documentation, **when** it is reviewed, **then** it identifies an isolated future MIDI output boundary without exposing outbound MIDI in PoC 1, PoC 2 or the initial MVP.

**Trace:** FR-010, FR-023; DEC-004, DEC-021, DEC-022.

## Historical CA criteria
The initial functional conversation proposed CA-001 through CA-037, but did not validate or test them as normative criteria.

- CA-001–CA-007 covered discovery/listing, dynamic detection, USB/BLE, retryable failure, disconnection reporting, event preservation and interruption recording.
- CA-008–CA-034 covered MIDI 1.0 fidelity, ordering/timing, session lifecycle, continuous capture, expiry/saving/deletion, optional account, offline operation/deferred transfer, permissions, ChatGPT and analysis of a real performance.
- The individual original wording of CA-001–CA-034 is unavailable. It must not be invented or reassigned. If recovered, it should be mapped to the consolidated scenarios without creating duplicates.
- CA-035 proposed 1,000 events/second for 60 seconds with all 60,000 captured.
- CA-036 proposed timestamp resolution of 1 ms or better with monotonic timestamps.
- CA-037 proposed local P99 latency of 10 ms or less.

CA-035 through CA-037 are unapproved qualification proposals. Measurement point, clock, environment, workload and method must be defined before review. Timestamp resolution alone does not prove accuracy or latency.

## Consolidated candidate verification matrix

Legend: `A` automated/simulated, `M` manual with real environment/hardware, `R` documentary review. Every current result is **Not executed**.

| ID | Trace | Gate | Candidate scenario | Method | Result |
|---|---|---|---|---|---|
| T-01 | FR-002/012; DEC-012/013 | PoC 1 | With FP-10 USB on Linux Chromium and granted permission, discover and select the MIDI port. | M | Not executed |
| T-02 | FR-002; DEC-013 | PoC 1 | On denied permission or no port, report the state and allow retry without crash. | A/M | Not executed |
| T-03 | FR-003/004/013; DEC-006/015 | PoC 1 | Play notes, chords, releases, varied velocities and sustain; decode events/channels and retain permitted received bytes. | A/M | Not executed |
| T-04 | FR-013; DEC-015 | PoC 1 | Inject valid data, Note On velocity 0, CC, permitted unknown messages and invalid data; normalize without losing raw data, report errors and never request SysEx. | A | Not executed |
| T-05 | FR-004/013; DEC-006/015 | PoC 1 | Preserve order and usable relative timestamps for simulated and continuous real sequences, with a documented tie rule. | A/M | Not executed |
| T-06 | FR-005/009; DEC-009/011 | PoC 1 | With Internet disabled, start and continue capture without account or external service. | M | Not executed |
| T-07 | FR-015; DEC-018 | PoC 1 | Unplug USB; report disconnection, preserve received data, mark interruption and invent no notes. | A/M | Not executed |
| T-08 | FR-017; DEC-020 | PoC 1 | Capture a reference sequence and export minimal JSON for independent event/timestamp verification. | A/M | Not executed |
| T-09 | FR-018; DEC-002/014/021 | PoC 2 | Connect a read-only MCP server to ChatGPT and retrieve a real authorized FP-10 capture without manual file transfer. | M | Not executed |
| T-10 | FR-019; DEC-022 | PoC 2 | Ask ChatGPT for authorized active/finalized events and compare notes, timing and velocities with a known exercise. | M | Not executed |
| T-11 | FR-019; DEC-022 | PoC 2 | Retrieve successive pages after new events and obtain an ordered continuation without gaps or duplicates within scope. | A/M | Not executed |
| T-12 | FR-005/019; DEC-009/022 | PoC 2 | With AI unavailable, network disconnected or response delayed, local capture continues without attributable loss or blocking. | A/M | Not executed |
| T-13 | FR-020/021; DEC-021/023 | PoC 2 | Reject an unauthorized client/session request, including listing and metadata, without disclosure. | A | Not executed |
| T-14 | FR-020; DEC-023 | PoC 2 | Enforce authorization scope and reject access after revocation or expiry. | A/M | Not executed |
| T-15 | FR-021; DEC-023 | PoC 2 | When only interpreted events are allowed, reject/filter raw data and other sessions. | A | Not executed |
| T-16 | FR-021/022; DEC-023 | PoC 2 | Verify protected transport, authentication, request authorization and a local access log without musical content or secrets. | A/R/M | Not executed |
| T-17 | FR-022; DEC-023 | PoC 2 | Before sharing, show scope, duration and external-copy limits; verify telemetry off and no unauthorized traffic. | M/R | Not executed |
| T-18 | FR-018/020; DEC-021/023 | PoC 2 | Confirm the initial MCP exposes no modification, deletion, capture control or MIDI output tool. | A/R | Not executed |
| T-19 | FR-006/014; DEC-010/017 | MVP | Pause/resume one session; record no played events during pause, preserve original time and derive compacted time. | A/M | Not executed |
| T-20 | FR-014; DEC-017 | MVP | Handle held note/sustain across pause without changing originals; identify any synthetic reconciliation separately. | A/M | Not executed |
| T-21 | FR-015; DEC-018 | MVP | On reliable same-device reconnection during authorized capture, resume with a recorded gap; otherwise require confirmation. | A/M | Not executed |
| T-22 | FR-015/016; DEC-018/019 | MVP | After close/crash following persistence, recover unexpired data on restart without automatic capture. | A/M | Not executed |
| T-23 | FR-015; DEC-018 | MVP | Explicitly finalize from capture, pause or interruption and prevent later resumption of that session. | A | Not executed |
| T-24 | FR-008; DEC-008/016 | MVP | With a simulated clock, allow a finalized temporary session before finalization + 24 h and deny/purge it at expiry. | A | Not executed |
| T-25 | FR-008; DEC-016 | MVP | Expire an abandoned session after last activity + 24 h while protecting a genuinely active long capture. | A | Not executed |
| T-26 | FR-007/016; DEC-005/016/019 | MVP | Explicitly save a session; retain it after temporary expiry and allow user deletion. | A/M | Not executed |
| T-27 | FR-008/016; DEC-016/019 | MVP | Reopen after an offline expiry; make expired data inaccessible and purge it at the next check. | A/M | Not executed |
| T-28 | FR-016/019 | MVP | On persistence failure, quota exhaustion or browser clearing, expose the failure and never falsely confirm saving. | A/M | Not executed |
| T-29 | FR-017/020 | MVP | Export/import versioned JSON containing pauses, interruption and raw data; preserve semantic equality and reject invalid imports. | A | Not executed |
| T-30 | FR-017/020 | MVP | Open exported SMF independently and verify notes, velocities, controllers and documented timing conversion; report information loss. | A/M | Not executed |
| T-31 | FR-007/017; DEC-019/020 | MVP | Verify internal purge does not remove an independently exported user file. | M | Not executed |
| T-32 | FR-020/022; DEC-021/023 | MVP | After reconnection/new session, do not extend or broaden revoked/expired authorization implicitly. | A/M | Not executed |
| T-33 | FR-002/013; DEC-013 | BLE extension | In an explicitly supported environment, test FP-10 BLE discovery, communication, loss and resumption with hardware evidence. | M | Not executed |
| T-34 | FR-010/023; DEC-004/022 | Future review | Verify output/AI decoupling and identify new prerequisites before periodic, real-time or outbound behavior. | R | Not executed |
| T-35 | FR-001/011; DEC-003/007 | All | Preserve AGPL-3.0, review dependencies and keep base capture free without account or paid API. | R/M | Not executed |

## Evidence requirements
Each executed scenario must record:

- scenario ID and requirement/decision trace;
- date, OS, browser/runtime, versions and hardware/connection details;
- preconditions and exact procedure or command;
- expected and observed results;
- `Passed`, `Failed` or `Blocked` status;
- reproducible, non-sensitive logs, fixtures, screenshots or output where appropriate;
- limitations and any deviations from the approved environment.

Automated simulation cannot establish hardware compatibility. PoC 2 must compare locally captured data with data actually retrieved by ChatGPT. Manual export is not a successful T-09 result.
