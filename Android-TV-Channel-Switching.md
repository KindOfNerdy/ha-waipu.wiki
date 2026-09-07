# Android TV Channel Switching

🇩🇪 [Deutsch](Android-TV-Senderwechsel)

waipu exposes no public channel-level deep link on Android TV — the app can only be *opened*, not told which channel to show. Both mechanisms below work around that by remote-controlling the app like a physical remote would, and both are confirmed working — but both depend on the app's on-screen state matching what this integration assumes, so treat them as best-effort rather than a guaranteed channel changer.

## Mechanism 1: exact switch via number keys

`waipu.switch_channel_on_android_tv` sends the target channel's on-screen *position* as number-key presses (`remote.send_command` with keycodes `"0"`–`"9"`), exactly like typing a channel number on a physical remote.

**How the position is derived:** waipu's API doesn't expose a channel number field. The number shown in the app is simply the channel's position in your account's own channel list — 1st channel → `1`, 8th → `8`, and so on. This was confirmed by cross-checking the API's station order against the app's own on-screen numbering; they matched exactly, so this integration recomputes the position live from the same list order the API already returns.

**The catch:** that list can be either *all channels* or *favorites only* — a client-side display setting inside the waipu app itself, which Home Assistant has no way to read or change. The **Channel number basis** option (see [Installation and Setup](Installation-and-Setup)) tells this integration which list to count against. If it doesn't match what the app is actually showing, the service switches to the *wrong* channel — whatever number N happens to be in the app's active view — silently, since there's no feedback path from the app back to HA to detect the mismatch.

**If channels keep landing wrong:** check which view (all channels / favorites) is currently active in the waipu app itself, and set *Channel number basis* to match.

## Mechanism 2: relative step via `media_player`

The [media_player entity](Entities-Reference)'s next-track/previous-track (skip) buttons step the channel by one, via D-pad navigation (`KEYCODE_DPAD_RIGHT`/`KEYCODE_DPAD_LEFT`).

This was **not** the first thing tried — the dedicated `CHANNEL_UP`/`CHANNEL_DOWN` Android keycodes exist and are what a real TV's own tuner input responds to, but the waipu app itself ignores them entirely. Only D-pad navigation actually moves the on-screen selection, confirmed by testing both live via Developer Tools → Actions → `remote.send_command`.

Because this is a *relative* step, not a jump to a specific channel, it also keeps the shared "currently tuned channel" (used by the select entity and the media_player's own source/media info) in sync — by advancing one position in the same app-numbered list `waipu.switch_channel_on_android_tv` counts against. Two things follow from that:

- It only works starting from a channel *this integration* already knew about (e.g. you picked it via the select entity or `media_player.select_source` at some point) — stepping from a channel it never knew about just sends the key press without updating anything.
- It has the exact same **Channel number basis** dependency as mechanism 1, for the same reason: the position math only makes sense if it's counting against the same list the app is showing.

## Quick reference

| | Exact switch (service) | Relative step (media_player) |
|---|---|---|
| Picks a specific channel | Yes | No — moves ±1 from wherever it thinks you are |
| Needs a known starting channel | No | Yes |
| Keycodes used | `"0"`–`"9"` | `DPAD_RIGHT`/`DPAD_LEFT` |
| Depends on Channel number basis matching the app | Yes | Yes |
