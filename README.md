# Relic Roulette

**A free Twitch chaos mod for Tomb Raider I, II and III Remastered. Your chat votes on what happens to Lara next.**

Killer whales swimming through the air. A T-Rex charging while Lara strikes a pose. Fifty Foot Lara squeezing through
doorways. Boulders, darts, Pogo Lara, Vertigo, Paint Job Deluxe and hundreds more. Every round, your chat picks one.

**[⬇️ Download the latest version](https://github.com/AstroShroomie/Relic-Roulette/releases/latest)** · Free · Tomb Raider I, II and III · Works with Twitch and OBS

---

## What it does

- 🗳️ **Chat votes** on the next chaos card every round, live on stream.
- 🦖 **Enemies in any level:** send the T-Rex, the dragon, Turbo Raptors or a Killer Whale anywhere in the game. They run on the game's own AI.
- 🎲 **Chaos cards:** Fifty Foot Lara, Heads Up!, Mannequin Challenge, Strike a Pose, Flatland, Vertigo, snowmobiles in Venice and loads more.
- 💎 **Bits:** viewers can cheer to send a boss straight in, with their name floating over its head, or buy Mercy for Lara.
- 🔥 **Hard Mode:** Turbo enemies at triple speed that hit even harder.
- 📺 **OBS overlay:** shows the vote, the chaos that's active and the kill feed.
- 💬 Optionally posts each vote in your chat.

## Install (about 5 minutes)

You need your own copy of **Tomb Raider I-III Remastered on Steam**, on Windows.

1. **Download** `Relic-Roulette-Community.zip` from the [latest release](https://github.com/AstroShroomie/Relic-Roulette/releases/latest).
2. **Unzip it** anywhere (for example your Documents folder) and run **Relic Roulette.exe**.
3. If Windows says **"Windows protected your PC"**, see [the warning below](#windows-protected-your-pc).
4. Press **Install**, then **Start**. The first start prepares the levels once, which takes a few minutes.
5. Pick your game and you're in. Press **Try demo** to see the cards in action before you connect Twitch.

**Already have it?** Open Relic Roulette and press **Update** when it offers a new version. Your settings, Twitch sign-in and installed levels are kept.

## Set it up for your stream

1. **Twitch:** in the app, type **Your Twitch channel** and press **Connect**. That's all chat voting needs.
   Want each vote posted in chat too? Press **Sign in on Twitch** and switch on **Post votes in chat**.
2. **OBS:** add a **Browser Source** with the URL `http://127.0.0.1:19796/overlay`, width **900**, height **520**.
   Relic Roulette has to be running for the overlay to show.
3. **Bits (optional):** set the prices for the boss spawns, Curse and Mercy in **Settings**, or leave them as they are.
4. Press **Unleash chaos**. **F12** is the emergency stop at any time.

## Good to know

- **Built for tank controls.** With modern controls some effects may not work fully. Switch to tank controls in the game's settings for the full experience.
- **Your game and saves are safe.** Install swaps 45 Tomb Raider I level files in your Steam folder after backing them up, and keeps the mod's saves apart from yours. **Remove** puts the original files and your own saves back exactly.
- **When Steam updates the game,** the mod pauses until it's updated, and the app tells you. The game itself keeps working. Press **Remove** to play normally in the meantime, and watch here for the update.
- The full source of the app and its tools is inside the zip. Relic Roulette is free software under the GPL-3.0 licence, with no warranty.

## "Windows protected your PC"

Relic Roulette isn't code signed (signing costs money every year, and the mod is free), so Windows may warn you the first time you run it.

1. Click **More info**.
2. Click **Run anyway**.

Some antivirus programs also flag it, because it hooks into a running game the way mods and trainers do.
If yours removes a file, restore it and add the Relic Roulette folder as an exception. The full source code is in the zip if you'd like to check it.

## Found a bug or have an idea?

[Open an issue](https://github.com/AstroShroomie/Relic-Roulette/issues) and tell us what happened, which game and level you were in, and which card was active.

---

Mod and music by **AstroShroomie**.
Relic Roulette is a fan-made mod and is not affiliated with or endorsed by Crystal Dynamics, Aspyr or the owners of Tomb Raider.
