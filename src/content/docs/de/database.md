---
title: Datenbank-Browser
description: Tabellen und Zeilen direkt im Browser ansehen, Felder wie in DataGrip bearbeiten und SQL ausführen – geschützt durch erneute Anmeldung, Zeitlimit und Audit-Log.
order: 14.5
section: Administration
source: docs/permissions.md
---

<script>
	import DocShot from '$lib/components/docs/DocShot.svelte';
</script>

Unter **Administration → Datenbank** sehen Sie die PostgreSQL-Datenbank von Atrium direkt im Browser – ähnlich wie in einem Datenbank-Werkzeug wie DataGrip: links alle Tabellen, rechts ein Raster mit einzelnen Feldern, dazu Struktur und eine SQL-Konsole. Ansehen geht sofort. **Ändern** geht erst nach einer einmaligen Freigabe mit Ihrem Passwort, die 30 Minuten gilt.

<DocShot name="34-database-browse" lang="de" />

> **Wichtig:** Änderungen hier gehen **direkt** in die Datenbank – an allen Prüfungen und Nebenwirkungen der App vorbei: Es werden keine Rechte geprüft, keine Mails verschickt, keine Caches geleert und keine Module benachrichtigt. Nutzen Sie den Datenbank-Browser für Diagnose und gezielte Korrekturen, nicht für die tägliche Arbeit. Erstellen Sie vor größeren Änderungen eine [Datensicherung](/de/docs/backup-restore).

## Voraussetzungen

