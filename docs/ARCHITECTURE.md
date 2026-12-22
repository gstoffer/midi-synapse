# Target architecture — midi-synapse

**Status:** Validated constraints and direction are marked [V]. Detailed contracts are [P], unresolved implementation choices are [O], and unproven integration paths are [E]. No component described here has been implemented or tested.

## Validated direction [V]
- Local-first architecture with an AI-independent core and platform adapters.
- TypeScript + Web MIDI is the PoC 1 implementation direction, not the permanent universal platform.
- First environment: Roland FP-10, USB MIDI, Linux, Chrome/Chromium; Bluetooth follows USB.
- MIDI 1.0 notes, velocities, Control Change and permitted raw data are captured; SysEx is disabled.
- Capture remains autonomous when storage bridges, network, MCP or AI are unavailable.
- Local temporary storage, permanent local library and independent export sit behind a storage abstraction; IndexedDB is the first Web candidate.
- Native JSON and SMF are distinct outputs; JSON is the lossless canonical interchange.
- MCP is the first ChatGPT integration path to validate, with initially read-only tools and explicit authorization.
- On-demand analysis precedes periodic and real-time modes.
- Outbound MIDI is a future isolated capability, not an initial tool.

## Evaluated approaches

| Approach | Outcome |
|---|---|
| Web/PWA only | Useful for rapid PoC 1, but browser/mobile coverage is limited. Retained as the first adapter, not as the universal target. |
| Separate native applications | Potentially stronger platform integration, but too costly as the first experiment. Reconsider per future platform. |
| Local-first core with ports/adapters | Target direction. It preserves capture autonomy, platform evolution and provider independence. |
| Rust core or Flutter/Kotlin Multiplatform | Deferred alternatives. No native/mobile stack has been approved. |

## Logical responsibilities [P within validated boundaries]

```mermaid
flowchart TD
    I[Instrument MIDI: FP-10 reference] -->|USB first; BLE later| A[Web MIDI adapter: PoC 1]
    N[Future native adapters] --> C
    A --> C[TypeScript core: parsing, events, capture, sessions]
    C --> R[Abstract session repository]
    R --> D[IndexedDB candidate for Web]
    C --> S[Native JSON and SMF serialization]
    S --> F[User-controlled local files]
    C --> Q[Bounded incremental session queries]
    Q --> P[Access policy and consent]
    P --> B[Browser-to-MCP bridge: experimental]
    B --> M[Read-only MCP server]
    M -->|Secure transport to validate| H[ChatGPT]
    P -. future .-> X[Other AI/API adapters]
    O[Future MIDI output port] -. not initial scope .-> A
```

The diagram describes responsibilities, not deployed processes. External communication always crosses an access-control boundary. Manual export is an explicit user action and does not prove MCP compatibility.

## Proposed core contracts [P]

| Contract | Responsibility | Must not do |
|---|---|---|
| `MidiInputPort` / `CaptureAdapter` | Device discovery and state changes; deliver received packets and source timestamps. | Perform AI analysis or own session policy. |
| `MidiParser` | Decode supported messages, retain permitted raw bytes and report invalid input. | Destructively rewrite original data or request SysEx. |
| `CaptureSession` | Maintain lifecycle, ordering, pauses, interruptions, chronologies and active note/controller state. | Depend directly on Web MIDI, IndexedDB or an AI provider. |
| `SessionRepository` | Persist, recover, save, expire, purge and read sessions. | Require cloud storage or an account. |
| `SessionExporter` | Round-trip native JSON and produce SMF at the approved milestone. | Treat SMF as the complete canonical session. |
| `SessionQuery` | Return bounded, incremental, stable session views and objective metrics. | Block capture or reveal unauthorized data. |
| `AccessPolicy` | Check client, session, data categories, scope, duration and revocation on every operation. | Infer permission from MIDI access or expose the whole library implicitly. |
| `AnalysisProvider` | Adapt authorized query results to MCP or future providers. | Become part of capture correctness. |
| `MidiOutputPort` | Define a future outbound boundary. | Be exposed during PoCs or initial MVP without a new decision. |

PoC 1 should use simple testable boundaries and must not implement every future contract prematurely.

## MIDI event fidelity

### Validated [V]
- MIDI 1.0 initial scope.
- Notes, velocities and Control Change are interpreted progressively.
- Permitted raw bytes are retained.
- SysEx is disabled and must not be requested or exposed initially.
- Original timestamps are immutable; pause intervals are retained; a compacted chronology is derived rather than rewriting originals.

### Proposed conventions [P]
- Display channels as 1–16 and retain values 0–127 for notes/velocities/controllers.
- Interpret Note On with velocity 0 as Note Off while preserving the raw bytes.
- Recognize CC64 as sustain without making the model instrument-specific.
- Assign a stable per-session sequence number and define deterministic order for equal timestamps.
- Copy received bytes immutably and represent connection events separately from musical messages.
- Retain permitted undecoded messages as raw events.

Illustrative, non-normative structure:

```json
{
  "schemaVersion": "1.0.0",
  "sessionId": "example",
  "events": [
    {
      "sequence": 1,
      "timestampMs": 0,
      "sourcePortId": "local-port",
      "raw": [144, 60, 80],
      "type": "noteOn",
      "channel": 1,
      "note": 60,
      "velocity": 80
    }
  ],
  "pauses": [],
  "interruptions": []
}
```

