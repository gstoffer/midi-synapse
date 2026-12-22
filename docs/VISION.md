# Product vision — midi-synapse

**Status:** [V] Product direction validated by DEC-001 through DEC-011; delivery strategy constrained by DEC-012 through DEC-023.

## Purpose
midi-synapse is a **free and open-source universal MIDI interface** connecting musical instruments to software and AI-assisted experiences. ChatGPT is the first integration target, but the product and core data model must remain independent of any single AI provider.

The system receives MIDI events from an instrument connected by USB or Bluetooth to a computer and, progressively, to mobile devices. Capture remains local and autonomous. Users control whether temporary performances are saved or shared. The architecture prepares eventual bidirectional MIDI communication without making outbound MIDI an initial delivery requirement.

## Reference use case
Shannohar plays an exercise on a Roland FP-10. midi-synapse receives the digital performance events, preserves authorized raw data and interpreted notes, velocities and controllers locally, and lets ChatGPT consult an explicitly authorized session to provide feedback on demand.

The first feasibility environment is intentionally narrow: Roland FP-10, USB MIDI, Linux and Chrome/Chromium. Bluetooth, other operating systems, mobile devices, periodic analysis, real-time interaction and outbound MIDI are later increments subject to separate validation.

## Validated outcomes
- Provide a universal interface through progressive platform adapters rather than promise immediate support for every device or platform.
- Keep the software open source, free for local capture and licensed under GNU AGPL-3.0.
- Capture MIDI continuously within an active session, with pause and resume.
- Operate locally without requiring a network, AI provider, cloud service or midi-synapse account.
- Keep sessions temporary for 24 hours according to the validated lifecycle, unless the user explicitly saves them.
- Preserve data fidelity through permitted MIDI 1.0 raw messages and progressive interpretation.
- Validate real read-only communication with ChatGPT through MCP before the MVP, while retaining manual export and future provider adapters.
- Apply Privacy by Design: no sharing without explicit, limited and revocable authorization.
- Prepare, but do not initially deliver, bidirectional MIDI communication.

## Product boundaries
midi-synapse is not:

- merely a file exporter; direct, authorized AI consultation is an essential goal, while export remains an independent fallback;
- an audio recorder requirement; MIDI describes digital performance events and does not capture the piano's sound;
- a cloud service required for capture;
- a promise of universal compatibility in the first release;
- a promise that ChatGPT, Zed or a remote conversation can directly access local USB or Bluetooth hardware;
- a promise of spontaneous real-time AI analysis; the first target is analysis on demand;
- a system that can reliably infer fingering, posture or musical intent from MIDI alone;
- an initial outbound MIDI controller, mobile application, account system or cloud synchronization service.

## Success progression
1. Demonstrate local USB MIDI capture in the validated reference environment.
2. Demonstrate that ChatGPT can retrieve an explicitly authorized capture through a read-only MCP integration without blocking capture.
3. Build an MVP with resilient sessions, retention, local saving, round-trip JSON and Standard MIDI File export.
4. Expand compatibility and interaction modes only with recorded evidence and additional decisions.

No PoC, hardware compatibility, ChatGPT integration or performance result is currently claimed as tested.
