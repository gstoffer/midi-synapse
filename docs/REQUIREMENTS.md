# Consolidated requirements — midi-synapse

**Status:** Requirements derive from validated DEC-001 through DEC-023. The requirement is binding where stated; detailed implementation and the proposed first milestone remain subject to the decision register and approval gates.

## Status and milestone conventions
- **[V]** validated requirement derived directly from approved decisions.
- Milestones are `PoC 1`, `PoC 2`, `MVP` or `Future`. DEC-014 validates their ordering; detailed gates remain [P] until reviewed.
- Candidate verification IDs refer to `docs/ACCEPTANCE_CRITERIA.md`. They are not test results.

## Product and functional requirements

| ID | Requirement | Source decisions | First milestone | Candidate verification |
|---|---|---|---|---|
| FR-001 | Provide a universal, open-source and free MIDI interface. | DEC-001, DEC-003, DEC-007 | All | AC-001, AC-008, T-35 |
| FR-002 | Receive MIDI from an external instrument, targeting USB and Bluetooth, computer first and mobile progressively. | DEC-001, DEC-012, DEC-013, DEC-015 | PoC 1 USB; BLE/mobile later | AC-001, T-01, T-02, T-33 |
| FR-003 | Associate capture with a defined session. | DEC-005, DEC-006 | PoC 1 minimal; MVP complete | AC-002, T-03, T-23 |
| FR-004 | Capture continuously while a session is active. | DEC-006, DEC-022 | PoC 1 | AC-003, T-03, T-05 |
| FR-005 | Keep capture autonomous, local and operational without network, AI or bridge availability. | DEC-009, DEC-022 | PoC 1; PoC 2 regression | AC-005, T-06, T-12 |
| FR-006 | Pause and resume an active session under the validated dual-chronology rules. | DEC-010, DEC-017 | MVP | AC-004, T-19, T-20 |
| FR-007 | Make sessions temporary by default and save only on explicit user action. | DEC-005, DEC-019 | MVP | AC-007, T-26, T-31 |
| FR-008 | Apply the hybrid 24-hour retention lifecycle and automatic local purge. | DEC-008, DEC-016 | MVP | AC-006, T-24, T-25, T-27 |
| FR-009 | Require no midi-synapse account for basic local capture. | DEC-011 | PoC 1 and MVP | AC-008, T-06, T-35 |
| FR-010 | Preserve an architectural boundary for future outbound MIDI without exposing it initially. | DEC-004, DEC-021 | Design now; delivery future | AC-009, T-18, T-34 |
| FR-011 | Distribute the project under GNU AGPL version 3 and review dependency compatibility. | DEC-003, DEC-007 | All | T-35 |

## Technical and integration requirements

The FR-012 through FR-023 identifiers were introduced during consolidation. Their content derives from validated decisions; exact contracts and implementation details may remain [P] or [O].

| ID | Requirement | Source decisions | First milestone | Candidate verification |
|---|---|---|---|---|
| FR-012 | Validate a TypeScript/Web MIDI prototype with a Roland FP-10 over USB MIDI on Linux Chrome/Chromium. | DEC-012, DEC-013, DEC-014 | PoC 1 | T-01–T-08 |
| FR-013 | Capture MIDI 1.0 notes, velocities, Control Change and permitted raw data; keep SysEx disabled. | DEC-015 | PoC 1 | T-03, T-04, T-05 |
| FR-014 | Preserve original timing and pause metadata while making a compacted chronology derivable. | DEC-017 | MVP | AC-002, AC-004, T-19, T-20 |
| FR-015 | Distinguish technical interruptions from pauses, preserve recoverable data and apply safe resumption/finalization rules. | DEC-018 | PoC 1 disconnection; MVP complete | T-07, T-21–T-23 |
| FR-016 | Put local temporary and permanent storage behind an abstraction; use IndexedDB only as the initial Web candidate. | DEC-016, DEC-019 | PoC as needed; MVP complete | T-22, T-24–T-28 |
| FR-017 | Provide open, documented, versioned native JSON with lossless re-import and an extensible Standard MIDI File export. | DEC-020 | JSON in PoCs; complete in MVP | T-08, T-29–T-31 |
| FR-018 | Validate a decoupled, read-only MCP integration with ChatGPT; retain manual export and permit future provider adapters. | DEC-002, DEC-014, DEC-021 | PoC 2 | T-09, T-18 |
| FR-019 | Support on-demand, bounded and incremental consultation without blocking capture. | DEC-022 | PoC 2 | T-10–T-12 |
| FR-020 | Require explicit, scoped, time-limited and revocable authorization for AI access. | DEC-021, DEC-023 | PoC 2 | T-13–T-15, T-32 |
| FR-021 | Minimize shared data and secure, authenticate and authorize external communication. | DEC-023 | PoC 2 | T-13, T-15, T-16 |
| FR-022 | Keep a local access log, disable telemetry by default and disclose external-provider handling limits. | DEC-023 | PoC 2; mature in MVP | T-16, T-17 |
| FR-023 | Defer periodic analysis, real-time interaction and outbound MIDI until separate validation. | DEC-004, DEC-022 | Future | T-34 |

## Validated lifecycle semantics
- A genuinely active capture is protected from expiration.
- A finalized, unsaved session expires 24 hours after finalization.
- An abandoned, unsaved session expires 24 hours after its last activity.
- Explicitly saved sessions have no automatic expiry and must support user deletion.
- Expired data must become unavailable and be purged locally when execution permits.
- A technical interruption does not become a voluntary pause and does not justify inventing missing events.
- After process restart, persisted unexpired data may be recovered, but capture does not restart automatically.

## Validated integration boundaries
- MIDI permission is not authorization to share data with an AI.
- MCP tools are initially read-only. They do not start, stop, delete or modify capture and do not send MIDI.
- Manual export is available but is not evidence that ChatGPT can retrieve data through MCP.
- The capture engine must remain operational when MCP, the network or the AI client is unavailable.
- Revocation prevents future access but cannot guarantee deletion of data already transmitted to an external provider.

## Open specification details [O]
- Exact event schema, timestamp origin and restart segmentation, deterministic tie rules and stable port identity.
- Session behavior during sleep, hidden/suspended browser tabs, crashes, source changes and simultaneous captures.
- Which actions update `lastActivityAt`, prolonged-pause abandonment rules and physical purge scheduling.
- JSON migration rules, SMF timing/tempo conversion, quota handling and storage durability limits.
- MCP bridge, transport, authentication, authorization duration, account availability and hosting.
- UI/build/tooling choices, supported browser versions, BLE schedule and mobile stacks.
- Performance thresholds CA-035 through CA-037 and all T-* scenarios require owner review before becoming normative.

## Out of initial scope
Mandatory accounts, cloud synchronization, remote capture storage, production hosting, native mobile implementation, outbound MIDI, continuous or spontaneous AI analysis, SysEx, MIDI 2.0 and a definitive cross-platform UI stack are not approved for the initial implementation.
