# Changelog

## v0.1.7

- Installer: when an earlier ScreenTab exited without unloading its hook, restart Explorer before replacing files. Previously the update failed with the hook DLL in use, and the new version could not hook the old Explorer.

## v0.1.6

- Fix "Explorer has not confirmed hook startup yet" when ScreenTab starts with Windows. The hook was ready, but its finished startup thread's ID had been reused by a protected process, and ScreenTab kept waiting for it.

## v0.1.5

- Fix Alt+Tab opening on the wrong monitor after the November 2026 Windows 11 update (build 26200.9974). Windows no longer calls the switcher positioning path ScreenTab used, so ScreenTab now passes the working monitor directly when Alt+Tab is shown.

## v0.1.4

- Open existing installations directly at update confirmation, with the installed/new versions and Update button visible on the first screen.
- Skip destination, start-menu, and startup selection during update/reinstall/downgrade, retaining the registered installation folder and current Start with Windows state.
- Test the actual first wizard page for existing and fresh installations, including enabled and disabled startup settings.

## v0.1.3

- Show Update and the installed/incoming versions throughout the installer when ScreenTab is already installed.
- Label installing the same version as Reinstall and installing an older version as Downgrade. Ignore stale registration entries with no executable.

## v0.1.2

- Ignore hidden, desktop, and Alt+Tab shell foreground windows when choosing the working monitor; use the cursor monitor instead. This fixes incorrect monitor selection when no File Explorer window is active.
- Refresh the working monitor and filter visibility whenever Alt+Tab is shown, including when Windows reuses a host after its creation grace period.
- Keep visibility filtering active after the switcher has been positioned.

## v0.1.1

- Fix first-run symbol resolution by bundling the Microsoft DbgHelp, SymSrv, and DIA runtime with both downloads.
- Require exact public symbol names and a matching PDB before installing the Alt+Tab hook.
- Reconnect after Explorer restarts, recheck the shell image, and wait for the hook to report that it is ready.
- Retry temporary symbol and hook failures and show recovery status in the tray menu.
- Restore the tray icon when Explorer recreates the taskbar.

## v0.1.0

- Initial public release of native, per-monitor Windows 11 Alt+Tab filtering.
- **Known issue:** The first release used the DbgHelp DLL supplied with Windows, which cannot fetch symbols from Microsoft's symbol server in this setup. Use v0.1.1 or later.
