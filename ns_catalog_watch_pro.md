# Catalog Watch Pro

Pro-Erweiterung zu [Catalog Watch](ns_catalog_watch.md): überwacht JTL-Wawi-Abgleiche automatisch im Hintergrund über alle aktiven Sprachen und Kundengruppen, bewahrt bis zu 90 Tage Snapshot-Historie auf, exportiert fünf spaltengenaue CSV-Reparaturvorlagen für JTL-Wawi Ameise und warnt sofort per E-Mail oder HTTPS-Webhook.

Version 1.0.0 · JTL-Shop 5.7.1 bis 5.8.x · Voraussetzung: Catalog Watch (`ns_catalog_watch`) ab 1.0.0

## Installation

1. Stellen Sie sicher, dass das kostenlose Basis-Plugin **Catalog Watch** (`ns_catalog_watch`) ab Version 1.0.0 in Ihrem JTL-Shop installiert und aktiviert ist.
2. Laden Sie `ns_catalog_watch_pro` in der JTL-Shop-Pluginverwaltung hoch und installieren Sie **Catalog Watch Pro**. Der Integrations-Check prüft beim Installieren automatisch das Vorhandensein des Basis-Plugins.
3. Prüfen Sie unter **System → Aufgabenplaner (Cron)**, dass Ihr JTL-Shop-Cron regelmäßig angestoßen wird. Der Hintergrund-Jobtyp `ns_cwatch_monitor` wird automatisch registriert.

## Konfiguration

1. Öffnen Sie **Plugins → Catalog Watch → Pro und Automatik** (oder den Status-Reiter direkt unter **Catalog Watch Pro**).
2. Aktivieren Sie die **Automatische Prüfung nach Wawi-Abgleich** und legen Sie die gewünschte **Ruhezeit in Sekunden** (Standard: 180 Sekunden) fest. Das Plugin sammelt eingehende Artikel-, QuickSync- und Lösch-Ereignisse aus `dbeS` und startet den Prüflauf erst, wenn der Abgleichstoß zur Ruhe gekommen ist.
3. Wählen Sie die gewünschte **Snapshot-Aufbewahrung** (bis 90 Tage) für die Multi-Kontext-Matrix über alle aktiven Shop-Sprachen und Kundengruppen.
4. Hinterlegen Sie optional eine Empfänger-E-Mail-Adresse für den JTL-Mailer und/oder eine HTTPS-Webhook-URL (Port 443, mit DNS-IP-Pinning gegen SSRF), stellen Sie die Warnschwelle für Preisrutsche (z. B. 30 Prozent) sowie das Cooldown-Intervall ein und senden Sie über **Test-Warnung senden** eine Probe.

## JTL-Ameise-Reparaturvorlagen nutzen

1. Öffnen Sie im Reiter **Pro und Automatik** den Bereich **JTL-Ameise-Reparaturvorlagen**.
2. Laden Sie je nach Befundart per Klick die vorbereitete CSV-Datei herunter: **Grundpreis/VPE**, **GPSR-Pflichtattribute**, **GTIN/EAN und HAN**, **SEO Meta-Description** oder **Bild-Alt-Texte** (`img_alt_1..n`).
3. Ergänzen Sie die fehlenden Werte in Ihrer Tabellenkalkulation und importieren Sie die Datei direkt über **JTL-Wawi Ameise** in Ihre führenden Artikelstammdaten.

## Hinweise

- Auch Catalog Watch Pro greift auf alle JTL-Kerntabellen ausschließlich lesend zu; alle Einstellungen, Ereignisse und Snapshots liegen in den gemeinsamen `xplugin_ns_cwatch_*`-Tabellen.
- Läuft eine 14-tägige Testlizenz ohne anschließenden Kauf aus, deaktiviert JTL-Shop ausschließlich die Pro-Automatik – Ihr kostenloses Basis-Plugin **Catalog Watch** arbeitet ohne Datenverlust weiter.
- Für HTTPS-Webhooks werden ausschließlich öffentliche Zieladressen auf Port 443 akzeptiert; interne und private IP-Bereiche werden zum Schutz vor SSRF abgewiesen.

[Support kontaktieren](https://help.neusued.de/support/)
