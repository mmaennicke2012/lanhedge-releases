# LanHedge installieren

LanHedge filtert Werbung und ungeeignete Seiten im Heimnetz. Die private Nutzung im eigenen Haushalt ist kostenlos, es gelten die [Nutzungsbedingungen](LIZENZ.txt).

Es gibt zwei Wege:

- **Eigener PC oder VM mit Debian:** die Schritte 1 bis 4.
- **Windows-Rechner, der immer läuft (im Test):** [Installation unter Windows](#installation-unter-windows), danach weiter mit Schritt 5.

**Für Debian brauchst du:** einen PC oder eine VM mit frischem Debian 13 (64 Bit, Intel/AMD), 4 GB Arbeitsspeicher, etwa 20 GB Festplatte und Internet. Der Server muss dauerhaft laufen.

## 1. Feste Adresse vergeben

Stelle im Router ein, dass der Server immer dieselbe IPv4-Adresse bekommt, und starte ihn neu. Bei der FRITZ!Box geht das unter „Heimnetz“ → „Netzwerk“ beim jeweiligen Gerät.

## 2. Adressen notieren

Melde dich auf dem Server an und wechsle mit `su -` zu root. Klappt das nicht, nimm `sudo -i`. Gib dann ein:

```bash
hostname -I
ip route | grep default
```

Die erste Zeile beginnt mit der Adresse des Servers. In der zweiten steht hinter `via` die Adresse des Routers.

## 3. Herunterladen und prüfen

```bash
apt update && apt install -y wget ca-certificates
wget https://github.com/mmaennicke2012/lanhedge-releases/releases/latest/download/lanhedge-linux-amd64
wget https://github.com/mmaennicke2012/lanhedge-releases/releases/latest/download/update.json
sha256sum lanhedge-linux-amd64
grep sha256 update.json
```

Beide Prüfsummen müssen gleich sein. Sonst lösche die Dateien und lade sie neu.

## 4. Installieren

Ersetze `ROUTER-ADRESSE` durch die Adresse aus Schritt 2:

```bash
chmod 755 lanhedge-linux-amd64
./lanhedge-linux-amd64 install -router ROUTER-ADRESSE
```

Notiere dir die Adresse und den Einrichtungscode, die am Ende erscheinen.

Warte danach etwa zwei Minuten. So lange lädt LanHedge die Sperrlisten, vorher ist noch nichts gesperrt.

## 5. Einrichten

Öffne die Adresse im Browser. Die Zertifikatswarnung ist beim ersten Mal normal. Gib den Code ein, lege ein Passwort fest und wähle unter „Gruppen und Filter“ die Filter aus.

## 6. Erstes Gerät umstellen

Öffne auf einem Testgerät `http://` und dahinter die Adresse des Servers, zum Beispiel `http://192.168.178.5`. Die Seite erkennt das Gerät und zeigt dir den nächsten Schritt:

1. Die Adresse des Servers als einzigen DNS-Server eintragen.
2. Das Zertifikat von LanHedge installieren. Auf iPhone und iPad gehört ein zusätzlicher Schalter für das Vertrauen dazu.

Schalte im Browser „Sicheres DNS“ aus. Klappt alles, folgen die anderen Geräte.

## Installation unter Windows

Lade [LanHedge-Setup.exe](https://github.com/mmaennicke2012/lanhedge-releases/releases/latest/download/LanHedge-Setup.exe) herunter und öffne sie. Windows warnt, weil das Programm nicht signiert ist: „Weitere Informationen“ → „Trotzdem ausführen“. Das Setup zeigt vorher, was sich ändert, und am Ende den Einrichtungscode.

| | Nur DNS | VM mit Hyper-V |
|---|---|---|
| Umfang | Filter, Gruppen und Zeiten. Ohne Gateway und automatische Updates | alles |
| Windows | 10 (ab 1809), 11 oder Server ab 2019 | dasselbe, aber nicht Home |
| Arbeitsspeicher | 4 GB, davon etwa 2 GB frei | 5 GB frei |
| Platz auf dem Systemlaufwerk | – | 16 GB |
| Netzwerk | feste Adresse für den Rechner | Netzwerkkabel und eine freie, feste Adresse für die VM |
| Vorher | – | Hyper-V einschalten und den Rechner neu starten |

- Der Rechner darf nicht in den Ruhezustand gehen: Ohne ihn haben umgestellte Geräte kein Internet.
- Eine neue Fassung installierst du bei „Nur DNS“ selbst: das neue Setup laden und öffnen.
- Norton und andere Virenscanner, die verschlüsselte Verbindungen prüfen, können „Nur DNS“ verhindern.

## Nützliche Funktionen

- **Apps sperren:** „Gruppen und Filter“ → Gruppe → „Apps sperren“. Ein Schalter sperrt zum Beispiel TikTok, Roblox oder YouTube. War die App gerade offen, schließe sie einmal ganz.
- **Einzelne Seiten sperren oder erlauben:** im Protokoll mit einem Klick oder unter „Eigene Domains“, auf Wunsch nur für einzelne Gruppen.
- **Eigene Namen:** „System“ → „Namen im Heimnetz“. Danach öffnet zum Beispiel `http://drucker` die Seite deines Druckers. Klappt das an einem PC nicht, nimm `http://drucker.fritz.box`.
- **Anmeldung in zwei Schritten:** „System“ → „Anmeldung in zwei Schritten“. LanHedge fragt dann zusätzlich nach einem Code aus einer App auf dem Handy. Schreib die Wiederherstellungscodes auf Papier.
- **Sicherung:** „System“ → „Sicherung“ speichert deine Einstellungen in einer Datei. Mach das am besten gleich nach dem Einrichten. Passwort und Zertifikat stehen nicht darin.

## Passwort vergessen

Das geht ab Version 0.2.5. Neu installieren ist nicht nötig, alle Einstellungen bleiben. Hole dir einen Code dort, wo LanHedge läuft:

- **Debian-Server:** Melde dich am Server mit dem Konto an, das du bei der Installation von Debian angelegt hast. Wechsle mit `su -` zu root, klappt das nicht, mit `sudo -i`. Gib dann `lanhedge reset-code` ein.
- **VM auf Proxmox:** In der VM musst du dich nicht anmelden. Wähle in der Oberfläche von Proxmox links den Knoten mit der VM, öffne „Shell“ und gib mit der Nummer deiner VM ein: `qm guest exec NUMMER -- /usr/local/bin/lanhedge reset-code`. Der Code steht hinter `out-data`, ohne das `\n` am Ende.
- **Windows, „Nur DNS“:** Öffne auf diesem Rechner `LanHedge-Setup.exe` und wähle „Neuen Code anzeigen“. Ohne das Programm geht es in der Eingabeaufforderung als Administrator: `"C:\Program Files\LanHedge-Server\lanhedge.exe" reset-code`
- **Windows, Hyper-V-VM:** Öffne auf dem Windows-Rechner `LanHedge-Setup.exe` und wähle „Neuen Code anzeigen“. Das Fenster zeigt den Bildschirm der VM mit dem Code.

Klicke dann auf der Anmeldeseite von LanHedge auf „Passwort vergessen?“ und gib den Code und ein neues Passwort mit mindestens 10 Zeichen ein. Der Code gilt eine Stunde. War die Anmeldung in zwei Schritten an, ist sie danach aus.

## Wichtig

- LanHedge protokolliert, welches Gerät welche Internetadresse abfragt. Sag das allen im Haushalt. Abschalten kannst du es unter „System“ → „Protokoll“.
- Neue Fassungen installiert LanHedge nachts selbst (nicht bei „Nur DNS“ unter Windows), abschaltbar unter „System“ → „Updates“.
- Kein Filter erkennt alles.
- Funktioniert etwas nicht, stelle DNS am Gerät wieder auf automatisch. Fehlermeldungen zeigt `journalctl -u lanhedge -u unbound -n 50`.
