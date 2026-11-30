---
title: Updates
description: Atrium sicher aktualisieren – Ablauf mit Docker Compose oder Dokploy, Neukompilieren der Module, gepinnte Images, Rollback und Herunterfahren.
order: 24
section: Betrieb
source: docs/deployment.md
---

Ein Update von Atrium besteht aus einem neuen Image der Anwendung. Datenbank-Migrationen laufen beim Start automatisch, installierte Module werden bei Bedarf neu kompiliert. Diese Seite beschreibt den Ablauf und worauf Sie achten sollten.

## Vor jedem Update

1. **Sicherung erstellen** – eine Datensicherung in der Oberfläche oder ein sofortiger Lauf des Sicherungsdienstes (`docker compose run --rm db-backup run`). Siehe [Datensicherung und Wiederherstellung](/de/docs/backup-restore).
2. **Änderungen lesen** – Release-Hinweise bzw. Commits im [Repository](https://github.com/KalypzoSolutions/kalypzo-atrium).
3. **Zeitpunkt wählen** – nicht während laufender Massenvorgänge (z. B. Mail-Versand an viele Empfänger) oder einer Wiederherstellung. Hintergrundjobs reagieren noch nicht auf das Herunterfahren.

> **Wichtig:** Migrationen sind nicht automatisch umkehrbar. Ein Rollback bedeutet: Image der Vorversion starten **und** die Datenbank aus der Sicherung wiederherstellen. Die Befehle dafür stehen unter [Installation – Wiederherstellung](/de/docs/installation#wiederherstellung).

## Mit Docker Compose

```bash
git pull
docker compose build app
docker compose up -d app     # Migrationen laufen beim Start
docker compose ps            # app sollte wieder "healthy" sein
```

Beim Start wendet Atrium zuerst die Core-Migrationen an, synchronisiert dann die Module und wendet die Migrationen bereits aktiver Module an. Eine Datenbanksperre (Advisory Lock) sorgt dafür, dass jede Migration genau einmal läuft – auch wenn zwei Starts sich überschneiden.

## Mit Dokploy

Dokploy deployt bei jedem Push auf den gewählten Branch automatisch (Autodeploy) oder auf Knopfdruck mit **Deploy**. Das Vorgehen ist dasselbe: vorher sichern ([Sicherung unter Dokploy](/de/docs/dokploy#sicherung-unter-dokploy)), danach im Log von `app` prüfen, dass Migrationen und Start durchgelaufen sind.

> **Tipp:** Wer Updates erst nach einer grünen CI einspielen möchte, lässt Pushes auf den Deploy-Branch nur über geschützte Pull Requests zu oder löst Dokploy per Webhook aus der CI aus.

## Installierte Module und Core-Versionen

Module, die Sie unter **Administration → Module** installiert haben, liegen einzeln kompiliert im Daten-Volume (`/data/atrium/bundles`). Die App selbst wird dabei nie neu gebaut, sie läuft immer aus dem Image.

Jedes kompilierte Modul gehört zu einer bestimmten Schnittstelle des Core (Core- und Svelte-Version, geteilte Bausteine). Ändert sie sich mit einem neuen Image, passiert Folgendes:

1. Die App startet sofort mit allen Modulen, die weiter passen.
2. Die betroffenen Module zeigen **„Wird für die neue Version vorbereitet“**; ihre Seiten und API-Endpunkte antworten so lange mit `503`. Ihre Daten bleiben unberührt.
3. Der Supervisor kompiliert sie aus der gespeicherten Quelle neu (wenige Sekunden je Modul) und startet die App einmal kurz neu.

Solange Module neu kompiliert werden, ist der **[Wartungsmodus](/de/docs/maintenance) automatisch an**: Nur Konten mit dem Recht `core.maintenance.access` (z. B. Administratoren) können sich anmelden und arbeiten, alle anderen sehen eine Wartungsseite. Der Health-Check bleibt erreichbar. Sind alle Module bereit, endet der Wartungsmodus von selbst.

Scheitert das Kompilieren, erscheint das Modul unter **Nicht geladen** als **Defekt** mit dem Grund, z. B. „Paket „x“ fehlt – Modul aktualisieren“. Die übrigen Module laufen weiter. Abhilfe ist meist ein Update des Moduls.

Bestehende Installationen mit älteren Build-Generationen (`/data/atrium/gen`) übernimmt der Supervisor beim ersten Start mit dem neuen Image einmal und löscht sie danach – Sie müssen nichts tun.

Module selbst aktualisieren Sie unabhängig vom Core über **Module → Nach Updates suchen** (siehe [Module verwalten](/de/docs/module-management#aktualisieren)). Passt ein Modul nicht mehr zur neuen Core-Version, zeigt die Installationsvorschau das an.

## Gepinnte Images

Alle Images sind mit **fester Version und Digest** gepinnt (`name:tag@sha256:…`), zum Beispiel `oven/bun:1.4.4-slim` (App), `postgres:17.11-alpine3.24` und `nginx:1.30.6-alpine3.24`. Ein Deploy ändert damit nie unbemerkt eine Basisversion.

- Heben Sie bei einem Update **Tag und Digest gemeinsam** an.
- Ändern Sie beim PostgreSQL-Update den Dienst `db` und `deploy/backup/Dockerfile` zusammen, damit `pg_dump` zur Server-Version passt.
- Ein **Major-Wechsel** von PostgreSQL (z. B. 17 → 18) braucht Dump und Restore oder `pg_upgrade` – ein einfacher Image-Tausch genügt nicht.
- Das Repository hält Abhängigkeiten mit Dependabot aktuell (Bun, Docker, GitHub Actions; wöchentlich).

## Herunterfahren

```bash
docker compose stop
```

Compose sendet SIGTERM und wartet je Dienst eine feste Zeit (`stop_grace_period`), bevor es den Prozess beendet:

| Dienst | Wartezeit |
|---|---|
| `app` | 30 s (in den Dokploy-Stacks 45 s) |
| `db`, `db-backup` | 60 s |

Der HTTP-Server schließt dabei geordnet. Hintergrundjobs, Chromium (PDF) und der Datenbank-Pool reagieren in der App aber noch **nicht** auf das Herunterfahren – ein laufender Job kann abbrechen. Ein abgebrochener Job gilt nach 10 Minuten ohne Lebenszeichen als beendet und läuft beim nächsten Takt erneut.

## Nur eine Instanz

Atrium ist für **eine** App-Instanz ausgelegt. Rate Limiter, Login-Sperre und Live-Bearbeitung arbeiten im Prozessspeicher. Starten Sie deshalb keine zweite Instanz parallel – auch nicht für ein „Rolling Update“.

## Nach dem Update prüfen

- [ ] `docker compose ps` bzw. Dokploy zeigt `app` als „healthy“
- [ ] `GET /api/v1/health` antwortet mit `200`
- [ ] Anmeldung funktioniert, unter **Administration → Module** sind alle Module aktiv und nicht „Defekt“
- [ ] Test-E-Mail und Speichertest unter **Einstellungen** erfolgreich

## Nächste Schritte

- Wenn etwas nicht startet: [Fehlerbehebung](/de/docs/troubleshooting)
- Sicherung und Rollback: [Datensicherung und Wiederherstellung](/de/docs/backup-restore)
