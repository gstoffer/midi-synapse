# Roadmap and validation gates — midi-synapse

**Status:** DEC-014 [V] validates the order “capture PoC, AI communication PoC, then MVP.” The detailed deliverables and candidate test gates below are [P] pending review. No implementation phase has started.

## Phase sequence

| Phase | Scope and deliverable | Proposed gate | Blocking risks |
|---|---|---|---|
| 0 — Functional and technical framing | Product direction, feasibility report and DEC-001 through DEC-023. | Decisions recorded without claiming implementation evidence. | Completed as framing only. |
| 1 — Documentation consolidation | Eight coherent project documents; DEC → FR → criteria → milestone traceability; open choices and risks recorded. | Shannohar and ChatGPT review and approve consolidation before implementation. | Contradictory sources or unrecorded decisions. |
| 2 — PoC 1: USB MIDI capture | Minimal TypeScript/Web MIDI demonstration on Linux Chrome/Chromium with FP-10 USB: permission, discovery, input, supported decoding, timing, disconnection, offline capture and verification JSON. | Candidate T-01–T-08 executed with automated and real-hardware evidence; report environment and limitations. | R-01 hardware/API access; timestamp/fidelity assumptions; no available test device. |
| 3 — PoC 2: read-only MCP | Narrow authorized bridge and MCP server; ChatGPT retrieves actual session data on demand without manual file transfer; capture remains independent. | Candidate T-09–T-18 executed; real connection and scoped access demonstrated. If blocked, record the obstacle and submit alternatives rather than claiming success. | R-03 account/client compatibility; R-04 browser/MCP boundary; R-07 authorization/security. |
| 4 — MVP | Resilient lifecycle, pause/resume, progressive persistence, temporary area and local library, retention/purge, lossless JSON round-trip, SMF export, authorization UX and validated ChatGPT integration. | PoC regression plus approved T-19–T-32 and product-owner validation. | Persistence/quotas, lifecycle edge cases, schema/SMF design and authorization UX. |
| 5 — Extensions | BLE, other desktop OSes, mobile/native adapters, other AI providers, periodic/real-time analysis and outbound MIDI. | A compatibility matrix, new requirements/decisions and evidence for each increment. | Platform fragmentation, BLE, provider capabilities, latency, safety and maintenance cost. |

## Validated sequencing constraints [V]
- USB precedes Bluetooth for the reference environment.
- PoC 1 validates capture before product-scale session features.
- PoC 2 validates actual ChatGPT/MCP communication before the MVP.
- Manual export may be implemented for inspection but does not pass the MCP gate.
- The network, bridge and AI must never become prerequisites for capture.
- Analysis is on demand for PoC 2 and MVP; periodic and real-time behavior are later increments.
- Outbound MIDI is not part of either PoC or the initial MVP.

## Phase 1 completion checklist [P]
- [x] Eight documents updated locally.
- [x] DEC-001 through DEC-023 restored without renumbering.
- [x] Requirements linked to decisions, candidate criteria and milestones.
- [x] Historical AC/CA material separated from proposed T-* scenarios.
- [x] Architecture separates validated direction, proposals, experiments and open choices.
- [x] PoC 1 and PoC 2 have independent gates.
- [ ] Shannohar review complete.
- [ ] ChatGPT review complete.
- [ ] Documentation approved for implementation.

## PoC 1 entry checklist [P]
Before scaffolding:

- approve the consolidated documentation and candidate PoC 1 gate;
- confirm access to the FP-10 and Linux Chrome/Chromium test environment;
- approve currently open tooling choices: runtime versions, package manager, build/test tools and minimal UI approach;
- define exact evidence recording and expected MIDI sequence;
- agree which persistence, if any, is necessary for PoC 1 beyond verification export;
- preserve SysEx-disabled configuration and offline operation.

## PoC 1 exit evidence [P]
- Exact OS and Chrome/Chromium versions, hardware connection and permission flow.
- Reproducible automated parser/order tests and manual FP-10 procedure.
- Notes, releases, velocities and sustain observations; permitted raw-byte comparison.
- Disconnection behavior and no invented events.
- Offline capture and minimal JSON inspection.
- Failures and limitations, including any mismatch with Web MIDI assumptions.

## PoC 2 entry checklist [P]
Before building the bridge:

- verify current ChatGPT account/client support for the intended MCP connection;
- approve a threat model, bridge boundary, transport and authentication experiment;
- define session-scoped, limited and revocable consent;
- define a minimal read-only tool schema, pagination/cursors and local access logging;
- confirm that no capture-control, modification, deletion or MIDI-output tool is exposed;
- distinguish local capture data from data transmitted to external providers.

A lightweight availability check for MCP may run alongside planning for PoC 1, but it must not become premature construction of PoC 2 or delay capture validation.

## Deferred scope
Visual design completion, accounts, synchronization, cloud capture/storage, production hosting, native mobile stacks, BLE before USB evidence, outbound MIDI, continuous AI analysis, SysEx, MIDI 2.0, distributed infrastructure and a definitive universal UI stack are outside the documentation mission and PoC 1.

## Risk register

| ID | Risk | Proposed severity | Reduction / required evidence |
|---|---|---|---|
| R-01 | Web MIDI unavailable or permission blocked in the real environment. | High | PoC 1 on real FP-10 USB; record versions, context, errors and retry behavior. |
| R-02 | BLE MIDI not exposed under Linux/Chromium. | High | Test after USB; evaluate a native adapter if needed without promising support. |
| R-03 | ChatGPT account/client cannot connect to or use the proposed MCP server. | Critical | Verify current client/account, authentication, transport and a real tool call before MVP. |
| R-04 | Browser–IndexedDB–MCP boundary requires an unsafe or brittle bridge. | High | Compare narrow local bridges, prove authorization and capture independence. |
| R-05 | Data loss during sleep, disconnection or crash. | High | Progressive persistence, interruption metadata and recovery testing. |
| R-06 | Browser quota, eviction or profile clearing. | Medium–High | Explicit failures and warnings; independent export; no durability overclaim. |
| R-07 | MCP data leak or access without consent. | Critical | Threat model, authentication, per-request authorization, negative tests and minimization. |
| R-08 | Delayed purge while closed or changed system clock. | High | Persist deadlines, deny before access, test restart/clock changes and document physical-purge limits. |
| R-09 | AI volume, token usage or latency. | High | Pagination, cursors, windows, local objective metrics and separate measurements. |
| R-10 | Stuck notes/sustain or chronology errors at pause/interruption boundaries. | High | State tests and explicit separation of original and synthetic events. |
| R-11 | SMF conversion or JSON schema evolution loses meaning. | Medium | Versioned fixtures, JSON round-trip and independent SMF validation. |
| R-12 | Native/mobile complexity and dependency licensing. | Medium | Adapter boundaries, later platform-specific decisions and license review. |
| R-13 | Client cannot support real-time or bidirectional interaction safely. | High (future) | Separate experiments and explicit approval before outbound actions. |
| R-14 | Provider costs or external retention terms conflict with expectations. | High | Keep capture free/local and disclose verified provider terms before sharing. |

## Open planning decisions
- PoC 1 UI/build/package/test stack and runtime versions.
- Exact test fixtures, timestamp contract and acceptable measurement methods.
- Persistence boundary required during PoC 1.
- Whether BLE occurs immediately after PoC 1, after PoC 2 or during MVP work.
- MCP bridge, authentication, hosting/private transport and account prerequisites.
- MVP version label and approval of T-* scenarios and CA-035–CA-037 thresholds.
