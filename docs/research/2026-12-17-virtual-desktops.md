# Virtual desktops: what a program can read and change

For a bar that shows Windows' virtual desktops as workspaces. Checked on
Windows 11 Pro 25H2, build 26200.10251, on 2026-12-17, by reading only: no
desktop was switched, created or moved.

## How they behave

Only the first of these was looked up. The rest is general knowledge of Windows,
not tested in this session.

- **They span every monitor.** Switching changes all of them together. User
  reports agree there is
  [no built-in per-monitor option](https://learn.microsoft.com/en-us/answers/questions/788101/windows-11-indendent-virtual-desktops-on-each-moni);
  Microsoft's own documentation wasn't checked. GlazeWM and komorebi run
  workspaces of their own.
- **A number is only a position.** Close desktop 2 and desktop 3 becomes 2.
- **Empty desktops stay** until someone closes them. Hyprland drops an empty
  workspace once you leave it.
- **They can be named,** and dragged into a new order in Task View. A name stays
  with its desktop.

## What can be read

This worked on the machine:

| What | Where | Documented |
|---|---|---|
| The desktops, in order | `VirtualDesktopIDs`, 16 bytes (a GUID) per desktop | no |
| The current desktop | `CurrentVirtualDesktop`, one GUID | no |
| The desktop a window is on | `IVirtualDesktopManager::GetWindowDesktopId` | [yes](https://learn.microsoft.com/en-us/windows/win32/api/shobjidl_core/nn-shobjidl_core-ivirtualdesktopmanager) |

Both values are under
`HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\VirtualDesktops`.

- A window on another desktop is still "visible" to `IsWindowVisible`, but
  `DWMWA_CLOAKED` reads 2 (cloaked by the shell).
- `GetWindowDesktopId` can succeed with a GUID that is not in the list. It did
  for the Settings app and for a Store app's frame window, both cloaked. Leave
  such windows out of a window list.

Not checked yet:

- that `RegNotifyChangeKeyValue` on that key reports a switch quickly enough;
- that the order in `VirtualDesktopIDs` changes as soon as desktops are dragged
  in Task View;
- where the names are kept.

## What can be changed

`IVirtualDesktopManager` has three methods: the one above,
`IsWindowOnCurrentVirtualDesktop`, and `MoveWindowToDesktop`. None of them
switches, creates, removes or reorders a desktop.

Two ways to switch, neither tried:

- **The shell's internal COM interfaces**, which are undocumented and expected
  to change between Windows builds. They should also cover creating, removing
  and reordering.
- **Simulated keys**: Win+Ctrl+Left and Right step one desktop at a time, and
  Win+Ctrl+D adds one. No internals involved, but it steps through the desktops
  in between and can't reorder.

## Elsewhere

Who else lets you drag workspaces into a new order:

- **GNOME:** apparently not built in. It was
  [asked for in 2011](https://bugzilla.gnome.org/show_bug.cgi?id=655262), and the
  usual answer is
  [an extension](https://discourse.gnome.org/t/is-there-any-way-to-drag-and-drop-to-reorder-workspaces-in-the-overview/11497).
  Recent releases weren't checked.
- **KDE Plasma 6:** yes, in its overview. Its pager
  [kept the old order](https://bugs.kde.org/show_bug.cgi?id=506247) afterwards,
  the mistake for a bar to avoid.
