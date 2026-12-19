# Initial acceptance criteria — midi-synapse

**Status: provisional draft.** These are candidate verifiable scenarios consistent with confirmed directions, not an assertion that the complete acceptance criteria were already approved.

## AC-001 — MIDI input
**Given** a compatible MIDI keyboard connected by a supported transport to the host, **when** the user grants required device permission and starts capture, **then** the host software receives recognizable MIDI input messages without needing to record microphone audio.

## AC-002 — Session capture
**Given** an active capture session, **when** MIDI messages arrive, **then** the application associates incoming events with that session in their arrival order, retaining the timing information needed for agreed use cases.

## AC-003 — Continuous capture
**Given** a session in the capturing state, **when** the user plays over time, **then** events continue being captured without having to initiate each note individually.

## AC-004 — Pause / resume
**Given** a session capturing MIDI, **when** the user pauses, **then** no new played events are added to the recorded capture until resume. **When** capture resumes, **then** new events are appended to the same session. Precise time-gap semantics are TBD.

## AC-005 — Autonomous local operation
**Given** a supported host and already granted local MIDI permissions, **when** the network is unavailable, **then** the local capture workflow can operate without an online service. AI analysis may still require an online connection.

## AC-006 — Temporary retention
**Given** a non-saved session, **when** its retention deadline is reached, **then** its temporary data is deleted or made unavailable according to a documented and testable 24-hour lifecycle. Deadline origin and offline cleanup behavior remain TBD.

## AC-007 — Optional saving
**Given** a temporary session, **when** the user explicitly saves it, **then** it can be retained using a documented local or remote mechanism that requires separate approval.

## AC-008 — Optional account
**Given** a first-time user, **when** they want to perform the supported basic local MIDI capture flow, **then** they are not required to create an account.

## AC-009 — Future bidirectional readiness
**Given** architectural design documentation, **when** an engineer reviews it, **then** it explains how a later outbound MIDI capability could be introduced. Sending MIDI is not an initial-delivery requirement until prioritized.

## Verification planning
For each criterion, define device/browser/OS test matrix, automated tests where feasible, manual hardware tests and evidence. No hardware tests have yet been run.