- Das Recht **`core.system.database`** („Datenbank“). Es ist **admin-gleich**: Wer SQL schreibend ausführen kann, kann jede Einstellung und jedes Konto verändern. Vergeben können es deshalb nur Administrator*innen; die Rolle **Administrator** hat es automatisch (siehe [Benutzer, Rollen und Rechte](/de/docs/users-roles#admin-gleiche-rechte)).
- Für Änderungen: Ihr Konto-Passwort und – falls aktiv – der Code aus Ihrer Authenticator-App. API-Keys können den Datenbank-Browser nicht nutzen.

Die Seite finden Sie in der Seitenleiste unter **Administration → Datenbank** oder über die Suche (<kbd>Strg</kbd>+<kbd>K</kbd>, z. B. „SQL“ oder „Tabelle“).

## Tabellen ansehen

Die linke Spalte listet alle Schemas und ihre Tabellen – den Core im Schema `public` und jedes Modul in seinem eigenen Schema `mod_<id>`. Das Feld **Tabellen filtern** grenzt die Liste ein. Ein Klick auf eine Tabelle öffnet sie im Reiter **Daten**:

- **Raster:** Jede Zeile hat links eine Nummer, jede Spalte zeigt Name und Datentyp; der Primärschlüssel trägt ein Schlüssel-Symbol. Leere Werte erscheinen als `<null>`.
- **Sortieren:** Klick auf einen Spaltennamen sortiert aufsteigend, ein zweiter Klick absteigend.
- **Durchsuchen:** Das Suchfeld in der Werkzeugleiste findet Zeilen, in denen der Text in irgendeiner Spalte vorkommt (Enter startet die Suche).
- **Blättern:** Rechts in der Werkzeugleiste steht „1–50 von 123“ mit Pfeilen für die nächste und vorige Seite. Eine Seite hat 50 Zeilen.
- **Auswählen:** Ein Klick wählt ein Feld; mit den Pfeiltasten und <kbd>Tab</kbd> bewegen Sie die Auswahl. Die **Statusleiste** unten zeigt Spalte, Typ und den vollständigen Wert – praktisch bei langen Texten, die im Raster abgeschnitten sind.

Der Reiter **Struktur** zeigt die Spalten der Tabelle mit Typ, ob `NULL` erlaubt ist, Primärschlüssel und Verweisen (Fremdschlüssel) auf andere Tabellen:

<DocShot name="34d-database-structure" lang="de" crop="420" />

## Bearbeiten freigeben

Solange die Bearbeitung gesperrt ist, steht oben rechts der Knopf **Bearbeitung freigeben**. Er öffnet einen Dialog, in dem Sie Ihr Passwort und – falls aktiv – den 2FA-Code eingeben:

<DocShot name="34b-database-unlock" lang="de" />

Danach ist die Bearbeitung **30 Minuten** freigegeben. Oben rechts läuft die Restzeit mit; **Sperren** beendet die Freigabe sofort. Nach Ablauf – oder nach einem Neustart des Servers – geben Sie einfach erneut frei. Zu viele falsche Passwörter oder Codes sperren den Dialog für einige Minuten.

## Felder bearbeiten

Nach der Freigabe bearbeiten Sie Felder direkt im Raster:

<DocShot name="34f-database-edit-anim" lang="de" />

| Aktion | So geht’s |
|---|---|
| Feld öffnen | Doppelklick, <kbd>Enter</kbd> oder <kbd>F2</kbd> |
| Speichern | <kbd>Enter</kbd> oder ein Klick daneben |
| Speichern und zum nächsten Feld | <kbd>Tab</kbd> (<kbd>Umschalt</kbd>+<kbd>Tab</kbd> zum vorigen) |
| Abbrechen | <kbd>Esc</kbd> |
| Wert auf `NULL` setzen | Feld wählen, **NULL setzen** in der Werkzeugleiste (nur bei Spalten, die `NULL` erlauben) |
| Zeile hinzufügen | **+** in der Werkzeugleiste; leere Felder bekommen den Standardwert der Spalte |
| Zeile löschen | ein Feld der Zeile wählen, **−** in der Werkzeugleiste, Rückfrage bestätigen |

<DocShot name="34c-database-edit" lang="de" crop="420" />

Werte geben Sie als Text ein; PostgreSQL wandelt sie in den Typ der Spalte um. Ein Datum schreiben Sie also z. B. als `2026-12-24`, einen Wahrheitswert als `true` oder `false`, JSON als JSON-Text. Passt ein Wert nicht zum Typ oder verletzt er eine Regel der Tabelle (Pflichtfeld, eindeutiger Wert, Verweis), lehnt die Datenbank die Änderung ab und Sie sehen die Meldung von PostgreSQL. Hat jemand die Zeile inzwischen gelöscht oder ihren Schlüssel geändert, kommt der Hinweis, die Seite neu zu laden.

### Was sich nicht bearbeiten lässt

Einige Tabellen sind immer **nur lesbar** und in der Liste mit einem Schloss markiert:

| Tabelle | Grund |
|---|---|
| `audit_log` | Das Protokoll ist unveränderlich |
| `session`, `account`, `verification`, `two_factor` | Anmeldedaten, Sitzungen und Passwörter |
| `api_key`, `login_qr_request`, `user_impersonation` | Schlüssel, QR-Anmeldungen und „Als Person handeln“ |
| Tabellen **ohne Primärschlüssel** | Eine Zeile lässt sich nicht eindeutig ansprechen |

Spalten, deren Name auf ein Geheimnis hindeutet (`password`, `secret`, `token`, `hash`, `private`), zeigt das Raster nur als `••••` und lässt sie nicht bearbeiten. Primärschlüssel sind davon ausgenommen.

## SQL ausführen

Der Reiter **SQL** ist eine Konsole für eigene Abfragen. Abfrage eingeben, mit **Ausführen** oder <kbd>Strg</kbd>+<kbd>Enter</kbd> starten; das Ergebnis erscheint darunter im selben Raster.

<DocShot name="34e-database-sql" lang="de" crop="520" />

| | Ohne Freigabe | Mit Freigabe und „Schreibend ausführen“ |
|---|---|---|
| Erlaubt | nur lesen (`SELECT`, `EXPLAIN` …) | alles, auch `UPDATE`, `DELETE`, `ALTER` |
| Anweisungen | genau eine (kein `;` dazwischen) | auch mehrere; angezeigt wird das Ergebnis der letzten |
| Zeitlimit | 10 Sekunden | 10 Sekunden |
| Ausgabe | höchstens 500 Zeilen | höchstens 500 Zeilen |
| Audit-Log | – | ja, mit Länge und Prüfsumme der Anweisung |

Lesende Abfragen laufen in einer schreibgeschützten Transaktion – ein versehentliches `DELETE` scheitert dort. Schreibend gilt dagegen **keine** Schutzliste: Auch die oben genannten geschützten Tabellen lassen sich per SQL verändern. Prüfen Sie schreibende Anweisungen deshalb erst mit einem `SELECT` und denselben Bedingungen.

## Protokoll

Folgende Vorgänge landen im [Audit-Log](/de/docs/security):

| Aktion | Eintrag |
|---|---|
| Bearbeitung freigegeben | `core.system.database_unlocked` |
| Feld geändert | `core.system.database_row_updated` mit Tabelle, Primärschlüssel und Spaltenname |
| Zeile angelegt | `core.system.database_row_inserted` mit Tabelle und Spaltennamen |
| Zeile gelöscht | `core.system.database_row_deleted` mit Tabelle und Primärschlüssel |
| SQL schreibend ausgeführt | `core.system.database_sql_executed` mit Länge und SHA-256 der Anweisung |

Die **Werte** selbst stehen bewusst nicht im Protokoll, damit dort keine personenbezogenen oder geheimen Daten landen. Lesen und lesendes SQL werden nicht protokolliert.

## Tipps

- **Erst sichern, dann ändern:** Vor größeren Korrekturen eine [Datensicherung](/de/docs/backup-restore) erstellen.
- **Lieber die Oberfläche:** Konten, Rollen, Einstellungen und Moduldaten ändern Sie besser über die jeweiligen Seiten – dort greifen Prüfungen, Benachrichtigungen und Caches. Manche Werte (z. B. Einstellungen) liest Atrium mit kurzem Cache; Änderungen wirken dann erst nach wenigen Sekunden.
- **Verschlüsselte Werte** (z. B. SMTP- oder Speicher-Zugangsdaten in `setting`) sehen Sie als verschlüsselten Text. Ändern Sie sie nur über **Administration → Einstellungen**.
- **Sperren, wenn fertig:** Beenden Sie die Freigabe mit **Sperren**, statt die 30 Minuten ablaufen zu lassen.

## Nächste Schritte

- Rechte und admin-gleiche Rechte: [Benutzer, Rollen und Rechte](/de/docs/users-roles)
- Daten sichern und wiederherstellen: [Datensicherung und Wiederherstellung](/de/docs/backup-restore)
- Datenbank-Grundlagen für Entwickler*innen: [Architektur](/de/docs/architecture)
