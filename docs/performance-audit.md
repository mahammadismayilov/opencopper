# Startup and runtime optimization audit

Five GPT-6 Luna agents, each using high reasoning, independently inspected
font/application startup, shaders/Direct3D, UI/store work, native integration,
and memory/build overhead. The initial audit was read-only. The implementation status below records the
first changes applied after that audit.

The agents inspected source, build metadata, and the existing Windows binary.
There are no native Windows startup, working-set, frame-time, or CPU measurements
from this audit. Linux software rendering and Wine cannot establish timings on
the user's Intel UHD Graphics machine. Operation counts and complexity below
describe the code, not measured speed improvements.

## Applied changes

- Renderer and emoji bytecode is cached by shader module/target in this process.
  Opening more windows and recreating devices reuse owned immutable bytecode;
  device-specific shader objects are still created for each device. Failed
  compilations are not cached. This does not remove first-launch compilation.
- Adapter selection retains the successfully validated Direct3D device and
  context, eliminating the second creation for the selected adapter while
  keeping the enumeration and feature checks.
- Matching notes are grouped by section in one pass using indices, preserving
  section and note order. Rendering clones each matching note once, rather than
  cloning the entire match set and then cloning each row again.
- Animation cleanup builds a set of live note IDs once. Membership checks are
  constant-time on average, replacing the nested full-note scans.

The graphics diagnostic checks cache pointer reuse for all 16 shaders and
repeats initialization against a newly created device. These changes reduce
known repeated work; no native Windows startup or frame-time improvement is
claimed without measurements. Viewport virtualization, off-thread persistence,
search caching, and event-driven native dispatch remain follow-up work.

## Prioritized candidates

| Priority | Current work | Candidate change | Validation needed |
| --- | --- | --- | --- |
| 1 — startup / extra windows | Embedded HLSL is compiled at runtime: 14 renderer shaders for each window, plus two emoji shaders at platform initialization. Opening Settings recompiles the renderer shaders. | Cache bytecode in process by module/target; for faster first startup, evaluate embedding generated release bytecode with reproducible regeneration. Keep shader objects tied to their device. | Cold/warm first-frame timings; settings-window timings; all 16 shader checks; device-loss recovery and stale-cache rejection. |
| 1 — runtime | Motion cleanup scans all stored note IDs once for each motion entry, giving quadratic work when the map contains all notes. | Build an ID set once or remove motion entries when deleting notes. | Compare cleanup with 1k/10k notes, selection and animation changes; preserve note state. |
| 1 — large stores | Every matching note gets a row and Markdown view even when off-screen. Matching notes are cloned, then cloned again for row construction; each section rescans matches. | Viewport-aware rows, fewer clones, and one-pass grouping. Variable row heights and stable scroll position need care. | First paint, scroll, and search with 100/1k/10k notes; selection, edit, merge, attachments, and scroll anchoring. |
| 2 — startup | Adapter probing creates a D3D device, drops the successful candidate, then creates the selected device again. | Return the successful probe's device/context without changing adapter fallback. | Adapter selection, software/unsupported fallback, multiple GPUs, feature levels, and graphics diagnostic. |
| 2 — startup | Renderer resources start at 1×1 and are resized/recreated for the actual window. | Pass initial drawable dimensions into renderer creation. | First-frame size, high DPI, minimized startup, resizing, and device recovery. |
| 2 — runtime latency / idle | Native events are drained by a 100 ms timer: up to 100 ms of bridge latency and ten timer wakes per second. | An awaitable channel or UI-thread dispatch notification. Preserve ownership and event ordering. | Idle CPU/wake counts, hotkey-to-UI latency, capture completion, shutdown, and burst events. |
| 2 — search | Each candidate gets a newly formatted, joined, lowercase string on every search render. | Search fields without joining; cache normalized text only if profiling warrants it, invalidating after edits and attachment changes. | Per-keystroke timings/allocations with common and no-hit queries, Unicode, and long notes. |
| 2 — persistence | Mutations clone and validate the full store, serialize pretty JSON, sync, copy the backup, and replace the file on the UI thread. | Ordered off-thread persistence or a journal, while keeping write/backup/crash guarantees. | Add/edit/complete p50/p95 across store sizes; failures, restart, ordering, backups, and durability. |
| 3 — startup | Store loading/parsing/validation precedes the window; duplicate launches read the store before checking the instance lock. DirectWrite collection creation asks to wait for font downloads. | Acquire the instance lock earlier. Instrument store and DirectWrite phases before considering background loading or disabling font-download waits. | Cold/warm startup, corrupted stores, duplicate launches, missing/cloud fonts, and fallback typography. |
| 3 — drawing | Canvas construction clones all stroke points; painting rebuilds all paths. Closing/attaching leaves the old sketch retained until another sketch opens. | Reuse immutable strokes/paths and clear the sketch after successful attachment. | Long-stroke drawing responsiveness, undo, PNG output, and memory after closing. |

## Source evidence

- [Application startup and render](../src/main.rs): `main`, `Copper::render`,
  `Copper::visible`, `note_motion.retain`, and the 100 ms native-event task.
- [Store loading and commits](../src/model.rs): `Store::open`, `Store::change`,
  `Store::persist`, and `Data::validate`.
- [Windows renderer](../vendor/gpui/src/platform/windows/directx_renderer.rs):
  `RawShaderBytes::new`, `DirectXRenderPipelines::new`, initial resources, and resize.
- [Direct3D adapter/device selection](../vendor/gpui/src/platform/windows/directx_devices.rs).
- [DirectWrite initialization and font resolution](../vendor/gpui/src/platform/windows/direct_write.rs).
- [Native capture and event handling](../src/native.rs), [focus handling](../src/native/panel.rs),
  and [sketch storage/painting](../src/sketch.rs).

## Lower-priority ideas and constraints

The audited Windows release binary was about 14.85 MiB. The profile already
uses thin LTO, one codegen unit, and stripping; changing those without a
measured size/startup gain is a low priority. GPUI's wider image-codec feature
set is a possible size experiment, but removing codecs can break clipboard
or image loading. Linux display features are target-gated and do not directly
inflate the Windows executable.

Keep capture workers disposable: provider fault containment is more valuable
than saving a process launch. Process waits could replace the 25 ms completion
poll and timings could reveal whether file IPC matters. Do not remove clipboard
format preservation, source/focus checks, or the overall timeout to gain speed.

Atlas textures are allocated lazily. There is no measured atlas leak or reason
to preallocate them. Instrument first-frame phases and representative datasets
before larger rendering or storage changes.
