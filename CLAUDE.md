# RechnungsFee – Agent-Instruktionen

## Projekt
Open-Source-Buchhaltungssoftware für Freiberufler & Kleinunternehmer (§19 UStG).
**Stack:** FastAPI + SQLAlchemy 2.0 + SQLite (WAL) | React 19 + Vite + TypeScript + Tailwind v4 | Tauri 2

## Wichtige Konventionen
- UI-Texte in Du-Ansprache (nicht Sie)
- Geldbeträge als `NUMERIC(12,2)` – keine floats
- Commits auf Deutsch, Co-Authored-By: Claude Sonnet 4.6
- Kein `git push` ohne explizite Nachfrage; ein Tag `v*` startet den Release-Build
- Skripte mit neuer Version: Änderungen nicht einzeln nachfragen

## PDF-Endpunkte: Content-Disposition `inline`

Backend-Endpunkte, die PDFs zurückgeben und im Frontend per `openUrl()` aufgerufen werden, verwenden `inline` als Content-Disposition, weil das WebviewWindow bei `attachment` ein schwarzes Fenster zeigt:

```python
# RICHTIG – PDF wird im WebviewWindow angezeigt
headers={"Content-Disposition": f'inline; filename="{dateiname}"'}

# FALSCH – WebviewWindow öffnet schwarzes Fenster (versucht zu downloaden)
headers={"Content-Disposition": f'attachment; filename="{dateiname}"'}
```

`attachment` ist nur korrekt für: CSV, ZIP, JSON, Backup-Dateien – alles was explizit als Datei-Download gedacht ist (nicht angezeigt werden soll).

## Issue-Management

### Automatisches Schließen bei ausbleibender Antwort

Label **`awaiting-response`** auf ein Issue setzen → schließt sich automatisch nach **14 Tagen** ohne Reaktion (täglicher Cron-Job, `.github/workflows/stale.yml`).

**Ablauf:**
1. Issue kommentieren und auf Antwort warten
2. Label `awaiting-response` setzen (GitHub-Seitenleiste)
3. Antwortet jemand → Label entfernen, sonst schließt es sich automatisch

---

## Tastaturkürzel

