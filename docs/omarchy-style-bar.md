# An Omarchy-style bar for Windows

Status: an idea being worked out, 2026-12-17. This is not an approved design,
and nothing is built.

## What it is

A bar for Windows 11 that looks and behaves like the one in Jim's Omarchy setup,
as the first step toward a Windows desktop that resembles Omarchy.

It adds one thing Omarchy's bar doesn't have. Windows has minimized windows, so
a "windows" button, when pressed, reveals a list of the windows on the current
desktop.

A sketch, with invented values (`⧉` is the windows button):

```text
Main      ≡  1 [2] 3  ⧉ 4  main.jai - Emacs      Thursday 22:43  London 03:43      tray  vol mic  4%  21G
Portrait  ≡  1 [2] 3  ⧉ 4  main.jai - Emacs                                                         tray
```

## Decided (Jim, 2026-12-17)

- The bar's workspaces are Windows' own virtual desktops. Windows switches every
  monitor together, where Omarchy gives each monitor its own set. That's OK.
- Desktops that come and go are OK. The bar does not need a fixed ten, as
  Omarchy has.
- Dragging desktops into a new order in Task View is a feature he values and
  wishes more systems had.

## Proposed, not confirmed

- The bar sits along the top and runs beside the existing taskbar, which is
  auto-hidden on the right. Hiding the old taskbar and hosting tray icons, the
  hard parts of a replacement, then wait for a later version.
- The portrait monitor gets a shorter bar, as it does on Omarchy.
- No tiling. That is a separate question.
- The bar follows the order set in Task View, as soon as it changes.
- Rearranging stays in Task View: the bar opens it and doesn't rebuild it.
- Desktop names appear beside or instead of the numbers. A name stays with its
  desktop when the numbers shift.
- Both monitors show the same window list, since a desktop spans both.
- The window list works from the keyboard: a chord opens it, typing filters it,
  the arrows move, and Enter brings the window forward, restoring it if it was
  minimized. A click does the same.

## Open questions

1. **What happens on Super+5 when only two desktops exist?** Nothing, one new
   desktop at the end, or enough new ones to reach 5. This mostly decides
   whether desktops feel like fixed places or like a list that grows and
   shrinks. Jim is thinking about it.
2. **Which of the Omarchy bar's right-hand items does he actually look at?**
   Each is its own small job on Windows, and some are awkward. The answer
   decides what the first version has.
3. **How is it built?** Jai is likely. How the bar draws itself has not been
   discussed.

## Next step

A throwaway test of switching to desktop N, the one thing every version of the
bar needs that has no documented API. It could try reordering at the same time.
What is known so far is in
[the virtual desktop notes](research/2026-12-17-virtual-desktops.md).
