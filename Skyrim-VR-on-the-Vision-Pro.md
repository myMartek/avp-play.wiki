🇩🇪 [Deutsche Fassung](Skyrim-VR-auf-der-Vision-Pro)

# Skyrim VR

From AVP Play 1.10.17 on you can play **The Elder Scrolls V: Skyrim VR** on the Vision Pro – the whole game runs on the headset itself, with no streaming from a PC.

The project [Skyrim VR on Apple Vision Pro](https://github.com/gseddon/Skyrim-VR-Vision-Pro) by gseddon makes this possible. AVP Play fetches that project when you open the game's page (a few megabytes) and takes care of the rest: the game files from your Steam purchase, mods, languages and the install.

## What you need

- **Skyrim VR bought on Steam** (the Windows version). Nothing of the game is distributed – everything comes from your own purchase.
- The **Steam sign-in** under [Setup](Setup#5-sign-in-to-steam-optional).
- A **paid Apple developer account**. This game does not work with a free one: it needs a memory permission that Apple gives to paid accounts only.
- **PlayStation VR2 Sense controllers.**
- **Space:** about 40 GB on the Mac, about 16 GB on the Vision Pro (up to 25 GB with mods and a second language).
- It was tested on a **Vision Pro with M5**.

## Installing

1. Tick **Steam** above the list of games and open **The Elder Scrolls V: Skyrim VR**.
2. Click **Install**.

The first install takes a good while:

- AVP Play downloads the game from your Steam account (about 15 GB).
- Then the game's program is **translated for Apple's chips** on your Mac, and its graphics programs (shaders) are prepared. A few tools are downloaded once for this.
- At the end the game data is copied to the Vision Pro (about 15 GB).

Later installs are much faster, because what was translated stays on the Mac.

## Mods

The game's page has a box **Mods** with two sets. Both are off until you switch them on:

- **Hands, body and menus** – you see your body, you can grab things with your hands and pull them towards you, and the menus are clearer (SKSE VR, SkyrimVRTools, HIGGS, PLANCK, VRIK, SkyUI VR).
- **Sharper landscape and buildings** – the textures of Skyland.

The mod files come from **Nexus Mods**; you need a (free) account there.

- **Without a key:** AVP Play opens each download page in your browser. There you click “Manual download” and “Slow download”. The file is picked up from your Downloads folder.
- **With a key** (Nexus Premium only): enter your personal key in the **Mods** box. Then AVP Play downloads everything itself and shows the progress.

With the first set the game starts **once, muted, for a few minutes on your Mac** during the build. This is needed so the mods can be built in.

Switching mods on or off is an update: install the game again afterwards. Your saved games stay.

**Good to know:** in a saved game that was made without mods, your body only appears from the second load on.

## Language

The game has no menu of its own for the language. You choose it like this:

- **Texts:** German, French, Italian, Spanish, Polish and Russian are already in the game data. The game takes the **Game language** from the [app settings](App-Settings). You can also change it on the headset: in the start window under **Settings › Language & graphics › Game language**.
- **Voices** are a download of their own. On the game's page, tick your language under **Optional Content** and install again (about 2 GB each). Without this download you hear English voices with the texts of your language.
- **Japanese and Chinese (traditional)** exist only with their download. Chinese has no voices of its own; the voices stay English.

If you untick a language again, AVP Play frees its space on the Vision Pro with the next install.

## On the Vision Pro

The game first opens a **start window** with **Start** and **Settings**.

- **Settings** open as a window of pages, with the explanation of each setting on the right (see [On the Vision Pro](On-the-Vision-Pro)). On top, **Presets** set the whole picture: *Quality* (base resolution 3584, the whole picture, highest display quality), *Vision Pro M5* (the start settings: 3072 at 75 % with MetalFX) and *Performance* (2560 at 75 % with MetalFX), plus presets of your own.
- **Picture:** base resolution, resolution, upscaling, foveated rendering (the edge of the picture is drawn with less effort), unseen edge, display quality and picture filter. **Frame rate:** frame rate and smoothness.
- **Language & graphics**, **Turning & movement** and a page for each group of the game's own options (controls, comfort, body, interface, teleport).
- **Performance panel:** hold **Create** and **Options** together for a second to show or hide it.

With the mod set “Hands, body and menus”:

- **Grabbing:** hold your hand at an object and press the trigger or the grip button.
- **Pulling:** point at a distant object, hold the trigger or the grip button and flick your hand towards you.

## With AVP Play Remote

You can install Skyrim VR from the headset while the Remote is **connected to your Mac**: the game's page there shows the mods and languages too. AVP Play on the Mac does the work.

In the mode **This Headset (without a Mac)** it is not possible: translating the game needs the Mac. See [[Remote Control]].

## Limits

- On a Vision Pro with M5 the game runs at about **24 to 30 pictures a second**. That is playable, but less smooth than a Quest game.
- With the set “Sharper landscape and buildings” little working memory stays free on the headset. If the game ends with it, switch the set off or choose a smaller **base resolution**.
- AVP Play does not back up this game's saved games yet.

---

➡️ [Beat Saber with mods](Beat-Saber-with-Mods)
