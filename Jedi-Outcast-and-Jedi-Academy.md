🇩🇪 [Deutsche Fassung](Jedi-Outcast-und-Jedi-Academy)

# Jedi Outcast and Jedi Academy

From AVP Play 1.10.18 on you can play **Jedi Outcast** and **Jedi Academy**, the two classics of the early 2000s, on the Vision Pro – in VR, running on the headset itself.

The open-source VR engine [JKXR](https://github.com/Team-Beef-Studios/JKXR) by Team Beef makes this possible; it is based on OpenJK. AVP Play uses its port to the Vision Pro. It fetches that project when you install a game and takes care of the rest: the game files from your Steam purchase, the build and the install.

Each game is an app of its own, with its own tile in AVP Play and its own icon on the headset.

## What you need

- **The game bought on Steam:** Jedi Outcast (Steam app 6030) or Jedi Academy (Steam app 6020). Nothing of the games is distributed – everything comes from your own purchase.
- The **Steam sign-in** under [Setup](Setup#5-sign-in-to-steam-optional).
- **PlayStation VR2 Sense controllers.**
- An Apple developer account. A **free one should do** (the app asks for no special permission; not tried yet); then the game has to be installed again every 7 days.
- **Space:** Jedi Outcast about 0.7 GB, Jedi Academy about 1.3 GB. Only the game's folder `base` is copied to the Vision Pro.
- It was tested on a **Vision Pro with M5**.

## Installing

1. Tick **Steam** above the list of games and open **Jedi Outcast** or **Jedi Academy**.
2. Click **Install**.

What happens:

- AVP Play downloads the game from your Steam account. The game's page says how much is still to download.
- The app is built on your Mac from the port's source code.
- At the end the game data is copied to the Vision Pro.

**Download Only** below the button only downloads the files.

## On the Vision Pro

The game opens a **start window** first, like AVP Play's other games.

- **Sharper textures** can be downloaded in the app itself, under **Settings**.
- **Performance panel:** hold **Create** and **Options** together for a second to show or hide it.

## Saved games

Your saved games stay inside each game's app. AVP Play does not back them up: if you delete the app, they are gone.

## Limits

- On the game's page the toolchain is shown as **JKXR 705**. That number counts the versions of the port and has nothing to do with AVP Play's own toolchain number.
- Jedi Outcast was played on the Vision Pro; Jedi Academy was installed there and its app seen on the headset. How far into the games it was played was not reported.
- With AVP Play Remote in the mode **This Headset (without a Mac)** the games cannot be installed; they need the Mac.
- JKXR is free software under the GPL-2.0. See [THIRD-PARTY.md](https://github.com/myMartek/avp-play/blob/main/THIRD-PARTY.md).

---

➡️ [Games from Steam](Steam-Games)
