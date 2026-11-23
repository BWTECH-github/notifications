# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/).

## [1.0.5] - 2026-11-23

### Behoben

- Benachrichtigungen ohne eigenes Ziel öffnen im Desktop-Client wieder die Weboberfläche.

## [1.0.4] - 2026-11-04

### Behoben

- Benachrichtigungen: Eine eingeblendete Meldung verdeckt die geöffnete Liste nicht mehr.

## [1.0.3] - 2026-10-29

### Behoben

- Benachrichtigungen: mehrzeilige Nachrichten (etwa Ankündigungen) behalten ihre Zeilenumbrüche.

## [1.0.2] - 2026-10-08

Stand der main-Linie (0.7.4 vom 26.09.2026) übernommen.

### Hinzugefügt

- `occ notifications:repairNotifications oldBaseUrl --old-base-url <URL>`
  schreibt nach dem Umzug einer Datenbank Verweis, Symbol und Aktions-Links
  der übernommenen Benachrichtigungen auf diese Instanz um. Die Altinstanz (10.x)
  hat sie mit ihrem Webroot gespeichert (`/owncloud/index.php/f/12`,
  `/owncloud/core/img/actions/shared.svg`, Annehmen/Ablehnen ausstehender
  Freigaben) und teils mit ihrem Host. Lag die Altinstanz unter einem
  Unterpfad oder auf einem anderen Host, führten diese Werte nach dem Umzug
  ins Leere, auch die Annehmen/Ablehnen-Knöpfe. Umgeschrieben wird
  nur, was unter dem alten Webroot oder auf dem alten Host liegt; Verweise
  dieser Instanz und fremder Hosts bleiben unberührt, ein zweiter Lauf ist
  ein No-op, Anfrage und Anker bleiben erhalten. Belegt in
  `tests/unit/LegacyLinkRewriterTest.php` und
  `HandlerTest::testRewriteLegacyLinks`.

## [1.0.1] - 2026-10-08

### Behoben

- Glocke: der Text einer Meldung steht vollständig da. Er wurde ab 240 Zeichen
  mit „…“ gekürzt; bei einer Meldung ohne Verweis war der Rest nirgends zu
  lesen.
- Persönliche Einstellungen › Benachrichtigungen: die Mail-Einstellung ist
  eine Optionsgruppe statt einer Auswahlliste. Eine Auswahl kann nicht
  umbrechen; „Nur benachrichtigen, wenn eine Aktion nötig ist“ wurde bei
  320–390 px unter dem Pfeil abgeschnitten.

## [1.0.0] - 2026-09-17

Erste Fassung für die Redesign-Oberfläche von owncloud.online 11.1.

Ausrollen: nur zusammen mit dem Redesign-Kern, der die Glocken-Sonderregeln
(CSS-Maske, Leertext-Skript, Umhängen der Glocke) nicht mehr enthält. Ein
älterer Redesign-Kern verschiebt und überzeichnet die neue Glocke; ein neuer
Kern mit App 0.7.x zeigt sie ohne Leertext und an falscher Stelle.

### Changed

- Glocke und Liste für die neue Kopfzeile neu gebaut: Glocke als eingebettete
  Grafik rechts in den Kopfleisten-Aktionen, Zähler mit der Anzahl, Überschrift,
  neueste Meldung zuerst, Zeitangabe je Meldung, Standardsymbol für Meldungen
  ohne eigenes. Die Glocken-Sonderregeln im Kern (CSS-Maske, Leertext-Skript,
  Umhängen der Glocke) sind damit entfallen.
- Benachrichtigungsmail im Mailrahmen der Instanz: eingebettetes Logo,
  Betreff, Nachricht mit Zeilenumbrüchen, Schaltfläche zum Öffnen.
- Mails in der Sprache des Empfängers; ohne eigene Sprache oder ohne
  Übersetzung dafür in `default_language`. Betreff und Nachricht folgen der
  Übersetzung der auslösenden App und tragen ein eigenes `lang`, wenn sie
  vom Rahmen abweichen.
- Browser-Benachrichtigungen nur für unsichtbare Tabs, mehrere neue Meldungen
  als eine Sammelmeldung. Ein unsichtbarer Tab fragt nur mit erteilter
  Erlaubnis ab, dann alle zwei Minuten.
- Neue Karte „Browser-Benachrichtigungen“ in den persönlichen Einstellungen:
  zeigt, ob der Browser Benachrichtigungen erlaubt, blockiert oder noch nicht
  gefragt hat, und fragt per Knopf nach. Die Glocke fragt nicht mehr von sich
  aus (Browser lehnen Anfragen ohne Nutzeraktion ab); ohne die Karte ließen
  sich Browser-Benachrichtigungen nicht mehr erlauben.
- Die offene Liste liegt über dem Upload-Panel.
- Einstellungskarte: Hinweis auf die E-Mail-Adresse nur, wenn keine
  eingetragen ist; er verweist auf das Profil.
