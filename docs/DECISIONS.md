# Decision register — midi-synapse

**Status:** DEC-001 through DEC-023 are [V] validated and binding. Their identifiers must not be changed or reused.

## Sources and chronology
- DEC-001 through DEC-011 originate from the functional framing conversation of 18 December 2026. DEC-001 through DEC-006 were restored from the original conversation history after being absent from the initial repository handoff.
- DEC-012 through DEC-023 were explicitly approved after review of the Zed agent's initial feasibility report.
- Rationales below are concise summaries, not verbatim transcripts.
- Detailed contracts, candidate tests, thresholds and implementation technologies are not validated merely because they support a decision.

## Functional decisions

| ID | Validated decision | Rationale | Principal implication |
|---|---|---|---|
| DEC-001 | Universal MIDI interface | Avoid limiting the product to one instrument or AI. | Use progressive platform adapters; do not promise immediate universal compatibility. |
| DEC-002 | ChatGPT as the first integration | Address the initial conversational musical-feedback use case. | Validate ChatGPT first without making the core provider-specific. |
| DEC-003 | Open-source and free software | Preserve access and community contribution. | Local capture cannot require a paid service; external-provider costs must be distinguished. |
| DEC-004 | Eventual bidirectional communication | Permit future interaction from AI/software back to instruments. | Prioritize reception and prepare an output boundary; outbound MIDI is not an initial MVP requirement. |
| DEC-005 | Temporary sessions with optional saving | Avoid mandatory accumulation while allowing users to retain performances. | Temporary by default; saving is explicit. |
| DEC-006 | Per-session and continuous capture | Support short exercises and long practice sessions. | Events flow continuously while capture is active. |
| DEC-007 | GNU AGPL version 3 | Preserve the project's free-software character. | Keep the existing license and verify dependency compatibility. |
| DEC-008 | 24-hour temporary retention | Limit automatic retention. | Apply the lifecycle specified by DEC-016. |
| DEC-009 | Autonomous local capture | Remain independent from network and providers. | No AI, remote server or account may be required for capture. |
| DEC-010 | Pause and resume are allowed | Support interruptions during practice. | Apply the chronology and state rules in DEC-017 and DEC-018. |
| DEC-011 | Account is optional | Reduce barriers and preserve autonomy. | No midi-synapse account for basic local capture; third-party clients may have separate requirements. |

## Technical and delivery decisions

| ID | Validated decision | Rationale and consequences |
|---|---|---|
| DEC-012 | Computer first; TypeScript + Web MIDI for the prototype; mobile later. | Minimize first-experiment cost. This does not select a mobile stack or promise support in every browser. |
| DEC-013 | Roland FP-10 on Linux with Chrome/Chromium; USB MIDI first, then Bluetooth. | Use available real hardware and isolate Bluetooth risk. Actual compatibility remains to be tested. |
| DEC-014 | Evolving proof of concept: validate MIDI capture, then AI communication, before the MVP. | Resolve the two principal risks before investing in a complete product. PoC 1 and PoC 2 require separate evidence. |
| DEC-015 | Extended capture and progressive interpretation: MIDI 1.0, permitted raw data, notes, velocities and Control Change; SysEx disabled. | Preserve useful fidelity without tying the project to one instrument. Unsupported permitted messages may remain raw. |
| DEC-016 | Hybrid retention: 24 hours after finalization or last activity when abandoned; protect active captures; explicit permanent saving; automatic local purge. | Preserve long active sessions while removing abandoned temporary data. “Permanent” means no automatic expiry, not protection from device loss. |
| DEC-017 | Dual chronology: immutable original timestamps, preserved pause intervals, derivable compacted time, and active note/controller handling. | Distinguish voluntary pauses from musical silence and maintain coherent note/pedal state. |
| DEC-018 | Resilient lifecycle: distinguish pause from technical interruption; automatically resume only with the same reliably identified instrument; manual resume after restart; explicit finalization; recover persisted data. | Disconnection must not discard the session. Restart must not trigger unintended capture, and missing events must never be invented. |
| DEC-019 | Hybrid local storage: temporary area, permanent local library, independent export, storage abstraction; IndexedDB is the first Web prototype candidate. | Support progressive persistence and portability without coupling the core to IndexedDB. |
| DEC-020 | Open, documented, versioned native JSON with lossless re-import; Standard MIDI File export; extensible serialization implemented progressively. | Preserve complete session semantics in JSON and provide musical interoperability through SMF. |
| DEC-021 | Hybrid architecture; MCP first; AI-independent core; ChatGPT first validation client; initially read-only tools; manual export and later API integrations. | Provide a real ChatGPT bridge without provider lock-in. Account and MCP transport compatibility remain experimental. |
| DEC-022 | Progressive timing: on-demand analysis for PoC/MVP; incremental retrieval by design; later periodic analysis; real time eventually; capture-engine independence. | Do not depend on automatic client triggers and limit transfer volume. |
| DEC-023 | Privacy by Design: local by default; explicit, granular, limited and revocable authorization; minimization; secure communication; local access log; telemetry off by default; external-provider transparency. | Keep capture, retention and sharing separate and explain limits once data reaches third parties. |

## Rejected or deferred alternatives
- A Web/PWA-only architecture is useful for PoC 1 but is not the universal target.
- Separate native applications may be added when required but are too costly as the first experiment.
- Rust, Flutter and Kotlin Multiplatform remain possible future options, not approved prototype stacks.
- Manual file export does not satisfy PoC 2's MCP validation requirement.
- Cloud-dependent capture, mandatory accounts, SysEx, MIDI 2.0, outbound MIDI and continuous AI analysis are outside the initial scope.

## Open choices not covered by these decisions
- UI framework, build system, package manager, Node/TypeScript versions, repository structure and CI tooling.
- Exact core contracts, timestamps across process restarts, parser boundaries, stable device identity and simultaneous-session policy.
- Final JSON schema, migrations, SMF conversion, quotas, persistence strategy and detailed purge implementation.
- Browser-to-MCP bridge, transport, authentication, account availability, hosting and associated costs.
- Mobile/native stacks, production deployment, optional telemetry policy and support matrix.
- Candidate performance thresholds and acceptance scenarios in `docs/ACCEPTANCE_CRITERIA.md`.

Any future decision must record context, alternatives, rationale, approval date and implications without renumbering DEC-001 through DEC-023.
