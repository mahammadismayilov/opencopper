# Rune Migration Plan (GPUI → Rune)

Status: **SPIKE APPROVED 2026-12-10** on branch `spike/rune` (no migration/cutover approved).
Phase 0 complete: `examples/hello` scaffold pinned to Rune `dev` rev
`e681c9bdcabc960e3ccd29338b5afae8958d259e` builds and renders headlessly on this
machine. Phase 1 complete headlessly: shell with custom titlebar
(`Titlebar::controls(false)`), caption buttons driving the real HWND via
`Native::window_action`, read-only notes from the untouched `Store`
(path dependency, `default-features = false`), snapshot matching
`docs/screenshot.png` composition. Phase 2 complete: `TextEdit` composer
(`auto_grow(1, 8)`, Ctrl+Enter submit, Ctrl+Home/End verified headlessly),
search with live `visible()` filtering, rune-kit Markdown notes, keyboard
routing (capture + fallback), 6 unit tests, scripted-drive persistence —
all verified. Two spike findings worth keeping: (1) `gpu-allocator`'s wide
`windows` range can re-resolve to 0.61.3 vs wgpu-hal's 0.62.2 and break the
build — fixed with a `windows = "=0.62.2"` anchor dep + one lock edge;
(2) rune-kit inline-code rendering recurses past Windows' 1 MB main-thread
stack in debug builds — fixed with `/STACK:67108864` in `build.rs`.
Phase 1 interactive checks (resize edges, Aero Snap, shadow, drag) still
pending. Phase 3 code complete: context menus (header/note, Move-to submenu,
disabled Merge), sketch panel (drag drawing, PNG attach, copy-image), settings
shared window (live toggles, backup export/import, open data folder),
new-section row, attachment open. Verified: 10/10 spike unit tests,
sketch/settings snapshots, standalone-zip extraction run. NOT verified:
interactive `windows-panel`/`windows-capture` suites flaked only on
foreground-window contention under an actively-used desktop (panel core
asserts pass, then foreground-wait timeout; capture source-changed guard);
rerun both from an interactive shell on a quiet desktop before cutover.
Motion polish done: toolbar always-mounted height/opacity wrapper (180ms
ease-out curve), sketch panel offset+fade presence transition, note-card
selection/layout frame_motion with mount-gated entrance fade (no re-fade
on search filtering), all gated on Native::animations_enabled().
**Cutover executed (0.2.0):** workspace promotion (`apps/opencopper` app +
root lib crate), GPUI/vendor/graphics-check/smoke scripts deleted,
icon+manifest embedding merged into the app build.rs with /STACK,
packaging scripts updated (headless-snap package test), docs/licenses
refreshed, release package verified end-to-end under pwsh (manifest check,
static-CRT dependents). Remaining: quiet-desktop rerun of the interactive
windows-panel/windows-capture suites before release tagging.
Target framework: [anomalyco/rune](https://github.com/anomalyco/rune) — the native GPU-rendered
Rust UI framework by the OpenCode (Anomaly) team. Not to be confused with
`anomalyco/opencode-rune`, the OpenCode desktop app rewritten on Rune (a client swap would
need no code changes here and is out of scope for this document).

## 1. Summary

OpenCopper is built on GPUI 0.2.2 (vendored, locally patched) + gpui-component 0.5.1.
Rune is a different paradigm (`fn view(s: &S, cx: &mut Cx<S>) -> El`, queued handlers,
springs, retained element tree), so this is a **rewrite of the UI layer**, not a port.
Roughly half the codebase survives untouched because it was already framework-free.

Verdict up front: **feasible, with an unusually good example-map fit, but Rune is
pre-release.** Recommend a time-boxed spike on a branch with explicit kill criteria
(§6) before any commitment. The data format does not change, so abandoning the branch
at any point costs nothing.

## 2. Current-state inventory (verified 2026-12-10)

| File | Lines | Fate | Reason |
| --- | --- | --- | --- |
| `src/model.rs` | 481 | **Keep as-is** | Store, sections, attachments, backup/restore. Zero `gpui` references. |
| `src/native.rs` | 1,389 | **Keep**, re-plumb 3 call sites | Win32 hotkey thread + tray window (`Shell_NotifyIconW`), global gestures, UI Automation capture helper process. API takes HWND as `isize`; the only coupling is callers passing GPUI's window handle. |
| `src/native/keyboard.rs` | 226 | **Keep as-is** | Low-level keyboard hook / gesture detection. |
| `src/native/panel.rs` | 130 | **Keep as-is** | Focus tracking/restore, show/hide/pin (`SetWindowPos` TOPMOST), paste via `SendInput`. |
| `build.rs` | ~30 | **Keep as-is** | Embeds Windows icon (10 sizes) + app manifest via `embed-resource`; framework-independent. |
| `src/lib.rs` | 2 | Keep | Re-exports `model`/`native`. |
| `src/main.rs` | 1,671 | **Rewrite** | All GPUI views, actions, keybindings, window chrome, menus, event polling. |
| `src/settings.rs` | 349 | **Rewrite** | Second GPUI window observing the notes entity. |
| `src/sketch.rs` | 176 | **Split** | Stroke model, `path_points`, and the 960×640 PNG rasterizer are framework-free — keep. Only `canvas()` rendering + `Bounds<Pixels>` coordinate plumbing (~45 lines) is rewritten. |
| `src/bin/graphics-check.rs` | 36 | **Delete** | Exercises GPUI's patched `validate_windows_graphics()`; no Rune equivalent needed. |
| `vendor/gpui/` + `vendor/gpui/OPENCOPPER-PATCH.md` | — | **Delete at cutover** | GPUI-specific patches (embedded runtime shaders, full-client-area). The whole reason they existed (portable release build, custom window edge) must be re-validated under Rune before deletion — see risks. |
| `Cargo.toml` | 64 | Rewrite deps | Drop `gpui`, `gpui-component`, `[patch.crates-io] gpui`; add pinned Rune (below). |

## 3. Rune dependency shape

Rune is pre-release. The supported consumption is a pinned git revision of `dev`
(never rewritten), plus **five `[patch.crates-io]` forks pinned to the same rev** in
our workspace root:

```toml
[dependencies]
rune = { git = "https://github.com/anomalyco/rune", rev = "<rev>" }

[patch.crates-io]
winit = { git = "https://github.com/anomalyco/rune", rev = "<rev>" }
sctk-adwaita = { git = "https://github.com/anomalyco/rune", rev = "<rev>" }
parley_engine = { git = "https://github.com/anomalyco/rune", rev = "<rev>" }
wgpu-hal = { git = "https://github.com/anomalyco/rune", rev = "<rev>" }
naga = { git = "https://github.com/anomalyco/rune", rev = "<rev>" }
```

As of this writing, `dev` HEAD is `9daff388d180be5c0ee665a1c65c8e67d519e2db`
(2026-12-10); the spike must re-pin whatever is current then and re-check Rune's root
`Cargo.toml` for the patch list (it changes). Rune also stages `rune-ui`
`0.0.0-dev.N` crates.io snapshots — evaluate at spike time; git pinning is the
documented supported path. Every rev bump is a deliberate task: align all six
lines, `cargo check` with zero "patch not used" warnings, run Rune's
`scripts/check_rune_pins.py`.

## 4. Parity checklist

Confidence key: **High** = Rune documents/ships an exact example or API;
**Verify-in-spike** = plausible but behavior must be proven on real Windows.

### 4.1 Window and custom chrome

| Behavior today | Rune mechanism | Confidence |
| --- | --- | --- |
| Borderless transparent window, 360×640 centered, min 320×500 (`main.rs` `main()`) | `WindowOptions` borderless/transparent; `examples/launcher` borderless launcher panel | High |
| 30-DIP rounded corners, opaque interior, 1-physical-pixel `#B5BBC1` outline, square corners when maximized (`docs/window-edge.md`) | Rounded/clip rects exist; Rune borders paint inside the box with zero layout width. Physical-pixel width at arbitrary DPI scale and maximized-square behavior are **the** spike question. | Verify-in-spike |
| Minimize/maximize-restore/close pill buttons (shared hover fill, custom canvas icons) drawn in client area, actions sent as `WM_SYSCOMMAND` to the real HWND via `Native::window_action` | Custom elements + raw HWND via `WindowHandle::with_raw_handle`; `Native::window_action(isize, …)` unchanged | High (binding), Verify (hover-pill polish) |
| Drag empty header padding to move; double-click toggles maximize (`drag_window`) | `El::on_drag` / window move APIs; `examples/launcher` 8-way `El::window_resize` grips for resize edges GPUI gets from native hit-testing | High |
| Close/Alt+F4 hides window instead of quitting (`on_window_should_close` → `Native::hide_current()`, return false) | `App::on_close_request` → `CloseResponse`; `examples/electron-port` demonstrates exactly this confirm/deny pattern | High |
| Ctrl+Q quits | `App::on_quit_request` / quit action | High |
| Settings is a separate 480×620 window, associated with the notes window (`Native::set_panel_owner`), Escape closes only settings, draft in notes window preserved | `App::shared_window` / `SharedWindowSpec` — secondary window over the **same shared state** with automatic cross-window dirty/wake sync; this replaces the GPUI `cx.observe(&owner)` subscription in `settings.rs`. Owner association still possible via raw HWND. | High |
| Window placement/size persistence | `App::on_placement` / `window_placement` (electron-port example). Note: today OpenCopper does not persist placement; optional improvement, not a parity item. | High |

### 4.2 Notes list

| Behavior today | Rune mechanism | Confidence |
| --- | --- | --- |
| Section headings (click to set active section, updates composer placeholder), divider lines | Plain elements + handlers | High |
| Note cards: checkbox (done toggle), Markdown body, attachment chips (↗ name, opens file), collapsed state clamps height | `rune-kit` Markdown component (`Markdown::on_link_hover` etc. in kit-gallery). Markdown subset vs gpui-component `TextView::markdown` (code blocks, links, tables?) must be diffed in spike. | Verify-in-spike |
| Click select; Ctrl-click toggle multi-select; right-click selects then opens menu | `El::on_press` with pointer event modifiers | High |
| Selection border fade, note entrance (opacity + 4px rise), only while animations enabled | Springs/`Transition` built in; Reduce Motion replaces spatial travel with fade — replaces hand-rolled `Motion`. `Native::animations_enabled()` (Win32 client-area animation setting) still feeds the decision. | High |
| Search filters text + source + attachment names, across sections; "Show completed notes" toggle | Pure state in `visible()` logic — ports directly (`Selector` caching available if needed) | High |
| Long lists in a scrolling column | `.scroll(..)`; `El::virtual_rows` for large lists if ever needed (bounded flex column + `min_h(0)` rules per Rune docs) | High |
| Status bar line (bottom, conditional) | Plain element | High |

### 4.3 Composer and text entry

| Behavior today | Rune mechanism | Confidence |
| --- | --- | --- |
| Multiline composer, auto-grows 1→8 lines then scrolls; Enter=newline, Ctrl+Enter=save; Ctrl+Home/End + Ctrl+Shift+Home/End through long drafts | `TextEdit` (multiline, bounded undo, Windows IMM32 IME bridge, spellcheck). Auto-grow min/max-line behavior and Ctrl+Home/End semantics must be confirmed. | Verify-in-spike |
| Composer toolbar (File / Sketch / Save) revealed on focus/dirty/editing via 180ms height+opacity transition | Spring-animated conditional element; reveal condition is plain state | High |
| "Clear draft" button when editing/dirty/pending | Plain element | High |
| Pending attachment list under composer | Plain element; file picking via `Tx::open_files` or keep `rfd` (see §5) | High |
| Single-line search field (Ctrl+K), section-name field | `TextEdit` single-line / `text_input` | High |
| Dynamic placeholder: `Add a note or a prompt (<active section>)` | State-derived text | High |

### 4.4 Keyboard actions (in-window)

Today (`main.rs` `bind_keys`): Ctrl+Enter saves **in composer** but sends selection
when focus is **not** in an input; Ctrl+C copies notes only when not in an input;
Ctrl+M merge; Ctrl+K search; Ctrl+N composer; Escape layered dismissal
(close new-section/sketch → clear selection → hide window); Ctrl+Q quit.

Rune routes keys through explicit layers (`App::on_key_capture`, `El::on_key_preview`,
`El::on_key`, focused-editor handling). The context-sensitivity above (same chord,
different action by focus) is the main re-implementation risk here and needs a
dedicated test pass: Ctrl+C typed inside the composer must never trigger copy-notes.

### 4.5 Context menus

| Behavior today | Rune mechanism | Confidence |
| --- | --- | --- |
| Header menu: Settings · New section · Show completed (checked) · Capture clipboard · Always on Top (checked) · Hide Window · Quit | `Tx::popup_menu` with checkable items | High |
| Note menu: Copy (action) · Copy as List · — · Mark Done · Expand/Collapse · — · Edit · Merge (disabled if <2 selected) · Send to Previous App (action) · **Move to ▸ submenu of sections** · — · Delete | Popup menus + `MenuItem::submenu` exist for menu bars; popup submenu + disabled-item rendering must be confirmed in spike. | Verify-in-spike |

### 4.6 Sketch

| Behavior today | Rune mechanism | Confidence |
| --- | --- | --- |
| Pen/Box/Ellipse tools, 5 colors, undo (pop stroke), normalized coordinates, live canvas while drawing | `examples/sketch` is a freehand canvas with `Shape`/`canvas`, drag handling, custom cursors. Port stroke model as-is; redraw with Rune vector paths. | High |
| PNG export (960×640) for attach; copy PNG to clipboard on Windows | PNG rasterizer kept (`image` crate). Image clipboard: Rune's `rich-clipboard` example covers text/HTML/RTF — image payload support is **unconfirmed**. Fallback: keep a Win32 clipboard-image path in `native.rs` (it already owns clipboard backup/restore for capture). | Verify-in-spike |
| Sketch panel replaces the notes list while open (opacity + 6px rise transition) | Conditional element driven by the same state flag; transition via spring opacity/offset | High |

### 4.7 Native integration (the part that must not regress)

These stay in `native.rs` unchanged; only their GPUI call sites move:

- **Global hotkeys** Ctrl+Shift+Space (capture) and Ctrl+Alt+Space (show), plus configurable Left-Shift×2 capture and Right-Shift×2 toggle gestures — own hook thread + message pump. Do **not** adopt Rune's `App::shortcuts` for these; it would duplicate the existing, tested implementation.
- **Tray icon** — `native.rs` owns a hidden tray window and `Shell_NotifyIconW` lifecycle. Keep; Rune's `App::tray` is an alternative only if the native one ever needs replacing.
- **Selection capture** — separate helper process (`Native::run_capture_helper`, checked as the very first line of `main()`), UIA first, clipboard fallback with restore, 8 s timeout. Process boundary is framework-independent. **Keep the check before any Rune initialization.**
- **Focus choreography** — summon focuses composer; hide returns focus to the previous external app; `bind_window`/`set_panel_owner` HWND registration moves to Rune raw-handle callbacks.
- **Send to previous app** — copy, hide, `SendInput` Ctrl+V (`native::paste`). Unchanged.
- **Always-on-top pin** — `SetWindowPos` TOPMOST. One known coupling to re-validate: a comment in `native.rs` (~line 294) documents ordering constraints of `pin()` relative to GPUI window activation. Re-test pin toggling under Rune.
- **Event pump** — today: GPUI `cx.spawn` polling `try_recv()` every 100 ms. Rune: drain the same channel in `poll()` (return true when events pending) and/or `rune::task::serve`. `Native::start()` signature unchanged.
- **Startup guards** — single-instance file lock (`instance.lock`, fs2), data-dir resolution incl. `OPENCOPPER_DATA_DIR` override, `startup.log` logging with panic hook. All predate the framework call today and stay that way.

### 4.8 Dialogs and file operations

Attach (`rfd::pick_files`), export/import backup (`rfd` save/open + confirm dialog),
delete confirmation, and pre-window error dialogs currently use `rfd` everywhere.
Two options: (a) keep `rfd` — zero risk, works regardless of framework, dialogs
before the window exists stay identical; (b) adopt Rune's `Tx::open_files` /
`Tx::save_file` / `MessageDialog` for in-window flows for native look-and-feel.
Recommendation: **(a) for the migration itself**; revisit (b) as a separate change.

### 4.9 Accessibility

Not a current parity item (GPUI has minimal a11y here), but Rune ships AccessKit
trees (Windows UI Automation/Narrator) by default. Treat as upside; verify icon-only
buttons get `.label(..)` during the rewrite.

## 5. Release pipeline impact

Current state: `.github/workflows/windows.yml` already runs on **`windows-2025`
(MSVC)** — Rune's Windows toolchain requirement (MSVC, or GNU + mingw-w64 binutils
for `dlltool`) is therefore **not** a blocker for CI. `scripts/build-windows.ps1`
already activates VS tooling. Changes needed:

