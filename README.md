# Dresden-Archiv

Hier gibt es das Installationsprogramm für die Windows-App Dresden-Archiv. Die App sammelt Scans, Pläne, PDFs und Word-Dateien in einem durchsuchbaren Archiv und hilft, daraus Texte mit Quellenangaben zu schreiben.

**[Neueste Version herunterladen](https://github.com/mayer-maximilian/dresden-archiv-download/releases/latest/download/Dresden-Archiv-Setup.exe)**

## Installieren

Nötig ist ein Computer mit Windows 10 oder 11 (64 Bit). Ein Administrator-Passwort braucht es nicht.

1. Die Datei `Dresden-Archiv-Setup.exe` über den Link oben herunterladen und öffnen.
2. Windows meldet wahrscheinlich, dass es die App nicht kennt, weil sie nicht signiert ist. Dann auf „Weitere Informationen“ klicken und danach auf „Trotzdem ausführen“.
3. Dem Installationsprogramm folgen. Danach liegt „Dresden-Archiv“ auf dem Desktop und im Startmenü.

Beim ersten Start führt die App durch die Einrichtung.

**Fehlt „Trotzdem ausführen“?** Dann blockiert vermutlich die „Intelligente App-Steuerung“ von Windows 11 (Smart App Control) die App. Bitte in diesem Fall nichts umstellen, sondern bei der Person nachfragen, von der Sie den Link haben.

## Aktualisieren

Die App sucht beim Start selbst nach neuen Versionen und zeigt oben einen Hinweis an. Ein Klick auf „Ansehen und installieren“ und dann auf „Jetzt installieren“ genügt. Die App schließt sich dabei und startet von selbst wieder. Das Archiv bleibt erhalten.

Was die Versionen bringen, steht in der App unter „Einstellungen“ bei „Über die App“, bei den [Versionen](https://github.com/mayer-maximilian/dresden-archiv-download/releases) und für die Zeit bis Version 1.0.111 [hier](FRUEHER.md).

Laufen gerade Aufgaben, müssen sie vorher unter „Aufgaben“ angehalten werden.

## Wo die Daten liegen

- Eingelesene Ordner bleiben, wo sie sind. Die App liest sie nur und verändert nichts.
- Das Archiv mit allen Texten liegt im Ordner `Dresden-Archiv` im eigenen Benutzerordner. Die App sichert es jeden Tag. Eine zweite Sicherung auf einer anderen Festplatte lässt sich in den Einstellungen wählen.
- Für die Texterkennung, die Suche nach dem Sinn und das Schreiben schickt die App die nötigen Seiten und Texte an Google, Mistral oder Anthropic. Dafür sind eigene Zugangsschlüssel nötig, und es entstehen Kosten. Die Monatsgrenze dafür legen Sie selbst fest.

## Deinstallieren

In den Windows-Einstellungen unter „Apps“ das Dresden-Archiv entfernen. Der Ordner `Dresden-Archiv` mit den Texten und Sicherungen bleibt dabei liegen.
