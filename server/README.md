# Live-Synchronisation einrichten

Ein kleiner Dienst auf dem TrueNAS hält den gemeinsamen Stand. Die Geräte melden Änderungen selbst, ohne Dateiauswahl. Der Planer selbst bleibt unter seiner bisherigen Adresse.

## 1. Dienst auf dem TrueNAS starten (ab Version 24.10)

1. **Apps > Discover Apps**, drei Punkte oben rechts, **Install via YAML**.
2. Name: `baustellenplaner`. Den Inhalt von [`truenas.yaml`](truenas.yaml) einfügen.
3. Bei `PASSWORT` ein eigenes langes Passwort eintragen (mindestens 16 Zeichen, ohne Dollarzeichen und Anführungszeichen), dann **Save**.
4. Probe im Heimnetz: `http://IP-DES-TRUENAS:8095` zeigt „Baustellenplaner-Sync laeuft.“

## 2. Unter der Domain erreichbar machen

Der Planer braucht eine Adresse mit HTTPS, zum Beispiel `planer.example.de`.

**Es läuft schon ein Webserver, der von außen erreichbar ist (nginx):** Subdomain beim DNS-Anbieter auf dieselbe Adresse wie die vorhandene Website zeigen lassen, dann auf dem Webserver:

```nginx
server {
    listen 80;
    server_name planer.example.de;
    client_max_body_size 100m;   # sonst scheitern Fotos über 1 MB
    location / {
        proxy_pass http://IP-DES-TRUENAS:8095;
        proxy_read_timeout 90s;
    }
}
```

Danach `sudo nginx -t && sudo systemctl reload nginx` und `sudo certbot --nginx -d planer.example.de` für das Zertifikat.

**Es läuft schon ein Cloudflare Tunnel:** dort eine Route vom Typ „Published application“ mit der Subdomain und der Service URL `http://IP-DES-TRUENAS:8095` anlegen.

**Es gibt noch nichts:** Die Domain muss bei Cloudflare liegen. Unter **Networking > Tunnels** einen Tunnel anlegen, das Token (beginnt mit `eyJ`) in `truenas.yaml` eintragen und den Abschnitt `tunnel` einschalten. Route wie oben, Service URL `http://planer:8080`.

## 3. Geräte verbinden

Auf jedem Gerät **Mehr > Live-Synchronisation**, Adresse und Passwort eingeben. Mit dem Gerät beginnen, das den aktuellen Stand hat. Vorher dort einmal **Export** als Sicherung.

## Gut zu wissen

- Ändern zwei Geräte dieselbe Angabe, gilt das Gerät, das zuletzt abgleicht. Alles andere wird zusammengeführt.
- Ohne Verbindung arbeitet man weiter, der Abgleich folgt später. Im Hintergrund pausiert er.
- Der Dienst hebt für die letzten 30 Tage mit Änderungen je einen Stand auf (`sicherung/` im Volume `daten`). Gelöschte Anhänge bleiben auf dem Server liegen.
- Wer die App in TrueNAS samt Volumes löscht, löscht auch diese Daten. Die Geräte behalten ihre Kopie.
