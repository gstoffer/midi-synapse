# Project status

**Last updated:** 2026-12-22

**Current phase:** Phase 1 — documentation consolidation completed locally; awaiting review.

**Implementation state:** No PoC, application code, deployment or hardware test has started.

## Completed framing
- Product name and universal MIDI interface direction confirmed.
- Public repository: https://github.com/gstoffer/midi-synapse
- GNU AGPL-3.0 license present.
- Initial Zed feasibility report completed and reviewed.
- DEC-001 through DEC-023 validated by Shannohar and consolidated in `docs/DECISIONS.md`.
- Local-first adapter architecture, PoC sequence and privacy constraints documented.

## Documentation consolidation performed
The following eight files were updated from the 19 December 2026 transmission dossier:

- `AGENTS.md`
- `docs/VISION.md`
- `docs/REQUIREMENTS.md`
- `docs/DECISIONS.md`
- `docs/ACCEPTANCE_CRITERIA.md`
- `docs/ARCHITECTURE.md`
- `docs/ROADMAP.md`
- `docs/STATUS.md`

The consolidation:

- restored DEC-001 through DEC-006 and added DEC-012 through DEC-023;
- retained FR-001 through FR-011 and introduced traceable FR-012 through FR-023;
- preserved candidate AC-001 through AC-009;
- documented historical CA families without inventing CA-001 through CA-034 wording;
- preserved the unapproved CA-035 through CA-037 performance proposals;
- introduced candidate T-01 through T-35, all explicitly marked `Not executed`;
- separated validated decisions from proposals, experiments, open questions and test evidence;
- established distinct PoC 1 USB and PoC 2 MCP gates before the MVP.

## Current validated delivery direction
1. PoC 1: TypeScript + Web MIDI, Roland FP-10, USB MIDI, Linux Chrome/Chromium.
2. PoC 2: actual read-only MCP access from ChatGPT to an explicitly authorized capture.
3. MVP only after both risks have been validated with evidence.
4. Bluetooth, mobile, periodic/real-time analysis and outbound MIDI are later increments.

Manual export remains useful but does not constitute PoC 2 success. Capture must remain functional without network, bridge or AI.

## Evidence status
- Automated tests: none run.
- Hardware tests: none run.
- FP-10 USB compatibility: not tested.
- FP-10 BLE compatibility: not tested.
- Web MIDI permissions/support in the target environment: not tested.
- IndexedDB suitability: not tested.
- ChatGPT/MCP account, transport and tool compatibility: not tested.
- Latency, event-loss and timestamp thresholds: not tested and not yet approved.

No candidate criterion is [T] tested.

## Review required before PoC 1
- Shannohar review of all eight consolidated documents.
- ChatGPT review of decision fidelity, traceability and proposed gates.
- Approval or correction of FR-012 through FR-023 and T-01 through T-35 as consolidation identifiers.
- Approval of PoC 1 entry/exit criteria.
- Approval of open tooling choices: runtime versions, package manager, build/test tools and minimal UI approach.
- Confirmation of access to the reference hardware and test environment.
- Agreement on evidence recording and the minimal JSON verification output.

## Open architecture and product details
- Exact timestamp, event, interruption and stable-device identity contracts.
- JSON schema/migrations, SMF conversion and persistence/quota handling.
- Browser-to-MCP bridge, authentication, transport, account availability, hosting and costs.
- Fine-grained consent durations, in-flight revocation and access-log retention.
- BLE timing in the roadmap, support matrix and future native/mobile stacks.
- Performance thresholds CA-035 through CA-037.
- UI framework, build system, package manager, Node/TypeScript versions, repository structure and CI.

## Principal blocking risks
- Web MIDI or permission failure in the real Linux/Chromium environment.
- ChatGPT inability to connect to the intended MCP integration on the user's account/client.
- Unsafe or impractical browser–IndexedDB–MCP bridge.
- Data loss around browser lifecycle, disconnection and persistence quotas.
- Unauthorized disclosure through MCP.

See `docs/ROADMAP.md` for R-01 through R-14 and proposed mitigations.

## Repository note
At consolidation start, all tracked files were clean on `main`; `midi-synapse-transmission-zgpt.md` was an untracked user-provided handoff file. It was read but not modified. No code, `README.md`, `LICENSE` or `.gitignore` change was made. No commit or push was performed.

## Next action
Submit this documentation consolidation and the accompanying Zed report to Shannohar and ChatGPT. Do not begin PoC 1 or PoC 2 until the review explicitly approves the documentation and relevant validation gate.
