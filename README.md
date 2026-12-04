# LChat

**English** · [Español](README.es.md) · [Português](README.pt-BR.md)

Twitch chat on top of your games. Type a channel name (Twitch, YouTube, Kick or TikTok), click **Connect**, and the chat shows up over everything on your screen, even over borderless-fullscreen games like Valorant. Mouse clicks go straight through to the game.

Read your chat without looking away from the game and without a second monitor. Sister app of [LLyrics](https://github.com/Luezion/LLyrics).

![Ready-made looks](docs/previa.png)

## Download

1. Go to [**Releases**](https://github.com/Luezion/LChat/releases/latest) and download `LChat-windows.zip`.
2. Extract the whole zip into a folder of yours (e.g. `Documents\LChat`). Avoid "Program Files": the app can't update itself there.
3. Double-click `LChat.exe`. If Windows shows "Windows protected your PC", click **More info › Run anyway** (the app has no paid signature).
4. Type the channel (e.g. `gaules` or `https://twitch.tv/gaules`) and click **Connect**.

No login needed: the app only **reads** the chat.

## What it does

- **Twitch, YouTube, Kick and TikTok** at the same time, with the platform icon next to each message (use your own images if you want).
- **5 layouts**: classic list, bubbles, side scroll (niconico style), random position, and spotlight (only the last message, big).
- **"Keep the centre free"** for shooters: nothing passes over your crosshair.
- **Emotes** from Twitch, 7TV, BetterTTV and FrankerFaceZ, animated ones included.
- **Badges** for streamer, mod, VIP and sub, and each person's name colour.
- **Highlights** for subs, gifts, raids, announcements and messages that mention the streamer.
- **Filters**: hide bots, `!commands`, links and blocked words; show only subs/VIPs/mods.
- Messages deleted by moderators (and timeouts/bans) **disappear from the screen right away**.
- Fonts, gradients, rainbow, outline, glow, shadow, background strip/bubble/panel, entrance and exit animations, live preview.
- **My styles**: save your looks and share them as a text code (`LCH1-…`).
- Updates itself: when a new version is out, a window asks if you want to update.
- English, Español and Português.

![Side scroll and random position](docs/layouts.png)

## Show the chat on stream (OBS)

1. In LChat: **Settings › Stream (OBS)** › **Copy link** (this also turns it on).
2. In OBS: **Sources › + › Browser**, paste the link in **URL**, set width/height to your screen size (e.g. 1920 × 1080).
3. Right-click the source › **Transform › Fit to screen**, and keep it above the game. The chat shows in the same place as on your screen.

Viewers see the chat with the same look as on your screen. Everything runs on your PC (`localhost`): no account, nothing goes to the internet. You can also choose to show the chat **only on stream**.

## Shortcuts (change them in Settings › Shortcuts)

| Shortcut | What it does |
|---|---|
| `Ctrl+Alt+C` | show/hide the chat |
| `Ctrl+Alt+M` | move mode: drag the chat box, resize it from the corner; press again to finish |
| `Ctrl+Alt+S` | settings |

They use Ctrl+Alt so they don't clash with LLyrics (Ctrl+Shift).

## Is it safe with anticheats?

LChat doesn't read the game's memory, doesn't inject anything and doesn't capture the screen. It's only a transparent window that stays on top and lets clicks through, the same kind of thing Discord and OBS do. Use the game in **borderless / windowed fullscreen**: in exclusive fullscreen no overlay can appear on top.

---

Not affiliated with Twitch. Fonts under the SIL Open Font License (see `fonts/`).