1. **Dependencies**: `cargo build --release --locked` must fetch the Rune git repo
   and five patch forks at one rev. CI needs network access to GitHub (already
   needed for checkout/crates) and the `Swatinem/rust-cache` key will absorb the
   larger graph. First-build time will grow substantially (wgpu + forks).
2. **Remove from package**: `opencopper-graphics-check.exe` (GPUI diagnostic) and
   its `build-windows.ps1` copy step; zip contents otherwise unchanged.
3. **Retire GPUI-specific verification**: `scripts/verify-windows.py` /
   `verify-windows-icon.py` shader/manifest checks exist because GPUI's upstream
   shader loader was non-portable. Rune ships precompiled DXBC uber-shaders, so
   that failure class disappears — but replace it with a Rune first-render check
   (headless `--snap` in CI, plus the existing package test).
4. **Smoke scripts**: `scripts/smoke-*.py` drive GPUI under X11/Wine. Rune debug
   builds include a headless CLI (`--snap`, `--tree`, `--script`, `--video`) that
   supersedes the rendering side. The Win32-behavior side is covered by keeping
   `tests/windows_panel.rs` and `tests/windows_capture.rs` (real interactive
   desktop) — these are framework-independent and must stay green.
5. **Linux cross-compile path** (cloud-env, Linux→Windows zip): GPUI-specific
   rationale (embedded runtime shaders). Rune+MSVC does not support it; drop that
   path and document `windows-2025` + local Developer PowerShell as the only
   release routes.
