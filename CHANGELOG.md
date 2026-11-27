# Changelog

All notable changes to the OpenChat extension are documented here.

## [0.4.0] - 2026-11-27

### Added

- Queued messages are visible above the composer while OpenCode is working, with their delivery mode (`steer` / `queued`) and a button to remove them. A new delivery selector chooses between *Steer now* (inject into the current turn) and *Queue* (send after it).
- The model and agent dropdowns now follow the selected session: each session keeps its own model and agent, and switching sessions restores them.

### Fixed

- Markdown rendering now supports tables (with column alignment), ordered and unordered lists, blockquotes, horizontal rules and strikethrough, so tables in responses are readable.

## [0.3.0] - 2026-11-13

### Added

- Send messages while the model is working. They are delivered as a `steer` to the current turn, and the Send button stays available next to Stop.
- Mention files with `@` in the composer: an autocomplete list of workspace files, and the selected file is attached to the message (like the paperclip).

## [0.2.2] - 2026-10-30

### Fixed

- The active editor context (file, line and selection) was sometimes not sent with the prompt. The initial context received on startup was not stored, and the context is now read fresh at send time. The prompt also labels it explicitly as `Active file:`.

## [0.2.1] - 2026-10-23

### Fixed

- The question form's dropdown closed by itself a couple of seconds after opening it. The panel no longer re-renders or reorders the form while it is open, and it avoids re-writing unchanged messages.

## [0.2.0] - 2026-10-23

### Added

- Answer interactive questions from agents (e.g. the plan agent) directly in the panel. OpenCode asks via its form API, so the chat now renders the question with its fields — text, select, number, checkbox, multiselect and external links — and a Submit/Cancel action.

## [0.1.1] - 2026-10-22

### Fixed

- Long sessions (more than 200 messages) stopped showing new messages. The message list now fetches the newest page instead of the oldest, so your prompts and the replies always appear.
- The event stream now reconnects if it goes silent for a while (idle watchdog) instead of leaving the panel frozen.

## [0.1.0] - 2026-10-20

### Added

- Session list is now scoped to the current workspace (only sessions from the open folder are shown).
- Rename sessions from the panel (✏️ button next to the session picker).
- "Thinking" indicator while the model is working.
- Toggle to show or hide the model's reasoning ("Thinking" button).
- Diagnostics in the **OpenChat** output channel (server URL, init summary, prompts, event stream).

### Fixed

- Sending a message with no active session was silently ignored; it now creates a session on the fly or reports a clear error.

## [0.0.1] - 2026-10-19

### Added

- Native chat panel in the Activity Bar with automatic editor context (active file, cursor line and selection).
- Attach files to a prompt via the 📎 button (sent as real file parts).
- Session management: list, create, switch and delete.
- Model and agent selection per session.
- Streaming responses with markdown rendering, code copy/insert and file links.
- Changed-files panel with side-by-side diff.
- Session revert and permission prompts.
- CLI pre-validation: checks that OpenCode is installed and is v2 before starting the server.

### Changed

- Migrated from the OpenCode v1 HTTP API to the v2 API (`/api/*`) with Basic auth.
- Replaced the OpenCode SDK client with a small built-in HTTP client based on `node:http`.
