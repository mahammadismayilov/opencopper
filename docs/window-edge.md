# Windows window edge

> **Superseded by the Rune cutover (0.2.0).** The GPUI-era analysis below is
> kept as history. The current app draws on Rune's transparent custom-titlebar
> frame (`Titlebar::controls(false)`: invisible resize borders, Aero Snap, and
> the Alt+Space system menu retained; caption buttons drawn by the app and
> driven through the raw HWND via `Native::window_action`). The visible
> silhouette is the root element's 8-DIP radius (Win11 default; square when
> maximized) with `clip_rounded` and a 0.5pt border snapped to device pixels;
> no GDI region is involved. Inner surfaces use the same 8-DIP family.

Version 0.1.9 removes `CreateRoundRectRgn` / `SetWindowRgn` from the app.
The previous two-pixel region expansion was an attempted workaround, and
the user still reported jagged edges at 150% or higher display scaling.

## Established Windows approach

Microsoft's [High-Performance Window Layering Using the Windows Composition
Engine](https://learn.microsoft.com/en-us/archive/msdn-magazine/2014/june/windows-with-c-high-performance-window-layering-using-the-windows-composition-engine)
describes GPU per-pixel transparency using `WS_EX_NOREDIRECTIONBITMAP`,
`CreateSwapChainForComposition`, and `DXGI_ALPHA_MODE_PREMULTIPLIED`. This
allows partially transparent edge pixels to blend with the desktop without
copying the window surface through a traditional CPU layered window.

GPUI already uses those three parts of the documented implementation on
Windows. Its rounded quad shader provides fractional alpha coverage. The
app now leaves that surface as the sole source of the visible window shape,
instead of applying a second, integer-coordinate GDI clipping region.
The shader itself has not been modified for this release.

Microsoft's [Apply rounded corners in desktop apps for Windows 11](https://learn.microsoft.com/en-us/windows/apps/desktop/modernize/ui/apply-rounded-corners)
also distinguishes system-rounded rectangular windows from custom windows
using per-pixel alpha or window regions. The DWM corner-preference hint is
not a replacement for this app's custom 30-DIP silhouette.

## Appearance and input

The interior is opaque, the border is #B5BBC1 and one physical pixel wide,
and the corner radius is 30 DIP. Maximized windows render square corners.
There is no acrylic blur. DPI changes flow through GPUI's scaled rendering;
the app no longer maintains a separate region using rounded integer bounds.

As the DirectComposition article explains, this technique does not provide
automatic per-pixel input hit testing. The native window's hit-test bounds
remain rectangular, including its transparent corner pixels. Native resize
hit testing, explicit header dragging, and window controls remain enabled.

## Validation limits

The Windows integration queries `GetWindowRgn` on a real Win32 panel after
binding it and verifies that no custom region exists. It also exercises the
existing native panel show/hide/focus/shortcut behavior.

Rendered pixel checks at 150% and 200% verify a one-physical-pixel border,
transparent exterior, intermediate corner alpha, and opaque interior. Those
checks use the Linux renderer and do not prove Windows desktop appearance.
The Windows graphics diagnostic checks Direct3D/DirectWrite initialization
and the production shaders. Wine's missing `GetFontSet` implementation still
prevents rendering the complete GPUI Windows panel here. The reported jagged
appearance must be confirmed on a native Windows desktop with the new build.
