---
title: Anmeldung über externe Anbieter (SSO)
description: Anmelden mit Google, Microsoft, Discord, GitHub, GitLab oder einem eigenen OIDC-Anbieter wie Keycloak – einrichten, verknüpfen, Fehler verstehen.
order: 11.5
section: Administration
source: docs/security.md
---

<script>
	import DocShot from '$lib/components/docs/DocShot.svelte';
</script>

Neben E-Mail und Passwort können sich Personen auch über einen **externen Anbieter** anmelden (Single Sign-on). Atrium unterstützt:

| Anbieter | Typisch für |
|---|---|
| **Google** | Google-Workspace- und Gmail-Konten |
| **Microsoft** | Microsoft 365 / Entra ID (mit Tenant) und private Microsoft-Konten |
| **Discord** | Gemeinschaften, die ohnehin auf Discord organisiert sind |
| **GitHub** | Entwickler-Teams |
| **GitLab** | gitlab.com oder eine eigene GitLab-Instanz |
| **Eigene OIDC-Anbieter** | Keycloak, Authentik, Entra ID, Okta und jeder andere Dienst mit OpenID Connect – beliebig viele |

> **Hinweis:** Die Anmeldung über externe Anbieter ist Teil des Core ab der Version mit [PR #15](https://github.com/KalypzoSolutions/kalypzo-atrium/pull/15). Ältere Versionen zeigen den Reiter **Anmeldung** nicht.

## So funktioniert es

- **Keine Selbstregistrierung.** Konten legt weiterhin die Verwaltung an (siehe [Benutzer, Rollen und Rechte](/de/docs/users-roles)). Ein Anbieter-Login führt nur in ein **bestehendes** Konto.
- **Verknüpfen über die E-Mail-Adresse.** Beim ersten Login über einen Anbieter verknüpft Atrium das Konto automatisch, wenn der Anbieter **dieselbe E-Mail-Adresse als bestätigt** meldet. Unbekannte Adressen werden abgelehnt.
- **Zwei-Faktor bleibt Pflicht.** Hat ein Konto die Zwei-Faktor-Anmeldung aktiv, fragt Atrium den Code auch nach dem Anbieter-Login ab.
- **Passwort bleibt gültig.** Das Anbieter-Login ist ein zusätzlicher Weg; Passwort und QR-Code-Anmeldung funktionieren weiter.

## Voraussetzungen

- Das Recht **`core.auth.manage`** („Anmelde-Anbieter verwalten“). Es ist **privilegiert**: Ein falsch eingerichteter eigener OIDC-Anbieter könnte jede beliebige E-Mail-Adresse als bestätigt melden und so in fremde Konten führen. Vergeben können es deshalb nur Administrator*innen; die Rolle **Administrator** hat es automatisch. Wer das Recht nicht hat, sieht die Seite nur zur Ansicht.
- **`ORIGIN`** muss die öffentliche Adresse Ihrer Instanz sein (z. B. `https://atrium.example.org`), denn daraus entsteht die Rückruf-URL, die Sie beim Anbieter eintragen (siehe [Konfiguration](/de/docs/configuration)).
- Ein **App-Eintrag beim Anbieter** (OAuth-Client) mit Client-ID und Client-Secret.

## Einen Anbieter einrichten

1. Öffnen Sie **Administration → Einstellungen → Anmeldung**.
2. Kopieren Sie in der Karte des Anbieters die **Rückruf-URL** (Knopf neben dem Feld). Sie hat die Form `https://<Ihre-Domain>/api/auth/callback/<anbieter>`.
3. Legen Sie beim Anbieter einen OAuth-Client an und tragen Sie dort die Rückruf-URL ein (Tabelle unten).
4. Übernehmen Sie **Client-ID** und **Client-Secret** in die Karte. Bei Microsoft optional den **Tenant**, bei GitLab optional die eigene **GitLab-Instanz**.
5. Schalten Sie **Aktiv** ein und klicken Sie auf **Speichern**. Die Änderung gilt sofort, ein Neustart ist nicht nötig.

<DocShot name="33e-sso-enable" lang="de" />

Danach zeigt die Karte „Gespeichert. Leer lassen, um es zu behalten.“ unter dem Secret-Feld: Das Secret wird verschlüsselt gespeichert und nie wieder angezeigt. Zum Ändern tragen Sie ein neues ein; **Gespeichertes Secret entfernen** löscht es. Ändern Sie die Client-ID (bzw. Tenant oder GitLab-Instanz), verwirft Atrium das alte Secret – geben Sie es dann neu ein.

<DocShot name="33-sso-settings" lang="de" crop="900" />

### Wo Sie den OAuth-Client anlegen

| Anbieter | Wo | Rückruf-URL eintragen als |
|---|---|---|
| Google | Google Cloud Console → **APIs & Dienste → Anmeldedaten → OAuth-Client-ID** (Typ „Webanwendung“) | „Autorisierte Weiterleitungs-URI“ |
| Microsoft | Microsoft Entra Admin Center → **App-Registrierungen → Neue Registrierung** (Plattform „Web“), Secret unter **Zertifikate & Geheimnisse** | „Umleitungs-URI“ |
| Discord | Discord Developer Portal → **Applications → OAuth2** | „Redirects“ |
| GitHub | GitHub → **Settings → Developer settings → OAuth Apps** | „Authorization callback URL“ |
| GitLab | GitLab → **Einstellungen → Anwendungen** (bzw. Admin-Bereich), Scope `read_user` | „Redirect URI“ |

**Microsoft-Tenant:** Tragen Sie die Tenant-ID Ihrer Organisation ein, damit sich nur Konten aus Ihrem Verzeichnis anmelden können. `common` erlaubt alle Konten, `organizations` nur Geschäftskonten, `consumers` nur private Microsoft-Konten.

## Eigene OIDC-Anbieter

Für Keycloak, Authentik, Okta, Zitadel & Co. klicken Sie unter **Eigene OIDC-Anbieter** auf **Anbieter hinzufügen**:

| Feld | Inhalt |
|---|---|
| **Name** | erscheint auf dem Knopf der Anmeldeseite, z. B. „Keycloak“ |
| **Discovery-URL** | Adresse von `/.well-known/openid-configuration`, **nur https** |
| **Client-ID** | aus dem Client beim Anbieter |
| **Client-Secret** | leer lassen bei öffentlichen Clients (PKCE) |
| **Scopes** | vorbelegt mit `openid email profile`, durch Leerzeichen getrennt |
| **Icon** | Symbol auf dem Knopf der Anmeldeseite, frei wählbar aus der Icon-Bibliothek (Suche auch mit deutschen Begriffen); ohne Auswahl ein Schlüssel |
| **Knopf-Beschriftung** | eigener Text für den Knopf, z. B. „Mit Vereinskonto anmelden“; leer = „Weiter mit &lt;Name&gt;“ |
| **Gruppen-Claim** | woher die Gruppen für die [Rollen-Zuordnung](#rollen-vom-anbieter-übernehmen) kommen (siehe unten) |

Die **Vorschau** im Dialog zeigt den Knopf so, wie er auf der Anmeldeseite erscheint.

<DocShot name="33b-sso-oidc-dialog" lang="de" />

Nach dem Speichern zeigt die Zeile die Rückruf-URL (`…/api/auth/callback/oidc-<id>`), die Sie im Client beim Anbieter als Redirect-URI eintragen. Atrium ruft die Discovery-URL beim Speichern und beim Start ab (Zeitlimit 5 Sekunden). Ist sie nicht erreichbar, steht an der Zeile **Nicht erreichbar** und auf der Anmeldeseite erscheint kein Knopf – bis zum nächsten Speichern oder Neustart.

Der Anbieter muss die E-Mail-Adresse im ID-Token als bestätigt melden (`email_verified`). Bei Keycloak heißt das: Die E-Mail-Adresse der Person ist im Realm als verifiziert markiert.

## Rollen vom Anbieter übernehmen

Atrium kann Rollen automatisch vergeben – abhängig davon, in welcher **Gruppe**, welchem **Team** oder mit welcher **Discord-Serverrolle** eine Person beim Anbieter ist. Jede Anbieter-Karte (außer Google) und der Dialog eigener OIDC-Anbieter hat dafür den Bereich **Rollen vom Anbieter übernehmen**: Pro Zeile tragen Sie einen **Wert beim Anbieter** ein und wählen die **Rolle** in Atrium.

| Anbieter | Wert beim Anbieter | Zusätzlich nötig |
|---|---|---|
| **Discord** | ID einer Serverrolle, oder die **Server-ID** selbst für „jedes Mitglied des Servers“ | Feld **Discord-Server-ID** in der Karte |
| **GitHub** | Organisation (`meine-org`) oder Team (`meine-org/team-slug`) | Die Organisation muss der OAuth-App den Zugriff erlauben (Organisation → Settings → Third-party access) |
| **GitLab** | Gruppenpfad, z. B. `meine-gruppe/untergruppe` | – |
| **Microsoft** | Gruppen-Objekt-ID oder App-Rolle | In Entra unter **Tokenkonfiguration** den Gruppen-Claim aktivieren bzw. unter **App-Rollen** Rollen anlegen und zuweisen |
| **Eigener OIDC-Anbieter** | Wert aus dem **Gruppen-Claim**, z. B. `/vorstand` | Der Anbieter muss den Claim ins ID-Token oder in die Userinfo schreiben |
| Google | – | Nicht möglich (Gruppen gibt es nur über die Admin-API von Google Workspace) |

<DocShot name="33g-sso-discord-roles" lang="de" />

**Discord-IDs finden:** Schalten Sie in Discord unter **Einstellungen → Erweitert** den **Entwicklermodus** ein. Danach kopiert ein Rechtsklick auf den Server bzw. auf eine Rolle (Servereinstellungen → Rollen) die ID.

**Gruppen-Claim bei eigenen OIDC-Anbietern:** Leer bedeutet `groups`. Verschachtelte Claims schreiben Sie mit Punkt, z. B. `realm_access.roles` für Realm-Rollen in Keycloak. In Keycloak liefert ein Mapper vom Typ „Group Membership“ (Token Claim Name `groups`) die Gruppen als Pfade wie `/vorstand`.

<DocShot name="33f-sso-oidc-roles" lang="de" />

### So wird abgeglichen

- **Bei jeder Anmeldung** über den Anbieter (und beim Verbinden im Profil) fragt Atrium die aktuellen Gruppen bzw. Rollen ab. Passende Rollen werden vergeben, Rollen, die nicht mehr passen, werden entzogen. Groß-/Kleinschreibung spielt keine Rolle.
- **Manuell vergebene Rollen bleiben unberührt.** Hat jemand eine Rolle sowohl manuell als auch über den Anbieter, bleibt sie, auch wenn die Gruppe beim Anbieter wegfällt.
- **Anbieter nicht erreichbar?** Dann bleiben die bisherigen Rollen bestehen; die Anmeldung läuft trotzdem.
- **Zuordnung entfernt oder Anbieter deaktiviert:** Beim Speichern entfallen die darüber vergebenen Rollen sofort. Trennt eine Person ihr Konto im Profil vom Anbieter, entfallen dessen Rollen ebenfalls.
- **Keine Rechteausweitung:** Neu zuordnen kann eine Rolle nur, wer alle Rechte dieser Rolle selbst besitzt.
- **Zusätzliche Berechtigung beim Anbieter:** Sobald es Zuordnungen gibt, fragt Atrium beim Anbieter mehr Zugriff an (Discord `guilds.members.read`, GitHub `read:org`, GitLab `openid`). Personen bestätigen das beim nächsten Anmelden einmalig.

> **Hinweis:** Rollen vom Anbieter sowie Icon und Beschriftung des Knopfs gibt es ab der Core-Version mit [PR #20](https://github.com/KalypzoSolutions/kalypzo-atrium/pull/20).

## Anmelden

Jeder aktive Anbieter bekommt auf der Anmeldeseite einen Knopf **Weiter mit …** – bei eigenen OIDC-Anbietern mit dem gewählten Icon und ggf. der eigenen Beschriftung. Ein Klick leitet zum Anbieter; nach der Bestätigung dort landet die Person wieder in Atrium – bei aktiver Zwei-Faktor-Anmeldung zuerst beim Code-Schritt.

<DocShot name="33c-sso-login" lang="de" />

## Konten verbinden und trennen

Unter **Profil → Sicherheit → Verbundene Konten** verbindet jede Person ihr Konto selbst mit einem Anbieter – auch dann, wenn die E-Mail-Adresse beim Anbieter eine **andere** ist, denn sie ist ja bereits angemeldet. Dort lässt sich eine Verbindung auch wieder trennen.

<DocShot name="33d-sso-profile" lang="de" />

Den **letzten Anmeldeweg** kann niemand trennen: Wer kein Passwort hat, muss zuerst eines setzen oder einen weiteren Anbieter verbinden. Während „Als Person handeln“ aktiv ist, ist Verbinden und Trennen gesperrt.

## Meldungen auf der Anmeldeseite

| Meldung | Ursache | Lösung |
|---|---|---|
| Zu dieser E-Mail-Adresse gibt es kein Konto | Der Anbieter meldet eine Adresse, zu der es in Atrium kein Konto gibt | Konto in der Verwaltung anlegen oder mit der passenden Adresse anmelden |
| Der Anbieter hat die E-Mail-Adresse nicht bestätigt | Der Anbieter meldet die Adresse nicht als bestätigt | Mit Passwort anmelden und das Konto im Profil verbinden |
| Anmeldung über den Anbieter fehlgeschlagen | z. B. falsches Secret, Rückruf-URL beim Anbieter falsch eingetragen, Anbieter nicht erreichbar | Client-ID, Secret und Rückruf-URL prüfen; Details im Audit-Log |
| Wartungsmodus: Anmelden ist gerade nur für berechtigte Konten möglich | Der [Wartungsmodus](/de/docs/maintenance) ist an | Gilt für alle Anmeldewege gleich |

## Datenschutz und Protokoll

- Beim Anmelden leitet der Browser der Person zum Anbieter weiter – der Anbieter sieht also ihre IP-Adresse. Atrium erhält vom Anbieter E-Mail-Adresse, Name, Profilbild und eine Kennung. Nehmen Sie die genutzten Anbieter in Ihre Datenschutzerklärung auf; bei Anbietern außerhalb der EU prüfen Sie die Übermittlungsgrundlage.
- Das [Audit-Log](/de/docs/privacy) verzeichnet Anmeldungen mit dem genutzten Anbieter, fehlgeschlagene Versuche mit Fehlercode sowie das Verbinden und Trennen von Konten.

## Nächste Schritte

- [Benutzer, Rollen und Rechte](/de/docs/users-roles): Konten anlegen, das Recht `core.auth.manage` vergeben
- [Sicherheit](/de/docs/security): Zwei-Faktor-Anmeldung und Härtungs-Checkliste
- [Einstellungen](/de/docs/settings): die übrigen Reiter unter Administration → Einstellungen
