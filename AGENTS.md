# Instructions for AI coding agents — midi-synapse

## Product context
midi-synapse is a free, open-source universal MIDI interface intended to bridge MIDI instruments and AI-assisted experiences. ChatGPT is the first integration target, not the only provider. The initial validation environment is a Roland FP-10 connected by USB MIDI to Linux with Chrome/Chromium; Bluetooth and mobile follow progressively. Capture is local-first, with eventual bidirectional MIDI.

## Source hierarchy
Before proposing or implementing work, read:

1. `docs/DECISIONS.md` — binding decisions DEC-001 through DEC-023.
2. `docs/REQUIREMENTS.md` — traceable requirements derived from those decisions.
3. `docs/VISION.md` — validated product direction and boundaries.
4. `docs/ARCHITECTURE.md` — validated target constraints plus clearly marked proposals and open choices.
5. `docs/ACCEPTANCE_CRITERIA.md` — candidate scenarios and test evidence status.
6. `docs/ROADMAP.md` — approved phase ordering and proposed validation gates.
7. `docs/STATUS.md` — current handoff and work state.

When sources conflict, preserve validated decisions and report the conflict. Do not replace a validated decision with a technical preference.

## Status vocabulary
- **[V] Validated:** explicitly approved and binding.
- **[P] Proposed:** a recommendation or candidate detail requiring review.
- **[O] Open:** unresolved and requiring an explicit decision.
- **[E] Experimental:** feasibility must be demonstrated.
- **[T] Tested:** supported by reproducible evidence. No PoC or hardware result may be marked tested without that evidence.

A long-term validated goal is not automatically an MVP requirement. A candidate acceptance scenario is not a successful test result.

## Validated delivery constraints
- DEC-001 through DEC-023 are binding and must retain their identifiers.
- The target architecture is local-first with a platform-independent core and adapters.
- PoC 1 validates TypeScript, Web MIDI, Linux, Chrome/Chromium, Roland FP-10 and USB MIDI before Bluetooth.
- PoC 2 separately validates read-only MCP communication with ChatGPT before the MVP.
- Manual export remains available but does not count as successful MCP validation.
- Capture must remain autonomous if the network, MCP bridge or AI client is unavailable.
- SysEx is disabled for the initial scope; MIDI 1.0 notes, velocities, Control Change and permitted raw data are in scope.
- Accounts, cloud synchronization, production hosting, mobile stacks, outbound MIDI, continuous AI analysis, MIDI 2.0 and a definitive UI/build stack are not approved for initial implementation.

## Agent workflow
1. Review the repository and all source documents before editing.
2. Present a short plan and distinguish validated requirements from proposals and assumptions.
3. Request project-owner approval before locking an open architecture choice, including UI framework, build system, package manager, Node/TypeScript versions, native/mobile stack, browser-to-MCP bridge, authentication, hosting, persistence details or deployment.
4. Implement only the approved phase, in small independently testable increments.
5. Do not begin PoC 1 or PoC 2 until the documentation consolidation is reviewed and approved.
6. Never claim MIDI-device access, ChatGPT/MCP compatibility, latency, data fidelity or successful hardware tests unless actually verified with recorded evidence.
7. Document commands, environments, results, limitations and decisions; update `docs/STATUS.md` after changes.
8. Avoid mandatory accounts, cloud capture, paid capture dependencies, remote storage or longer default retention without approval.
9. Preserve GNU AGPL-3.0 licensing and review dependency compatibility.
10. Do not commit, push, publish or deploy unless explicitly requested.

## Coordination
ChatGPT in the design conversation maintains functional direction; the Zed agent develops and tests approved increments. GitHub files, issues and pull requests are the shared record. Conversation contexts are not automatically synchronized, so decisions must be recorded in the repository before they are treated as durable project direction.

## Immediate task
Consolidate and review the eight project documents only. Do not implement PoC 1 or PoC 2 until Shannohar and ChatGPT approve the consolidated documentation and validation gates.
