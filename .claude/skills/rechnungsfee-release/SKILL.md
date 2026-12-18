---
name: rechnungsfee-release
description: Release von RechnungsFee vorbereiten und durchführen (Tag setzen, Changelog, Roadmap, GitHub-Actions-Build, Release-Notes, Tauri-Updater-Key). Auch nutzen, wenn eine Änderung `konten`, `unternehmen` oder `kassenbestand` betrifft und der Setup-Wizard getestet werden muss.
---

# RechnungsFee Release

Die App-Version kommt aus dem Git-Tag. Ändere sie nie von Hand in `package.json`.

## Checkliste vor jedem Release

Erledige das, bevor du den Tag setzt und pushst:

1. `src/frontend/src/data/changelog.ts`: neuen Versionsblock ganz oben eintragen (alle `neu` / `verbesserung` / `fix` seit dem letzten Tag).
2. `docs/ROADMAP.md`: erledigte Items abhaken, neue Stufen ergänzen.
3. Diese Dateien committen, danach den Tag setzen.

## Setup-Wizard testen

Wenn im Release etwas an `konten`, `unternehmen` oder `kassenbestand` geändert wurde (Schema, API-Endpoint, Pydantic-Schema, Frontend-Formular), den Setup-Wizard einmal komplett mit leerer Datenbank durchlaufen und prüfen, dass Schritt 4 („Einrichtung abschließen") fehlerfrei durchläuft.

Grund: Der Wizard ist der einzige Weg, wie diese drei Tabellen beim Erststart befüllt werden. Fehler dort fallen in Tests nicht auf und treffen nur Neu-Installationen (Issue #102).

## Neues Release erstellen
```bash
git tag v0.x.y
git push origin main   # erst Commits pushen!
git push --tags        # dann Tag → löst GitHub Actions aus
```

Pushe den Tag erst, nachdem alle Commits auf `origin/main` sind, sonst findet GitHub Actions die Workflow-Datei nicht. Pushen nur auf ausdrückliche Anweisung (Repo-Regel: kein `git push` ohne Nachfrage).

## GitHub Actions (`.github/workflows/build.yml`)
- Trigger: `push tags v*`
- Matrix: Ubuntu (AppImage) + Windows (MSI/NSIS) + macOS arm64 + macOS x86_64 (DMG, unsigned)
- Sidecar: PyInstaller (Linux/macOS: `build-sidecar.sh`, Windows: `build-sidecar.ps1`)
- Signierung: `TAURI_SIGNING_PRIVATE_KEY` + `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` als GitHub Secrets
- macOS: kein Apple-Zertifikat → Gatekeeper-Bypass per Rechtsklick→Öffnen oder `xattr -cr`
- Ergebnis: Release mit `.AppImage`, `.msi`, `.dmg` (arm64+x64), `latest.json`
- Veröffentlichung läuft automatisch (`draft: false`) – der Updater ist direkt nach erfolgreichem Build aktiv, kein manueller Freigabe-Schritt nötig
- Job `deploy-web` (nach `release-notes`) triggert automatisch `website.yml --ref web`, sobald `PAGES_TOKEN`-Secret gesetzt ist – die Website aktualisiert sich also von selbst
- Trotzdem nach jedem Release kurz verifizieren: `gh release view vX.Y.Z` (Status + Notes) und `gh run list --workflow=website.yml` (Website-Deploy erfolgreich?)


## Release-Notes Download-Tabelle – echte Dateinamen (Tauri-Namensschema)
```markdown
| 🪟 **Windows** (x64) | [⬇ RechnungsFee_X.X.X_x64-setup.exe](.../RechnungsFee_X.X.X_x64-setup.exe) |
| 🐧 **Linux** (x86_64, versioniert) | [⬇ RechnungsFee_X.X.X_amd64.AppImage](.../RechnungsFee_X.X.X_amd64.AppImage) |
| 🐧 **Linux** (x86_64, via install.sh) | [⬇ RechnungsFee_amd64.AppImage](.../RechnungsFee_amd64.AppImage) |
| 🐧 **Linux** Installer | [⬇ install-linux.sh](.../install-linux.sh) |
| 🍎 **macOS** (Apple Silicon, versioniert) | [⬇ RechnungsFee_X.X.X_aarch64.dmg](.../RechnungsFee_X.X.X_aarch64.dmg) |
| 🍎 **macOS** (Apple Silicon) | [⬇ RechnungsFee_aarch64.dmg](.../RechnungsFee_aarch64.dmg) |
```
Tauri verwendet Unterstriche und `amd64`/`aarch64` (nicht Bindestriche/`x86_64`). Installer heißt `install-linux.sh`.
macOS: kein Apple-Zertifikat → Hinweis `xattr -cr` in Release-Notes ergänzen.

Diese Abschnitte gehören in jede Release-Notes, direkt nach der Download-Tabelle:
```markdown
> 🐧 **Linux:** `install-linux.sh` lädt die App nicht selbst herunter – zusätzlich die AppImage in denselben Ordner legen (empfohlen: die neutrale `RechnungsFee_amd64.AppImage`, bleibt bei Updates gleich benannt). Dann `bash install-linux.sh` ausführen (kein `chmod +x` nötig – weder für das Skript noch die AppImage, das macht `install-linux.sh` selbst).

> 🍎 **macOS:** Nicht signiert – beim ersten Start Rechtsklick → Öffnen, oder:
> `xattr -cr RechnungsFee_X.X.X_aarch64.dmg`

> 🔍 **OCR für gescannte Belege & Kassenbons** (Tesseract OCR):
> - 🪟 Windows: automatisch durch den Installer
> - 🐧 Linux: wird vom `install-linux.sh`-Skript angeboten; manuell: `sudo apt install tesseract-ocr tesseract-ocr-deu`
> - 🍎 macOS: `brew install tesseract tesseract-lang`
>
> Ohne Tesseract zeigt RechnungsFee einen Installationshinweis sobald ein gescannter Beleg importiert wird.
```

## Tauri Updater (`tauri-plugin-updater`)
- Signing-Key lokal: `~/.tauri/rechnungsfee.key` (privat, nie committen!)
- Public Key in `src-tauri/tauri.conf.json` unter `plugins.updater.pubkey`
- Endpoint: GitHub Releases `latest.json`
- Frontend: `useUpdateCheck`-Hook + grünes Banner in `InfoPage`
- Key neu generieren: `npx tauri signer generate -w ~/.tauri/rechnungsfee.key`
