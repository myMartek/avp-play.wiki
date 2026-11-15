🇬🇧 [English version](Minecraft-on-the-Vision-Pro)

# Minecraft

Seit AVP Play 1.10.17 kannst du **Minecraft: Java Edition** mit der VR-Mod **Vivecraft** auf der Vision Pro spielen – das Spiel läuft auf der Brille selbst.

Möglich macht das die Portierung [vivecraft-visionos](https://github.com/rebelancap/vivecraft-visionos) von rebelancap, zusammen mit [Vivecraft](https://github.com/Vivecraft/VivecraftMod) und Klepton. Danke!

Dieses Spiel ist anders als die anderen: Es kommt weder aus dem Meta-Store noch von Steam, und es wird nicht fertig geladen. **AVP Play baut die Spielteile auf deinem Mac** – aus dem, was Mojangs eigene Server ausliefern. Vom Spiel selbst gibt dieses Projekt nichts weiter.

> **Neu und noch wenig erprobt.** Gespielt wurde auf einer Vision Pro mit M5: zuerst mit den Spielteilen aus dem Release 1.0.3 der Portierung, dann mit Spielteilen, die AVP Play auf einem Mac gebaut und über die App installiert hat – bis in eine Welt, mit Ton, mit dem Kreativ-Inventar und mit **Quit Game**, das die App schließt. Wenn etwas nicht klappt: [bitte melden](https://github.com/myMartek/avp-play/issues).

## Was du brauchst

- **Minecraft: Java Edition**, gekauft mit einem **Microsoft-Konto**. Die Bedrock Edition (das Minecraft für Konsolen und Handys und „Minecraft for Windows“) zählt nicht.
- Einen **Mac mit Apple-Chip und 16 GB Arbeitsspeicher**.
- Etwa **12 GB freien Speicherplatz** auf dem Mac. Weniger lässt der Bau nicht zu.
- **Xcode** mit dem Baustein für visionOS – wie unter [Einrichtung](Einrichtung).
- **Internet** während des Baus.
- Gespielt wurde mit einem **bezahlten Apple-Entwicklerkonto**. Ob das Spiel mit einem kostenlosen Konto läuft, ist nicht ausprobiert.

## Installieren

1. Tippe unter **Spiele** oben rechts im Suchfeld **Spiele suchen** „Minecraft“ ein und öffne **Minecraft: Java Edition (Vivecraft)**.
2. Oben auf der Seite stehen zwei Kästen: **Du brauchst Minecraft: Java Edition** und **Wird auf diesem Mac gebaut**. Dort steht noch einmal, was gleich passiert.
3. Klicke auf **Installieren**.

Die erste Installation dauert **etwa 50 Minuten** (45 bis 60). Läuft auf dem Mac gleichzeitig andere große Arbeit (etwa ein zweiter Bau), dauert es länger; in einem Test waren es 89 Minuten. Du kannst unter [Aufträge](Auftraege) zusehen.

Du willst den langen Teil schon erledigen, ohne die Vision Pro zur Hand zu haben? Dann nimm **Nur Spielteile bauen**. Das baut nur die Spielteile; installiert wird später.

## Was in den 50 Minuten passiert

Der lange Teil steckt im Auftrag im Schritt **Dateien laden**. Darunter zeigt die App jeden der 20 Schritte mit Namen („Schritt 3 von 20“ und so weiter), einen Balken, wo sich ein Schritt zählen lässt, und wie lange der Bau noch ungefähr dauert.

- AVP Play holt das **Bauwerkzeug** von GitHub – genau den Stand, der im Kasten **Wird auf diesem Mac gebaut** genannt ist.
- Das Bauwerkzeug **prüft deinen Mac**: Arbeitsspeicher, freier Platz, Xcode, Internet. Fehlt etwas, sagt der Auftrag, was – und es wird nichts gebaut.
- Es lädt **Werkzeuge** für den Bau. Darunter ist Oracle GraalVM; Oracle gibt es unter seinen „GraalVM Free Terms and Conditions“ kostenlos ab. Auf deinem Mac wird dafür nichts dauerhaft installiert – alles liegt im Arbeitsordner des Baus.
- Es lädt **Minecraft von Mojangs Servern** (bei uns etwa eine Viertelstunde).
- **Zweimal läuft Minecraft kurz auf dem Mac**, zusammen etwa drei Minuten. Das gehört zum Bau. Es läuft im Hintergrund: Es erscheint kein Fenster, es gibt keinen Ton, und du kannst weiterarbeiten.
- **Lass den Mac dabei eingeschaltet und entsperrt.** Solange sein Bildschirm gesperrt ist, kann Minecraft nicht laufen: Der Bau wartet dann an dieser Stelle und macht nach dem Entsperren von selbst weiter. AVP Play hält den Bildschirm wach, solange es baut. Falls doch einmal ein kleines Minecraft-Fenster erscheint, lass es offen – es schließt sich von selbst.
- Dann wird das Spiel **für Apples Chips übersetzt** (bei uns noch einmal etwa eine Viertelstunde). Das braucht viel Arbeitsspeicher; der Mac kann dabei träge werden.
- Zum Schluss baut AVP Play die App wie bei jedem anderen Spiel und installiert sie auf der Vision Pro. Danach wird nichts mehr auf die Brille kopiert: Die Dateien des Spiels stecken in seiner App.

**Spätere Installationen** bauen die Spielteile nicht noch einmal. Auf der Seite des Spiels steht dann bei **Spielteile**, wann sie gebaut wurden. Der Arbeitsordner des Baus (etwa 7 GB) bleibt dafür auf dem Mac.

**Bringt ein Update von AVP Play ein geändertes Bauwerkzeug**, wird nur ab dem ersten Schritt neu gebaut, den die Änderung betrifft, und die Downloads bleiben liegen. Betrifft sie nur die letzten Schritte, dauert das etwa 18 statt 50 Minuten.

**Platz wieder freigeben:** **Von diesem Mac entfernen …** auf der Seite des Spiels löscht die Spielteile und den Arbeitsordner. Die App fragt vorher nach. Für das nächste Update müssen sie dann neu gebaut werden – so lange wie beim ersten Mal. Das Spiel auf der Vision Pro bleibt.

## Wenn der Bau stehen bleibt

- **Der Auftrag sagt, in welchem Schritt** es stehen geblieben ist, und nennt eine Protokolldatei. Klicke unter **Aufträge** auf **Fortsetzen**: Der Bau macht mit den Schritten weiter, die noch nicht fertig sind. Fertige Schritte werden nicht wiederholt.
- **„Dieser Mac kann die Spielteile noch nicht bauen“:** Dahinter steht, was fehlt – zum Beispiel zu wenig freier Platz, Xcode nicht fertig eingerichtet, der visionOS-Baustein fehlt oder ein Download-Server ist nicht erreichbar. Behebe das und starte die Installation noch einmal.
- **Offline ist eingeschaltet:** Die Spielteile lassen sich nur mit Internet bauen. Schalte **Offline** in den [Einstellungen der App](Einstellungen-der-App) aus und versuche es noch einmal. Sind die Spielteile schon gebaut, geht die Installation auch offline.
- **Du hast den Auftrag abgebrochen:** nicht schlimm. **Abbrechen** beendet auch ein gerade laufendes Minecraft auf dem Mac, und **Fortsetzen** macht später dort weiter.
- **Es klappt auch beim zweiten Mal nicht:** [Lege ein Issue an](https://github.com/myMartek/avp-play/issues) und nenne den Schritt und die Meldung aus dem Auftrag. Wenn du die Protokolldatei mitschickst: Darin stehen Ordnernamen von deinem Mac, also auch dein Benutzername.

## Das erste Mal starten: Microsoft-Konto anmelden

**AVP Play meldet sich nie bei Microsoft an** und prüft nicht, ob dir das Spiel gehört. Das macht das Spiel selbst – einmal, auf der Vision Pro. Vorher startet es nicht.

Das Startfenster von Minecraft ist auf Englisch.

1. Öffne **Minecraft** auf der Vision Pro. Es erscheint das Startfenster mit den Bereichen **Account** und **Play**.
2. Wähle unter **Account** die Karte **Add account** (darunter steht „Microsoft sign-in“).
3. Das Fenster zeigt einen **kurzen Code** und die Adresse **microsoft.com/link**. Öffne diese Adresse auf einem beliebigen Gerät – Handy, Mac oder Safari auf der Brille –, tippe den Code ein und melde dich mit deinem Microsoft-Konto an. Der Code läuft nach einiger Zeit ab; das Fenster zeigt, wann.
4. Zurück im Startfenster steht „Added …“ mit deinem Spielernamen. Tippe auf **OK**.

Danach brauchst du das nicht mehr zu tun.

- **Microsoft lehnt die Anmeldung mit einer Fehlermeldung ab?** Brich mit **Cancel** ab und versuche es mit einem neuen Code noch einmal. Bei unserem Test ging der zweite Versuch.
- **Das Konto hat nur die Bedrock Edition?** Dann startet das Spiel nicht. Es braucht die Java Edition.
- **Java Edition gekauft, aber noch nie gespielt?** Dann fehlt vielleicht noch dein Spielername. Das Startfenster sagt es und nennt die Seite minecraft.net/msaprofile, auf der du ihn anlegst.

## Spielen und Einstellungen

Im Startfenster, im Bereich **Play**:

- **Create world** öffnet beim ersten Mal den Titelbildschirm von Minecraft. Hast du schon eine Welt, steht dort **Continue** mit ihrem Namen. Daneben gibt es **Title screen** und **Join server**.
- **Play mode:** **Immersive VR** (das Spiel füllt den Raum um dich) oder **Windowed** (das Spiel läuft flach in diesem Fenster).
- **Picture › Picture and performance:** die Bildeinstellungen, die du von den anderen Spielen kennst – Foveated Rendering (der Bildrand wird sparsamer gezeichnet), Bildrate, Zwischenbilder, deine echten Hände über dem Spiel und unter **Erweitert** die Auflösung je Auge. Sie gelten ab dem nächsten Start.
- **Turning:** **Snap 45** dreht in Schritten von 45° (Voreinstellung), **Smooth** dreht weich.
- Der große Knopf unten startet das Spiel: **Play in VR** oder **Play in a window**.

Sobald das Bild des Spiels da ist, **schließt sich das Startfenster**.

**Startwerte:** Eine neue Spielerin oder ein neuer Spieler beginnt mit **Renderentfernung 5** und **Simulationsentfernung 8**. Damit lief das Spiel bei uns am besten. Ändern kannst du beides in den Grafikeinstellungen von Minecraft selbst. Hast du schon eigene Einstellungen, bleiben sie, wie sie sind.

**Leistungsanzeige:** Halte **Create** und **Options** zusammen eine Sekunde gedrückt, um sie ein- oder auszublenden – wie bei den anderen Spielen.

**Inventar:** Das **Dreieck am linken Controller** öffnet das Inventar, in einer Kreativ-Welt das Kreativ-Inventar.

**Anzeige im Spiel:** Schnellleiste, Herzen und Fadenkreuz bleiben vor Blöcken, die dir ganz nah sind, statt dahinter zu verschwinden.

**Kein Sitzmodus:** Die Spielart „Seated“ von Vivecraft gibt es auf der Vision Pro nicht. Sie wartet auf Tastatur und Maus und überhört die Controller – wer sie wählte, konnte nichts mehr tun. War sie in einem Profil schon gespeichert, stellt das Startfenster beim nächsten Start auf Stehen zurück.

**Beenden:** **Quit Game** (auf Deutsch „Spiel beenden“) im Titelbildschirm von Minecraft schließt die App, so wie die Digital Crown die anderen Spiele beendet. Deine Welt ist dann schon gespeichert. Beim nächsten Öffnen über das Symbol beginnt Minecraft wieder im Startfenster.

## Deine Welten

Deine **Welten**, deine **Einstellungen** und deine **Anmeldung** liegen in der Minecraft-App auf der Vision Pro – nicht auf dem Mac.

- **AVP Play sichert sie nicht.**
- **Entfernst du die App von der Brille, sind sie weg.**
- Ein **Update** oder eine erneute Installation über AVP Play lässt sie, wo sie sind.

## Mit AVP Play Remote

**Mit dem Mac verbunden:** Auf der Seite des Spiels in der [Fernbedienung](Fernbedienung) stehen dieselben Hinweise wie am Mac. **Installieren** und **Nur Spielteile bauen** gibt es auch dort; die Arbeit macht der Mac.

**Ohne Mac (experimentell):** Die Brille kann die Spielteile nie selbst bauen – das kann nur ein Mac. Sie kann Minecraft aber allein installieren, sobald ein Mac die Spielteile einmal gebaut und übergeben hat. Wie das geht, steht unter [Fernbedienung › Ein auf dem Mac gebautes Spiel mitgeben](Fernbedienung#ein-auf-dem-mac-gebautes-spiel-mitgeben-minecraft). Das ist auf einer Brille noch nicht ausprobiert.

## Grenzen

- Das Startfenster von Minecraft gibt es nur auf Englisch.
- Welten sichert AVP Play nicht.
- Minecraft ist eine Marke von Microsoft/Mojang. Dieses Projekt gehört weder zu Microsoft noch zu Mojang Studios oder zum Vivecraft-Projekt.

---

➡️ [Aufträge](Auftraege)