| Kürzel | Aktion | Implementierung |
|--------|--------|-----------------|
| Strg + F | Suchfeld fokussieren (wenn Seite eine Suche hat) | `AppLayout.tsx` keydown-Handler → `[data-search-input]` fokussieren |
| Strg + Shift + E | Direkt zu Eingangsrechnungen | `AppLayout.tsx` keydown-Handler → `/rechnungen?typ=eingang`; `RechnungenPage` liest `?typ=`-Parameter |
| + | Journal: „Neue Buchung"-Fenster öffnen | `JournalPage.tsx` keydown-Handler → `setShowBuchung(true)`; nur wenn kein Eingabefeld fokussiert und kein anderer Dialog offen ist |
| E / A (im Fenster „Neue Buchung") | Art zwischen Einnahme/Ausgabe wechseln | `BuchungForm.tsx` keydown-Handler → `setValue`/`setValueS('art', ...)` je nach Split-Modus; nur wenn kein Eingabefeld fokussiert und keine Modifier-Taste gedrückt ist |

---

## Tests

`cd src/backend && HOME=$(mktemp -d) python -m pytest tests/ -q`. `HOME` zeigt auf ein Wegwerf-Verzeichnis, damit die Tests nicht das echte Datenverzeichnis (`~/.local/share/RechnungsFee`) berühren (wie in `.github/workflows/ci.yml`).

## Dev-Start (lokal)

Zwei Terminals:
```bash
# Terminal 1 – Backend
cd src/backend && .venv/bin/uvicorn main:app --port 8002

# Terminal 2 – Tauri-Desktop-App (startet Vite automatisch via beforeDevCommand)
npm run tauri:dev

# Alternativ: nur Browser ohne nativen Wrapper
cd src/frontend && npm run dev   # dann http://localhost:5173
```

## Ports & Pfade
- Backend: Port **8002**
- Frontend Dev: Port **5173** (Vite) – `cd src/frontend && npm run dev`
- DB: `~/.local/share/RechnungsFee/profile/<Name>/rechnungsfee.db`
- Uploads: `~/.local/share/RechnungsFee/profile/<Name>/uploads/`
- Backups: `~/.local/share/RechnungsFee/profile/<Name>/backups/`

### Profilmanager (`src/backend/database/connection.py`)

Seit v0.6.0 zeigt `APP_DATA_DIR` nicht mehr direkt auf den Basisordner, sondern eine Ebene tiefer auf das jeweils **aktive Profil** (`BASE_DIR/profile/<Name>/`, Zeiger in `BASE_DIR/profile.json`). Ein Profilwechsel erfordert zwingend einen Prozess-Neustart – siehe [Wiki: Profile](https://github.com/nicolettas-muggelbude/RechnungsFee/wiki/Profile).

Für neuen Code: Importiere `APP_DATA_DIR` aus `database.connection` und hartkodiere keinen eigenen Datenpfad (z. B. `Path.home() / ".local/share/RechnungsFee"`), weil ein eigener Pfad sowohl die Profiltrennung als auch die Windows/macOS-Pfadlogik umgeht. Genau dieser Fehler steckte bis v0.6.0 in `api/unternehmen.py` (Logo-Upload) und führte nach der Profilmanager-Migration zu 404 beim Logo-Abruf, weil die Datei woanders lag als der eigene hartkodierte Pfad annahm.

## DB-Schema-Versionierung (`src/backend/main.py`)

`SCHEMA_VERSION` ist die zentrale Konstante in `main.py`. Was jede Migration ändert, steht dort in `_run_migrations()`.

### Ablauf beim App-Start
```
create_all → _run_migrations() → _migrate_kategorien() → _migrate_signaturen() → _setup_gobd_triggers() → seeds
```

### `_run_migrations()` – Muster
```python
def _run_migrations():
    version = PRAGMA user_version
    if version >= SCHEMA_VERSION:
        return                  # Fast-Path, kein PRAGMA-Overhead

    _backup_datenbank()         # WAL-sicheres Backup vor jeder Migration

    if version < 1:
        # Pro Tabelle 1× PRAGMA table_info, dann Spalten in Loop prüfen
        # Am Ende: PRAGMA user_version = 1 + commit
    if version < 2:
        # PRAGMA user_version = 2 + commit
    # ...
    if version < N:
        # PRAGMA user_version = N + commit
```

### Neue Migration hinzufügen
1. `if version < N:` Block in `_run_migrations()` ergänzen
2. `SCHEMA_VERSION = N` erhöhen
3. Pro Tabelle nur **1×** `PRAGMA table_info` – alle neuen Spalten in einem Loop

### Stammdaten (unternehmen) erweitern

Ergänze jedes neue Feld in `unternehmen` an 5 Stellen gleichzeitig:

| Was | Wo |
|-----|----|
| SQLAlchemy-Feld | `src/backend/database/models.py` → `Unternehmen` |
| Pydantic-Schema | `src/backend/api/schemas.py` → `UnternehmenBase` |
| Migration | `src/backend/main.py` → `if version < N:` + `SCHEMA_VERSION` erhöhen |
| TypeScript-Typ | `src/frontend/src/api/client.ts` → `Unternehmen`-Interface |
| Formular | `src/frontend/src/pages/stammdaten/UnternehmenPage.tsx` |

**Fehlt `schemas.py`:** Feld wird vom API-Endpoint ignoriert (silent discard) → kann nicht gespeichert werden.  
**Fehlt `client.ts`:** TypeScript-Fehler oder Feld unsichtbar im Frontend-State.

### Kategorien ändern oder hinzufügen

Ändere Kategorien in `seed.py` (Neuinstallation) und `main.py` (bestehende DBs) gleichzeitig:

| Was | Wo | Wirkung |
|-----|----|---------|
| Neue Kategorie anlegen | `seed.py` → `STANDARD_KATEGORIEN` | Neuinstallation |
| Neue Kategorie anlegen | `main.py` → `_migrate_kategorien()` → `neue`-Liste | Bestehende DBs |
| Wert korrigieren (z. B. `euer_zeile`) | `seed.py` → `STANDARD_KATEGORIEN` | Neuinstallation |
| Wert korrigieren | `main.py` → neuer `if version < N:` Block in `_run_migrations()` | Bestehende DBs |

**Wichtig:** Die `neue`-Liste in `_migrate_kategorien()` wird bei **jedem Start** geprüft (nicht versioniert) – sie repariert bestehende DBs ohne Migration. `_migrate_signaturen()` läuft danach und kann dort angelegte Kategorien bereits nutzen (Datenfix kategorie_id=NULL).

Faustregel: Frage bei jeder Änderung „Wirkt das auch bei einer leeren Datenbank?" und „Wirkt das auch bei einer DB die seit v0.1.0 lebt?"

### `_backup_datenbank()`
- `sqlite3.connect().backup()` – WAL-sicher, konsistentes Snapshot
- Ziel: `~/.local/share/RechnungsFee/backups/rechnungsfee_YYYYMMDD_HHMMSS.db`
- Rotation: max. 5 Backups, älteste werden automatisch gelöscht

## App-Versionierung & Release-Prozess

Die Version kommt aus dem Git-Tag; ändere sie nicht von Hand in `package.json`. Release-Ablauf (Checkliste, Tag, Build, Release-Notes, Updater-Key): Skill `rechnungsfee-release`. Wer `konten`, `unternehmen` oder `kassenbestand` ändert, testet außerdem den Setup-Wizard mit leerer DB (Details im Skill; Grund: Issue #102).

## GoBD-Schutz
- `_migrate_kategorien()` und `_migrate_signaturen()` laufen bei **jedem** Start (idempotent)
- `_setup_gobd_triggers()` schützt `immutable=1`-Einträge auf DB-Ebene
- Trigger werden vor `_migrate_signaturen()` temporär entfernt und danach neu gesetzt

### Änderungsprotokoll bei Migrationen auf versiegelte Zeilen (Issue #385)

Ändert eine künftige Migration ein Feld auf einer bereits immutable Zeile (`journal`,
`vorsteuer_ansprueche`, `tagesabschluesse`) – z. B. ein weiterer Datenfix nach dem Muster von
Issue #132 –, rufe pro geänderter Zeile `protokolliere_aenderung()` aus `utils/aenderungsprotokoll.py` auf (funktioniert mit roher `Connection` und mit ORM-`Session`):

```python
from utils.aenderungsprotokoll import protokolliere_aenderung

protokolliere_aenderung(
    db, tabelle="journal", datensatz_id=e.id, feld="kategorie_id",
    alter_wert=None, neuer_wert=neue_kat_id,
    migration_version=SCHEMA_VERSION,
    grund="Issue #NNN: kurze Begründung des Datenfix",
)
```

Ohne diesen Eintrag lässt sich bei einer Betriebsprüfung nicht mehr nachweisen, dass ein
Eingriff auf eine signierte Zeile ein dokumentierter Software-Fix war und keine nachträgliche
Manipulation. Die Tabelle selbst ist GoBD-geschützt (`protect_aenderungsprotokoll_update/_delete`
in `_setup_gobd_triggers()`) und wird im GoBD-Export als `aenderungsprotokoll.csv` mitgeliefert.
Deckt **nicht** normale Nutzerkorrekturen ab – die laufen über den Storno-Weg.
