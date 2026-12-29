# LanHedge installieren

LanHedge filtert Werbung und ungeeignete Seiten im Heimnetz. Die private Nutzung im eigenen Haushalt ist kostenlos, es gelten die [Nutzungsbedingungen](LIZENZ.txt).

**Du brauchst:** einen PC oder eine VM mit frischem Debian 13 (64 Bit, Intel/AMD), 4 GB Arbeitsspeicher, etwa 20 GB Festplatte und Internet. Der Server muss dauerhaft laufen.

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

Trage an einem Testgerät die Adresse des Servers als einzigen DNS-Server ein und schalte im Browser „Sicheres DNS“ aus. Klappt alles, folgen die anderen Geräte.

## Wichtig

- LanHedge protokolliert, welches Gerät welche Internetadresse abfragt. Sag das allen im Haushalt. Abschalten kannst du es unter „System“ → „Protokoll“.
- Neue Fassungen installiert LanHedge nachts selbst, abschaltbar unter „System“ → „Updates“.
- Kein Filter erkennt alles.
- Funktioniert etwas nicht, stelle DNS am Gerät wieder auf automatisch. Fehlermeldungen zeigt `journalctl -u lanhedge -u unbound -n 50`.
