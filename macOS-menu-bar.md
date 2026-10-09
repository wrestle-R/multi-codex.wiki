# macOS menu bar

Open the Multi Codex icon in the macOS menu bar to pick an account. Each account submenu offers only installed supported targets: **Open VS Code**, **Open Codex**, and **Open CLI** as available.

Launching from the menu uses the same workspace selection, launch settings, and account safety checks as the main window. The menu updates when accounts change or applications become available.

**Open Multi Codex** restores the main window. **Refresh All Usage** checks saved account usage. Closing the main window leaves the menu-bar app running; **Quit Multi Codex** fully exits the launcher.

Quitting the launcher does not sign out or forcibly close separately launched VS Code, Codex, or CLI sessions.

[Native menu validation](https://github.com/wrestle-R/multi-codex/actions/runs/37909325891) passed installed-target filtering, account name and app-installation updates, close/hide, tray Open, Dock reopen and Quit against the exact released DMG. This menu probe does not test authenticated launches.
