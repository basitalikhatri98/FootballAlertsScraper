# Windows release 1.5.1

## New PC setup

1. Download FootballAlerts-Setup-1.5.1.exe from the trusted release location. Compare its PowerShell Get-FileHash SHA256 result with SHA256SUMS.txt.
2. Double-click Setup. It installs for your Windows account without administrator rights and creates Desktop and Start menu shortcuts. Python is not required.
3. Choose Alerts only on the welcome screen, or configure Watch. Change starter team/competition follows in Following.
4. For Watch, open Login, paste your own complete IPTV playlist URL and Save securely. Username/password in the URL are read automatically; URL source is selected.
5. Open Source, preview the catalog and apply it. Alternatively select File and browse to your authorized M3U or XSPF catalog.
6. Review countries. Check VLC detection in step 4. Use the official download button if missing, then reopen the step or browse to vlc.exe.
7. Finish setup in Review and test a channel from the channel library. Background preparation caches matched playlists for followed fixtures; the match VLC button opens all matched alternatives.
8. Adjust alerts, sounds, timezone, quiet hours and optional Start with Windows in Settings. Run Test notification.

## Start, stop and update

Open the Desktop/Start menu shortcut to start. Closing the dashboard leaves alerts running in the system tray; choose Quit in its menu to stop completely. Start with Windows is opt-in. Run the next Setup to update program files while preserving settings, follows, history and cache. Run the same Setup to repair. Uninstall using Windows Settings > Apps > FootballAlertsScraper. Keeping data is the default.

## Private data

Program files live in %LOCALAPPDATA%/Programs/FootballAlertsScraper. Installed user data lives separately in %LOCALAPPDATA%/FootballAlertsScraper. Developer data remains in the source project's .appdata folder. Setup contains no developer account or catalogs. Every user supplies their own IPTV subscription and VLC installation.

Secrets are saved in Windows Credential Manager. Login shows saved flags and the provider host. Edit saved details loads masked inputs; Show reveals them explicitly. Editing fields clear after 30 seconds, changing steps or leaving Watch. Copy URL clears the clipboard after 30 seconds if unchanged. Blank inputs preserve saved secrets; Clear removes them. Vault entries remain after uninstall for reinstall; remove them through Watch before uninstalling or Windows Credential Manager under FootballAlertsScraper/IPTV/ and FootballAlertsScraper/SMTP.

Catalogs and generated playlists contain private stream URLs. Never upload them, raw watch data or .appdata to GitHub. Share Setup, checksum and public documentation. Local files use Windows account permissions and are not encrypted exports.

## Troubleshooting

No fixtures: check follows, feed connection, date and timezone. Try All fixtures in Watch. No channels: open Channels for the exact lookup error. Public listings may omit a fixture or restrict automation. Installed Chrome/Edge enables the isolated background browser fallback; no personal tab needs to remain open. Every fixture cannot be guaranteed. First catalog import and lookup take time; valid prepared playlists open locally afterwards.

Import fails: check the full URL, account expiry, internet and provider availability. A failed import preserves the previous catalog. Empty login fields are intentional; check saved status above Login. HTTP links are used as supplied; prefer HTTPS if supported by your provider.

VLC missing: use the official download button or select the real vlc.exe. Working streams are ordered first, unknown next and failed last. Health checks are snapshots; providers may limit connections or reject probes. Checks pause during app-managed playback. Automatic fallback needs New VLC instance and automatic fallback enabled. It advances on startup failure/stall, uses bounded attempts and respects Pause/Stop. Actual playback needs your authorized account and network.

Missing artwork: verified team/league images cache locally; initials remain where a source supplies no image. Offline: existing images/catalogs/valid playlists remain available, but live scores, new listings and streams need internet. Missing alerts: check follows, mute, event toggles, quiet hours and delay/spoiler settings. Test notification and inspect logs through Settings. Share redacted errors, never private URLs.

## Release notes and distribution

1.5.1 adds per-user Setup/uninstall, verified payload checksums, private-data packaging checks, first-run welcome with Alerts-only choice, saved-provider status, explicit edit/show/copy controls, login parsing, VLC validation and a VLC shortcut on match toasts when a playlist is prepared. Full offline help is in Settings.

This build is unsigned; Windows may show Unknown publisher or SmartScreen. Verify the source and checksum. Code signing requires a publisher certificate. Windows x64 is the packaged target. External scraping sources and providers can change. Automatic checks and quiet installation are enabled by default. Updates come from GitHub Releases at basitalikhatri98/FootballAlertsScraper. The app checks after startup and periodically while running; internet and automatic updates must be enabled. Source pushes alone do not update installed apps.

## Build from source

On Windows x64 run build_installer.bat. It installs app/test dependencies and pinned PyInstaller, runs tests, packages allowlisted resources, exercises the frozen UI with temporary data and audits the result. Output is one current Setup plus SHA256SUMS.txt in dist. Later source edits require rebuilding. Keep runtime data, credentials, catalogs, .venv, build and dist out of source commits. Review source before publishing. Nothing is published automatically.
