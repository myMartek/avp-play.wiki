🇩🇪 [Deutsche Fassung](Auf-der-Vision-Pro)

# On the Vision Pro

Every game AVP Play installs is an app of its own on the Vision Pro. You find it on the Home View like any other app.

## The start window

When you open a game, a window with the game's picture and name appears first.

![Beat Saber's start window on the Vision Pro](images/en/vp-start-window-room.jpg)

- **Start** – starts the game. The window closes once the game is running.
- **Settings** – this game's settings (see below).
- **Measure room** – set up your play area (see [Play area](Play-Area)). Greyed out when the play area is set to *Stationary* or *Off*.
- **Play area** – *Room scale*, *Stationary* or *Off*, and **At the edge** – *Wall* or *Fade out*. Right under *Start*, without going into the settings (see [Play area](Play-Area)).
- Bottom right: the version of the game and of the toolchain.

![The start window up close](images/en/vp-start-window.jpg)

**On the first start** many games prepare their graphics ("Preparing graphics: X of Y"). That takes a few minutes the first time and only seconds after that. Just wait – the game then starts by itself.

**Quitting a game:** Press the **Digital Crown**. The game ends itself shortly after. The next time you open it, it starts fresh – there is no pausing and resuming in the background.

**Showing your room (progressive immersion, since AVP Play 1.10.15):** In a game's settings, on the page **Immersion & hands**, turn on **Progressive immersion** there and start the game. When you now **turn** the Digital Crown, the game shrinks into a window over your room. At 0 % you only see the room, and the sound fades out. Turn back and both return. Afterwards a note asks you to tap your fingers together briefly – then the controllers respond again. The switch is separate for every game and starts off. Mixed-reality games do not have it; there you see your room anyway.

**Changing settings:** Most settings apply from the next start. So: quit the game, open it, change **Settings**, **Start**.

---

## A game's settings

Each game has its own settings. What you set in Beat Saber doesn't apply to Walkabout.

Since AVP Play 1.10.20 the settings open as a window in three parts: the **pages** on the left, the **settings** of the page in the middle, and on the right **what the setting does**. Next to every setting is an **ⓘ** – tap it, and its explanation appears on the right. The explanation also appears by itself as soon as you change a setting. Where a setting has two variants, a **split picture** shows both at once: the lower one on the left, the higher one on the right. Tap the picture for a large view, where you can switch between the two.

![A game's settings: the Presets page](images/en/vp-settings-presets.jpg)

### Presets

A preset sets the whole **picture** at once. Frame rate, controls, language and play area stay as you chose them.

- **Quality** – the next larger picture (unless it is the largest already), drawn over the whole display, finely put on it. Sharper, and more work for the headset.
- **Vision Pro M5** – the settings the game was tuned with. A new installation starts with them.
- **Performance** – the picture at 75 % with **MetalFX** making it sharp again. Smoother and cooler, a little softer.
- **Your own** – set the picture the way you like it and save it under a name. **Share** sends a preset as text, **Paste** reads one back in.

On the right, the page says what you have changed since the preset you chose last – for example *Resolution 75 % → 85 %*.

**Have a Vision Pro with the M2?** The presets were tuned on an M5. Start from *Performance*, save what runs well as your own preset and share it on GitHub, so others with an M2 can use it. The settings know which Vision Pro they run on: on an M2 the frame rate choices are 90 and 100.

### Steam Cloud

Only in games that keep their saves in Steam Cloud (so far Half-Life: Alyx), right under *Presets*: sign in with your Steam account here in the game, and your saves are kept in step with Steam at every start. You confirm the sign-in in the Steam app on your phone.

### Picture

![Settings: Picture](images/en/vp-settings-picture.jpg)

- **Resolution** – how finely the game is drawn. If the picture stutters when you look around, lower it a little.
- **MetalFX upscaling** – makes a picture below 100 % sharp again. Turning it on at 100 % sets the resolution to 75 %.
- **Max resolution per eye** – the largest picture size. Above the size the game was tested with, it may stutter or not start.
- **Foveated rendering** – keeps the middle of the picture sharp and draws the edges more coarsely. Games run more smoothly with it.
- **Edge smoothing** – smooths jagged edges (only in some games).
- **Display output** – how finely the finished picture goes to the display. *Light* leaves the graphics chip more time for the game.

### Frame rate

- **Frame rate** – *Up to 100* (default, the most stable) or *Up to 120* (smoother, where the game manages it). On a Vision Pro with the M2 it is *Up to 90* or *Up to 100*. When a game can't keep up, the Vision Pro halves the rate for a while. Mixed-reality games don't have this choice.
- **Frame cadence** – *Every refresh*, or *Every second refresh*: the game then draws an even half of the pictures – for a game that does not quite hold the full rate and stutters unevenly.
- **Frame generation** – for a game that draws fewer pictures than the display shows: *Off*, *Ahead* or *In between*. The app makes the missing pictures from the game's last two; your head's movement stays as quick as before. Some games tell AVP Play how every part of their picture moved, which it then uses (so far HITMAN 3 VR: Reloaded, Assassin's Creed Nexus VR and LEGO Bricktales). Not while MetalFX upscaling is on. With the performance panel shown (hold **Create** and **Options** together for a second), a short tap of the two cycles the three.

### Immersion and hands

- **Progressive immersion** – see above, *Showing your room*.
- **Show my real hands over the game** – normally off, because most games draw their own hands or controllers.
- **Pinch pulls the trigger** – on: pinching your fingers pulls the trigger.

### Controls, play area, game

- **Controls** – the controller type (*Standard controllers* or *Surreal Touch*), whether an ordinary game controller is connected (pair it on the Vision Pro under **Settings › Bluetooth**, see [Controls](Controls)), and the controller alignment for tinkerers.
- **Play area** – everything about it is on the [Play area](Play-Area) page.
- **Game** – the **game language** (like this Vision Pro, English or one of 21 others; the default for new games is set on the Mac under [App settings](App-Settings)) and the **player name** for games that show one.

### Advanced and diagnostics

Settings you don't need to play: in-game videos, *Picture through RealityKit (proof of concept)*, the microphone in games with voice chat, and **Test** – switches for improvements that are built in but not yet on for everyone (one of them: show the performance panel from the start). Under **Diagnostics** is the game's log: **Export log** sends it, for example by AirDrop, to your Mac when you report a problem.

---

## Special features of single games

### Walkabout Mini Golf

- **Unlock all putters and balls** – unlocks every lost ball, the Foxhunt and activity putters and earned Homestar celebrations. Works only after the game has been started once. Cannot be undone (the app makes a backup first, though).
- **Microphone** – so others hear you in multiplayer voice chat. The Vision Pro asks for permission once.

### Half-Life: Alyx

- **Steam Cloud** has its own page right under *Presets*.
- **Picture** – Resolution and MetalFX, then the game's own dials: picture size, field of view (*Trimmed* or *Full*), edge smoothing, foveated rendering, display output, effects and texture memory. *Quality* draws the full field of view at the largest picture size.
- **Frame rate** – including the **frame cadence** (*Every second refresh* is the default here) and frame generation (default *In between*).
- **Controls** – controller type, **Walking speed**, **Wait for the trigger after loading**, and the game controller.
- **Language** (including German voices if installed).

The performance panel and the depth-sample switch are under **Advanced**.

While loading, the game shows its own loading screen: the golden map of City 17 with your way through the city, in the game's language. At the start of the game and in the prologue the screen stays black while loading. That is normal.

---

➡️ [Play area (measure room)](Play-Area)
