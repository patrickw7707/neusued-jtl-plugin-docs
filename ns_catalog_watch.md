# Catalog Watch

Dauerhaft kostenlose Katalog-Qualitätsprüfung und Wawi-Sync-Kontrolle für JTL-Shop 5. Prüft Preise, Varkombis, GPSR-Pflichtangaben, PAngV-Grundpreise, GS1-GTINs, Bild-Alt-Texte, SEO-Daten und Lieferzeiten in einem rein lesenden Durchlauf.

Version 1.0.0 · JTL-Shop 5.7.1 bis 5.8.x

## Installation

1. Prüfen Sie, dass Ihr Shop JTL-Shop 5.7.1 bis 5.8.x mit PHP 8.3, 8.4 oder 8.5 sowie MariaDB 10.6+ oder MySQL 8.0+ nutzt.
2. Laden Sie das Paket `ns_catalog_watch` in der JTL-Shop-Pluginverwaltung hoch und installieren Sie **Catalog Watch**.
3. Das Plugin legt ausschließlich eigene Tabellen unter `xplugin_ns_cwatch_*` an. Auf alle JTL-Kerntabellen greift Catalog Watch zu 100 Prozent lesend (`SELECT`) zu.

## Konfiguration

1. Öffnen Sie im JTL-Backend **Plugins → Catalog Watch → Übersicht**. Auf Wunsch können Sie zusätzlich das Dashboard-Widget **Catalog Watch** auf Ihrer Backend-Startseite einblenden.
2. Wählen Sie oben die zu prüfende **Shop-Sprache** und **Kundengruppe** aus und klicken Sie auf **Katalog jetzt prüfen**.
3. Der Scanner durchläuft Ihren Katalog stapelweise im Browser und berechnet anschließend den **Katalog-Health-Score (0 bis 100)**.
4. Wechseln Sie in den Reiter **Befunde**, filtern Sie nach Schweregrad, Prüfregel oder Artikelnummer (`cArtNr`) und laden Sie die vollständige Liste bei Bedarf über **CSV exportieren** herunter.

## Vorher-Nachher-Vergleich beim JTL-Wawi-Abgleich

1. Klicken Sie vor einem größeren JTL-Wawi-Abgleich oder Ameise-Import im Reiter **Übersicht** oder **Sync-Vergleich** auf **Als Referenz-Snapshot speichern**.
2. Führen Sie Ihren Abgleich aus JTL-Wawi wie gewohnt durch.
3. Starten Sie danach einen neuen Prüflauf und öffnen Sie **Sync-Vergleich**. Sie sehen sofort Artikel mit Preisrutsch, Lagersturz auf 0, verlorener Sichtbarkeit, entfernten Produktbildern oder komplett aus dem Katalog verschwundene Artikel.

## Hinweise

- Alle acht Prüfregeln dienen der technischen Vollständigkeits- und Plausibilitätskontrolle Ihrer Artikeldaten und ersetzen keine Rechtsberatung (insbesondere zu GPSR und PAngV).
- Stammdatenkorrekturen nehmen Sie wie gewohnt in Ihrer führenden **JTL-Wawi** vor; zu jedem Befund zeigt Catalog Watch den passenden Reparaturweg an.
- Für automatische Hintergrundprüfungen nach jedem Wawi-Sync, Matrix-Läufe über alle Sprachen und Kundengruppen, 90 Tage Snapshot-Historie, 5 Ameise-Reparaturvorlagen und Sofort-Warnungen können Sie jederzeit die Erweiterung [Catalog Watch Pro](../ns_catalog_watch_pro/) ergänzen.

[Support kontaktieren](https://help.neusued.de/support/)