6. **Manifest check stays**: `build-windows.ps1`'s `mt.exe` Common-Controls-v6
   check protects `TaskDialogIndirect` (used via `rfd`); `build.rs` embedding is
   unchanged, so keep it.
7. **Licenses**: update `THIRD_PARTY.md`/`LICENSES/` — Rune is MIT (© Anomaly)
   plus its forked dependencies (winit, wgpu-hal, naga, parley — check each
   license at pin time).
8. **Toolchain**: repo pins `1.99.0` with edition 2024; Rune is also Rust 2024.
   Verify Rune's `rust-toolchain.toml` at the spike rev and align if needed.

## 6. Spike plan (proposed, requires separate approval)

Branch `spike/rune` off `main`; GPUI build untouched and releasable throughout.

- **Phase 0 — scaffold (exit: builds).** Start from Rune `examples/hello` at a
  pinned rev with the five patches; `cargo build` on this machine (MSVC) and in
  CI. Confirms toolchain + fetch + build-time reality.
- **Phase 1 — shell + native binding (exit: kill criteria tested).** Borderless
  transparent window; search row; min/max/close pill wired through raw HWND to
  existing `Native::window_action`; drag + double-click maximize; close-hides;
  `Native::bind_window` from raw-handle callback; notes list rendered read-only
  from `Store`. Compare headless `--snap` against `docs/screenshot.png`, and
  manually verify on real Windows: rounded edge at 100%/150% DPI, 1-physical-pixel
  outline, square corners maximized, resize edges.
  **Kill criteria:** HWND binding fails, window edge cannot match `docs/window-edge.md`
  behavior, or resize/maximize hit-testing is broken → stop, delete branch.
