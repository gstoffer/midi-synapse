# Product vision — midi-synapse

**Status:** project direction validated; implementation architecture pending.

midi-synapse aims to be a **free and open-source universal MIDI interface**, connecting MIDI-capable musical instruments to software and AI-assisted tools. The motivating use case is capturing note events from a keyboard (such as a digital piano) connected to a computer or smartphone by USB or Bluetooth so that an AI-assisted learning experience can analyze the performance.

## Intended outcomes
- Access incoming MIDI data from supported instruments and expose it to an application or assistant through an integration to be designed.
- Support local, autonomous capture that does not require continuous network connectivity.
- Record MIDI activity continuously within an active capture, while offering pause and resume.
- Keep sessions temporary by default, with optional saving.
- Design toward eventual bidirectional MIDI communication.
- Keep participation free and account creation optional.

## Important boundary
This vision **does not imply** that a ChatGPT conversation or Zed agent can directly access USB/Bluetooth hardware or MIDI streams. The host-side capture mechanism and ChatGPT integration need an explicit technical design, compatible permissions, and testing.
