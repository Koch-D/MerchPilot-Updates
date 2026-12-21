# MerchPilot für Firefox

Dieses Repository dient der Verteilung von Updates für das Firefox-Add-on MerchPilot. Es enthält keine Produktpakete, Kontodaten oder Diagnoseberichte. Bitte solche Dateien hier auch nicht in Issues hochladen.

## Installation und Updates

Für die Erstinstallation wird eine von Mozilla signierte XPI-Datei benötigt. In Firefox unter „Add-ons und Themes“ über das Zahnrad „Add-on aus Datei installieren“ auswählen und die signierte Datei öffnen. Automatische Updates in Firefox aktiviert lassen.

Firefox liest die [Update-Liste](https://raw.githubusercontent.com/Koch-D/MerchPilot-Updates/main/updates.json) über HTTPS. Eine leere Liste bedeutet, dass hier aktuell keine Version angeboten wird. Freigegebene Einträge enthalten die Version, den Downloadlink und eine SHA-256-Prüfsumme der signierten XPI-Datei. Der separate Linux-Helfer wird durch Firefox-Updates nicht verändert.

## Datenschutz

Beim Abruf der Update-Liste und von Versionsdateien erhält GitHub die üblichen Verbindungsdaten. Der Updatekanal ist von der optionalen Übertragung von Produktpaketen und Berichten getrennt. Die Erweiterung veröffentlicht keine Produkte automatisch.
