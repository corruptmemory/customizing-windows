# customizing-windows

Custom software that changes how the Windows 11 desktop looks and behaves,
written from scratch rather than installed. The aim is a Windows desktop that
feels like [Omarchy](https://omarchy.org), the Hyprland-based Linux setup.

The programs will probably be written in Jai, against the plain Win32 and COM
interfaces. The notes describe everything at the C level, so they are useful
from any language. Jim Powers writes the code, and Claude Code does much of the
research.

## Status

Exploring. There is no code yet. What exists is research, checked against a
real machine, and the start of a design for the first project.

## The first project: an Omarchy-style bar

A bar along the top of each monitor, showing the workspaces, the window title,
a clock and some status items, plus one thing Omarchy doesn't have: a button
that lists every window on the current desktop, minimized ones included.

It does not have to replace the Windows taskbar to be useful. It can run beside
an auto-hidden one, which leaves the hard parts of a replacement for later.

- [What the bar is, what is decided and what is still open](docs/omarchy-style-bar.md)
- [Replacing the Windows taskbar: the three ways, and what each takes](docs/research/2026-12-17-replacing-the-taskbar.md)
- [Virtual desktops: what a program can read and change](docs/research/2026-12-17-virtual-desktops.md)

## Session notes

- [2026-12-17: the taskbar, and an idea for a bar](docs/sessions/2026-12-17-taskbar-and-bar.md)

## License

[MIT](LICENSE)
