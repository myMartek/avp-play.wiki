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

**Den Raum einblenden (Progressive Immersion, seit AVP Play 1.10.15):** In den Einstellungen des Spiels, auf der Seite **Immersion & Hände**, schalte **Progressive Immersion** ein und starte das Spiel. Wenn du jetzt die Digital Crown **drehst**, zieht sich das Spiel in ein Fenster über deinem Raum zusammen. Bei 0 % siehst du nur noch den Raum, und der Ton blendet aus. Drehst du zurück, kommt beides wieder. Danach bittet dich ein Hinweis, die Finger kurz zusammenzutippen – dann reagieren die Controller wieder. Der Schalter ist für jedes Spiel einzeln und steht am Anfang auf Aus. Bei Mixed-Reality-Spielen gibt es ihn nicht, dort siehst du den Raum ohnehin.

**Einstellungen ändern:** Die meisten Einstellungen gelten ab dem nächsten Start. Also: Spiel beenden, öffnen, **Einstellungen** ändern, **Starten**.

---

## Die Einstellungen eines Spiels

Jedes Spiel hat eigene Einstellungen. Was du in Beat Saber einstellst, gilt nicht für Walkabout.

Seit AVP Play 1.10.20 öffnen sich die Einstellungen als Fenster in drei Teilen: links die **Seiten**, in der Mitte die **Einstellungen** der Seite, rechts **was die Einstellung bewirkt**. Neben jeder Einstellung steht ein **ⓘ** – tippst du darauf, erscheint rechts die Erklärung. Sie erscheint auch von selbst, sobald du eine Einstellung änderst. Hat eine Einstellung zwei Varianten, zeigt ein **geteiltes Bild** beide auf einmal: links die niedrigere, rechts die höhere. Tippst du auf das Bild, öffnet es sich groß, und du kannst zwischen beiden wechseln.

![Die Einstellungen eines Spiels: die Seite Presets](images/de/vp-settings-presets.jpg)

### Presets

Ein Preset stellt das ganze **Bild** auf einmal ein. Bildrate, Steuerung, Sprache und Spielbereich bleiben, wie du sie gewählt hast.

- **Qualität** – das nächstgrößere Bild (wenn es nicht schon das größte ist), übers ganze Display gezeichnet und fein darauf gebracht. Schärfer, und mehr Arbeit für das Headset.
- **Vision Pro M5** – die Einstellungen, mit denen das Spiel abgestimmt wurde. Eine neue Installation startet damit.
- **Leistung** – das Bild mit 75 %, und **MetalFX** macht es wieder scharf. Flüssiger und kühler, etwas weicher.
- **Eigene** – stell das Bild so ein, wie es dir gefällt, und speichere es unter einem Namen. **Teilen** schickt ein Preset als Text, **Einfügen** liest eins wieder ein.

Rechts steht, was du seit dem zuletzt gewählten Preset geändert hast – zum Beispiel *Auflösung 75 % → 85 %*.

**Du hast eine Vision Pro mit M2?** Die Presets sind auf einer M5 abgestimmt. Fang mit *Leistung* an, speichere, was gut läuft, als eigenes Preset und teile es auf GitHub, damit andere mit einer M2 es nutzen können. Die Einstellungen wissen, auf welcher Vision Pro sie laufen: Auf einer M2 stehen bei der Bildrate 90 und 100 zur Wahl.

### Steam Cloud

Nur in Spielen, die ihre Spielstände in der Steam Cloud haben (bisher Half-Life: Alyx), direkt unter *Presets*: Melde dich hier im Spiel mit deinem Steam-Konto an, dann werden deine Spielstände bei jedem Start mit Steam abgeglichen. Die Anmeldung bestätigst du in der Steam-App auf dem Handy.

### Bild

![Einstellungen: Bild](images/de/vp-settings-picture.jpg)

- **Auflösung** – wie fein das Spiel gezeichnet wird. Ruckelt das Bild beim Umsehen, etwas verringern.
- **MetalFX-Hochskalieren** – macht ein Bild unter 100 % wieder scharf. Einschalten bei 100 % setzt die Auflösung auf 75 %.
- **Maximale Auflösung je Auge** – die größte Bildgröße. Über der Größe, mit der das Spiel getestet wurde, kann es ruckeln oder nicht starten.
- **Foveated Rendering** – hält die Bildmitte scharf und zeichnet die Ränder gröber. Spiele laufen damit flüssiger.
- **Kantenglättung** – glättet gezackte Kanten (nur in manchen Spielen).
- **Ausgabe aufs Display** – wie fein das fertige Bild aufs Display kommt. *Leicht* lässt dem Grafikchip mehr Zeit fürs Spiel.

### Bildrate

