# neusued ChatGPT Ads

Das Plugin überträgt den Produktkatalog samt Varianten als Feed in ein freigeschaltetes OpenAI-Werbekonto, verwaltet Kampagnenentwürfe, misst Conversions mit Einwilligung und zeigt Berichte.

Version 2.1.1 · JTL-Shop ab 5.7.1

## Installation

1. Das Plugin über die JTL-Pluginverwaltung installieren und aktivieren. Beim Update von 1.3.x bleiben Einstellungen, Entwürfe, Messungsschalter und der SFTP-Zugang erhalten.
2. Ein freigeschaltetes OpenAI-Werbekonto mit Advertiser-API-Zugang bereithalten.
3. Den Reiter „Übersicht“ öffnen: Der Schnellstart führt durch die Einrichtung.

## Konfiguration

1. Konto verbinden: Im Schnellstart den Advertiser API Key einfügen; das Konto wird sofort geprüft.
2. Produkte prüfen: Im Reiter „Produkte“ Regeln festlegen (Kategorien, Hersteller, Mindestpreis, Lagerbestand, Varianten, Zielländer) und den Katalog prüfen. Jede Variante wird standardmäßig ein eigenes Produkt im Feed; alternativ nur die Hauptvariante je Produkt.
3. Feed verbinden: Im Reiter „Feed“ einen Feed wählen oder anlegen, den SFTP-Zugang mit dem im Shop erzeugten Schlüssel verbinden, den Fingerabdruck des Servers bestätigen und die erste Datei übertragen.
4. Automatik einschalten: Abstand festlegen; die Zeitplan-Einträge legt das Plugin selbst an. Voraussetzung ist ein laufender Cron des Shops.
5. Kampagnen: Im Reiter „Kampagnen“ einen Entwurf mit passender Gebotsstrategie (TKP für Impressionen, Ziel-CPC oder Autobid für Klicks, Ziel-CPA oder Autobid für Conversions) anlegen, pausiert übertragen und erst nach genehmigter Anzeigenprüfung ausdrücklich aktivieren.
6. Messung (optional): Im Reiter „Messung“ Pixel und Conversions API nur mit passender Kundeneinwilligung und geprüfter Datenschutzerklärung einschalten.

## Hinweise

- Installation und lokale Entwürfe schalten weder ein OpenAI-Werbekonto noch Anzeigen frei.
- Ob ein Werbekonto Produktfeeds für das gewünschte Zielland führen darf, entscheidet OpenAI.
- Ein produktiver Werbestart braucht freigeschalteten API-Zugang, geeignete Zielländer, Anzeigenprüfung und Ihre ausdrückliche Aktivierung.
- Unabhängige Entwicklung der neusued GmbH; keine Partnerschaft oder Freigabe durch OpenAI.

Support: https://help.neusued.de/support/
