Sleepy Bird for Windows — portable, no install.

Run:  sleepy-bird.exe   (double-click it, anywhere — Desktop, Downloads, a USB stick)

One file, ~2.2 MB, statically linked. It only touches DLLs that ship with every
Windows 10/11 install (kernel32, user32, gdi32, msvcrt, winmm, shell32, opengl32) —
no MinGW runtime DLLs, no installer, nothing else to place next to it.

HOW SCHEDULING WORKS
Arming creates a one-time Windows Task Scheduler task named "SleepyBird" (you can see
it in Task Scheduler / taskschd.msc) instead of keeping a timer inside this app's own
process. That's deliberate: the task fires even if you close this app, it crashes, or
the PC is asleep at the target time — a task marked "run as soon as possible after a
scheduled start is missed" fires the moment the machine wakes, the direct equivalent
of the systemd timers the Linux build uses. Re-opening the app re-reads its state from
Task Scheduler itself, not a local file, so the UI can't drift out of sync with what's
actually scheduled. Cancel just unregisters that task.

No admin/UAC prompt: the task runs as your own user account, which already has the
Windows shutdown privilege — same as clicking Start > Power > Shut down.

FORCING THE SHUTDOWN THROUGH
Shutdown and Restart both call `shutdown.exe /s|/r /f /t 0` — the /f flag force-closes
every running app without waiting for a "save your work?" prompt, so a stuck or
unresponsive app can't block it.

ABOUT WINDOWS UPDATE
Calling shutdown.exe directly (as this app does) does a plain shutdown/restart — it does
NOT trigger the "Update and shut down / Update and restart" flow. That special
update-install-then-shutdown behavior is specific to the Start menu's own power button
UI, not the underlying shutdown API this app uses, so an update won't get injected into
your scheduled shutdown.

What this does NOT do: stop Windows Update from independently forcing its own restart
on its own schedule (a separate, well-known Windows nuisance, e.g. for mandatory
security updates). Blocking that entirely needs an OS-level policy/registry change
(Group Policy "No auto-restart with logged on users..." or Active Hours settings) —
outside what a portable no-install app can enforce on its own. Ask if you want that
set up too; it's a one-time registry tweak.
