# Troubleshooting and Limitations

🇩🇪 [Deutsch](Fehlerbehebung-und-Einschraenkungen)

## Known limitations

- **Apple TV: app launch only.** No links are known for the waipu tvOS app that would open a channel or recording directly. App launch (via `select_source`, `play_media`, or `waipu.launch_on_apple_tv`) always opens to whatever the app was last showing; the channel has to be picked manually afterwards. On Android TV both work directly, see [Android TV Channel Switching](Android-TV-Channel-Switching).
- **No 2FA.** waipu only supports plain password login today. If 2FA is ever enabled on your account, the login flow will stop working until this integration is reworked to support it.
- **API breakage.** waipu has blocked older app versions server-side more than once. If the integration suddenly returns nothing (stations, EPG, or recordings all empty), check for an update to this integration before assuming something else is wrong.
- **Cloud DVR features need the right subscription.** Recording buttons/sensors/the calendar only appear for Perfect, Perfect Plus, or O2 TV L/XL — detected from your subscription's name server-side, not something you can override locally.
- **Android TV app-state detection is one-directional in what it can tell you.** `current_activity` (used to derive the media_player's state/select entity availability, see [Entities Reference](Entities-Reference)) only reveals whether waipu is the foreground app — never which channel. Configure the TV's Google Cast entity to see what's actually playing.
- **What Google Cast can't tell.** Ads aren't visible (the program and position just keep running). The same title on several channels at once (regional programs) keeps the current channel rather than guessing. The waiputhek is recognized but can't be opened from HA — no link is known.
- **Seeking/restart is up to waipu per program.** Where a program forbids seeking (often on private channels live), waipu ignores it and the TV shows "Spulen nicht verfügbar" (seeking not available); `restart_available` is then `false`. Seeking in recordings always worked in testing.
- **EPG data (and with it "now"/"next"/`upcoming`) can be stale by up to the EPG cache TTL for a schedule *correction*.** The integration caches each fetched EPG grid slot (a 4h block) for the duration set in *Configure → EPG cache TTL* (default 60 minutes, 0 disables it) to keep request volume down. This doesn't affect which program shows as "now"/"next" under normal circumstances — that's always computed against the real current time, not against when the block was last fetched. It only means a *last-minute* schedule change (e.g. a live sports broadcast overrunning) can take up to the TTL to show up here, instead of the ~5 minutes it used to.

## Common issues

**Android TV channel switching does nothing.** Check that the waipu app on the TV is up to date and the configured Android TV remote entity is reachable (state not `unavailable`). To test, send `remote.turn_on` with `activity: waipu://tv?id=zdf` to the remote entity under *Developer Tools → Actions* — if that doesn't switch to ZDF, the issue is the TV/app, not this integration.

**The media_player entity stays `idle` even though waipu is clearly on.** If it was opened some other way (its own remote, another automation) rather than through this integration, `state` should still flip to `playing` via `current_activity` — but only once the coordinator has picked that up. If it doesn't, confirm the configured Android TV remote entity's `current_activity` attribute actually shows the waipu package (`de.exaring.waipu`) — check its state under *Developer Tools → States*.

**The waipu player doesn't follow a switch made on the TV.** Check that the Google Cast entity is set under *Configure → Android TV* and that, while waipu plays, it shows `app_name: waipu.tv` and a `media_title` (*Developer Tools → States*). A brand-new program can take until the next poll (5 minutes) to be found in the EPG.

**Recording entities/services don't show up at all.** Your subscription doesn't include cloud DVR — see *Cloud DVR features* above. This isn't configurable; it's read from your account.

**"Kein Apple TV/Android TV in den Waipu-Optionen konfiguriert" error.** Exactly what it says — the relevant TV isn't configured in *Configure*, or (for services) the configured remote/media_player entity no longer exists. Check *Installation and Setup*.

**A Repairs notification says an Apple TV/Android TV entity wasn't found.** This is the same "configured entity no longer exists" situation above, caught proactively — checked on every poll, so it shows up under *Settings → Repairs* even before you hit a failing service call. Open *Configure* and reselect the correct entity (or remove that pairing if you no longer use it); the notification clears itself on the next successful poll once fixed.

## Reporting a real bug

Check the [Troubleshooting](#common-issues) section above first, then open an issue on whichever repository you installed from (this fork, or [upstream](https://github.com/GB-1972/ha-waipu) if you're on the original). Include the Home Assistant log around the error (`Settings → System → Logs`, filtered to `custom_components.waipu`), and ideally also the integration's diagnostics: *Settings → Devices & services → waipu.tv → ⋮ → Download diagnostics*. It's a JSON file with credentials/tokens redacted — safe to attach, and gives a much clearer picture than the log alone (config state, last update success/failure, station/recording counts).