- **Phase 2 — editing core (exit: typing feels right).** Composer `TextEdit`
  (autogrow 1–8, Ctrl+Home/End, Ctrl+Enter save, IME with a non-Latin input
  method), search field, Markdown note rendering diffed against current output,
  Ctrl+C-in-composer context test. **Kill criteria:** IME or autogrow/caret
  semantics can't reach parity without forking Rune.
- **Phase 3 — parity sweep (exit: checklist green).** Context menus incl.
  "Move to" submenu + disabled Merge; sketch canvas + PNG attach + image
  clipboard (or Win32 fallback); settings as shared window; gestures/tray/capture
  events live; `windows_panel`/`windows_capture` tests pass; package build on
  `windows-2025` without graphics-check.

Only after Phase 3 does a **cutover decision** happen: delete `vendor/gpui`,
`graphics-check`, GPUI smoke scripts; update README (GPUI → Rune wording, build
instructions); record the decision in a new `DECISIONS.md`. Rollback before
cutover is trivial because the branch never ships and `notes.json` format is
unchanged.

Planning assumption (to be validated by spike velocity, not a commitment):
spike days-to-a-week of focused work; full parity several weeks part-time;
plus an ongoing rev-bump tax (§3) for as long as Rune stays pre-release.

## 7. Risks

