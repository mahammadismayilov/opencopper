# OpenCopper Windows technical specification

Prepared October 3, 2026 against OpenCopper 0.1.7. This is an implementation
specification; the proposed behavior below is not a claim that it already ships.

Milestone 1 is implemented in 0.1.8: separate Shift gestures, independent
enablement, composer focus on summon, capture without activation, and validated
focus return. See [validation.md](validation.md) for checks and remaining Windows
desktop limits. Timing fields persist with legacy defaults; timing/chord editing
and shortcut help remain milestone 2. The baseline audit table below describes
0.1.7 and is retained for comparison.

## Product and architecture

OpenCopper is a local working-memory panel: deliberately capture useful text,
queue prompts, copy them into another application, and mark them done. Notes,
tasks, and prompts share one item type. Capture is explicit; there is no clipboard
history, model, account, telemetry, synchronization, or required network service.

Keep **Rust + GPUI + direct Win32 integration**. Cooper is a useful reference for
interaction and Windows behavior, not a reason to replace the native UI with
Tauri, React, or a WebView. Use GPUI views for the component responsibilities
described below. Retain the embedded Direct3D shaders and static CRT packaging.

## Evidence and reference audit

Inspected Cooper at commit
[`f219f63b874c4b1344988b09f12308cf933161e3`](https://github.com/TouchMyBar/cooper/tree/f219f63b874c4b1344988b09f12308cf933161e3).
Its package/configuration reports version 0.3.75 and Apache-2.0 licensing.
No Cooper implementation code has been imported into OpenCopper.

| Verified Cooper source | Finding and implication |
|---|---|
| [capture.rs](https://github.com/TouchMyBar/cooper/blob/f219f63b874c4b1344988b09f12308cf933161e3/src-tauri/src/capture.rs) | Left Shift double tap captures; right Shift double tap toggles. Tap interval is 400 ms, hold limit 500 ms. Ordinary key presses cancel a tap sequence. |
| Same capture source | Writes a clipboard sentinel, saves only previous text, and leaves captured text on the clipboard on success. OpenCopper should retain its UI Automation path and materialized clipboard backup instead. |
| [panel.rs](https://github.com/TouchMyBar/cooper/blob/f219f63b874c4b1344988b09f12308cf933161e3/src-tauri/src/panel.rs) | Remembers the foreground HWND and restores focus when hiding. Show/hide/toggle operations are dispatched to the main thread. |
| [tauri.conf.json](https://github.com/TouchMyBar/cooper/blob/f219f63b874c4b1344988b09f12308cf933161e3/src-tauri/tauri.conf.json) | Default 380 × 600, transparent, frameless, resizable, always on top, skipped from the taskbar, with shadow disabled. These are Cooper defaults, not established Copper requirements. |
| [db.rs](https://github.com/TouchMyBar/cooper/blob/f219f63b874c4b1344988b09f12308cf933161e3/src-tauri/src/db.rs) | SQLite uses WAL and foreign keys; the model includes sections, items, settings, attachments, and branches. Branches are outside this specification. |
| [Panel.tsx](https://github.com/TouchMyBar/cooper/blob/f219f63b874c4b1344988b09f12308cf933161e3/src/components/Panel.tsx) | The panel-shown event focuses the composer. Section commands and keyboard navigation are handled in the view. |

The supplied research also describes official Copper updates. Treat those as
reported behavior unless corroborated by the primary sources in
[research.md](research.md); this audit did not freshly verify every X post.
Keep Copper, Cooper, and proposed OpenCopper behavior distinct. If reference
code is adopted later, preserve its Apache-2.0 license and required notices.

## Existing implementation versus remaining work

| Workflow | OpenCopper 0.1.7 | Next requirement |
|---|---|---|
| Selection capture | Isolated same-executable worker, UIA MTA, Ctrl+C fallback, eight-second timeout | Broader real Windows provider and clipboard-format validation |
| Clipboard preservation | Duplicates clipboard allocations; restores completed fallback captures unless clipboard changed again | Cover images/files/HTML/RTF, unsupported formats, and interruption; document failure limits |
| Shift gestures | Both Shift keys share one optional capture detector; fixed timing | Separate left capture/right toggle; configurable timing and enablement |
| Summon/hide | Ctrl+Alt+Space and tray summon; close hides; Escape dismisses UI/selection before hiding | Composer focus on summon and explicit previous-app focus restoration |
| Sections | Named sections, active-section headings, move-to menu | `# Name`, `## Name`, and Ctrl+K section switcher |
| Search | Ctrl+K currently focuses text search | Move text search to Ctrl+F when Ctrl+K becomes the section switcher |
| Notes | Markdown, completion, multi-selection, list copy, merge, editing | Persistent drag ordering and keyboard reorder |
| Attachments | File picker and managed local copies | Explorer drops/paste, screenshot paste, thumbnails |
| Source | Stores source window title | Application name/executable plus title; optional source badge |
| Drawing | Pen, rectangles, ellipses, colors, undo, PNG save/copy | Text, arrows, configurable global drawing shortcut |
| Storage | Validated JSON, atomic replacement, previous-file backup, attachment-aware export/import | Versioned migration before adding richer item types/storage |
| Appearance | Inline search/gear/controls, separate settings window, 30-DIP corners, clipped hover fills, animations, 1-physical-pixel gray outline | Preserve these choices while implementing workflow changes |

## Window and focus contract

Retain the current 360 × 640 DIP default and 320 × 500 minimum. Keep the search,
settings gear, and window controls in one row. The gear opens a separate
settings window with General and Shortcuts tabs. Rounded corners remain 30 DIP, square when
maximized; the gray border remains one physical pixel at every DPI. The interior
is opaque, with alpha blending only needed at the outer edge. No acrylic blur.

Support hidden, visible-unfocused, visible-focused, and minimized states. A
right-Shift gesture or summon shortcut brings a hidden/unfocused panel forward;
the same gesture hides a focused panel. Minimize and maximize retain their
existing explicit native commands. Close hides to the tray; Ctrl+Q exits.

Before activation, remember the external foreground HWND **and process ID**.
Never replace this record with OpenCopper's own window. On hide, restore only
if the HWND still exists, still belongs to that process, and is not OpenCopper.
Respect a newer user focus change; do not forcibly steal focus from a third app.
Check the result of `SetForegroundWindow`; failure must leave the application
usable and must not inject input into another target.

Explicit summon focuses the composer and preserves its draft. Escape first
dismisses a popup/editor, then clears selection, then hides on the next press.
Keep that existing layered behavior and explain it in keyboard help. Capture
success should save without stealing focus from the source app; show optional
nonactivating feedback. An explicit summon activates the panel afterward.

An optional companion mode can skip the taskbar and initially place the panel
16 DIP inside the active monitor's **work area**. Do not overwrite a manually
moved/resized window on every summon. Persist geometry, clamp it to connected
monitors, and handle negative monitor coordinates and DPI changes. Preserve
existing always-on-top preferences rather than forcing the setting on upgrade.

## Keyboard state machine

Use `WH_KEYBOARD_LL` for Shift taps and `RegisterHotKey` for ordinary global
chords. The hook must enqueue intents and return promptly; no capture, file IO,
COM calls, or UI work inside it. Ignore injected key events and key repeat.

Maintain side, down time, dirty flag, and last eligible release. A tap requires
matching down/up on one side, release within the hold limit, and no intervening
non-Shift key or opposite Shift press. A second eligible tap on the same side
within the configured interval emits one action and clears the sequence.
Cancel on modifiers, mixed sides, timeout, a long hold, or another key. Holding
both Shift keys must never count as two taps. Preserve normal key propagation.

Suggested defaults: 400 ms between taps, 500 ms maximum hold; expose both in
settings with sensible validated bounds (150–1000 ms and 100–1000 ms).

| Binding | Default action |
|---|---|
| Left Shift × 2 | Capture, independently disableable |
| Right Shift × 2 | Summon/toggle, independently disableable |
| Ctrl+Shift+Space | Capture fallback chord |
| Ctrl+Alt+Space | Summon fallback chord |
| Ctrl+K | Section switcher |
| Ctrl+F | Text search |
| Ctrl+/ | Keyboard help |
| Ctrl+Enter | Save composer; preserve current multiline entry behavior |
| Ctrl+C | Copy selection; normal text-input copy when an input has focus |
| Escape | Dismiss/clear/hide as above |
| Ctrl+Q | Quit |

Make global chords configurable. Register a replacement before releasing its
previous working chord; a conflict must show an error and retain the old binding.
Revert any newly registered chord if settings persistence fails. Warn about
common double-Shift conflicts without blocking users from enabling the gesture.

## Capture and clipboard contract

Retain process isolation: helper mode starts before logging, note-store access,
instance locking, tray creation, or GPUI initialization. Snapshot the foreground
HWND/PID before the gesture changes focus; validate identity and focus again
before injecting Ctrl+C. Reject OpenCopper windows and recognized password
fields. Busy capture requests coalesce rather than running concurrently.

First use UI Automation `TextPattern.GetSelection()` in an MTA apartment. Drop
interfaces before apartment teardown. Failure/unavailable patterns may use the
fallback; a recognized password field must not. Keep current range/response
limits and the eight-second parent timeout. Child crashes/hangs become errors,
never note-process termination. Reset busy state on every exit path.

Before fallback, materialize and duplicate supported clipboard formats under a
bounded backup budget. Text-only backup and a lazy `IDataObject` reference are
insufficient: OpenCopper's earlier OLE-reference restoration failed its Wine
regression. Include Unicode text, HTML, RTF, files, DIB/bitmap data, and supported
custom formats. If backup cannot complete, fail **before Ctrl+C**. Do not place
a sentinel on the user's clipboard.

Observe the sequence number, send Ctrl+C only to the validated source, wait for
a change, read the selection, and restore owned backup allocations. Never
overwrite a subsequent unrelated clipboard update. Delete temporary capture
responses on completion; diagnostics must omit captured text and app titles.

The present worker can be killed after Ctrl+C but before restoration; clipboard
preservation in that case is not guaranteed. A stronger implementation needs a
separate restoration owner that survives the selection-reader worker, with an
explicit sequence/ownership handshake. Do not move unsafe provider calls back
into the notes process to solve this. Specify and validate the interruption
protocol before advertising unconditional preservation. Also distinguish UIA's
zero clipboard mutation from fallback's temporary mutation: clipboard-history
tools can observe Ctrl+C even when the original clipboard is restored.

Collect source PID/title before capture. Query executable metadata with
`OpenProcess(PROCESS_QUERY_LIMITED_INFORMATION)` and
`QueryFullProcessImageNameW`; close handles reliably. Metadata failure must not
discard successfully captured text. Conversation URLs remain outside scope.

## Sections, ordering, files, and drawing

On saving a typed composer entry, an exact first-line command `# Name` creates
or switches to a section; `## Name` creates a subheading in the active section.
Captured external text is never interpreted as a section command. A multiline
Markdown document starting with a heading stays a note. Reject blank/oversized
names and define duplicate matching consistently. Ctrl+K opens a searchable
section switcher, with the same choices available from the menu.

Drag reorder uses stable item IDs and insertion positions. Preview the target,
autoscroll, persist one transaction on drop, and restore the previous order if
persistence fails. A multi-selection moves as a stable block; copied lists use
visible persisted order. Disable drag reorder while searching to avoid ambiguous
hidden positions. Provide keyboard move-up/down as an accessible alternative.

File drops and `CF_HDROP` paste make managed copies; never retain only temporary
Explorer paths. Image paste normalizes supported clipboard bitmaps to PNG.
Validate dimensions, decoded size, file size, and destination paths. Attachments
remain usable without note text. Render thumbnails asynchronously. Preserve
the current 50 MB attachment limit and protect backup/import validation.

Retain the existing drawing editor. Add arrow and text tools later, with undo
and the same PNG save/copy output; a global drawing action opens a GPUI editor.
No HTML Canvas or new browser runtime is required.

## Target persistence schema and migration

Keep JSON in the early focus/keyboard releases. SQLite is the proposed target
for subheadings, ordering, and richer source data; migration is a separate change,
not a prerequisite for fixing focus. Use `rusqlite` with bundled SQLite, WAL,
foreign keys, short transactions, and a serialized background storage executor.
Do not hold a write transaction across native capture or image decoding.

| Table | Fields and invariants |
|---|---|
| `schema_meta` | Schema version; migration history |
| `sections` | UUID `id`, nonempty `name`, integer `position`, `created_at`; unique position |
| `items` | UUID `id`, section FK, `kind` (`note`/`subheading`), `text`, `done`, integer `position`, `source_app`, `source_exe`, `source_title`, `created_at`, `updated_at`; unique `(section_id, position)` |
| `attachments` | UUID `id`, item FK, validated managed filename, display name, MIME type, byte size, position; unique `(item_id, position)` |
| `settings` | Validated JSON values keyed by name; active section references an existing section at the application layer |

Files/images/drawings are attachments on ordinary notes, not competing user-facing
note types. Use transactions to renumber positions without transient uniqueness
collisions. Removing an item does not delete a shared attachment file blindly.

Migration reads and validates existing version-1 JSON, preserves UUIDs and vector
order, copies title-only source into `source_title`, and imports attachments into
rows without moving their files. Missing metadata gets explicit defaults. Build
and validate a new database before switching the active store; retain
`notes.json`, `notes.json.bak`, and an attachment-inclusive backup. Interrupted
migration must be repeatable, never inferred successful from file existence alone.
Keep legacy backup import support and version the new export format. Export a
consistent database snapshot plus referenced attachments, not just a live WAL
database file. Paths and UUIDs retain the existing traversal protections.

## File-by-file delivery order

Each stage must produce a reviewable Windows build with its relevant checks;
avoid changing rendering and capture at the same time as storage migration.
New module names below are proposed, not existing files.

1. **Focus and gesture correctness.** Extract `src/native/panel.rs` and
   `src/native/keyboard.rs` from `src/native.rs`; define panel intents and a
   side-aware tap detector. Update `src/main.rs` summon handling to focus the
   composer and hide handling to restore the validated prior app. Extend
   `src/model.rs` settings with backward-compatible defaults. Check actual
   hide/summon/focus return on Windows, mixed-side taps, repeats, long holds,
   and failed foreground activation.
2. **Shortcut settings and help.** Add `src/ui/shortcut_settings.rs` and
   `src/ui/keyboard_help.rs`; implement transactional registration in the native
   keyboard module. Test chord conflicts, settings restart, and old JSON loading.
3. **Capture hardening.** Extract `src/native/capture.rs` and
   `src/native/clipboard.rs`; retain the existing helper protocol. Extend
   `tests/windows_capture.rs` to cover HTML/RTF, images, files, busy clipboard,
   source/focus changes, unsupported formats, and interrupted restoration.
   Verify Chrome/Edge, VS Code/Cursor, a native editor, and terminal selections
   on Windows. Keep pass/fail/unsupported outcomes separate.
4. **Storage upgrade.** Add `src/storage.rs` and versioned migrations; adapt
   `src/model.rs` while retaining legacy import. Add migration, crash recovery,
   ordering, attachment integrity, and backup round-trip tests before switching
   production persistence.
5. **Sections and ordering.** Add `src/ui/section_switcher.rs` and
   `src/ui/note_list.rs`; update composer parsing in `src/main.rs`. Implement
   persisted reorder and keyboard alternatives, then verify restart and copy
   order. Extract views incrementally rather than rewrite the whole UI.
6. **Source badges and attachments.** Add `src/native/source.rs` and
   `src/ui/attachments.rs`; implement file/image paste/drop and bounded thumbnail
   loading. Verify managed copies survive source-file deletion and backup restore.
7. **Drawing additions.** Extend `src/sketch.rs` with arrows/text and register
   the drawing action through the same configurable shortcut mechanism.
8. **Release verification.** Retain `scripts/verify-windows.py`, the graphics
   diagnostic, extracted-ZIP checks, desktop/chrome smoke scripts, and clear
   license inventory. Update `docs/validation.md` with what actually ran. A full
   Windows desktop smoke test is required before claiming Windows interaction
   reliability; Linux rendering and Wine checks alone do not establish it.

The first milestone is dependable capture → summon → type/save → hide → return
to the original app. Database expansion, thumbnails, and drawing additions must
not delay that interaction fix.
