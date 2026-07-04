---
name: sysfix
description: System-Troubleshooting auf CachyOS/Arch (Hyprland/caelestia, NVIDIA, Steam/Proton). Nutzen bei Systemproblemen — Freezes, Treiber, Audio, Monitore, Boot/Login, Gaming-Performance, "fix das", "geht nicht mehr", Installation von Systemsoftware. Enthält Vorgehen, bekannte Fixes und Sicherheitsregeln.
---

# Systemfix: CachyOS / Arch-Desktop

Für Setups mit einem Programmier-Anfänger: auf Deutsch antworten, Schritte einfach erklären, vor jeder Systemänderung in einem Satz sagen was passiert und warum.

## Sicherheitsregeln (wichtig)

- **Niemals das sudo-Passwort im Chat erfragen oder verwenden** — es gehört nicht in Logs. Wenn sudo nötig ist: entweder den Befehl normal ausführen (Permission-Prompt) oder den User `! sudo <befehl>` selbst eintippen lassen (dann fragt sudo lokal nach dem Passwort, es landet nie im Verlauf).
- Vor destruktiven Aktionen (Dateien löschen, Configs überschreiben, Services deaktivieren): Backup anlegen oder alten Zustand nennen, damit es rückgängig gemacht werden kann.
- Erst Diagnose, dann Fix: Beleg im Log/Status finden, bevor etwas geändert wird. Kein Raten-und-Neustarten.

## System-Steckbrief (Beispielprofil — an eigene Hardware anpassen)

- **Distro**: CachyOS (Arch-basiert), Bootloader Limine, Shell fish, deutsche Locale (bei Parsing von Befehlsausgaben `LC_ALL=C` voranstellen — `free`/`awk`-Gotcha!)
- **Desktop**: Hyprland mit caelestia-Dotfiles + quickshell (Qt), Session via uwsm (Env-Änderungen gehören nach `~/.config/uwsm/env-hyprland`), Login: SDDM
- **GPU**: NVIDIA (proprietärer Treiber)
- **Monitore**: Multi-Monitor; primärer Monitor auf `0x0`, weiterer links auf `-1920x0`
- **Gaming**: Steam mit Proton (auch Proton-GE), Geometry Dash mit Geode-Mods
- **Sonstiges**: Hibernate über `/swapfile` + `resume=` in der Limine-Cmdline; Ollama (+ ollama-cuda) als Dienst

## Bekannte Probleme & erprobte Fixes

| Symptom | Ursache/Fix |
|---|---|
| quickshell/Shell crasht (SIG11) | Qt 6.11.1 HTTP/2-Bug — mit qt6-base ≥ 6.11.2 behoben; erst `pacman -Q qt6-base` prüfen |
| Discord/Vesktop-Stream friert beim Fensterschließen ein | NVIDIA-Modifier-Bug → `AQ_NO_MODIFIERS=1` in `~/.config/uwsm/env-hyprland` |
| Steam-Spiel öffnet auf falschem Monitor | Monitor-Layout beachten (primärer Monitor auf 0x0) |
| Chromium headless crasht (Exit 144) | `--headless=old` statt `--headless=new` |
| `pkill` / `&` im Bash-Tool → Exit 144 | `run_in_background`-Parameter des Bash-Tools verwenden |

## Vorgehen bei neuen Problemen

1. **Einordnen**: Grafik/Wayland → `journalctl --user -b`, Hyprland-Log; Hardware/Kernel → `journalctl -b -p err`, `dmesg`; Pakete → `/var/log/pacman.log`; Audio → `wpctl status` (PipeWire/WirePlumber).
2. **Reproduzieren/Belegen**, dann kleinsten reversiblen Fix zuerst.
3. Nach dem Fix **verifizieren** (Symptom erneut auslösen bzw. User testen lassen).
4. **Merken**: Nicht-offensichtliche Ursache + Fix notieren, damit es beim nächsten Mal sofort da ist.

## Updates & Pakete

- Update: `sudo pacman -Syu` (bei AUR: `yay`). Niemals partielle Upgrades (`-Sy` + Einzelpaket).
- Nach Kernel-/NVIDIA-Updates Neustart empfehlen, vorher darauf hinweisen.
- AUR-Pakete, die gegen aktuelle proprietäre Downloads bauen, können am Upstream scheitern — Build-Log lesen statt blind neu versuchen.
