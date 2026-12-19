# Architecture — to be decided

No implementation stack or architecture has yet been formally accepted.

## Design constraints
- Local-first MIDI capture, independent of continuous network access.
- USB and Bluetooth MIDI as connectivity targets subject to host/platform support.
- Optional accounts, temporary data and explicit opt-in saving.
- Eventual bidirectional MIDI.
- AGPL-3.0-compatible dependencies and distribution.

## Architecture research task for Zed agent
Propose at least two viable implementation approaches (e.g. browser-centric with platform limitations versus native or hybrid host bridge) and compare:
- Browser/OS/mobile USB/Bluetooth MIDI availability and permission constraints.
- How a ChatGPT-facing interface or compatible plugin/action would consume captured data.
- Local storage and the 24-hour session expiration model.
- Cross-platform packaging, security, testing, developer experience, and maintenance.
- Separation of capture, session state, and transport into AI integrations.

Do not present unsupported platform claims as established facts. Provide a recommendation and request approval before scaffolding major components.
