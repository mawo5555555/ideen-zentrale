# Ideen-Zentrale – Stand

**Version:** 2.0.0 (sichtbar oben in der App)

## Stand 05.12.2026 (v2.0.0, lokal fertig, Push wartet auf Freigabe)
- Neues Design im Maggie-Stil: dunkles Glas, treibende Lichter, schwebende Leiste (Ideen · Heute · Diktier-Knopf · Projekte · Mehr), SVG-Icons, Animationen, reduced-motion beachtet.
- Großer Diktier-Knopf öffnet Blatt und startet Diktat sofort. Projekt als Chips (Automatisch/…/Neu).
- Wischen: rechts = erledigt (PUT erledigt), links = löschen; „Rückgängig“ 5 s, Cloud-Löschen erst danach.
- Haptik: navigator.vibrate (Android), Schalter-Trick (iOS 18 Safari).
- Filter: Projekt-Chips, Offen/Erledigt/Alle, Suche. Leere Zustände mit Knopf.
- Auto-Sync beim Start, beim Zurückkehren und bei Netz; Statuspunkt oben rechts (Tippen = Sync).
- Icons (icon.svg + PNG 180/192/512), SW-Cache 2.0.0, Seite network-first, Worker-API nie gecacht.
- Mac: Seitenleiste mit Projekten ab 900 px; Tasten N, ⌘Enter, Esc, /.
- Backups v1.7.0: index.html.bak-170, sw.js.bak-170, manifest.webmanifest.bak-170 (nicht pushen).
- Getestet lokal (375 px + 1280 px, Schein-Cloud): Sync, Erledigt, Löschen+Rückgängig, Speichern, Wischen. Keine Konsolenfehler.

## 1.3.0
- Optik überarbeitet: Projekt-Kacheln im Raster, Layout passt auf Mobil-Bildschirme
- Anleitung unter „Anleitung“ in der App

## Worker (Stand 27.11.2026)
- Live: https://ideen-zentrale.mawo555.workers.dev (Cloudflare, KV „IDEEN“, Token als Secret)
- Token lokal: `worker/.token-lokal.txt` (nicht teilen)
- Node v26.13.1 installiert
- **Offen:** Claude-App-Connector. Die Code-App hat keinen Connectors-Bereich. Befehl bereit, sobald `claude` im Terminal funktioniert:
  `claude mcp add --transport http --scope user ideen-zentrale https://ideen-zentrale.mawo555.workers.dev/mcp --header "Authorization: Bearer $(pbpaste)"`
- Offen: PWA an den Worker anbinden, Testidee im Speicher entfernen

## 1.1.0
- Auto-Zuordnung per Schlüsselwörter zu bekannten Projekten (Katalog in index.html: `KATALOG`), sonst neues Projekt aus den Wörtern der Idee
- „Fragen“-Feld und „Was heute?“: lokale Empfehlung aus offenen Ideen (Projekt mit den meisten offenen Ideen, älteste zuerst)
- Grenze: keine echte KI, nur Schlüsselwörter. Die Zuordnung wird ungenau, wenn Wörter mehrdeutig sind (z. B. „sim“). Schlüsselwörter im Katalog anpassen. Für echte Auswertung braucht es einen Server mit Claude-API-Schlüssel (noch nicht gebaut)

## Was drin ist
- Ideen erfassen: Text tippen oder Button **🎤 Diktieren** (Web Speech API, de-DE)
- Projekte: Auswahl + neues Projekt anlegen, Filter nach Projekt
- Speicherung lokal im Browser (localStorage) je Gerät
- Export/Import als JSON
- Logbuch (aufklappbar)

## Offen / Grenzen
- Keine Sync-Verbindung zwischen Mac und iPhone. Browser können nicht direkt in den Obsidian-Vault schreiben. Abgleich per Export/Import.
- Diktat braucht Safari und Mikrofon-Erlaubnis. Im Home-Bildschirm-Modus ist es auf iOS unzuverlässig.
- Noch offen: Erinnerungen, Arbeitsabläufe je Projekt, Icons, Hosting (GitHub Pages nur nach Freigabe).

## Dateien
- index.html (App inkl. Styles und Logik)
- manifest.webmanifest, sw.js (Offline-Cache)

## Stand 27.11.2026 (v1.6.0, Worker 1.3.0)
- iPhone und Mac-App (Safari „Zum Dock“) mit Cloud verbunden.
- Neu: Ideen bearbeiten/löschen (PUT/DELETE /ideen/:id), Sync in beide Richtungen, Diktat-Leerzeichen.
- Testidee gelöscht. Schichtenverzeichnis-Idee in der Cloud.
- Offene Punkte: LaunchAgent `~/Library/LaunchAgents/de.ideen-zentrale.sync-offen.plist` stündlich + beim Anmelden, Log `~/Library/Logs/ideen-zentrale-sync.log`.
- Claude-Connector geprüft: verbunden.
### Offen
- Optional: Claude-API-Zuordnung (Haiku), braucht API-Guthaben.

## Stand 27.11.2026 abends (v1.7.0, Worker 1.4.0)
- „Chat starten“ (Mac): Link `claude://code/new?folder=…&q=…` öffnet neue Code-Sitzung im Projektordner mit Startsatz + Notizen.
- Mac-Layout (Seitenleiste ab 900 px Breite).
- Projekte Claude → App: MCP-Werkzeug `projekt_anlegen`; Mac-Skript meldet Ordner mit CLAUDE.md/STAND.md an `/projekte`; App übernimmt sie beim Synchronisieren.
- Seitenfenster in der Claude-App: Mod `~/.claude/dev-mods/b3532eb6-…/ideen-zentrale`, Befehl `/ideen` (natives Fenster, keine eingebettete Webseite möglich).
