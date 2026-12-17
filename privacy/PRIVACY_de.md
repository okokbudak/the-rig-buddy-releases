# The Rig Buddy – Datenschutzerklärung

Version 1.0 · gültig ab 18. Dezember 2026 · [English](../PRIVACY.md) · [Türkçe](PRIVACY_tr.md)

The Rig Buddy wird von Orhan Kökbudak ("wir") entwickelt. Diese Erklärung beschreibt, was The Rig Buddy für Windows und die mobile App mit Daten tun. Der türkische Text ist das Original; dieser und die anderen sind Übersetzungen.

## Kurz gesagt

- Es gibt keine Konten, keine Analyse, keine Werbung und kein Tracking.
- **Wir erhalten von den Apps keine personenbezogenen Daten.** Nichts über Sie, Ihren Computer oder Ihre Spiele wird an uns gesendet.
- Ihre Daten bleiben auf Ihrem eigenen Computer und auf den Mobilgeräten, die Sie in Ihrem eigenen Netzwerk damit koppeln.
- Die Windows-App geht nur für zwei Dinge online: ihre Updates (von GitHub) und, während Sie im Spiel einen Internetradiosender hören, den Songtitel dieses Senders.

## Was auf Ihrem Computer bleibt

Die Windows-App speichert Folgendes in `%APPDATA%\The Rig Buddy` auf Ihrem PC:

- **Einstellungen:** die Spielordner, den Ordner für die Karten, die Sprache, das Design, den Start mit Windows, die gewählten Lenkradtasten.
- **Gekoppelte Geräte:** eine zufällige Kennung für jedes gekoppelte Mobilgerät und wann es gekoppelt und zuletzt gesehen wurde. Kein Gerätename, keine Telefonnummer, keine Hardwarekennung.
- **Lizenzannahme:** die Version des Lizenzvertrags, die Sie angenommen haben, und wann.
- **Protokoll:** was die App getan hat, mit Fehlern; es enthält die lokale Netzwerkadresse (etwa 192.168.1.20) eines Geräts, das um Kopplung gebeten hat.
- **Karten und Caches**, die aus Ihrem installierten Spiel erstellt wurden.

Um Ihre Daten auf dem Tablet zu zeigen, **liest** die App die Dateien Ihres Spiels und Ihre Spielstände (Name Ihres Profils, Firma, Geld, Lkw, Auflieger, Aufträge und Ähnliches). Sie verändert sie nie und sendet sie nirgendwohin außer an die Geräte, die Sie gekoppelt haben.

## Was auf Ihrem Mobilgerät bleibt

Die mobile App speichert die Adresse des PCs, ihre zufällige Gerätekennung, ihre Einstellungen (Sprache, Design, Einheiten, Routenwahl, Menüreihenfolge), die angenommene Lizenzversion und wann, und die Karten, die sie von Ihrem PC geladen hat. Die App selbst baut keine Verbindung ins Internet auf: Ihre Karten und Daten kommen von Ihrem PC. Sie verlangt nur die Netzwerkberechtigungen, die sie braucht, um Ihren PC im lokalen Netzwerk zu erreichen.

## Ihr lokales Netzwerk

Solange sie läuft, antwortet die Windows-App in Ihrem lokalen Netzwerk: auf den TCP-Ports 62840 und 62843 und auf dem UDP-Port 62846, über den sie einer suchenden mobilen App den Namen des PCs mitteilt. Ein neues Mobilgerät kann sie erst benutzen, nachdem Sie es in der Windows-App erlaubt haben. Die Daten zwischen Ihrem PC und Ihren gekoppelten Geräten laufen **nur in Ihrem lokalen Netzwerk und sind nicht verschlüsselt**; benutzen Sie The Rig Buddy deshalb nur in Netzwerken, denen Sie vertrauen, etwa Ihrem Heimnetz, und leiten Sie diese Ports nicht ins Internet weiter. Sie können jederzeit alle Kopplungen in der Windows-App entfernen.

## Was online geht und wer es sieht

- **Updates.** Die Windows-App fragt bei GitHub nach einer neuen Version und lädt sie von dort herunter. GitHub, Inc. sieht Ihre IP-Adresse und technische Angaben der Anfrage (etwa den User-Agent der App), gemäß der [GitHub-Datenschutzerklärung](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement). Dasselbe gilt, wenn Sie die Download-Seite öffnen.
- **Songtitel im Radio.** Wenn Sie im Spiel einen Internetradiosender hören, verbindet sich die Windows-App mit dem Stream dieses Senders, um den laufenden Song zu lesen. Der Sender (den Sie im Spiel gewählt haben) sieht Ihre IP-Adresse, nach seinen eigenen Regeln.

Wir sehen oder erhalten davon nichts.

## Rechtsgrundlage und Ihre Rechte

Da wir von den Apps keine personenbezogenen Daten erhalten, verarbeiten wir bei ihrer Nutzung keine personenbezogenen Daten von Ihnen als Verantwortlicher nach dem türkischen Datenschutzgesetz Nr. 6698 (KVKK) oder der Datenschutz-Grundverordnung (DSGVO); die oben genannten Daten werden auf Ihren eigenen Geräten unter Ihrer Kontrolle verarbeitet. GitHub und Radiosender verarbeiten die Daten, die sie sehen, als eigenständige Verantwortliche.

Wenn Sie uns kontaktieren (zum Beispiel über ein Issue auf der Download-Seite), sehen wir, was Sie dort schreiben, und Ihr GitHub-Konto, und verwenden es nur, um Ihnen zu antworten. Schreiben Sie keine personenbezogenen Daten in ein öffentliches Issue. Sie können uns fragen, was wir über Sie haben, die Berichtigung oder Löschung verlangen und sich bei Ihrer Datenschutzbehörde beschweren.

## Ihre Daten löschen

- **Windows:** deinstallieren Sie The Rig Buddy und löschen Sie dann den Ordner `%APPDATA%\The Rig Buddy`. In der App entfernt "Kopplungen vergessen" alle gekoppelten Geräte.
- **Mobil:** deinstallieren Sie die App oder löschen Sie ihren Speicher in den Android-Einstellungen.

## Kinder

The Rig Buddy ist ein Werkzeug für Lkw-Simulationsspiele und richtet sich nicht an Kinder. Es erhebt von niemandem Daten.

## Änderungen

Ändert sich diese Erklärung, ändern sich hier ihre Version und ihr Datum, und die Änderung wird auf der Download-Seite beschrieben.

## Kontakt

Über die Download-Seite: <https://github.com/okokbudak/the-rig-buddy-releases> (Issues).
