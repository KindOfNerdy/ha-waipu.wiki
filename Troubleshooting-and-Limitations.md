# Troubleshooting and Limitations

🇩🇪 [Deutsch](Fehlerbehebung-und-Einschraenkungen)

## Known limitations

- **No per-channel deep linking.** Neither the waipu tvOS nor the waipu Android TV app expose a public deep link to switch channels. App launch (via `select_source`, `play_media`, or the launch services) always opens to whatever the app itself was last showing. Android TV has two working (but best-effort) workarounds — see [Android TV Channel Switching](Android-TV-Channel-Switching) — Apple TV has none; the channel has to be picked manually after launch.
- **No 2FA.** waipu only supports plain password login today. If 2FA is ever enabled on your account, the login flow will stop working until this integration is reworked to support it.
- **API breakage.** waipu has blocked older app versions server-side more than once. If the integration suddenly returns nothing (stations, EPG, or recordings all empty), check for an update to this integration before assuming something else is wrong.
- **Cloud DVR features need the right subscription.** Recording buttons/sensors/the calendar only appear for Perfect, Perfect Plus, or O2 TV L/XL — detected from your subscription's name server-side, not something you can override locally.
- **Android TV app-state detection is one-directional in what it can tell you.** `current_activity` (used to derive the media_player's state/select entity availability, see [Entities Reference](Entities-Reference)) only reveals whether waipu is the foreground app — never which channel.
- **EPG data (and with it "now"/"next"/`upcoming`) can be stale by up to the EPG cache TTL for a schedule *correction*.** The integration caches each fetched EPG grid slot (a 4h block) for the duration set in *Configure → EPG cache TTL* (default 60 minutes, 0 disables it) to keep request volume down. This doesn't affect which program shows as "now"/"next" under normal circumstances — that's always computed against the real current time, not against when the block was last fetched. It only means a *last-minute* schedule change (e.g. a live sports broadcast overrunning) can take up to the TTL to show up here, instead of the ~5 minutes it used to.

## Common issues

**Android TV channel switching lands on the wrong channel.** Almost always a *Channel number basis* mismatch — see [Android TV Channel Switching](Android-TV-Channel-Switching) for the full explanation. Check what view the waipu app is currently showing and match the option to it.

**Channel switch does nothing on a cold start.** `remote.turn_on` only confirms the TV powered on, not that the app finished starting — raise **Wait before channel switch on Android TV** in the options (see [Installation and Setup](Installation-and-Setup)).

**The media_player entity stays `idle` even though waipu is clearly on.** If it was opened some other way (its own remote, another automation) rather than through this integration, `state` should still flip to `playing` via `current_activity` — but only once the coordinator has picked that up. If it doesn't, confirm the configured Android TV remote entity's `current_activity` attribute actually shows the waipu package (`de.exaring.waipu`) — check its state under *Developer Tools → States*.

**Recording entities/services don't show up at all.** Your subscription doesn't include cloud DVR — see *Cloud DVR features* above. This isn't configurable; it's read from your account.

**"Kein Apple TV/Android TV in den Waipu-Optionen konfiguriert" error.** Exactly what it says — the relevant TV isn't configured in *Configure*, or (for services) the configured remote/media_player entity no longer exists. Check *Installation and Setup*.

**A Repairs notification says an Apple TV/Android TV entity wasn't found.** This is the same "configured entity no longer exists" situation above, caught proactively — checked on every poll, so it shows up under *Settings → Repairs* even before you hit a failing service call. Open *Configure* and reselect the correct entity (or remove that pairing if you no longer use it); the notification clears itself on the next successful poll once fixed.

## Reporting a real bug

Check the [Troubleshooting](#common-issues) section above first, then open an issue on whichever repository you installed from (this fork, or [upstream](https://github.com/GB-1972/ha-waipu) if you're on the original). Include the Home Assistant log around the error (`Settings → System → Logs`, filtered to `custom_components.waipu`), and ideally also the integration's diagnostics: *Settings → Devices & services → waipu.tv → ⋮ → Download diagnostics*. It's a JSON file with credentials/tokens redacted — safe to attach, and gives a much clearer picture than the log alone (config state, last update success/failure, station/recording counts).
