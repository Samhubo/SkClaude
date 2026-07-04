---
name: SiteAutomation
description: Kompletter Workflow für statische Kunden-Landingpages (kleine Handwerks-/Industriefirmen) — von Template-Screenshots bis Deploy in ein privates Git-Repo. Nutzen bei "Website für Firma X", Template-Screenshots als Vorlage, Redesign bestehender Kundenseiten oder "deploy/push die Website".
---

# SiteAutomation — Kundenwebsite-Workflow

Workflow zum Bauen statischer Landingpages für lokale Firmen. Typischer Start: Screenshots eines Templates von oben nach unten + Firmenname. Dieser Skill kodiert den kompletten erprobten Ablauf.

## Grundregeln

- **Statisch, kein Build-Tool.** `index.html` (+ optional `styles.css`, `script.js`, `images/`), komplett self-contained, öffnet per `file://`.
- **Alles auf Deutsch** (Inhalte UND Antworten an den User, sofern er Anfänger ist).
- **Echte Firmendaten recherchieren** (WebSearch: Adresse, Telefon, Öffnungszeiten, Bewertung, Inhaber) BEVOR irgendetwas erfunden wird. Erfundene Zahlen ("500+ Projekte") klar als Platzhalter kennzeichnen und in der Abschlussmeldung auflisten.
- **Design-Skills laden**: `impeccable` + `taste-skill` für Layout/Richtung, `emil-design-eng` für alle Animationen.
- **Fotografie statt Vektor-Grafik.** SVG-Line-Art/Icon-Illustrationen wirken schnell "low-budget". Stock-Fotos (Pexels/Unsplash, kommerziell frei) als Platzhalter, IDs in `images/CREDITS.txt` dokumentieren.
- **Animationen**: transform/opacity-Reveals per IntersectionObserver, Count-ups, eigene ease-out-Kurven, volle `prefers-reduced-motion`-Unterstützung. Stil: ruhig, klassisch, seriös/luxuriös — nie verspielt.

## Projektstart (neue Firma)

1. Ordner `~/<firma-slug>/` anlegen, darin `CLAUDE.md` mit Firmendaten, Designentscheidungen und Deploy-Infos.
2. Screenshots Abschnitt für Abschnitt umsetzen — inspirieren lassen, nicht pixelgenau klonen; Inhalte auf die echte Firma anpassen.
3. Optional eine Projektnotiz anlegen, damit der Stand beim nächsten Mal sofort da ist.

## Lokal testen

- Server: `python -m http.server <port>` im Projektordner.
- **Handy-Zugriff**: Server auf `0.0.0.0` binden, LAN-IP ermitteln (`ip -4 addr`), URL `http://<LAN-IP>:<port>` nennen; wenn nicht erreichbar → Firewall prüfen.
- **Screenshots**: `chromium --headless=old` verwenden — `--headless=new` kann crashen (Exit 144, Sandbox). Hohe `--window-size` für Vollseiten-Shots, `--force-prefers-reduced-motion` für den ausanimierten Endzustand.
- **Bash-Gotcha**: `pkill` und `&`-Backgrounding im Bash-Tool können Exit 144 geben — Server stattdessen mit `run_in_background` starten.

## Deploy

- Jedes Projekt hat ein `./deploy.sh`: kopiert die Website-Dateien in einen Working-Clone (`.deploy-repo/`), committet und pusht in ein privates Git-Repo (`git@github.com:<org>/<deploy-repo>.git`), Unterordner = Firmenname.
- SSH-Key: eigener Deploy-Key (`~/.ssh/<deploy_key>`, chmod 600), via `GIT_SSH_COMMAND` mit `IdentitiesOnly=yes`.
- Neues Projekt: bestehendes `deploy.sh` kopieren und `SRC_DIR`/`TARGET_SUBDIR`/Dateiliste anpassen.
- Der Working-Clone wird bei jedem Deploy hart auf `origin/main` resettet — dort nie manuell arbeiten.

## Checkliste vor "live" (dem User am Ende immer nennen)

- [ ] Impressum + Datenschutz (in DE Pflicht — Footer-Links dürfen nicht auf `#` zeigen)
- [ ] Stock-Fotos durch echte Kundenfotos ersetzen
- [ ] Platzhalter-Stats durch echte Zahlen ersetzen
- [ ] Telefon/E-Mail verifiziert
- [ ] Kontaktformular hat Backend oder wird durch `mailto:`/Telefon-CTA ersetzt
