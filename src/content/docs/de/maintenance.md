---
title: Wartungsmodus
description: Atrium für Wartungsarbeiten sperren – von Hand oder automatisch beim Core-Update. Nur berechtigte Konten können sich dann anmelden; alle anderen sehen eine Wartungsseite.
order: 24.5
section: Betrieb
source: docs/deployment.md
---

<script>
	import DocShot from '$lib/components/docs/DocShot.svelte';
</script>

Im **Wartungsmodus** ist Atrium nur für Konten mit dem Recht `core.maintenance.access` erreichbar. Alle anderen sehen eine Wartungsseite – auch auf öffentlichen Seiten wie Anmeldeformularen und in der REST-API. So können Sie in Ruhe Daten prüfen, eine Sicherung einspielen oder ein Update nachbereiten, ohne dass jemand dazwischen arbeitet.

Der Wartungsmodus ist aus zwei Gründen an:

| Auslöser | Wann | Ende |
|---|---|---|
| **Von Hand** | Sie schalten ihn unter **Administration → Einstellungen → Allgemein** ein | wenn Sie ihn wieder ausschalten |
| **Automatisch** | nach einem [Core-Update](/de/docs/updates#installierte-module-und-core-versionen), solange installierte Module für die neue Version neu kompiliert werden | von selbst, sobald alle Module bereit sind – meist unter einer Minute |

> **Hinweis:** Der Wartungsmodus ist Teil des Core ab der Version mit [PR #14](https://github.com/KalypzoSolutions/kalypzo-atrium/pull/14). Ältere Versionen zeigen die Karte nicht.

## Einschalten und ausschalten

1. Öffnen Sie **Administration → Einstellungen → Allgemein** und scrollen Sie zur Karte **Wartungsmodus**. Die Suche (<kbd>Strg</kbd>+<kbd>K</kbd>) findet sie unter „Wartung“.
2. Setzen Sie den Haken bei **Wartungsmodus aktiv**.
3. Optional: Tragen Sie unter **Hinweis auf der Wartungsseite** einen kurzen Text ein, z. B. „Voraussichtlich bis 18 Uhr wieder erreichbar.“ Ohne Text erscheint ein Standardtext.
4. Klicken Sie auf **Speichern**. Der Modus gilt sofort.

<DocShot name="32-maintenance-settings" lang="de" crop="460" />

So sieht das Einschalten im Ablauf aus – nach dem Speichern erscheint oben die Hinweisleiste:

<DocShot name="32e-maintenance-toggle" lang="de" />

Zum Beenden nehmen Sie den Haken wieder heraus und speichern.

> **Wichtig:** Schalten dürfen den Wartungsmodus nur Konten, die selbst das Recht `core.maintenance.access` haben (zusätzlich zu `core.settings.manage`). So kann sich niemand versehentlich selbst aussperren. Wer das Recht nicht hat, sieht die Karte nur zur Ansicht.

## Wer weiterarbeiten darf

Das Recht `core.maintenance.access` („Während der Wartung anmelden“) erlaubt:

- sich während der Wartung **anzumelden** – mit Passwort, Zwei-Faktor-Code oder per QR-Code,
- alle Seiten und die **REST-API** wie gewohnt zu nutzen,
- den Wartungsmodus **ein- und auszuschalten**.

Die Rolle **Administrator** hat das Recht automatisch. Andere Rollen bekommen es unter **Administration → Rollen** (siehe [Konten und Rollen](/de/docs/users-roles)). Für API-Keys zählt der **Scope**: Ein Key arbeitet während der Wartung nur weiter, wenn er den Scope `core.maintenance.access` hat – auch wenn die Besitzer*in das Recht besitzt.

Berechtigte Konten sehen oben eine Hinweisleiste, damit niemand vergisst, den Modus wieder auszuschalten:

<DocShot name="32b-maintenance-banner" lang="de" caption="Hinweisleiste für berechtigte Konten, solange der Wartungsmodus an ist. „Einstellungen“ führt direkt zur Karte Wartungsmodus." />

## Was alle anderen sehen

**Anmeldeseite:** Sie bleibt erreichbar und weist auf den Wartungsmodus hin. Wer kein Recht hat, kann sich zwar mit richtigem Passwort anmelden wollen, bekommt dann aber die Meldung „Wartungsmodus: Anmelden ist gerade nur für berechtigte Konten möglich“. Ein falsches Passwort bleibt „falsche Zugangsdaten“ – die Seite verrät also nicht, welche Konten berechtigt sind.

<DocShot name="32c-maintenance-login" lang="de" caption="Die Anmeldeseite im Wartungsmodus." />

**Alle übrigen Seiten** – interne Seiten bereits angemeldeter Personen, öffentliche Modulseiten (`/p/…`) und eingebettete Seiten (`/embed/…`) – zeigen eine eigene Wartungsseite: eine große Meldung „Wartungsarbeiten“ mit animierten Zahnrädern und darunter Ihr Hinweistext. Ist im Betriebssystem „Bewegung reduzieren“ eingestellt, stehen die Zahnräder still. In der Fußzeile führt „Anmeldung für berechtigte Konten“ zur Anmeldeseite.

Die Seite lädt keine Module und keine externen Dateien und funktioniert deshalb auch während eines Updates. Wer schon angemeldet ist, wird nicht abgemeldet und arbeitet nach dem Ende der Wartung einfach weiter.

<DocShot name="32d-maintenance-page" lang="de" caption="Die Wartungsseite (HTTP 503) mit Hinweistext. Nach einem Core-Update lautet die Überschrift „Gleich wieder da“, und die Seite lädt sich alle 20 Sekunden selbst neu, bis Atrium wieder bereit ist." />

## Was technisch passiert

| Bereich | Verhalten im Wartungsmodus |
|---|---|
| Seiten ohne Recht | `503` mit Wartungsseite und `Retry-After` (300 s, beim Update 30 s) |
| Seitenwechsel in der App (`__data.json`) | `503` mit JSON-Meldung; nach dem Neuladen erscheint die Wartungsseite |
| REST-API ohne Recht bzw. Scope | `503` mit Fehlercode `unavailable` und `Retry-After: 60`, auch für öffentliche Endpunkte |
| Anmelden ohne Recht | abgelehnt mit Code `MAINTENANCE` (nach der Passwortprüfung) |
| Immer erreichbar | `/login`, „Passwort vergessen“, „Passwort zurücksetzen“, Logo und Icons, Programmdateien |
| Health-Check `GET /api/v1/health` | **bleibt offen** – Docker und der Supervisor prüfen damit, ob die App läuft |
| Bestehende Sitzungen | bleiben erhalten |

Den Zustand liest Atrium je Prozess höchstens alle 3 Sekunden neu. Speichern in der Oberfläche wirkt sofort; ändern Sie die Einstellung über die REST-API (`PUT /api/v1/settings` mit `core.maintenance.enabled`), greift sie nach spätestens 3 Sekunden.

## Typischer Ablauf einer Wartung

1. Wartungsmodus einschalten, Hinweistext mit voraussichtlichem Ende eintragen.
2. [Datensicherung](/de/docs/backup-restore) erstellen.
3. Arbeiten durchführen, z. B. Daten bereinigen, eine Sicherung wiederherstellen oder ein [Update](/de/docs/updates) einspielen.
4. Mit einem berechtigten Konto prüfen, dass alles läuft.
5. Wartungsmodus ausschalten.

## Nächste Schritte

- [Updates](/de/docs/updates): was beim Core-Update automatisch passiert
- [Konten und Rollen](/de/docs/users-roles): das Recht `core.maintenance.access` vergeben
- [Fehlerbehebung](/de/docs/troubleshooting): wenn die Wartungsseite nicht verschwindet
