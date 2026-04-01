# Agent Core Source (Simplified Edition)

This repository is a simplified extraction from a larger codebase, keeping only source files related to the agent.

Purpose:
- Study bridge + CLI based agent flows
- Understand the session/transport architecture
- Work on core code without unnecessary file clutter

## Contents

### Folders

- `assistant/`
  - Session history read/pagination helpers
  - Example: `assistant/sessionHistory.ts`

- `bridge/`
  - Remote control and session bridge core
  - Auth, session creation, reconnect, poll, heartbeat, and permission callbacks
  - Examples: `bridge/initReplBridge.ts`, `bridge/replBridge.ts`, `bridge/remoteBridgeCore.ts`

- `cli/`
  - Non-interactive runtime flow and messaging layer
  - Structured I/O, remote I/O, handlers, and transport implementations
  - Examples: `cli/print.ts`, `cli/structuredIO.ts`, `cli/remoteIO.ts`

- `buddy/`
  - Optional terminal companion/sprite layer
  - A UX feature independent from the core agent flow

## Short Architecture Flow

1. `cli/print.ts` enters the runtime flow.
2. `bridge/initReplBridge.ts` performs gate/auth checks and selects the appropriate bridge path.
3. The bridge core (`bridge/replBridge.ts` or `bridge/remoteBridgeCore.ts`) manages the session lifecycle.
4. Transports under `cli/transports/` (WS/SSE/POST) handle data transfer.

## About This Simplified Edition

This repo is a lean source package focused on inspection and development.
The following were intentionally removed:
- Documentation and promotional files
- Visual assets
- Other non-source files

## Notes

- Files required to run the full project standalone (build/dependency setup) may be missing in this simplified edition.
- Best use cases in its current form: code review, refactoring, architecture analysis, and modular development.
