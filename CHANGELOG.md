# Changelog

All notable changes to TaskbarAIMonitor will be documented in this file.

## [Unreleased]

## [0.5.0]

- Add optional Codex global reset alerts with a clickable taskbar countdown and forecasts from [Codex Resets](https://codex-resets.com/).
- Restore the tray icon when Windows Explorer restarts.
- Flip changed taskbar digits and briefly tint decreases pink and increases mint.
- Check Codex reset credits every 30 minutes and on manual refresh, independently of quota changes.
- Refresh OpenCode quotas on the same schedule as Codex and Devin.

## [0.4.2]

- Keep quota notifications active while dragging provider blocks on the taskbar.
- Show new quota readings in the open flyout during a drag and refresh the taskbar strip when the drag ends, without waiting for the next poll.
- Rename the Codex plan labels in the flyout and Settings from `prolite`, `pro` and `promax` to Pro 100, Pro 200 and Pro 500, respectively.

## [0.4.1]

- Keep the pace marker at the same position on the taskbar strip and in the flyout: near the bar ends the triangle is no longer clamped inside the bar, which shifted it left on the narrow strip bar.
- Show the "Go" subscription chip for OpenCode in the flyout: its usage endpoint returns no plan field, and the endpoint itself is Go-only.

## [0.4.0]

- Add a Background setting on the Taskbar tab to choose dark or light glass behind the strip; both keep bright, readable text, bars and provider icons.
- Improve taskbar strip contrast: brighter countdown times, refined quota tones and markers, separate bar-fill and text colors, and a highlighted red empty track at 0%.
- Color quota-threshold toasts by pace severity, tint DeepSeek balances in the flyout by the warning and critical thresholds, and highlight expiring reset credits in amber.
- Refresh the shared UI palette with blue warning, orange high-risk, red critical and green update accents across the strip, flyout, settings and toasts.

## [0.3.1]

- Give the flyout footer buttons (Refresh, Settings, Install) and the Settings window buttons a visible hover and pressed state.
- Clean up the flyout: drop the green "live" label and the "in" prefix from countdowns, color percentages by pace tone like the taskbar strip, and show the DeepSeek balance on the right of its header instead of on a line below.
- Paint provider icons in the flyout with their brand colors, following the Colored icons setting like the taskbar strip.

## [0.3.0]

- Add an OpenCode provider with Go rolling, weekly and monthly usage limits, using `OPENCODE_API_KEY` or a saved Settings key.
- Add provider ordering in Settings (drag or arrow keys) and on the taskbar strip (press and hold for 0.5 s, then drag), persisted across restarts.
- Add separate Test buttons for saved and environment API keys.
- Apply DeepSeek and OpenCode API key edits after a short pause, keep previous values visible until the new key is refreshed, and fetch immediately after the key changes or is cleared.
- Ignore accidental surrounding spaces when saving DeepSeek and OpenCode API keys; keep the previous key and show an error in Settings if saving a new key fails.
- Save settings and API keys atomically so an interrupted write keeps the previous copy.
- Ignore late provider responses and key-test results after the key or provider settings change.
- Say "invalid API key" instead of "sign-in expired" when DeepSeek or OpenCode rejects the saved key.
- Keep the "refreshing…" status visible until a manual refresh actually finishes, and keep the refresh countdown current while the flyout is open.
- Treat an unused OpenCode rolling window as dormant so polling backs off instead of staying on the fast interval.
- Show an error instead of silently freezing the counters if background polling stops.
- Show a clear message in the quota threshold toast when the provider does not report a reset time, instead of a broken "Resets ." sentence.
- Smoothly fade the flyout and the Settings window in and out.
- Center Settings on the monitor under the cursor and avoid a white flash on open.
- Make the Settings window resizable (minimum 820×540), keeping the four provider-order chips at their fixed size while the Providers list and scrollbar adjust to the window size.
- Close Settings with Escape.
- Distinguish single and double clicks on the strip and tray: wait for a possible double click before opening the flyout, and on double click or tray Settings hide the flyout and bring Settings to the foreground.
- Resize the flyout to fit its content when provider cards change instead of leaving empty space at the bottom.
- Show a key icon instead of the `auth` label on the taskbar strip, with the same icon and "sign in required" in the flyout.
- Refresh the DeepSeek balance color immediately after changing its thresholds.
- Highlight Settings navigation items on hover.
- Animate provider settings sections when their order changes in Settings.
- Keep the Settings navigation indicator centered and clear of the focus outline.
- Reduce idle work and memory: skip flyout updates while it is closed and free the Settings window's render surface after closing.

## [0.2.1]

- Preserve the DeepSeek API key if the settings file is missing or protected key storage cannot be updated.
- Parse numeric UTC offsets in Codex reset-credit expiry timestamps instead of misreading them as UTC.
- Show feedback instead of silently ignoring the "Install update" click while a background update check is still running.
- Keep the flyout inside the monitor horizontally so it no longer slides off-screen when the strip is narrow (few providers).

## [0.2.0]

- Show relative times (`2m ago`, `in 4m`) instead of clock times in the flyout header.
- Make the word "Reset" in the Codex flyout a link to ChatGPT usage settings.
- Show the time until the nearest Codex reset-credit expiry in the flyout and on the taskbar badge.
- Add a Settings threshold for the amber reset-credit badge warning.
- Report an error when a manual update check runs during an ongoing installation.
- Show the masked DeepSeek environment key in Settings.
- Reduce idle CPU usage and stop needless loading shimmer.

## [0.1.12]

- Add a "Colored icons" toggle to Settings / Taskbar: switch it off to render all provider glyphs in the strip in a uniform neutral color instead of brand colors.
- Show the pace marker and projected pace color on quota bars from the very start of each window instead of hiding them for the first ~5% of the window.
- Animate quota bar fills smoothly when values change instead of redrawing them in a step.
- Show a shimmering skeleton shaped like the incoming data while providers load at startup, and a neutral auth marker when sign-in is missing or expired instead of a red error dash.
- Align log columns so timestamps, levels and components line up.

## [0.1.11]

- Improve diagnostic logs with readable timestamps and optional debug details.
- Record the latest installation attempt and rollback result in the installer log.
- Name the cause of update failures (HTTP status, feed field, checksum) without exposing URLs.

## [0.1.10]

- Install and update Taskbar AI Monitor with a smaller NSIS installer.
  If you have a Velopack installation, uninstall it through Windows and run
  the new Setup once. Your settings and API keys are kept.

- The tray and taskbar context menu now renders dark to match the app,
  instead of the default light system menu.

## [0.1.7]

- Flyout update banner now links to the changelog (`changelog ↗`) for the
  pending version.

## [0.1.6]

- Refreshed bundled dependencies.

## [0.1.5]

- Flyout header now shows the app name and version instead of "AI usage".
- Flyout header shows the next scheduled refresh next to "updated";
  the footer's auto-refresh hint was removed.
- Flyout reset credits: expiration dates sit next to the "Reset credits"
  label, which now reads "Reset credits: N".

## [0.1.4]

- Settings gained a page header on every tab: the section title and
  description now sit on a dark band with an accent edge instead of a
  small inline heading.
- Fixed the "quota window has started over" toast firing on every Codex
  poll: an unused session window reports `reset_at` as request time plus the
  window length, so the timestamp drifted forward each fetch and looked like
  a rollover.
- The Codex reset-credit badge in the taskbar strip now shows only the
  days until the nearest credit expires — the credit count stays
  in the flyout.

## [0.1.3]

- Pending updates are now flagged in three places: a green `↑ version` pill
  at the end of the taskbar strip, an Install banner inside the flyout, and
  a matching dot painted onto the tray icon.

## [0.1.2]

- New "Remaining time" checkbox in Settings → Taskbar (on by default):
  shows a compact countdown to each quota window's reset — e.g. `3d`,
  `5h`, `47m` — to the left of every bar in the taskbar strip.
- Devin's exhausted daily/weekly quota now shows as 0% in the flyout instead
  of the row disappearing.
- Settings → DeepSeek now shows the key source explicitly: a `DEEPSEEK_API_KEY`
  row displays the masked env key (`sk-***`) or "(not set)", and the key field
  below is for a manually saved override.

## [0.1.1]

- Fixed "Start with Windows" not taking effect on fresh installs: the Run
  entry is now written during setup, removed on uninstall and kept in sync
  at every launch.

## [0.1.0]

- Initial release.
