# Hinweise für Claude

## Abgelöst durch peBs Medikamente (Dezember 2026)

- Seit peBs Medikamente 1.1.0 (Repo peBs-ha-medikamenten-verwaltung-einnahmeplan, Ordner
  `custom_components/pebs_medikamente/dexcom/`) ist die Dexcom-Verwaltung ein Teil davon – mit denselben Daten
  (`<config>/dexcom/`), Sensor-IDs, Karte `custom:dexcom-karte` und Diensten als `pebs_medikamente.dexcom_*`.
- Dieses Repo wird nicht weiterentwickelt: Änderungen und Fehlerbehebungen nur noch in peBs Medikamente. Der Stand hier
  (1.10.1) ist dort die Vorlage für `dexcom/logik.py`, `mail.py`, `speicher.py` und `kern.py`.
- Umzug einer bestehenden Installation: README von peBs Medikamente, Abschnitt „Umzug von peBs Dexcom Sensorbestand“.

## Versionsnummern und Releases

- Umbenannt am 28.12.2026: Das Repo hieß bis dahin `peBs-dexcom_auto_inventory_management_via_mailaccount`. GitHub leitet alte Adressen weiter; der Marketplace
  behält in Home Assistant Ordner, Domain und Karten-Adresse unverändert – dort heißt also nichts neu.
- Jede Änderung an `custom_components/` bekommt eine neue Versionsnummer `x.y.z`: Fehlerbehebung → z, neue Funktion → y, große Umstellung → x.
- Die Nummer steht an diesen Stellen und muss überall gleich sein:
  - `custom_components/dexcom_bestand/manifest.json` („version“)
  - `custom_components/dexcom_bestand/const.py` (`VERSION`)
  - `custom_components/dexcom_bestand/frontend/dexcom-karte.js` (`DXK_VERSION`)
- Nach dem Push auf `main` legt die Action „Release“ (`.github/workflows/release.yml`) Tag und GitHub-Release mit dieser Nummer an (ohne „v“, z. B. `1.4.0`). Die Commit-Texte seit dem letzten Release werden zu den Release-Notes, die Home Assistant im Update-Dialog zeigt – deshalb als Betreff „x.y.z: Was ist neu“ und darunter kurz auf Deutsch, was sich ändert.
- Ohne neue Nummer gibt es kein Release, und der Marketplace in Home Assistant bietet kein Update an; die Action schlägt dann fehl. Tags und Releases nicht von Hand anlegen oder verschieben.
- In Home Assistant installieren: warten, bis GitHub das Release in der Liste zeigt (`gh api repos/bryce2071/peBs-ha-dexcom-lieferungen-mailauswertung/releases --jq '.[0].tag_name'` ergibt `x.y.z`; das dauert manchmal einige Minuten, vorher sieht es der Marketplace nicht), dann im Marketplace `update_information` und `download` für dieses Repo, danach Home Assistant neu starten.

## Mails über den peBs Assistenten

- Quelle `assistent` (`const.MAIL_ASSISTENT`): Der peBs Assistent (Repo peBs-ha-assistent, ab 1.20.0) liest das Postfach
  und ruft für passende Mails `dexcom_bestand.mails_uebernehmen` auf (`{"mails": [{uid, datum, von, betreff, text,
  id}]}` → `{"ok", "mails": {uid: {typ, text}}, "neu"}`; `typ` „andere“ = nicht erkannt). Der Text kommt in der Textart
  „einfach“ (Assistent: `mail_logik.text_einfach`, eine Kopie von `mail._text_aus` hier) – ändert sich `_text_aus`,
  dort mitziehen, sonst erkennt die Logik Mails über den Assistenten anders. `_mail_erkennen` nimmt zur Sicherheit
  „[Link: domain]“ (Textart des Assistenten) heraus.
- „Jetzt prüfen“ ruft `pebs_assistent.mails_abrufen` (ohne `_mail_sperre`, sonst warten beide aufeinander), „Alle neu
  einlesen“ und eine geänderte `ERKENNUNG` `pebs_assistent.postfach_lesen` mit `mail.GMAIL_SUCHE`, `IMAP_ABSENDER` und
  `gmail_ab`. Ändern sich diese Dienste, ihre Felder oder Antworten, im Assistenten (`mails.py`, `const.MAIL_ZIELE`,
  `mail_logik.dexcom_passt`) mitziehen – und umgekehrt.

## Veröffentlichung: Lizenz, Haftungsausschluss, keine echten Daten

Das Repo ist öffentlich. Seit 6.12.2026 gilt (so für alle peBs-Repos festgelegt):

- Lizenz MIT (Datei `LICENSE`). Die README endet mit dem Abschnitt „Haftungsausschluss“ (privates Hobbyprojekt,
  kostenlos und ohne Gewähr, Nutzung auf eigene Gefahr, darunter eine englische Zeile) – beim Überarbeiten der
  README stehen lassen.
- Tests, Beispiele und Kommentare nur mit erfundenen Namen und Orten (z. B. „Musterstadt“): keine echten Namen,
  Adressen, Koordinaten, Kennzeichen, Vertrags- oder Versichertennummern, Zugangsdaten oder Messwerte.
