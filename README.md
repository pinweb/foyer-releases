# Foyer

[简体中文](README.cn.md) · **English**

A home for your local services.

If starting your day means opening several terminal windows, finding project folders and typing the same commands again, Foyer can save those steps for you. Start a web project, chat tool or background task with a click, and keep its status and output in view.

**[Download the latest version](https://github.com/pinweb/foyer-releases/releases/latest)** · [Report an issue](https://github.com/pinweb/foyer-releases/issues)

![Foyer showing example services, their status and live logs](docs/images/foyer-en.png)

## What you can do

- **Keep services together.** Save each project's folder and command, then start, stop or restart services individually or together.
- **See what's happening.** Check running status, uptime and logs, with clear messages when something goes wrong.
- **Recover from unexpected exits.** Turn on automatic restarts for services that need to keep running.
- **Use fewer windows.** Keep services running in the menu bar after closing the window, and hide the Dock icon if you prefer.
- **Keep a recovery copy.** Back up configurations before changes, or export a copy to restore later.

## Free edition and activation

Foyer free manages up to 3 services. A $6 one-time purchase unlocks unlimited services and service auto-start. Launching the app at login, logs, crash recovery and backups remain free.

Open Settings → License to purchase and enter the key from your email. A key supports up to 3 Macs; deactivate an old device before switching. Each successful validation allows 30 days offline. Services beyond the free limit are preserved when license status changes.

## Download and install

Foyer is available for macOS. Choose the DMG for your Mac:

- **Apple Silicon (M-series chips):** choose the file containing `arm64`.
- **Intel:** choose the file containing `amd64`.

Not sure which Mac you have? Open the Apple menu in the top-left corner and choose **About This Mac**.

Visit the [download page](https://github.com/pinweb/foyer-releases/releases/latest), open the appropriate DMG and drag **Foyer** into **Applications**. Open it from there. Foyer runs only from `/Applications/Foyer.app`.

Releases are signed and notarized by Apple, so you can open Foyer directly after dragging it into **Applications**.

## Add your first service

1. Click the **+** button at the top of the sidebar.
2. Choose the folder containing your project.
3. Enter the command you normally use, such as `npm run dev` or `python app.py`. Give it a name, or leave the name blank to let Foyer name it.
4. Click **Save service**, then **Start service**.

Output appears in **Live logs**. If your service has a web address, use the open button in the top-right corner to open it in your browser.

You do not need Go or any build tools to install Foyer. Your project's own tools and dependencies, such as Python or Node.js, still need to be installed.

## Everyday use

Select a service in the sidebar to see its details and controls. Search by name or use the **Running** and **Attention** filters to find the service you need.

Search logs by keyword or enable **Errors only**. Foyer checks structured levels, explicit prefixes, then recognized tool diagnostics on both `stdout` and `stderr`. Errors appear as `ERR`, warnings as `WARN`, and other output as `OUT`. Foyer messages use `SYS`. An abnormal exit also produces a filterable system record. In **Errors only**, use the arrow on a failure to show up to five final output lines from that run. Context keeps its original colors, without duplicate rows or extra errors. With an older daemon that lacks run IDs, turn off the filter for full output.

New processes briefly show **Starting**. **Running** means the process is alive. A web service may still be waiting for its port. Foyer refreshes the login environment after wake, changes to common shell profiles, a stale runtime directory, or reopening the window with an expired cache. Changes apply to future launches. Manual service variables override `.env`, which overrides the login environment. If the shell reports a missing command and exits with code 127, Foyer refreshes the environment when the restart policy allows it. It retries that service once only if the command is executable on the service’s effective `PATH`.

Right-click a line to copy it. Turn off **Follow latest** to read earlier output at your own pace.

If a port is already in use, Foyer shows which process is using it. Only stop that process if you no longer need it.

## Make it yours

Open **Settings** using the gear at the bottom of the sidebar, the menu bar or with `⌘ ,`. You can:

- Switch the interface between **English** and **简体中文**. The choice is saved and takes effect immediately.
- Show or hide the Dock icon.
- Open Foyer at login, optionally in the background.
- Show the running count in the menu bar and choose whether logs follow new output.
- Find or move your configuration, and manage backups.

Opening Foyer at login and starting a service automatically are separate choices. To start a particular service when Foyer opens, activate Foyer and enable that option in the service's advanced settings.

## Back up and restore

By default, Foyer saves a backup before changing an existing service configuration. In **Settings → Config & backups**, choose to keep the latest 5, 10 or 30 copies. You can also select **Back up now** or **Export backup…**.

Restoring first backs up your current configuration, then replaces the service list and stops current services. Imported services stay stopped until you start them.

Backups contain service settings, **not your project files**. Move those files separately when switching Macs. Backups also include environment variables you entered manually, so check for passwords or keys before sharing them.

## Common questions

### Do services keep running when I close the window?

Yes. The red close button and `⌘W` hide only the window. Reopen it from Foyer’s menu-bar icon, or from the Dock if the menu-bar icon is unavailable.

**Quit Foyer** (`⌘Q`) now closes only the desktop app and leaves running services in place. To stop all managed services and shut down the background service before closing the app, choose **Stop All Services and Quit**. The two former close and quit settings have been removed.

### How do I reopen Foyer after hiding the Dock icon?

Click the Foyer icon in the menu bar. Its menu also has a Settings entry.

### What if a service will not start?

Check the error message and logs, then confirm the project folder, command and required tools are correct. If a port is occupied, close the program using it or configure your project to use a different port.

### Does deleting a service delete my project?

No. It removes the service from Foyer and stops it if it is running. Your project files stay in place.

### Where are my settings and logs?

Configurations and backups stay on your Mac, in `~/.config/foyer` by default. Open their folders from Settings. Live logs are kept in memory, up to 2,000 lines and 8 MiB of log text per service. **Quit Foyer** leaves them available; **Stop All Services and Quit** clears them. Copy any output you want to keep before stopping the background service.

### How do I update?

Foyer checks for updates automatically and offers **Check for Updates…** in the app menu, menu bar and **Settings → About**. For a manual update, download a new version from the [release page](https://github.com/pinweb/foyer-releases/releases/latest), choose **Stop All Services and Quit**, then replace Foyer at the same path in Applications. The next CLI command starts the new daemon without opening the app. Your service configuration is kept. You can export a backup first, too.

## Handy shortcuts

- `⌘ N`: Add service
- `⌘ K`: Search services
- `⌘ F`: Search logs
- `⌘ ,`: Open Settings

Have a question or an idea? Tell us in [GitHub Issues](https://github.com/pinweb/foyer-releases/issues). Include your macOS version, Mac chip type and any error messages. Remove private information before sharing logs.

## Credits

Foyer is built with [MyGo](https://github.com/egoist/mygo), a Go toolkit for desktop apps with native UI and web frontends. Thanks to MyGo and its contributors.