- Übersetzungen: veraltete Einträge aus allen 37 Katalogen entfernt, die
  neuen Texte in 27 Sprachen übersetzt. In eu, ia, is, mk, sq und ug
  erscheinen die neuen Texte vorerst englisch. Knopfnamen setzen sich aus
  bereits übersetzten Texten zusammen („Ausblenden: <Betreff>“). In bg_BG,
  cs_CZ, el, he, hu_HU, is, it, mk, pl, pt_PT, th_TH und tr hieß „Dismiss“
  Ablehnen, Abbrechen oder Freigeben – direkt neben „Ablehnen“ einer Freigabe
  irreführend; jetzt Ausblenden bzw. Schließen.
- Deutsche Texte überarbeitet (geduzt in de, de_AT, de_CH; gesiezt in de_DE),
  de_AT neu.
- Auf schmalen Fenstern sind Glocke und „Ausblenden“ mindestens 44 × 44 px
  groß.
- Auf Fehler- und OAuth-Seiten (Gastvorlage) erscheint wie bisher keine
  Glocke.
- Voraussetzung owncloud.online 11.1.
- Zwölf ungenutzte Bilder entfernt.

### Fixed

- Die Liste ließ sich bei mehr als zwei Meldungen nicht rollen.
- Die Glocke hatte keinen sichtbaren Tastaturfokus.
- `aria-expanded` blieb nach dem ersten Öffnen dauerhaft auf „true“.
- „Ausblenden“ war nur beim Überfahren mit der Maus sichtbar, trug keinen
  Bezug zur Meldung, und danach fiel der Tastaturfokus auf die Seite. Jetzt
  immer sichtbar, mit Betreff im Namen; der Fokus wandert zur nächsten Meldung.
- Neue Meldungen und das Ausblenden werden Sprachausgaben angesagt.
- Scheiterte der Abruf, erschien alle 30 Sekunden ein Fehler-Hinweis. Jetzt
  steht in der Liste ein Hinweis mit „Erneut versuchen“, und der Abruf wartet
  bei wiederholten Fehlern länger (bis 5 Minuten).
- „Annehmen“/„Ablehnen“ meldete Erfolg, auch wenn die Freigabe scheiterte
  (OCS v1 antwortet dort mit HTTP 200).
- Ein kurzer Netzausfall beim Abruf lud die ganze Seite neu.
- Die Abfrage alle 30 Sekunden hielt Sitzungen trotz `session_keepalive=false`
  am Leben und lief auch in Hintergrund-Tabs.
- Die Browser-Benachrichtigung fragte ohne Nutzeraktion nach der Erlaubnis.
- Meldungen ohne Link verlinkten die Startseite.
- Lief beim Ausblenden gerade ein Abruf, kam die Meldung zurück und wurde
  als neu angesagt.
- Scheiterte das Laden der Einstellungskarte, endete jedes Speichern mit
  HTTP 405, und das Feld zeigte den nicht gespeicherten Wert.
- Gesperrte Benutzerkonten erhielten weiter Benachrichtigungsmails.
- Fehlermeldungen der Oberfläche waren nicht übersetzt.
- Feste Breiten schnitten lange Texte ab; auf schmalen Fenstern verschwanden
  die letzten Meldungen unter der Reiterleiste.

## [0.7.3] - 2026-08-13

### Changed

- README als Betriebsdokumentation neu geschrieben: Installation, Einstellungen,
  Kommandozeile und Fehlersuche; tote und fremde Verweise entfernt.

## [0.7.2] - 2026-08-13

### Changed

- Produktname, Beschreibung und übersetzte Zeichenketten nennen owncloud.online;
  Verweise auf Fehlerbereich, Repository und Dokumentation zeigen auf das eigene
  Repository. Screenshots aus fremden Repositories entfernt.

## [0.6.0] - 2023-07-10

### Changed

- Always return an int from Symfony Command execute method - Upstream #376


## [0.5.4] - 2021-06-30

### Fixed

- Provide get/list api link resource as absolute url - Upstream #342

## [0.5.3] - 2021-06-21

### Added

- Add command to repair notifications and properly handle mail sending … - Upstream #333
- Add Mail sender name - Upstream #338

## [0.5.2] - 2020-07-15

### Fixed

- Use language code to correctly translate mail body of notifications - Upstream #322

### Added

- Add `Hello` as translatable string to the mail templates - Upstream #320

### Changed

- Bump libraries

## [0.5.0] - 2019-04-25

### Added

- Added bell icon in black - Upstream #185

### Changed

- Drop php 5.6 - Upstream #267

### Fixes

- Only set icon in case an icon is available - Upstream #275

## [0.4.1]

### Added

- Notifications can now have an icon - Upstream #104
- Added occ command to send notification to a user or a group - Upstream #104

### Fixed

- Make sure buttons stays in place even with long messages - Upstream #114
- Don't escape link text title - Upstream #111
- Fix actions and escaping - Upstream #109
- Move OCS calls to app framework - consumes less resources - Upstream #98
- Don't use escaped message for browser notification - Upstream #100
