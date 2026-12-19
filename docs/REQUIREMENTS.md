# Functional requirements — midi-synapse

**Status:** initial functional scope from confirmed project discussion; precise transport/protocol/platform support to be specified.

| ID | Requirement | Status |
| --- | --- | --- |
| FR-001 | Provide an open-source, free universal MIDI interface. | Confirmed |
| FR-002 | Receive MIDI input originating from a musical instrument connected to a computer or smartphone, with USB/Bluetooth as target connectivity modes. | Product goal; technical compatibility TBD |
| FR-003 | Allow MIDI capture for a defined session. | Confirmed |
| FR-004 | Allow continuous capture while a session is active. | Confirmed |
| FR-005 | Capture must operate autonomously on the local device, without requiring an active network connection. | Confirmed |
| FR-006 | Allow pause and resume of an active capture. | Confirmed |
| FR-007 | Sessions are temporary by default, with optional explicit saving. | Confirmed |
| FR-008 | Apply a 24-hour temporary retention policy; exact starting point, expiration behavior, and offline enforcement are to be defined. | Confirmed duration; semantics TBD |
| FR-009 | User account is optional. | Confirmed |
| FR-010 | Design for eventual bidirectional MIDI communication. | Confirmed long-term direction; not necessarily MVP |
| FR-011 | Publish under GNU AGPL version 3. | Confirmed |

## Out of scope until approved
- Specific operating systems, browsers, and smartphone platforms, including guaranteed iOS/Android Bluetooth MIDI interoperability.
- Precise MIDI event schema, timing precision, transport and buffering strategy, MIDI 1.0 versus MIDI 2.0 support.
- Real-time bidirectional implementation in the first release.
- Direct injection of MIDI into a ChatGPT chat session without a compatible application integration.
- Cloud hosting, account system, synchronization, remote storage, database technology, and framework selection.

## Open questions
1. Exact supported platform matrix for initial release.
2. Meaning and lifecycle of a 24-hour temporary session (creation, finalization, expiry, user deletion).
3. What constitutes a saved session, and where does it live?
4. How the captured MIDI reaches AI systems: local application, browser bridge, remote service, tool connector, etc.
5. Which MIDI event types and fidelity are required for an initial useful demonstration?
6. Permission prompts, security/privacy boundaries, and instrumentation/diagnostics requirements.
