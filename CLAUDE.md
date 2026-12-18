# customizing-windows

Shared instructions for Codex and Claude Code. `AGENTS.md` is a relative symlink
to this file; edit `CLAUDE.md` to update both. (Git for Windows checks the
symlink out as a small text file holding the name `CLAUDE.md`.)

## Scope

Jim explores ways to customize the Windows 11 desktop by writing software, not
by installing it. The direction is a desktop that resembles his Omarchy
(Hyprland) setup. Jai is the likely language; explanations and research start at
the C/C++ level.

**This repository is public.** His real Omarchy bar config and Windows hotkeys
live in private repositories (`omarchy-tweaks`, `surviving-windows`). Read them
when they help, but don't copy their contents here. Keep personal details,
hostnames, what is open on his desktop, and anything about clients out too.

## Who does what

**Jim writes most of the code. An agent here is mainly a research agent.** Find
out how Windows does something, check it, explain it and write it up. Don't
write or scaffold program code unless he asks for it. A short snippet that shows
how a call is used is part of explaining; label it untested if it is.

## Where things stand

There is no code, no build and no approved design yet. Start with
`docs/omarchy-style-bar.md`: it separates what Jim decided from what was only
proposed, and lists the open questions. Keep those apart when you update it; a
proposal he hasn't answered is not a decision.

## Layout

| Path | Holds |
|---|---|
| `docs/omarchy-style-bar.md` | The first project: decisions, proposals, open questions |
| `docs/research/` | Findings about Windows, dated, with how each was checked |
| `docs/sessions/` | A short record of each working session |

## Working rules

- **Say how a fact was checked.** Most of what matters here is undocumented and
  changes between Windows builds. Give the build, and say whether a finding was
  seen on a machine, read in a program's source, read in Microsoft's
  documentation, or is only expected.
- **Prefer documented interfaces.** Where only an undocumented one exists, name
  it as such and keep it in one place, so a Windows update breaks one thing.
- **This is Jim's working desktop.** Reading state is fine. Ask before running
  anything that hides or moves his windows, hides the taskbar, switches or
  rearranges his desktops, restarts Explorer, or writes to the registry.
- **A program that hides something must put it back,** on a normal exit and
  after a crash.
- **No silent failures.** A call that fails gets reported with its error code.

## Facts worth knowing

Details and sources are in `docs/research/`.

- StartAllBack replaces the taskbar on Jim's machine, from inside
  `explorer.exe`. It keeps the standard window classes (`Shell_TrayWnd`,
  `Shell_SecondaryTrayWnd`), so code that looks for them finds its bars. A
  result there may not hold on a stock taskbar.
- Windows' virtual desktops span every monitor, and a desktop's number is only
  its position in the list.
- A program can read the desktops and which one a window is on. Switching to a
  desktop has no documented API.
- `Windows.jai` (beta 0.3.003) names many of the functions a bar needs only in
  comments, so they have to be declared with `#foreign`. A plain text search
  finds the comments and looks like a match: check for the `::`.
