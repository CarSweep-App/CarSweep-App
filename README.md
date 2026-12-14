# CarSweep

Impressum, Datenschutzerklärung und Support-Kontakt zur App CarSweep (iOS und Android).

https://carsweep.app/

Die Domain liegt bei Cloudflare (Registrar und DNS): CNAME `@` und `www` →
`carsweep-app.github.io`, beide „DNS only“ – mit Proxy stellt GitHub kein Zertifikat aus.
Die alte Adresse https://carsweep-app.github.io/CarSweep-App/ leitet hierher weiter.

## Indexierung

`index.html` setzt `noindex, nofollow`, zusätzlich schließt `robots.txt` alle Crawler inkl.
gängiger KI-Bots aus. Beides gilt nur für die GitHub-Pages-Domain, nicht für die Dateiansicht
im Repository selbst.

## Nutzungsbedingungen (`eula/`)

`/eula/` enthält die Nutzungsbedingungen der Android-App auf Deutsch (maßgeblich) und Englisch, dazu
Widerrufsbelehrung und Muster-Widerrufsformular im Wortlaut von Anlage 1 und 2 zu Art. 246a EGBGB.
Für das iPhone gilt Apples Standard-EULA. Diese Adresse gehört in die Play Console (App-Inhalte).
Ändert sich der Text: Stand-Datum anpassen, die englische Fassung mitziehen.

## Anleitungen (`guides/`)

Englische Schritt-für-Schritt-Anleitungen mit Screenshots, verlinkt von der Startseite:
`/guides/` (Übersicht), `/guides/expert-mode/`, `/guides/eq-designer/`, `/guides/troubleshooting/`
(Fehlerbilder, z. B. stummes Radio → „Report playback to the stereo“). Bilder in `guides/img/`.

## Aussehen: ein Stylesheet, eine Kopfleiste

Alle Seiten – Startseite (Impressum, Datenschutz, Support) und Anleitungen – nutzen `site.css`
(nur Systemschriften, keine Anfragen an Dritte) und **dieselbe Kopf- und Fußleiste**:
CarSweep · Guides · Expert mode · EQ Designer · Troubleshooting · Support · Imprint, die aktuelle Seite mit
`aria-current="page"`. Auf dem Handy entfallen die beiden einzelnen Anleitungen (Klasse `wide`),
sie sind über „Guides" einen Tipp entfernt. Kommt eine Seite dazu oder ändert sich ein Eintrag:
in allen Seiten gleich ändern. Das Impressum muss von jeder Seite aus erreichbar bleiben.

**Markierungen:** Jede Zahl auf einem Screenshot ist ein `<span class="pin" style="--x:…;--y:…">`
– Position in Prozent der Bildbreite bzw. -höhe, der Mittelpunkt des Kreises. Die Liste daneben
nennt dieselbe Nummer. Wer ein Bild austauscht, muss die Prozentwerte neu setzen.

**Screenshots neu machen:** Simulator iPhone 17 Pro (Referenzgerät der App), Debug-Build mit
Pro freigeschaltet, `xcrun simctl status_bar … override --time 9:41`, App gestartet mit
`-AppleLanguages "(en)" -ScreenshotInput "UMIK-1" -ScreenshotOutput "Tesla Model 3"` (sonst
steht in der Herkunftszeile „Simulator"). EQ-Designer-Schirme über `-DraftScreen hub|setup|prep|
boost|review|uncertain|result`. Aufnahme mit `xcrun simctl io … screenshot`, dann auf den
gezeigten Ausschnitt zuschneiden und auf 630 px Breite verkleinern (JPEG, Qualität ~84).
Im Experten-Bild „System info" und in den Einstellungen sind „Speaker"/„iPhone mic" durch
„Tesla Model 3"/„UMIK-1" ersetzt – der Simulator meldet nur seine eigenen Geräte.

Wie die übrige Seite stehen die Anleitungen auf `noindex`.
