🇬🇧 [English version](On-the-Vision-Pro)

# Auf der Vision Pro

Jedes Spiel, das AVP Play installiert, ist auf der Vision Pro eine eigene App. Du findest es in der App-Übersicht wie jede andere App.

## Das Startfenster

Wenn du ein Spiel öffnest, erscheint zuerst ein Fenster mit dem Bild und dem Namen des Spiels.

![Startfenster von Beat Saber auf der Vision Pro](images/de/vp-start-window-room.jpg)

- **Starten** – startet das Spiel. Das Fenster schließt sich, sobald das Spiel läuft.
- **Einstellungen** – die Einstellungen dieses Spiels (siehe unten).
- **Raum vermessen** – deinen Spielbereich festlegen (siehe [Spielbereich](Spielbereich)). Ausgegraut, wenn der Spielbereich auf *Stationär* oder *Aus* steht.
- **Spielbereich** – *Raumgröße*, *Stationär* oder *Aus*, und **Am Rand** – *Wand* oder *Ausblenden*. Direkt unter *Start*, ohne in die Einstellungen zu gehen (siehe [Spielbereich](Spielbereich)).
- Unten rechts steht die Version des Spiels und der Toolchain.

![Startfenster aus der Nähe](images/de/vp-start-window.jpg)

**Beim ersten Start** übersetzen viele Spiele ihre Grafik vor („Grafik wird vorbereitet: X von Y“). Das dauert beim ersten Mal einige Minuten, danach nur Sekunden. Einfach warten – das Spiel startet dann von selbst.

**Spiel beenden:** Drück die **Digital Crown**. Das Spiel beendet sich kurz darauf von selbst. Beim nächsten Öffnen startet es neu – es gibt kein Pausieren und Weitermachen im Hintergrund.

**Den Raum einblenden (Progressive Immersion, seit AVP Play 1.10.15):** In den Einstellungen des Spiels gibt es den Kasten **Progressiv (Digital Crown)**. Schalte dort **Progressive Immersion** ein und starte das Spiel. Wenn du jetzt die Digital Crown **drehst**, zieht sich das Spiel in ein Fenster über deinem Raum zusammen. Bei 0 % siehst du nur noch den Raum, und der Ton blendet aus. Drehst du zurück, kommt beides wieder. Danach bittet dich ein Hinweis, die Finger kurz zusammenzutippen – dann reagieren die Controller wieder. Der Schalter ist für jedes Spiel einzeln und steht am Anfang auf Aus. Bei Mixed-Reality-Spielen gibt es ihn nicht, dort siehst du den Raum ohnehin.

**Einstellungen ändern:** Die meisten Einstellungen gelten ab dem nächsten Start. Also: Spiel beenden, öffnen, **Einstellungen** ändern, **Starten**.

---

## Die Einstellungen eines Spiels

Jedes Spiel hat seine eigenen Einstellungen. Was du in Beat Saber einstellst, gilt nicht für Walkabout.

![Einstellungen eines Spiels, oberer Teil](images/de/vp-settings-top.jpg)

### Controller

**Controllertyp:** *Standard-Controller* (PlayStation-VR2-Sense-Controller, Gamecontroller und Hände) oder *Surreal Touch*. Vor dem Starten wählen. Die Wahl gilt nur für dieses Spiel.

### Bild

- **Foveated Rendering** – hält die Bildmitte scharf und zeichnet die Ränder gröber. Spiele laufen damit flüssiger. Bei manchen Spielen gibt es dafür Stufen von *Aus* bis *Sehr stark*.
- **Kantenglättung** – glättet treppenartige Kanten (nur bei manchen Spielen, z. B. Beat Saber ab 1.45). Kostet Leistung – dann am besten die Auflösung etwas senken.
- **Auflösung** – wie fein das Spiel gezeichnet wird (50–100 %). Ruckelt das Bild beim Umsehen, etwas senken.
- **MetalFX-Hochskalieren** – steht auf der Vision Pro direkt unter der Auflösung. Macht das Bild schärfer, wenn die Auflösung unter 100 % liegt. Schaltest du es bei 100 % ein, stellt die App die Auflösung auf 75 %. Das Umschalten wirkt sofort.

