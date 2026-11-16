🇬🇧 [English version](Skyrim-VR-on-the-Vision-Pro)

# Skyrim VR

Seit AVP Play 1.10.17 kannst du **The Elder Scrolls V: Skyrim VR** auf der Vision Pro spielen – das ganze Spiel läuft auf der Brille selbst, ohne Streaming von einem PC.

Möglich macht das das Projekt [Skyrim VR on Apple Vision Pro](https://github.com/gseddon/Skyrim-VR-Vision-Pro) von gseddon. AVP Play lädt dieses Projekt, sobald du die Seite des Spiels öffnest (ein paar Megabyte), und kümmert sich um den Rest: die Spieldateien aus deinem Steam-Kauf, Mods, Sprachen und die Installation.

## Was du brauchst

- **Skyrim VR bei Steam gekauft** (die Windows-Fassung). Es wird nichts vom Spiel verteilt – alles kommt aus deinem eigenen Kauf.
- Die **Steam-Anmeldung** unter [Einrichtung](Einrichtung#5-steam-konto-anmelden-optional).
- Ein **bezahltes Apple-Entwicklerkonto**. Mit einem kostenlosen Konto geht dieses Spiel nicht: Es braucht eine Speicher-Freigabe, die Apple nur bezahlten Konten gibt.
- **PlayStation VR2 Sense Controller.**
- **Platz:** etwa 40 GB auf dem Mac, etwa 16 GB auf der Vision Pro (mit Mods und einer zweiten Sprache bis zu 25 GB).
- Geprüft wurde auf einer **Vision Pro mit M5**.

## Installieren

1. Hake über der Spieleliste **Steam** an und öffne **The Elder Scrolls V: Skyrim VR**.
2. Klicke auf **Installieren**.

Die erste Installation dauert eine ganze Weile:

- AVP Play lädt das Spiel aus deinem Steam-Konto (etwa 15 GB).
- Dann wird das Programm des Spiels auf deinem Mac **für Apples Chips übersetzt**, und seine Grafikprogramme (Shader) werden vorbereitet. Dabei werden einmalig ein paar Werkzeuge geladen.
- Am Ende werden die Spieldaten auf die Vision Pro kopiert (etwa 15 GB).

Spätere Installationen sind viel schneller, weil das Übersetzte auf dem Mac bleibt.

## Mods

Auf der Seite des Spiels gibt es den Kasten **Mods** mit zwei Sets. Beide sind aus, bis du sie einschaltest:

- **Hände, Körper und Menüs** – du siehst deinen Körper, kannst Dinge mit den Händen greifen und heranziehen, und die Menüs sind übersichtlicher (SKSE VR, SkyrimVRTools, HIGGS, PLANCK, VRIK, SkyUI VR).
- **Schärfere Landschaft und Gebäude** – die Texturen von Skyland.

Die Mod-Dateien kommen von **Nexus Mods**; dafür brauchst du dort ein (kostenloses) Konto.

- **Ohne Schlüssel:** AVP Play öffnet jede Download-Seite in deinem Browser. Dort klickst du auf „Manual download“ und „Slow download“. Die Datei wird aus deinem Downloads-Ordner abgeholt.
- **Mit Schlüssel** (nur mit Nexus Premium): Trage im Kasten **Mods** deinen persönlichen Schlüssel ein. Dann lädt AVP Play alles selbst und zeigt den Fortschritt.

Mit dem ersten Set startet das Spiel beim Bauen **einmal für ein paar Minuten stumm auf deinem Mac**. Das ist nötig, damit die Mods fest eingebaut werden können.

Mods ein- oder auszuschalten ist ein Update: Installiere das Spiel danach erneut. Deine Spielstände bleiben.

**Gut zu wissen:** Dein Körper erscheint in einem Spielstand, der ohne Mods entstanden ist, erst ab dem zweiten Laden.

## Sprache

Das Spiel hat kein eigenes Menü für die Sprache. Du wählst sie so:

- **Texte:** Deutsch, Französisch, Italienisch, Spanisch, Polnisch und Russisch sind schon in den Spieldaten. Das Spiel nimmt die **Sprache der Spiele** aus den [Einstellungen der App](Einstellungen-der-App). Ändern kannst du sie auch auf der Brille: im Start-Fenster unter **Einstellungen › Sprache & Grafik › Sprache des Spiels**.
- **Sprachausgabe:** ist ein eigener Download. Hake auf der Seite des Spiels unter **Wählbare Inhalte** deine Sprache an und installiere erneut (je etwa 2 GB). Ohne diesen Download hörst du englische Stimmen zu den Texten deiner Sprache.
- **Japanisch und Chinesisch (traditionell)** gibt es nur mit ihrem Download. Chinesisch hat keine eigene Sprachausgabe; die Stimmen bleiben englisch.

Hakst du eine Sprache wieder ab, gibt AVP Play ihren Platz auf der Vision Pro bei der nächsten Installation frei.

## Auf der Vision Pro

Das Spiel öffnet zuerst ein **Start-Fenster** mit **Start** und **Einstellungen**.

- Die **Einstellungen** öffnen sich als Fenster mit Seiten, rechts steht die Erklärung zu jeder Einstellung (siehe [Auf der Vision Pro](Auf-der-Vision-Pro)). Ganz oben stellen **Presets** das ganze Bild ein: *Qualität* (Basisauflösung 3584, das ganze Bild, höchste Anzeigequalität), *Vision Pro M5* (die Starteinstellungen: 3072 mit 75 % und MetalFX) und *Leistung* (2560 mit 75 % und MetalFX), dazu eigene Presets.
- **Bild:** Basisauflösung, Auflösung, Hochskalieren, Foveated Rendering (der Bildrand wird sparsamer gezeichnet), unsichtbarer Rand, Anzeigequalität und Bildfilter. **Bildrate:** Bildrate und Flüssigkeit.
- **Sprache & Grafik**, **Drehen & Bewegung** und je eine Seite für die Gruppen der eigenen Optionen des Spiels (Steuerung, Komfort, Körper, Anzeigen, Teleport).
- **Leistungsanzeige:** Halte **Create** und **Options** zusammen eine Sekunde gedrückt, um sie ein- oder auszublenden.

Mit dem Mod-Set „Hände, Körper und Menüs“:

- **Greifen:** Hand an einen Gegenstand halten und Trigger oder Seitentaste drücken.
- **Heranziehen:** Auf einen entfernten Gegenstand zeigen, Trigger oder Seitentaste halten und die Hand kurz zu dir rucken.

## Mit AVP Play Remote

Von der Brille aus kannst du Skyrim VR installieren, wenn die Remote **mit deinem Mac verbunden** ist: Die Seite des Spiels zeigt dort auch die Mods und Sprachen. Die Arbeit macht AVP Play auf dem Mac.

Im Modus **Diese Brille (ohne Mac)** geht es nicht: Das Übersetzen des Spiels braucht den Mac. Siehe [[Fernbedienung]].

## Grenzen

- Das Spiel läuft auf einer Vision Pro mit M5 mit etwa **24 bis 30 Bildern pro Sekunde**. Das ist spielbar, aber weniger flüssig als ein Quest-Spiel.
- Mit dem Set „Schärfere Landschaft und Gebäude“ bleibt auf der Brille wenig Arbeitsspeicher frei. Wenn das Spiel sich damit beendet, schalte das Set aus oder wähle eine kleinere **Basisauflösung**.
- Spielstände dieses Spiels sichert AVP Play noch nicht.

---

➡️ [Beat Saber mit Mods](Beat-Saber-mit-Mods)
