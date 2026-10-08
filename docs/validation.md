# Version 0.1.10 validation

The settings gear now opens a separate native GPUI window. General groups
window preferences, Shift capture/toggle gestures, and backup tools. Shortcuts
has its own help tab. Repeated gear clicks focus the existing window; closing
it removes only settings. All views use the same live notes store. Preferences
persist immediately, and the settings view observes changes from the notes
window. Windows associates settings with the stable main HWND as an owned
window so it stays above a pinned notes panel. Main panel shortcuts continue
to target the main window.

Window creation is deferred until the notes entity's update has finished.
The first UI check caught a borrow panic when opening synchronously: GPUI
renders the new window's first frame and reads the notes preferences before
returning. Deferring the creation fixed that failure, and repeated opens now
pass the actual UI checks. New section, completed-note visibility, and manual
clipboard capture remain available in the header's right-click menu.

## Checks completed for 0.1.10

- Eight real Linux settings-window checks: separate window without moving
  notes; repeated-click focus with no duplicate; all three persisted switches;
  shortcut help tab; Escape close with an unsaved draft preserved; close button
  and reopen; section creation from the header menu; persisted preferences
  reflected in the UI after a restart.
- Six real Linux controls checks, including separate settings opening,
  minimize, maximize, restore, drag, and close.
- Nine Linux notes/sketch checks: saving, searching, copying, context menu,
  merging, completion, PNG attachment, and restart persistence.
- Eleven native Win32 checks under Wine, including owned-settings association
  and destruction while preserving the root notes HWND, the absence of a GDI
  region, and the existing gesture/focus regressions.
- Ten Rust unit tests, formatting, and Clippy with app warnings denied.
- Optimized Windows x64 release; PE manifest/embedded-shader/static-CRT checks
  on both executables; Direct3D/DirectWrite and all 16 shaders under Wine.

The new settings UI has been rendered and exercised on Linux. Win32 ownership
and panel operations have been exercised under Wine. Full Windows GPUI UI
verification remains blocked by Wine's missing GetFontSet implementation.
Backups use the existing export/restore implementation; native file-picker
interaction was not exercised in these new UI checks. Screenshots of notes,
General, and Shortcuts are captured from the actual Linux app with disposable
sample data. No Wine-only DLLs ship. CI has not run in this task.

## Retained 0.1.9 edge validation

This release removes the app's GDI rounded window region. The visible shape
now comes exclusively from GPUI's existing transparent, premultiplied-alpha
DirectComposition surface. The 30-DIP corners, one-physical-pixel gray border,
opaque interior, and square maximized edges remain. No shader change or new
blur effect is included. [Microsoft references and implementation](window-edge.md).

## Checks completed for 0.1.9

- Optimized x64 Windows release build with a static CRT.
- Both Windows executables inspected for the Common Controls v6 / DPI manifest,
  embedded shaders, memory compilation, and absence of a separate VC runtime.
- Windows graphics diagnostic under Wine: Direct3D, DirectWrite initialization,
  and all 16 production shader compilation/device-creation paths passed.
- Ten native panel checks under Wine, including the new `GetWindowRgn` check
  that confirms no custom clipping region, actual low-level left/right Shift
  hooks, capture/summon chords, toggle while focused, source focus return,
  preserving a newly focused app, newer summon cancellation, close, and
  rejection of a destroyed source window.
- Ten Rust storage, backup, sketch, preference, and gesture tests.
- Formatting and Clippy with app warnings denied.
- Rendered pixel readback at 150% and 200% on Linux: exactly one physical pixel
  of gray outline on straight edges, transparent exterior, fractional corner
  alpha (65/83 pixels with 22/27 coverage levels), and opaque interior.
- Six actual Linux window-control checks: settings, minimize, maximize,
  restore, header dragging, and close.

The first Linux control run started without waiting for the window manager
and failed its menu-pixel assertion; waiting for the WM's readiness property
resolved it. One native focus sequence timed out when activating the source
window after rapid show/hide. A serial run after the other UI checks finished
passed all ten assertions. That timing-sensitive Wine focus result remains
recorded; it is not evidence of full Windows desktop focus reliability.

## What these checks cannot establish