### Bildrate

- **Bis 100** (Standard) – am stabilsten. Wo das Spiel nichts zeichnet, ist es schwarz.
- **Bis 120** – flüssiger, wenn das Spiel das schafft.

Schafft ein Spiel die Bildrate nicht, halbiert die Vision Pro sie für eine Weile (von 100 auf 50, von 120 auf 60). Spiele mit Mixed Reality haben diese Wahl nicht.

### Zwischenbilder

Für ein Spiel, das weniger Bilder zeichnet, als das Display zeigt. Die App errechnet die fehlenden Bilder aus den letzten beiden des Spiels, damit Bewegungen weicher aussehen. Deine Kopfbewegung bleibt so schnell wie vorher.

- **Aus** – wie bisher. Standard in allen Spielen außer Half-Life: Alyx.
- **Vorausberechnet** – wo das Spiel kein neues Bild hat, wird sein letztes bis zu dem Moment weitergerückt, in dem es gezeigt wird.
- **Dazwischen** – die Mitte zwischen den letzten beiden Bildern des Spiels. Am weichsten; was das Spiel zeichnet, kommt 10 ms später. Standard in Half-Life: Alyx.

Manche Spiele zeichnen zusätzlich, wie sich jeder Teil ihres Bildes bewegt hat. AVP Play nimmt dann das, statt zu raten: bisher **HITMAN 3 VR: Reloaded**, **Assassin's Creed Nexus VR** und **LEGO Bricktales**. Einschalten musst du dafür nichts – das passiert von selbst.

Zwischenbilder entstehen nur, solange die Vision Pro ihr Display mit 100 Hz laufen lässt. Manchmal stellt visionOS von sich aus 50 Hz ein; dann sieht das Spiel aus wie mit *Aus*.

Solange **MetalFX-Hochskalieren** an ist, entstehen keine Zwischenbilder – die Einstellung sagt das dann. Spiele mit Mixed Reality haben diese Wahl auch.

Bei eingeblendeter Leistungsanzeige (**Create** und **Options** eine Sekunde zusammen halten) wechselt ein kurzer Tipp auf beide zwischen *Aus*, *Vorausberechnet* und *Dazwischen* – so kannst du vergleichen. Die große Zahl der Anzeige ist dann, was du siehst, mit den Zwischenbildern.

### Deine Hände

**Meine echten Hände über dem Spiel zeigen** – normalerweise aus, weil die meisten Spiele eigene Hände oder Controller zeichnen.

### Gamecontroller

Zeigt, ob ein normaler Gamecontroller (DualSense, Xbox) verbunden ist. Koppeln geht auf der Vision Pro unter **Einstellungen › Bluetooth**. Siehe [Steuerung](Steuerung).

### Spielbereich

![Einstellungen: Spielbereich](images/de/vp-settings-play-area.jpg)

- **Spielbereich in diesem Spiel verwenden** – an oder aus
- **Raumgröße** oder **Stationär / sitzend**
- **Am Rand:** *Virtuelle Wand*, *Ausblenden* oder *Aus*
- **Raum vermessen**

Alles dazu auf der Seite [Spielbereich](Spielbereich).

### Spielername, Sprache des Spiels

- **Spielername** – bei Spielen, die einen Namen zeigen (z. B. Demeo).
- **Sprache des Spiels** – in welcher Sprache das Spiel startet: wie diese Vision Pro, Englisch oder eine von 21 weiteren. Eine Wahl hier bleibt, wenn das Spiel aktualisiert wird. Den Standard für neue Spiele legst du auf dem Mac in den [Einstellungen der App](Einstellungen-der-App) fest.

### Erweitert

![Einstellungen: Erweitert](images/de/vp-settings-advanced.jpg)

Hier stehen Einstellungen, die du zum Spielen nicht brauchst:

