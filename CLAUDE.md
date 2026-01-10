# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Quick Start

```bash
# Install dependencies
bun install

# Run the CLI
bun start                              # Show help
bun run canvas/src/cli.ts show demo   # Display a demo canvas
bun run canvas/src/cli.ts spawn demo  # Spawn demo canvas in new tmux pane
```

## Project Overview

Claude Canvas is a TUI (terminal UI) toolkit that enables Claude Code to display interactive terminal-based canvases. These canvases render in tmux split panes and communicate with Claude via Unix domain sockets, allowing Claude to spawn interactive interfaces for emails, calendars, flight bookings, and more.

**Current canvases:**
- **Document**: Email, markdown documents with text selection and editing
- **Calendar**: Month/week view with meeting scheduling and selection
- **Flight**: Interactive flight booking with seat maps and route selection

## Architecture

### Workspace Structure
The root `package.json` is a monorepo that manages the `canvas/` workspace:
- Dependencies in root `package.json` are inherited by the canvas workspace
- Canvas-specific scripts are in `canvas/package.json`

### Core Flow
1. **CLI** (`canvas/src/cli.ts`) — Command parser using commander.js
   - `show` command: Display canvas in current terminal
   - `spawn` command: Launch canvas in new tmux pane
   - `update <id>` command: Send IPC messages to running canvas
   - `selection <id>` / `content <id>` commands: Query canvas state

2. **Canvas Rendering** (`canvas/src/canvases/`) — React components rendered with Ink (TUI framework)
   - Each canvas type (calendar, document, flight) is a React component
   - Components use Ink primitives for terminal rendering (text, boxes, containers)
   - Ink automatically handles reflows and responsive terminal UI

3. **Scenarios** (`canvas/src/scenarios/`) — Interaction modes for each canvas
   - Each canvas can support multiple scenarios (display, edit, booking, etc.)
   - Scenarios define keyboard interactions and state transitions
   - Examples: `meeting-picker` scenario for calendar, `email-preview` for documents

4. **IPC Communication** (`canvas/src/ipc/`) — Bidirectional socket-based messaging
   - Sockets located at `/tmp/canvas-{id}.sock`
   - Canvas → Claude: ready, selected, cancelled, content, selection, error
   - Claude → Canvas: update, close, getSelection, getContent, ping

### Adding a New Canvas Type

1. **Create canvas component** (`canvas/src/canvases/mycanvas.tsx`)
   - Export a React component that accepts props: `id`, `config`, `socketPath`, `scenario`
   - Use the `useIpc` hook for IPC server setup

2. **Register in renderer** (`canvas/src/canvases/index.tsx`)
   - Add case to `renderCanvas()` switch statement
   - Import component and define its config type

3. **Create scenarios** (`canvas/src/scenarios/`)
   - Define scenario files that specify keyboard interactions
   - Register in `canvas/src/scenarios/registry.ts`

4. **Add CLI routing** (`canvas/src/cli.ts`)
   - CLI already dynamically dispatches to `renderCanvas(kind, ...)`
   - Scenarios are passed via `--scenario` option

## IPC Protocol

Complete message types are defined in `canvas/src/ipc/types.ts`:

**Canvas → Claude:**
- `{ type: "ready", scenario: string }` — Canvas initialized, ready for input
- `{ type: "selected", data: unknown }` — User selected/confirmed something
- `{ type: "cancelled", reason?: string }` — User cancelled operation
- `{ type: "selection", data: { selectedText, startOffset, endOffset } | null }` — Text selection response
- `{ type: "content", data: { content, cursorPosition } }` — Document content response
- `{ type: "error", message: string }` — Canvas error occurred

**Claude → Canvas:**
- `{ type: "update", config: unknown }` — Update canvas configuration
- `{ type: "close" }` — Close canvas gracefully
- `{ type: "getSelection" }` — Query current text selection
- `{ type: "getContent" }` — Query current document content
- `{ type: "ping" }` — Health check

## Key Dependencies

- **Bun** — Runtime and build tool (not Node.js)
- **Ink** (`^6.6.0`) — React renderer for terminal UIs
- **Commander** (`^14.0.2`) — CLI argument parsing
- **React** (`^19.2.7`) — Component framework (peer dependency)

## Development Notes

- All code uses Bun's runtime features (no Node.js compatibility layer needed)
- Canvases are React components rendered to terminal, not HTML
- Ink's box/text components automatically handle terminal width/height constraints
- Keyboard input is captured by Ink's key handler in the root component
- Terminal detection (`canvas/src/terminal.ts`) determines if tmux is available for spawning

## Monorepo Details

- Root `package.json` has `"workspaces": ["canvas"]`
- Run `bun install` in root to install all dependencies
- Canvas-specific scripts use `bun run canvas/src/cli.ts`
- Both root and canvas have `tsconfig.json` for type checking