- **Bildrate** – *Bis 100* (Standard, am stabilsten) oder *Bis 120* (flüssiger, wo das Spiel es schafft). Auf einer Vision Pro mit M2 heißt es *Bis 90* oder *Bis 100*. Kommt ein Spiel nicht mit, halbiert die Vision Pro die Rate eine Weile. Mixed-Reality-Spiele haben diese Wahl nicht.
- **Bildtakt** – *Jedes Bild* oder *Jedes zweite Bild*: Das Spiel zeichnet dann gleichmäßig die Hälfte der Bilder – für ein Spiel, das die volle Rate nicht ganz hält und ungleichmäßig ruckelt.
- **Zwischenbilder** – für ein Spiel, das weniger Bilder zeichnet, als das Display zeigt: *Aus*, *Vorausberechnet* oder *Dazwischen*. Die App errechnet die fehlenden Bilder aus den letzten beiden des Spiels; deine Kopfbewegung bleibt so schnell wie vorher. Manche Spiele sagen AVP Play, wie sich jeder Teil ihres Bildes bewegt hat, und das wird dann genutzt (bisher HITMAN 3 VR: Reloaded, Assassin's Creed Nexus VR und LEGO Bricktales). Nicht zusammen mit MetalFX-Hochskalieren. Bei eingeblendeter Leistungsanzeige (**Create** und **Options** eine Sekunde zusammen halten) wechselt ein kurzer Tipp auf beide zwischen den dreien.

### Immersion und Hände

- **Progressive Immersion** – siehe oben, *Den Raum einblenden*.
- **Meine echten Hände über dem Spiel zeigen** – normalerweise aus, weil die meisten Spiele eigene Hände oder Controller zeichnen.
- **Pinch zieht den Trigger** – an: Finger zusammentippen zieht den Trigger.

### Steuerung, Spielbereich, Spiel

- **Steuerung** – der Controllertyp (*Standard-Controller* oder *Surreal Touch*), ob ein gewöhnlicher Gamecontroller verbunden ist (koppeln auf der Vision Pro unter **Einstellungen › Bluetooth**, siehe [Steuerung](Steuerung)), und die Ausrichtung der Controller für Bastler.
- **Spielbereich** – alles dazu steht auf der Seite [Spielbereich](Spielbereich).
- **Spiel** – die **Sprache des Spiels** (wie diese Vision Pro, Englisch oder eine von 21 weiteren; die Vorgabe für neue Spiele stellst du am Mac unter [Einstellungen der App](Einstellungen-der-App) ein) und der **Spielername** für Spiele, die einen zeigen.

### Erweitert und Diagnose

Einstellungen, die du zum Spielen nicht brauchst: Videos im Spiel, *Bild über RealityKit (Machbarkeitstest)*, das Mikrofon in Spielen mit Sprachchat und **Test** – Schalter für Verbesserungen, die eingebaut, aber noch nicht für alle an sind (darunter: die Leistungsanzeige von Anfang an zeigen). Unter **Diagnose** steht das Protokoll des Spiels: **Protokoll weitergeben** schickt es zum Beispiel per AirDrop an deinen Mac, wenn du ein Problem meldest.

---

## Besonderheiten einzelner Spiele

### Walkabout Mini Golf

- **Alle Putter und Bälle freischalten** – schaltet alle verlorenen Bälle, die Foxhunt- und Aktivitäts-Putter und erspielte Homestar-Feiern frei. Geht erst, nachdem das Spiel einmal gestartet wurde. Kann nicht rückgängig gemacht werden (die App legt aber vorher eine Sicherung an).
- **Mikrofon** – damit dich andere im Mehrspieler-Sprachchat hören. Die Vision Pro fragt einmal nach der Erlaubnis.

### Half-Life: Alyx

- **Steam Cloud** hat eine eigene Seite direkt unter *Presets*.
- **Bild** – Auflösung und MetalFX, dann die eigenen Regler des Spiels: Bildgröße, Sichtfeld (*Beschnitten* oder *Voll*), Kantenglättung, Foveated Rendering, Ausgabe aufs Display, Effekte und Texturspeicher. *Qualität* zeichnet das volle Sichtfeld in der größten Bildgröße.
- **Bildrate** – mit dem **Bildtakt** (hier Standard: *Jedes zweite Bild*) und den Zwischenbildern (Standard *Dazwischen*).
- **Steuerung** – Controllertyp, **Laufgeschwindigkeit**, **Nach dem Laden auf den Trigger warten** und der Gamecontroller.
- **Sprache** (inklusive deutscher Stimmen, wenn installiert).

Leistungsanzeige und der Schalter für die Tiefenwerte stehen unter **Erweitert**.

Beim Laden zeigt das Spiel seinen eigenen Ladebildschirm: die goldene Karte von City 17 mit deinem Weg durch die Stadt, in der Sprache des Spiels. Beim Spielstart und im Prolog bleibt es beim Laden schwarz, das ist normal.

---

➡️ [Spielbereich (Raum vermessen)](Spielbereich)
