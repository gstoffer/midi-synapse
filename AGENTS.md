# Instructions for AI coding agents — midi-synapse

## Product context
midi-synapse is a free, open-source universal MIDI interface intended to bridge MIDI instruments and AI-assisted experiences. The initial user scenario is receiving MIDI from a keyboard connected by USB or Bluetooth to a computer or smartphone, with an eventual bidirectional MIDI path.

## Sources of truth
Read `docs/VISION.md`, `docs/REQUIREMENTS.md`, `docs/DECISIONS.md`, `docs/ACCEPTANCE_CRITERIA.md`, and `docs/STATUS.md` before proposing an implementation. Treat confirmed decisions as binding. Treat proposals, open questions, and example acceptance scenarios as unapproved until confirmed by the project owner.

## Agent workflow
1. Review the project docs and repository before editing code.
2. Present a short implementation plan and explicitly distinguish confirmed requirements from assumptions.
3. For architecture-altering choices (runtime, language, frontend framework, host integration, backend, MIDI transport, persistence, authentication, deployment), propose alternatives and request project-owner approval before locking them in.
4. Implement small, independently testable increments; use branches and pull requests when possible.
5. Never claim access to MIDI devices or successful hardware tests unless actually verified.
6. Document test commands, limitations, and design decisions; update `docs/STATUS.md` with completed work and next steps.
7. Avoid adding mandatory accounts, cloud capture dependencies, paid services, or longer default session retention without approval.
8. Follow the repository's GNU AGPL-3.0 license.

## Coordination
ChatGPT in the design conversation maintains the functional direction. The AI agent in Zed develops and tests. GitHub files, issues, and pull requests are the shared record; chat contexts are not automatically synchronized.

## Immediate task
Do NOT begin a major implementation solely based on this documentation. First inspect the docs and propose an architecture/options report for review.
