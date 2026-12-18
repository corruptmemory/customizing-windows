# 2026-12-17: the taskbar, and an idea for a bar

Jim and Claude Code, the repository's first session. Nothing was built, and
nothing on the desktop was changed.

## What Jim asked

Whether the Windows taskbar can be replaced by custom software, and how, starting
from the C/C++ level, with Jai as the likely language.

## How it went

1. **Yes, in three ways:** hide it and draw another, replace the shell, or
   inject into Explorer. A look at the live desktop showed the third already in
   use: the vertical taskbar there is StartAllBack's, running inside Explorer.
   The first way is the one to use.
   ([research](../research/2026-12-17-replacing-the-taskbar.md))
2. **The real goal came out.** Not a better taskbar, but a bar like the one in
   his Omarchy setup, with a "windows" button that lists the windows on the
   current desktop. Beyond that, a Windows desktop that resembles Omarchy.
3. **That made it smaller.** His taskbar is already auto-hidden on the right, so
   a bar along the top can run beside it. Hiding the old one and hosting tray
   icons can wait.
4. **Workspaces were the sticking point.** On Omarchy each monitor has its own
   set; Windows switches all monitors together. Claude suggested building
   separate workspaces. Jim chose Windows' own desktops and is fine with how
   they switch.
5. **Reading desktops works.** The list, the current one and each window's
   desktop can all be read. Switching has no documented API.
   ([research](../research/2026-12-17-virtual-desktops.md))
6. **Claude proposed ten fixed desktops and dropped it.** Jim pointed out that
   Windows' desktops come and go, which is OK with him, and that he likes
   rearranging them in Task View. So the bar should follow that order rather
   than fight it.

## A correction along the way

A text search of Jai's `Windows.jai` seemed to show that it declares the
functions a bar needs. The matches were in comments. Most have to be declared by
hand.

## Where it stopped

Two questions are open: what Super+5 does when only two desktops exist, and which
status items belong in the first version. They are written up with everything
decided and proposed in [the bar's page](../omarchy-style-bar.md).

Jim also settled how the work is split: he writes most of the code, and Claude
mostly does research.

Next: a throwaway test of switching to desktop N.
