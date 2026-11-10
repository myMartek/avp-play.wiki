🇬🇧 [English version](Remote-Control)

# Fernbedienung (AVP Play Remote)

**AVP Play Remote** ist eine App für die Apple Vision Pro. Mit ihr steuerst du AVP Play auf deinem Mac, während du das Headset trägst: Spiele ansehen, installieren und aktualisieren und die Aufträge verfolgen. Die Arbeit macht weiterhin der Mac – die App auf der Vision Pro schickt nur deine Wahl an den Mac und zeigt, was der Mac sagt.

## Was du brauchst

- Einen Mac mit **AVP Play** ab Version 1.5.4 – [hier laden](https://github.com/myMartek/avp-play/releases/latest). Alles unter [Einrichtung](Einrichtung) gilt wie gewohnt.
- Mac und Vision Pro im **selben WLAN**.
- AVP Play auf dem Mac geöffnet.

## Die App bekommen

AVP Play Remote gibt es nicht im App Store. **AVP Play installiert sie für dich:**

1. In AVP Play die Kachel **AVP Play Remote** ganz vorn unter **Spiele** öffnen – oder die Seite **Fernbedienung**.
2. Auf **Installieren** klicken. AVP Play lädt die neueste Fassung des [Quellcodes](https://github.com/myMartek/avp-play-remote) der App, baut sie mit deinem Apple-Team, wie ein Spiel, und bringt sie auf die Vision Pro. Das dauert etwa eine halbe Minute; unter **Aufträge** kannst du zusehen.

Gibt es eine neuere Fassung der App, steht an der Kachel **Aktualisierung möglich** – dann auf **Aktualisieren** klicken. AVP Play selbst braucht dafür kein Update.

Mit einem **kostenlosen Apple-Team** zählt die App zu den drei Apps, die so ein Team auf der Vision Pro haben darf, und sie lässt sich sieben Tage öffnen – danach **Erneut installieren**, wie bei einem Spiel.

## Einschalten und koppeln

1. Auf dem Mac in der Seitenleiste von AVP Play **Fernbedienung** wählen und einschalten. Es erscheinen ein **sechsstelliger Code** und die Adressen des Macs.
2. AVP Play Remote auf der Vision Pro öffnen. Den Zugriff aufs **lokale Netzwerk** erlauben, wenn danach gefragt wird – so findet die App den Mac.
3. Die App findet den Mac von selbst und fragt nach dem Code. Eintippen. Das ist **nur einmal** nötig.

Danach verbindet sich die App bei jedem Öffnen von selbst – mit dem zuletzt benutzten Mac oder mit einem anderen gekoppelten Mac im Netz. Bei mehreren Macs wechselst du im Menü oben rechts.

**Der Mac erscheint nicht?** Manche Netze sperren die Suche (Bonjour). Tippe im Tab **Mac** die Adresse ein, die AVP Play unter *Fernbedienung* zeigt.

## Was du tun kannst

| Tab | |
|---|---|
| **Spiele** | alle Spiele mit Bild und Stand, mit denselben Filtern wie auf dem Mac. Die Seite eines Spiels hat *Installieren*, *Aktualisieren* und *Nur herunterladen*, darunter die Optionen des Macs: Favorit, eigene Filter, Fassung, Toolchain, Spielstände, wählbare Inhalte, DLC-Abgleich, Rückmeldung und die Store-Seite |
| **Updates** | Spiele mit einem neueren Bau, und *Alle aktualisieren* |
| **Aufträge** | jeder Auftrag; antippen zeigt Schritte, Fortschrittsbalken, woran es lag und den Verlauf. *Abbrechen* fragt vorher nach. *Leeren* nimmt abgeschlossene oder angehaltene Aufträge aus der Liste |
| **Einrichtung**, **Einstellungen** | wie auf dem Mac. Die Anmeldung bei Meta oder Steam und die Wahl von Ordnern passieren weiterhin auf dem Mac |
| **Mac** | der verbundene und die gekoppelten Macs, das Adressfeld, wo es AVP Play für den Mac gibt – *An den Mac senden* gibt den Link weiter, etwa per AirDrop – und *Ohne Mac ausprobieren* |

**Ohne Mac ausprobieren** zeigt einen Demo-Mac mit erfundenen Spielen, zum Umsehen. In der Demo wird nichts installiert.

**Steam Workshop (Half-Life: Alyx).** Auf der Alyx-Seite gibt es im Abschnitt *Steam Workshop* den Knopf *Workshop durchsuchen …*. Ab AVP Play Remote 1.1 und AVP Play 1.10.10 öffnet sich der Workshop direkt in der Fernbedienung. Öffne eine Karte, eine Waffe oder einen anderen Zusatz und tippe *In AVP Play laden*: Der Mac holt ihn mit seiner Steam-Anmeldung und legt ihn von selbst zum Spiel auf die Vision Pro. Unter der Seite siehst du, wie weit der Mac ist. Mit *Per Link oder Kennung hinzufügen …* kannst du auch einen Workshop-Link einfügen, und Zusätze wieder aus der Liste nehmen. Mehr unter [[Steam-Spiele]].

## Den Mac bei geschlossenem Fenster erreichen

Auf der Seite **Fernbedienung** am Mac (und in den Einstellungen) findest du die Schalter der Menüleiste. Ist *In der Menüleiste weiterlaufen, wenn das Fenster geschlossen ist* an, erreicht AVP Play Remote deinen Mac auch bei geschlossenem AVP-Play-Fenster, mit *Bei der Anmeldung öffnen* auch gleich nach dem Anmelden am Mac (auf dieser Seite seit AVP Play 1.5.7). Siehe [Einstellungen der App](Einstellungen-der-App#die-menüleiste).

## Ein Headset entfernen

Auf dem Mac unter **Fernbedienung** neben dem Headset auf *Entfernen*. Es kann sich erst nach einer neuen Kopplung wieder verbinden. *Neuer Code* macht den alten Code sofort ungültig.

## Datenschutz

AVP Play Remote **sammelt keine Daten**. Es gibt kein Konto, keine Anmeldung, keine Auswertung und keine Werbung, und die App spricht mit keinem Server im Internet.

- Sie sucht in deinem **lokalen Netz** nach Macs mit AVP Play (Bonjour, `_avpplay._tcp`) und verbindet sich nur mit den Macs, die du gekoppelt hast (TCP-Ports 47811 und 47812).
- Die Verbindung ist **verschlüsselt** (TLS), mit einem Schlüssel aus der Kopplung, den nur deine Vision Pro und dein Mac kennen. Er liegt auf beiden im Schlüsselbund.
- Was sie zeigt – deine Spiele, Aufträge und Einstellungen – kommt von deinem eigenen Mac und bleibt auf deinen Geräten. Bilder der Spiele liegen im Zwischenspeicher der App auf der Vision Pro.
- Die Links zur Download-Seite und zu diesem Wiki öffnen sich in Safari.

## Hilfe

Fragen und Probleme: [ein Issue anlegen](https://github.com/myMartek/avp-play/issues) auf GitHub – sag dazu, dass es um AVP Play Remote geht und welche Version von AVP Play auf deinem Mac ist.
