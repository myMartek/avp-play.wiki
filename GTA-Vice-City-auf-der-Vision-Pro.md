🇬🇧 [English version](GTA-Vice-City-on-the-Vision-Pro)

# GTA Vice City

Ab AVP Play 1.10.17 kannst du **Grand Theft Auto: Vice City** auf der Vision Pro spielen – das ganze Spiel läuft auf der Brille selbst, in 3D um dich herum, mit Blick von hinten auf deine Spielfigur.

Möglich macht das das Projekt [reVC for visionOS](https://github.com/LowRiderXR/revc-visionos-app) von LowRiderXR. Es nutzt **reVC**, einen Nachbau der Spiel-Engine vom re3-Projekt. AVP Play holt dieses Projekt, wenn du das Spiel installierst (wenige Megabyte), und kümmert sich um den Rest: die Spieldateien aus deinem Steam-Kauf, den Bau und die Installation.

## Was du brauchst

- **GTA Vice City, bei Steam gekauft** – die klassische Windows-Fassung (Steam-App 12110). Sie wurde bis 2019 bei Steam verkauft; hast du sie damals gekauft, auch in einem GTA-Paket, liegt sie in deiner Bibliothek. Die *Definitive Edition* geht **nicht**. Vom Spiel wird nichts weitergegeben – alles kommt aus deinem eigenen Kauf.
- Die **Steam-Anmeldung** unter [Einrichtung](Einrichtung#5-steam-konto-anmelden-optional).
- Einen **Controller** (Xbox oder PlayStation). Eine Steuerung mit den Händen gibt es nicht.
- Ein Apple-Entwicklerkonto. Ein **kostenloses sollte** auch gehen (noch nicht ausprobiert); dann muss das Spiel aber alle 7 Tage neu installiert werden.
- **Platz:** etwa 2 GB auf dem Mac (dazu etwa 0,6 GB für den Bau), etwa 1,6 GB auf der Vision Pro.
- Getestet wurde es auf einer **Vision Pro mit M5**.

## Installieren

1. Hake über der Spieleliste **Steam** an und öffne **Grand Theft Auto: Vice City (reVC)**.
2. Klicke auf **Installieren**.

Was dann passiert:

- AVP Play lädt das Spiel aus deinem Steam-Konto (etwa 1,3 GB).
- Die App wird auf deinem Mac gebaut. Beim ersten Mal werden dafür die Engine und ein paar Bibliotheken geladen; das dauert einige Minuten. Spätere Installationen gehen schneller.
- Zum Schluss werden die Spieldaten auf die Vision Pro kopiert (etwa 1,6 GB).

## Auf der Vision Pro

Das Spiel öffnet zuerst ein **Startfenster** mit **Start** und **Einstellungen**.

- **Einstellungen › Bild:** die **Basisauflösung je Auge**, der Regler **Auflösung** (ein Anteil davon – verringern, wenn das Bild ruckelt) und **Hochskalieren**: Mit **MetalFX** wird das kleinere Bild wieder scharf vergrößert.
- **Einstellungen › Steuerung:** wie schnell der rechte Stick die Kamera dreht.
- **Einstellungen › Spielstände:** **Sichere** deine Spielstände, bevor du die App löschst – AVP Play sichert sie bei diesem Spiel nicht.
- **Leistungsanzeige:** **Create** und **Options** (beim Xbox-Controller **View** und **Menü**) eine Sekunde zusammen halten, um sie zu zeigen oder auszublenden.

Die eigenen Optionen des Spiels (Sichtweite, Sprache, Radio, Untertitel) findest du in seinem Menü: im Spiel **Options** (Menü) drücken.

## Steuerung

Das Spiel nutzt seine ursprüngliche Belegung der PlayStation 2. Du siehst sie in den Optionen des Spiels, mit einem Bild deines Controllers.

- **Im Fahrzeug** schaltet **View** (Create) die Kamera um – eine der Ansichten ist vom Fahrersitz aus (Ich-Perspektive).
- **Zu Fuß** gibt es keine Ich-Perspektive; bewegst du im Stehen den rechten Stick, kannst du dich kurz umsehen.
- **Zielen** geht am leichtesten mit einem Gewehr: **RB** (R1) für das Zielfernrohr drücken und mit dem Kopf zielen.

## Grenzen

- Wenn zum ersten Mal etwas Neues auftaucht (Regen, Explosionen, das Innere eines Gebäudes), kann das Spiel kurz ruckeln. Das passiert nur einmal.
- Der Original-Code von reVC hat **keine Lizenz**: Seine Macher haben ihm keine gegeben. AVP Play nutzt ihn so, wie er veröffentlicht ist. Siehe [THIRD-PARTY.md](https://github.com/myMartek/avp-play/blob/main/THIRD-PARTY.md#gta-vice-city-through-revc).
- Mit AVP Play Remote im Modus **Diese Brille (ohne Mac)** lässt sich das Spiel nicht installieren; es braucht den Mac.

---

➡️ [Minecraft](Minecraft-auf-der-Vision-Pro)
