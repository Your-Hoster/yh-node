# Von Wings auf yh-node umstellen

Der Node läuft schon gegen das Your-Hoster-Backend (`remote: https://yourhoster.at` in
`/etc/pelican/config.yml`). yh-node benutzt genau diese Datei, dieselben Ordner und Ports.
Die Spielserver laufen beim Tausch weiter, nur die Steuerung ist ein paar Sekunden weg.

```bash
# 1. Programm holen (neuestes Release von atpascal07/yh-node)
cd /tmp
curl -fLO https://github.com/atpascal07/yh-node/releases/latest/download/yh-node_linux_amd64
curl -fLO https://github.com/atpascal07/yh-node/releases/latest/download/checksums.txt
grep yh-node_linux_amd64 checksums.txt | sha256sum -c -
install -m 755 yh-node_linux_amd64 /usr/local/bin/yh-node
yh-node version

# 2. Dienst einrichten
curl -fL -o /etc/systemd/system/yh-node.service https://raw.githubusercontent.com/atpascal07/yh-node/main/contrib/yh-node.service
systemctl daemon-reload

# 3. Tauschen (Wings bleibt installiert, nur aus)
systemctl disable --now wings
systemctl enable --now yh-node
journalctl -u yh-node -f        # "loading configuration from file", Server werden geladen
```

Danach im Admin Center bei der Node auf „Prüfen“: Version zeigt jetzt die yh-node-Version.
Konsole, Dateien, SFTP und ein Backup einmal testen.

## Zurück zu Wings

```bash
systemctl disable --now yh-node
systemctl enable --now wings
```

Komplett zurück zu Pelican (Panel und Wings): `npm run cli -w @yh/api -- notfall:pelican`
im Panel-Ordner, das stoppt yh-node auch selbst.

## Updates

```bash
yh-node update            # holt das neueste Release, prüft die Prüfsumme
systemctl restart yh-node
```
