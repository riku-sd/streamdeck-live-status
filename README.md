# Live Status (YouTube/Twitch) — Stream Deck Plugin

A Stream Deck plugin that shows whether your favorite YouTube and Twitch channels are live.

Each key shows the channel avatar: full color with a bold red frame and a LIVE badge while live, and grayscale while offline. When a stream starts, the key can blink for about 30 seconds and play an alert sound. Press the key to open the live stream or the channel page.

No API key, account, or sign-in is required.

## Setup

1. Drag the **YouTube Live Status** or **Twitch Live Status** action onto a key.
2. For YouTube, paste the channel URL (for example `https://www.youtube.com/@channel`).
   For Twitch, enter the channel name or its URL.
3. Optionally set a display name and the check interval (30–600 seconds, default 60).
4. Turn on **Blink** and/or **Sound** if you want an alert when a stream starts.

## FAQ

**The key stays gray even though the channel is live.**
Wait for the next check (up to your interval), or re-save the setting to trigger an immediate check. Make sure the channel URL/name is correct.

**No alert sound plays.**
Check that the sound toggle is on for that key, and that your system audio output is the device you expect. The alert plays through the default audio output.

**Does the plugin need an API key or my account?**
No. It only reads public channel pages. Nothing is uploaded, and no personal data is collected. Settings are stored locally by Stream Deck.

**The status is wrong right after a stream ends.**
The key updates on the next check. Shorter intervals (30 seconds) react faster.

## Support

Please open an issue in this repository.

## Requirements

- Stream Deck software 6.9 or later
- Windows 10 or later, or macOS 12 or later