### Open event questions [O]
Timestamp origin/unit and process-restart segmentation; stable port identity; adapter framing of partial/combined messages; permitted system messages; schema versions and migrations; import validation; capacity limits. A process-monotonic clock must not be presented as continuous across restart. Segments/offsets must preserve original values.

## Session lifecycle

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> CAPTURING: explicit start
    CAPTURING --> PAUSED: voluntary pause
    PAUSED --> CAPTURING: explicit resume
    CAPTURING --> INTERRUPTED: technical incident
    INTERRUPTED --> CAPTURING: authorized safe resume
    CAPTURING --> COMPLETED: explicit finalize
    PAUSED --> COMPLETED: explicit finalize
    INTERRUPTED --> COMPLETED: explicit finalize
    COMPLETED --> EXPIRED: temporary deadline
    PAUSED --> EXPIRED: abandonment deadline
    INTERRUPTED --> EXPIRED: abandonment deadline
```

### Validated rules [V]
- Do not record played musical events during a voluntary pause; preserve pause metadata.
- Keep original elapsed time and derive capture time compacted by voluntary pauses.
- Treat technical interruption as a potentially missing interval, not silence or voluntary pause.
- Preserve received data on disconnection and never invent missing events.
- Automatically resume only when the same instrument is reliably identified, capture remains authorized and no pause/finalization intervened; otherwise ask for confirmation.
- Recover persisted unexpired data after restart, but never restart capture automatically.
- A finalized session cannot resume.

### Edge handling [P/O]
Track held notes and controllers such as sustain across pause boundaries. Any synthetic closure/resynchronization must be distinguishable from real data. The exact synthesis policy, sleep/hidden-tab behavior, interruption during pause, abrupt termination, source change, device identity and simultaneous-session behavior remain open.

## Storage and retention

| Situation | Validated policy [V] |
|---|---|
| Genuinely active capture | Protected from expiration. |
| Finalized, unsaved session | Expires at finalization + 24 hours. |
| Abandoned, unsaved session | Expires at last activity + 24 hours. |
| Explicitly saved session | Local library; no automatic expiry; user deletion required. |
| Expired session | Immediately unavailable and locally purged when execution permits. |
| Exported user file | Independent copy; internal purge does not remove it. |

Progressive persistence and fields equivalent to `createdAt`, `startedAt`, `lastActivityAt`, `completedAt`, `expiresAt` and `savedAt` are [P]. A read must not silently extend expiry. Purge checks at startup, application resume, periodic operation and before read/share/export are [P]. Quotas, profile clearing, write failures and clock changes must produce explicit states rather than false durability claims.

IndexedDB is [V] as the first candidate to experiment with, not a permanent dependency or proof of adequate persistence.

## Serialization

### Validated [V]
- Native JSON is open, documented, versioned and losslessly re-importable for recorded session semantics.
- Standard MIDI File export provides musical interoperability but does not replace JSON.
- Serialization evolves incrementally by milestone.

### Proposed staging [P]
- PoC 1: minimal verification JSON.
- PoC 2: structured query-compatible JSON.
- MVP: complete round-trip JSON and SMF.

JSON should preserve original events, order, pauses, interruptions and metadata. SMF documentation must explain timing/tempo conversion, selected chronology, synthetic events and unrepresentable information.

## AI integration boundary

### Validated [V]
ChatGPT is the first client. MCP has priority, tools are initially read-only, access is explicit, and capture does not depend on the integration. PoC 2 succeeds only when ChatGPT actually retrieves an authorized capture through MCP; manual export is not equivalent.

### Experimental path [E]
Web MIDI and IndexedDB live in the browser, while a local MCP service cannot directly read browser storage. PoC 2 must evaluate a narrowly scoped browser-to-service bridge and a ChatGPT-compatible transport. Account availability, local/private connection support, HTTPS exposure, authentication, hosting and costs must be verified before commitment.

Candidate read-only tools [P]:

| Tool | Indicative purpose |
|---|---|
| `get_capture_status` | Return authorized capture state without exposing unshared data. |
| `list_sessions` | List only authorized sessions. |
| `get_session_metadata` | Return filtered metadata for an authorized session. |
| `get_session_events` | Return authorized events with bounds, cursor and optional time window. |
| `get_session_summary` | Return objective local metrics and disclose gaps. |

No initial MCP tool may start/stop capture, modify/delete sessions or permissions, or send MIDI.

## Privacy and security

### Validated [V]
- Local and denied-by-default sharing.
- MIDI permission is separate from AI-sharing authorization.
- Explicit, granular, limited and revocable access.
- Data minimization, secure communication, local access logging, telemetry off by default and provider transparency.

### Proposed controls [P]
Bind authorization to an identified client and session, data categories and duration. Validate every request server-side. Minimize raw bytes, hardware identifiers, absolute dates and identity. Use authenticated protected transport, schema validation, rate/volume limits and secret-free logs. Access logs record actor, operation, time and decision, not performance content. Revocation blocks future access but cannot delete copies already sent to an external provider.

### Open security choices [O]
Threat model, bridge design, authentication protocol, token rotation, authorization duration, in-flight revocation, log retention/deletion, optional telemetry policy, deployment and applicable regulatory requirements.

## Deployment and tooling choices still open [O]
No UI framework, build tool, package manager, Node/TypeScript version, monorepo layout, test runner, CI platform, mobile/native stack, production host or authentication provider has been approved. These choices require project-owner approval before they are locked in.
