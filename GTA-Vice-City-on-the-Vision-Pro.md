🇩🇪 [Deutsche Fassung](GTA-Vice-City-auf-der-Vision-Pro)

# GTA Vice City

From AVP Play 1.10.17 on you can play **Grand Theft Auto: Vice City** on the Vision Pro – the whole game runs on the headset itself, in 3D around you, seen from behind your character.

The project [reVC for visionOS](https://github.com/LowRiderXR/revc-visionos-app) by LowRiderXR makes this possible. It runs **reVC**, a rebuilt version of the game's engine made by the re3 project. AVP Play fetches that project when you install the game (a few megabytes) and takes care of the rest: the game files from your Steam purchase, the build and the install.

## What you need

- **GTA Vice City bought on Steam** – the classic Windows version (Steam app 12110). It was sold on Steam until 2019; if you bought it then, or as part of a GTA bundle, it is in your library. The *Definitive Edition* does **not** work. Nothing of the game is distributed – everything comes from your own purchase.
- The **Steam sign-in** under [Setup](Setup#5-sign-in-to-steam-optional).
- A **game controller** (Xbox or PlayStation). There is no hand control.
- An Apple developer account. A **free one should do** too (not tried yet); then the game has to be installed again every 7 days.
- **Space:** about 2 GB on the Mac (plus about 0.6 GB for the build), about 1.6 GB on the Vision Pro.
- It was tested on a **Vision Pro with M5**.

## Installing

1. Tick **Steam** above the list of games and open **Grand Theft Auto: Vice City (reVC)**.
2. Click **Install**.

What happens:

- AVP Play downloads the game from your Steam account (about 1.3 GB).
- The app is built on your Mac. The first time, the engine and a few libraries are downloaded for it; that takes a few minutes. Later installs are faster.
- At the end the game data is copied to the Vision Pro (about 1.6 GB).

## On the Vision Pro

The game first opens a **start window** with **Start** and **Settings**.

- **Settings › Picture:** the **base resolution per eye**, the **Resolution** slider (a share of it – lower it if the picture stutters) and **Upscaling**: with **MetalFX** the smaller picture is brought back up sharply.
- **Settings › Controls:** how fast the right stick turns the camera.
- **Settings › Saved games:** **Export** your saved games before you delete the app – AVP Play does not back them up for this game.
- **Performance panel:** hold **Create** and **Options** (on an Xbox controller: **View** and **Menu**) together for a second to show or hide it.

The game's own options (draw distance, language, radio, subtitles) are in its menu: press **Options** (Menu) while you play.

## Controls

The game uses its original PlayStation 2 layout. You can see it in the game's options, with a picture of your controller.

- **In a vehicle**, **View** (Create) switches the camera – one of the views is from the driver's seat (first person).
- **On foot** there is no first-person view; moving the right stick while standing still lets you look around for a moment.
- **Aiming** is easiest with a rifle: press **RB** (R1) for the scope and aim with your head.

## Limits

- The first time something new appears (rain, explosions, inside a building), the game may stutter for a moment. This happens only once.
- reVC's original code has **no licence**: its makers did not give it one. AVP Play uses it as it is published. See [THIRD-PARTY.md](https://github.com/myMartek/avp-play/blob/main/THIRD-PARTY.md#gta-vice-city-through-revc).
- With AVP Play Remote in the mode **This Headset (without a Mac)** the game cannot be installed; it needs the Mac.

---

➡️ [Minecraft](Minecraft-on-the-Vision-Pro)
