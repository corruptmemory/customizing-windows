# Replacing the Windows taskbar

Is it possible, and how? Yes, in three ways. Gathered 2026-12-17.

Each finding says where it comes from:

- **seen**: observed on Windows 11 Pro 25H2, build 26200.10251, without changing
  anything
- **source**: read in the source of
  [ManagedShell](https://github.com/cairoshell/ManagedShell), the library behind
  the RetroBar taskbar
- **docs**: Microsoft's documentation
- **expected**: not checked

## The three ways

| Approach | How it works | Main cost |
|---|---|---|
| Hide it and draw another | Explorer keeps running with its taskbar hidden; an ordinary program supplies the bar | Explorer keeps showing its bar again |
| Replace the shell | Winlogon's `Shell` registry value starts another program instead of Explorer | The desktop, Start and the tray go too |
| Inject into Explorer | A DLL patches the taskbar inside `explorer.exe` | Windows updates break it, and a crash takes Explorer down |

**The first is the one to use.** It is an ordinary program, so it is easy to
debug and to undo, and Explorer still provides Start, notifications and the
Windows-key shortcuts.

**Replacing the shell.** Cairo, an existing replacement shell, has open issues
about [UWP apps and Settings](https://github.com/cairoshell/cairoshell/issues/936)
when it runs as the shell. Microsoft's supported feature for this,
[Shell Launcher](https://learn.microsoft.com/en-us/windows/configuration/shell-launcher/),
is for Enterprise, Education and IoT Enterprise (docs), not Pro.

**Injecting.** StartAllBack works this way. Its DLLs were loaded in
`explorer.exe`, and its taskbar kept the standard window classes
`Shell_TrayWnd` and `Shell_SecondaryTrayWnd`, with its own `SIBTrayButton`
children (seen).

## What the first approach takes

### 1. Hide the real taskbar

Set it to auto-hide with `ABM_SETSTATE`, so it stops reserving space, then hide
`Shell_TrayWnd` and every `Shell_SecondaryTrayWnd`. Explorer shows them again
from time to time: ManagedShell checks every 100 ms and hides them again
(source). An event hook might replace the polling (expected).

The program has to restore the taskbar, and its earlier auto-hide state, when it
exits. After a crash something else must, such as a watchdog.

### 2. Claim a screen edge

Register the window as an
[appbar](https://learn.microsoft.com/en-us/windows/win32/shell/application-desktop-toolbars)
with `ABM_NEW`, `ABM_QUERYPOS` and `ABM_SETPOS`, so maximized windows stay clear
of it. An appbar must drop to the bottom of the window order when a full-screen
application opens, and come back after (docs).

### 3. Track the windows

- `EnumWindows` once at the start.
- Keep windows that are visible, have no owner, and are neither tool windows
  nor `WS_EX_NOACTIVATE`. `WS_EX_APPWINDOW` overrides the owner and no-activate
  tests (source).
- Leave out cloaked windows (`DWMWA_CLOAKED`): suspended Store apps are
  "visible" but not on screen, and so are windows on other desktops (seen).
- `RegisterShellHookWindow`, with the registered message `SHELLHOOK`, reports
  windows created, destroyed, activated or flashing. Microsoft's page says it is
  [not intended for general use](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-registershellhookwindow)
  and may change. ManagedShell relies on it (source).
- `SetWinEventHook` reports windows being cloaked and uncloaked (source).

### 4. Switch windows

`SetForegroundWindow`, which Windows allows because the user has just clicked the
bar (expected). `DwmRegisterThumbnail` draws live previews.

### 5. Host the tray icons

This is the hard part. Applications send their icons, through
`Shell_NotifyIcon`, to the first `Shell_TrayWnd` window found. ManagedShell
(source):

- creates its own hidden `Shell_TrayWnd`, with a `TrayNotifyWnd` child, and
  keeps it above Explorer's, checking every 100 ms;
- broadcasts `TaskbarCreated`, so applications add their icons again;
- decodes the `WM_COPYDATA` messages that arrive, whose format is undocumented:
  `dwData` 0 is an appbar message, 1 is a tray icon, and 3 asks where an icon is;
- forwards what it doesn't handle to Explorer's window.

## The core calls

An untested sketch of steps 1 to 3:

```c
APPBARDATA tb = { sizeof tb };
tb.hWnd   = FindWindowW(L"Shell_TrayWnd", NULL);
tb.lParam = ABS_AUTOHIDE;
SHAppBarMessage(ABM_SETSTATE, &tb);
ShowWindow(tb.hWnd, SW_HIDE);            // repeat for Shell_SecondaryTrayWnd

APPBARDATA me = { sizeof me, bar, WM_APP + 1, ABE_TOP, monitorRect };
SHAppBarMessage(ABM_NEW, &me);
SHAppBarMessage(ABM_QUERYPOS, &me);
me.rc.bottom = me.rc.top + height;
SHAppBarMessage(ABM_SETPOS, &me);        // then move `bar` to me.rc

UINT shellMsg = RegisterWindowMessageW(L"SHELLHOOK");
RegisterShellHookWindow(bar);            // HSHELL_* codes arrive as shellMsg
```

A bar that runs beside an auto-hidden taskbar needs only the second and third
parts.

## In Jai

Beta 0.3.003's `Windows.jai` names these only in comments, so each needs its own
`#foreign` declaration and structs: `SHAppBarMessage`, `Shell_NotifyIconW`,
`RegisterShellHookWindow`, `SetForegroundWindow`, `DwmRegisterThumbnail` and
`DwmGetWindowAttribute`. `SetWindowPos` and `GetForegroundWindow` are declared.
`EnumWindows` is declared inside the `Sound_Player` module, not in `Windows.jai`.