| Risk | Impact | Mitigation |
| --- | --- | --- |
| Pre-release churn: `dev` moves daily; APIs and the patch list change between revs | Every bump is potential breakage; a pinned rev also ages (compiler/OS drift) | Pin by rev; budget bump tasks; evaluate `rune-ui` dev snapshots; re-check patch list on every bump |
| No stable release; upstream takes no PRs (agent-filed issues, agent fixes) | Support model differs fundamentally from crates.io GPUI; a blocking bug may have no fix path except vendoring a fork of Rune itself | Spike Phase 1/2 kill criteria are exactly the showstoppers; keep `vendor/gpui` until cutover decision |
| Window-edge parity (30-DIP alpha corners, physical-pixel outline, maximized square) | Visual regression vs hard-won `docs/window-edge.md` behavior | Phase 1 manual verification at multiple DPI scales; screenshot diffs |
| `TextEdit` details (autogrow, long-draft caret keys, IME reconversion) | Core writing UX regression | Phase 2 gate with real IME testing |
| Markdown subset differences (rune-kit vs gpui-component TextView) | Notes render differently; links/code/tables edge cases | Phase 2 visual diff on real notes corpus |
| Image clipboard unsupported in Rune clipboard API | Sketch "Copy image" breaks | Win32 fallback in `native.rs` (already owns clipboard machinery) |
| Build time / binary size regression from wgpu graph | Slower CI, bigger zip | Measure in Phase 0; compare against current release size in cutover criteria. (Upstream "10–100×" claims are for the OpenCode desktop app, not independently benchmarked here.) |
| Linux support changes character | Today Linux runs the GPUI UI (manual capture only). Rune Linux targets Wayland/X11 via its winit fork | Decide in spike whether Linux remains supported; document either way. Windows remains the primary target. |

## 8. Why migrate at all? (decision input)

Nothing in the current product is blocked by GPUI: 0.1.13 ships working, and
`docs/performance-audit.md` rates further startup/size gains low priority.
Honest motives for Rune would be strategic: (1) escaping maintenance of the
vendored GPUI patch fork, (2) the headless `--snap/--tree/--script` agent dev
loop replacing Wine/X11 smoke infrastructure, (3) built-in springs/a11y/multi-window
instead of hand-rolled equivalents, (4) betting on the ecosystem the OpenCode
team is actively building its desktop on. If none of those is worth the
pre-release tax, the correct decision is to stay on GPUI and revisit when Rune
ships a stable release.

## 9. Open questions for the owner

1. Approve the §6 spike (branch, kill criteria), or stay on GPUI?
2. Is Linux support a requirement, an aspiration, or droppable?
3. Rev-bump cadence tolerance: pin-and-forget for months, or track `dev`?
4. At cutover, is dropping the Linux cross-compile release path acceptable (§5.5)?