- **Bild, im Einzelnen** – unter anderem **Ausgabe aufs Display** (*Leicht*, *Standard*, *Voll*): wie fein das fertige Bild auf das Display kommt. *Leicht* lässt dem Grafikchip mehr Zeit für das Spiel.
- **Maximale Auflösung je Auge** – die größte Bildgröße. Über der getesteten Grenze kann das Spiel ruckeln oder nicht starten.
- **Durchsicht und Chroma-Key**, **Ausrichtung der Controller** – für Bastler.
- **Bild über RealityKit (Proof of Concept)** – normalerweise aus. Das Bild ist dann überall scharf, wo du hinschaust, nicht nur in der Mitte. Dafür läuft das Spiel **schlechter**: weniger Bilder pro Sekunde und ein wärmeres Headset. Nur ein Versuch; wirkt beim nächsten Start des Spiels. Bei Mixed-Reality-Spielen gibt es die Option nicht.
- **Mikrofon** – bei Spielen mit Sprachchat.
- **Test** – Schalter für Verbesserungen, die eingebaut, aber noch nicht für alle eingeschaltet sind. Manche sind bei einzelnen Spielen schon an (dann steht das dabei). Einer davon: **Leistungsanzeige im Headset von Anfang an einblenden**; direkt darunter wählst du, was ein kurzer Tipp auf Create und Options tut (*Automatisch*, Zwischenbilder, MetalFX oder nichts). Wenn andere deine Stimme übersteuert oder knisternd hören (Steam Link, Walkabout), probiere **Mikrofon: keine automatische Verstärkung** oder **Mikrofon: ungefiltert** und schick das Protokoll.
- **Diagnose** – das Protokoll des Spiels. **Protokoll weitergeben** schickt es zum Beispiel per AirDrop an deinen Mac – nützlich, wenn du ein Problem meldest. *Aufzeichnen, worauf das Spiel wartet* hilft bei Spielen, die im Ladebildschirm hängen bleiben.

![Einstellungen: Test-Schalter](images/de/vp-settings-test.jpg)

---

## Besonderheiten einzelner Spiele

### Walkabout Mini Golf

- **Alle Putter und Bälle freischalten** – schaltet alle verlorenen Bälle, die Foxhunt- und Aktivitäts-Putter und erspielte Homestar-Feiern frei. Geht erst, nachdem das Spiel einmal gestartet wurde. Kann nicht rückgängig gemacht werden (die App legt aber vorher eine Sicherung an).
- **Mikrofon** – damit dich andere im Mehrspieler-Sprachchat hören. Die Vision Pro fragt einmal nach der Erlaubnis.

### Half-Life: Alyx

Die Seite hat fünf Kästen:

- **Steam Cloud** – melde dich hier im Spiel mit deinem Steam-Konto an, damit deine Spielstände mit Steam abgeglichen werden. Die Anmeldung bestätigst du in der Steam-App auf dem Handy.
- **Bild** – Grafik-Voreinstellungen *Flüssig*, *Ausgewogen* (Standard), *Scharf* oder *Eigene*, darunter **Zwischenbilder** (Standard *Dazwischen*) und **Bildrate**. Auflösung und MetalFX stehen unter *Eigene*, bei den anderen Reglern.
- **Steuerung** – Controllertyp, **Laufgeschwindigkeit**, **Nach dem Laden auf den Trigger warten** und der Gamecontroller.
- **Sprache** (inklusive deutscher Stimmen, wenn installiert).
- **Spielbereich**.

Leistungsanzeige und der Schalter für die Tiefenwerte stehen unter **Erweitert**.

Beim Laden zeigt das Spiel seinen eigenen Ladebildschirm: die goldene Karte von City 17 mit deinem Weg durch die Stadt, in der Sprache des Spiels. Beim Spielstart und im Prolog bleibt es beim Laden schwarz, das ist normal.

---

➡️ [Spielbereich (Raum vermessen)](Spielbereich)