The pixel checks run on Linux and do not verify Windows desktop composition.
The Win32 panel fixture checks the production native APIs and hooks, but does
not render the GPUI panel. Wine's `IDWriteFontCollection1::GetFontSet` returns
`E_NOTIMPL`, preventing the complete Windows UI test here. The user confirmed that the 0.1.9 window edge is fixed on their Windows desktop.
That confirmation applies to the edge, not to the new settings-window workflow.
The graphics diagnostic verifies initialization and shaders, not compositor
output. No Wine-only DLLs ship. The CI job has not run in this task.

## Retained behavior and earlier evidence

Version 0.1.8 introduced independent left-Shift capture and right-Shift toggle
preferences, default 400 ms tap interval / 500 ms hold limit, cancellation of
mixed sides/modifiers/other keys/long holds, and suppression of injected
input/repeat for gestures. Hook callbacks enqueue intents. Summon focuses the
composer and preserves its draft. Capture results update without activation.
Focus return validates the remembered HWND/process and cancels for new input
or a newer summon. If input tracking fails, explicit focus return is disabled.
Existing version-1 notes load with defaults for new settings. Those changes
remain in this release.

Earlier 0.1.8 desktop checks covered save/search/copy/menu/merge/completion,
sketch attachment, and restart persistence. Its Windows capture checks covered
Unicode selection and clipboard restoration, empty selection, helper failure,
timeout, and a subsequent successful capture. Capture still runs in an
isolated helper with an eight-second timeout, MTA UI Automation and clipboard
fallback. The user's original capture crash was not conclusively reproduced.
An interrupted clipboard fallback can leave captured text on the clipboard.

Earlier rendered control-hover checks verified square button fills clipped to
the shared pill and clearing on pointer exit. The UI retains the compact
search/gear/control row and 180 ms transitions respecting Windows' motion
preference. The current screenshots are from the 0.1.10 Linux alpha-surface readback;
the animation recording is from the actual 0.1.4 Linux app. These are not
screenshots of a verified Windows desktop.

SQLite, shortcut remapping/timing UI, Ctrl+K section switching, and drag
ordering remain later milestones in the technical spec.

## Performance changes after the initial repository push

The following checks passed on the optimization changes: Linux unit tests
(9 model/native tests and 1 sketch test), application Clippy with warnings
denied, the Linux build, and 23 actual desktop assertions (9 note/workflow,
8 settings, and 6 window-control checks). Search, selected-note copying, merge,
completion, sketch PNG attachments, persistence, settings ownership, and
window movement/control behavior were exercised with disposable data.

The Windows graphics diagnostic now checks that all 16 shader bytecode entries
reuse their backing allocation and runs initialization twice in one process
with separate Direct3D devices. See the performance audit for implemented
changes and the remaining candidates; desktop timings on native Windows have
not been measured.

The optimized Windows MSVC build passed. Its standalone graphics check passed
under Wine for Direct3D, DirectWrite, all 16 shader entries, bytecode allocation
reuse, and fresh-device initialization. Both Windows binaries passed manifest,
embedded shader/compiler, and static CRT inspection. Wine validation confirms
these paths execute; it does not establish native Windows UI performance.

## Version 0.1.12 — supplied app icon

The supplied transparent PNG is retained unchanged and converted to a Windows
ICO with 16, 20, 24, 32, 40, 48, 64, 96, 128, and 256 pixel images. Icon group 1
is embedded into both release executables; GPUI window/taskbar icons and the
tray load that resource. The tray keeps a system-icon fallback if loading fails.

The Windows MSVC release build, Linux check, application Clippy, and format
check passed. PE inspection confirms every embedded icon payload matches the
ICO byte-for-byte and retains the Common Controls v6 manifest, embedded shader
path, and static CRT. The release graphics diagnostic passed under Wine.

## Version 0.1.13 — full notes and multiline composer

Notes display their complete text by default; Collapse remains available in the
context menu. Note rows and the composer do not shrink to fit a crowded flex
layout. The composer grows from one to eight lines, then scrolls. Ctrl+Home,
Ctrl+End, and their Shift selection variants are bound for Windows/Linux input.

Three actual X11 multiline checks passed: typing twelve lines with Enter,
navigating to the first and last draft lines, and displaying all twelve saved
lines without Expand while verifying exact stored text. Screenshot/OCR checks
verify the actual display. The nine existing note, search, clipboard, merge,
completion, sketch, and restart checks passed. Linux build, application Clippy,
formatting, the Windows MSVC release build, and executable manifest/icon
inspection passed. These UI checks ran on Linux; native Windows UI behavior
still requires checking the packaged app on Windows.
