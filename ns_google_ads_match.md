# neusued Google Ads Kundenabgleich

Das Plugin überträgt einwilligungsberechtigte Käuferdaten als Hashes an eine Google Ads Customer-Match-Zielgruppe.

Version 1.8.0 · JTL-Shop ab 5.3.0

## Installation

1. Das Plugin über die JTL-Pluginverwaltung installieren und aktivieren.
2. In einem Google-Cloud-Projekt die Data Manager API aktivieren und Service-Account oder OAuth-Zugang vorbereiten. Beim Service-Account bekommt das Dienstkonto im Projekt die Rolle „Service Usage-Nutzer“.
3. Die verwendete Identität in Google Ads berechtigen und eine Customer-Match-Zielgruppe mit Zielgruppen-ID anlegen.

Wichtig bei jedem Update: JTL-Shop setzt bei einem Plugin-Update den Consent-Eintrag des Plugins auf den Auslieferungszustand zurück (eigene Textänderungen im Consent-Manager gehen verloren) und erhöht die Consent-Version des Shops. Je nach Template werden danach alle Besucher:innen erneut nach ihrer Einwilligung gefragt.

## Konfiguration

1. Im Plugin unter „Einstellungen“ Google-Ads-Konto-ID, gegebenenfalls MCC-ID, Zielgruppen-ID und Einwilligungs-Regel eintragen; Nutzungsbedingungen bestätigen.
2. Unter „Verbindung“ die Zugangsdaten hinterlegen und „Verbindung testen“ ausführen. Der Test nutzt validateOnly und speichert keine Zielgruppenmitglieder.
3. Erst nach erfolgreichem Test „Synchronisierung aktiv“ einschalten. Den automatisch angelegten Cronjob ns_gads_sync und den Status-Reiter prüfen.
4. Die Einstellung „Aufbewahrung übertragener Einträge (Tage)“ auf die Mitgliedschaftsdauer Ihrer Liste in Google Ads abstimmen (siehe „Aufbewahrung“).

## Übertragung und Status

- **Sofortübertragung:** Eine erfasste Bestellung aus dem Checkout geht direkt nach dem Bestellabschluss an Google, erst nachdem die Bestellbestätigung an den Browser ausgeliefert ist; der Checkout wartet nie auf Google. Die Einstellung „Sofortübertragung nach Bestellabschluss“ steht standardmäßig auf „Ja“ und braucht PHP-FPM. Ob sie auf Ihrem Server greift, zeigt der Reiter „Status“. Schlägt sie fehl, pausiert sie zehn Minuten und der Cronjob übernimmt.
- **Cronjob:** Der Cronjob ns_gads_sync (stündlich, wird bei der Installation automatisch angelegt) überträgt alles Übrige: Wiederholungen nach Fehlern, Entfernungen bei Widerruf oder Löschung, die Backfills und Bestellungen aus der Wawi. Der Reiter „Status“ zeigt, wann er zuletzt lief.
- **Letzte Bestellungen:** Im Reiter „Status“ zeigt diese Karte für die letzten 20 Bestellungen, ob sie eingereiht wurden und, wenn nicht, warum. Gespeichert werden nur Zeitpunkt, Herkunft und Ergebnis, keine Bestell- oder Kundendaten.
- **Verarbeitung bei Google:** Der Reiter „Status“ listet die letzten Übertragungen. „Status bei Google abrufen“ zeigt je Übertragung Zustand, Datensätze, Kennungen, Trefferquote und Ablehnungsgründe. Google stellt den Status frühestens etwa 30 Minuten nach der Übertragung bereit; für Testmodus-Anfragen gibt es keinen.
- **Testmodus (validateOnly):** Neue Mitglieder werden von Google nur geprüft, nicht gespeichert. Geprüfte Einträge stehen unter „Geprüft (Testmodus)“ und werden übertragen, sobald der Testmodus aus ist. Entfernungen (Widerruf, Löschung) werden auch im Testmodus ausgeführt.
- Bei ausgeschalteter „Synchronisierung aktiv“ werden neue Mitglieder nicht erfasst. Bereits geplante Entfernungen gehen trotzdem an Google. Eine Ablehnung im Checkout plant auch bei ausgeschalteter Synchronisierung eine Entfernung oder einen Sperrvermerk.

## Einwilligung

- Standard ist die ausdrückliche JTL-Consent-Manager-Einwilligung „Google Ads Kundenabgleich“. Newsletter-Einwilligung allein deckt eine Google-Datenweitergabe nicht automatisch ab.
- Wer den Dienst „Google Ads Kundenabgleich“ ausdrücklich ablehnt, wird in keiner Einwilligungs-Regel übertragen, soweit das Plugin die Ablehnung kennt. Ein Besuch ohne Entscheidung (neues Gerät, Banner noch offen) ändert nichts.
- Mitglieder auf Newsletter-Basis meldet das Plugin ohne Einwilligungssignal. Google verarbeitet solche Datensätze für Personen im EWR nicht; dort füllt praktisch nur eine ausdrückliche Einwilligung (Google-Einwilligung, Cookie-Protokoll oder Ihre Bestätigung) die Liste.
- **Gespeicherte Entscheidungen:** JTL-Shop führt die Einwilligung je Besuch, der Browser merkt sie sich dauerhaft. Das NOVA-Template meldet die gespeicherte Entscheidung bei jedem neuen Besuch an den Shop. Auf anderen Templates holt das Plugin diese Meldung mit einem kleinen Skript auf den Shop-Seiten nach, das denselben Weg nimmt wie der Consent-Banner. Es läuft nur, solange der Shop die Entscheidung noch nicht kennt und den Dienst über den JTL-Consent-Manager abfragt, und meldet nur Entscheidungen der aktuellen Consent-Version. Auf NOVA und davon abgeleiteten Templates wird es nicht eingebunden.
- Besucher:innen, die den Banner vor der Installation des Plugins beantwortet haben, kennen den Dienst noch nicht und gelten für die Einwilligungs-Regeln als „nicht entschieden“. Ein „Alle akzeptieren“ aus dieser Zeit umfasste den Dienst nicht, kann aber bei der Übertragung der Käufer:innen der letzten Tage als „alle Cookies akzeptiert“ zählen. Das deckt die erste Bestätigung ab.
- Wer auf der Abmeldeliste des Newsletters steht, wird ausgeschlossen, auch bei einer Bestellung mit ausdrücklicher Einwilligung, unabhängig von der Einstellung „E-Mail übertragen“. Das Plugin vergleicht die Adresse so, wie sie in der Abmeldeliste gespeichert ist, nicht in der Gmail-Schreibweise.

## Bestehende Kund:innen: Backfill

Im Reiter „Backfill“ gibt es zwei einmalige Wege, die Liste zu füllen. Customer-Match-Listen sind erst ab 100 Mitgliedern für Kampagnen nutzbar.

- **Klassischer Backfill:** reiht Kund:innen gemäß Einwilligungs-Regel ein (optional ab einem Stichtag). Unter der empfohlenen Consent-Regel übernimmt ein Backfill keine alten Kundendaten ohne nachweisbare Einwilligung. Mit der Standard-Regel „Nur Google-Datenfreigabe-Consent“ (der empfohlenen) reiht der klassische Backfill niemanden ein, weil dabei keine Session vorliegt: Aus dem Altbestand wird keine Einwilligung rückwirkend angenommen.
- **Käufer:innen der letzten Tage übertragen** (ab 1.8.0): die Karte über dem klassischen Backfill, siehe nächster Abschnitt.

## Käufer:innen der letzten Tage übertragen

Die Karte überträgt einmalig Käufer:innen der letzten 1 bis 365 Tage (Vorschlag 90), damit die Liste nicht erst über Wochen aus neuen Bestellungen wächst.

1. **Vorschau berechnen:** Die Vorschau verändert nichts. Sie zeigt, wie viele Käufer:innen es im Zeitraum gibt, wie viele davon laut Cookie-Protokoll Ihres Shops alle Cookies akzeptiert haben, wie viele abgelehnt haben und wie viele keine protokollierte Entscheidung haben. Die Zahlen sind Obergrenzen: Abgemeldete, gesperrte Personen (Widerruf oder Entfernung) und bereits eingereihte oder übertragene sortiert erst der Lauf aus und nennt sie in seinem Ergebnis. Starten lässt sich nur für den Zeitraum der Vorschau und innerhalb von 30 Minuten danach.
2. **Standard:** Es werden nur Käufer:innen übertragen, die laut Cookie-Protokoll alle Cookies akzeptiert haben (JTL-Shop 5.4 oder neuer). Der Schalter „Auch Kund:innen ohne protokollierte Cookie-Entscheidung übertragen“ nimmt die übrigen dazu. In dieser Gruppe können auch Personen sein, die das Cookie-Banner abgelehnt haben, ohne angemeldet zu sein (zum Beispiel bei Gastbestellungen vor 1.8.0); das Plugin kann das nicht erkennen.
3. **Zwei Bestätigungen:** Die erste ist immer nötig (Sie sind berechtigt, die Daten zu übertragen, und „Alle akzeptieren“ in Ihrem Banner umfasst diese Weitergabe), die zweite zusätzlich beim Schalter (Ihnen liegt auch für Kund:innen ohne protokollierte Entscheidung eine wirksame Einwilligung in die Weitergabe an Google Ads vor; das Plugin kann das nicht prüfen, und diese Kund:innen werden Google als „Einwilligung erteilt“ gemeldet). Die Kästchen sind nie vorab angekreuzt, und der Server prüft die Bestätigungen noch einmal. Den genauen Wortlaut zeigt die Karte im Backend. Die Texte sind die Formulierung des Plugins und keine Rechtsberatung: Die Verantwortung liegt bei Ihnen. Lassen Sie die Rechtsgrundlage für Ihren Shop prüfen.
4. **Lauf:** Der erste Abschnitt läuft direkt nach dem Klick, der Rest im Hintergrund über die Cronjobs. Läuft in Ihrem Shop kein Cronjob, setzen Sie den Lauf mit „Weiter verarbeiten“ von Hand fort. „Stoppen“ beendet ihn; was schon eingereiht ist, bleibt in der Warteschlange und geht wie alles andere raus. Eingereihte Einträge warten, solange „Synchronisierung aktiv“ aus ist, und werden im Testmodus nur von Google geprüft.
5. **Laufprotokoll:** Zu jedem Lauf merkt sich das Plugin, wer ihn wann bestätigt hat (Login-Name im Backend), Zeitraum, Schalter, Version der Bestätigungstexte sowie Vorschau- und Ergebniszahlen. Die letzten zehn Läufe bleiben erhalten. Kundendaten stehen nicht darin.

**Die Einwilligungs-Regel gilt hier nicht.** Die Einstellung „Einwilligungs-Regel (wer wird übertragen)“ gilt für die automatische Übertragung nach einer Bestellung und für den klassischen Backfill. Die Übertragung der Käufer:innen der letzten Tage folgt ihr nicht: Dort entscheiden das Cookie-Protokoll und die Bestätigungen in der Karte. Stellen Sie die Regel deshalb nicht in der Annahme um, sie steuere diese Übertragung.

**Was als „alle Cookies akzeptiert“ zählt:** ein echter Klick auf „Alle akzeptieren“ (im Protokoll steht dann für jeden Dienst, den Ihr Shop zurzeit anbietet, eine Zustimmung) oder die Zustimmung zum Dienst „Google Ads Kundenabgleich“ selbst. Das Merkmal „alles akzeptiert“ des Shops allein genügt nicht: Der Shop setzt es auch, wenn jemand nur einen einzelnen Dienst einschaltet. Ohne Eintrag zum Dienst des Plugins zählt ein Besuch nur dann als Zustimmung, wenn er für jeden anderen Dienst, den Ihr Shop zurzeit anbietet, eine Zustimmung enthält. Wer nur einen Teil davon einschaltet und nichts ablehnt, zählt als „ohne protokollierte Cookie-Entscheidung“. Als abgelehnt zählt ein Besuch, in dem der Dienst „Google Ads Kundenabgleich“ abgelehnt wurde; gibt es zu diesem Dienst keinen Eintrag, auch ein Besuch, in dem ein anderer angebotener Dienst abgelehnt wurde oder der Shop „nicht alles akzeptiert“ vermerkt hat. Es entscheidet der letzte Besuch; war der unklar, zählt eine frühere Ablehnung weiter, eine frühere Zustimmung nicht.

**Wer eine protokollierte Entscheidung hat:** Das Cookie-Protokoll des Shops ordnet eine Entscheidung nur einer Person zu, die dabei angemeldet war. Ein Gast bekommt seinen Kundendatensatz erst mit der Bestellung; seine eigene Entscheidung lässt sich nicht zuordnen. Eine Person wird an der E-Mail-Adresse über alle ihre Kundendatensätze hinweg erkannt (Schreibweisen bei Gmail und googlemail.com eingeschlossen). Lehnt das Konto ab, ist auch eine Gastbestellung mit derselben Adresse ausgeschlossen; hat es zugestimmt, gilt die Gastbestellung als akzeptiert, solange „E-Mail übertragen“ an ist. Nicht übertragen werden Personen, deren Ablehnung das Plugin kennt (aus dem Cookie-Protokoll oder als Sperrvermerk), Newsletter-Abgemeldete und wer schon in der Warteschlange oder bei Google steht.

**Meldung an Google:** Beide Gruppen gehen als „Einwilligung erteilt“ an Google. Bei der zweiten Gruppe (ohne protokollierte Entscheidung) beruht das allein auf Ihrer Bestätigung.

## Sperrvermerk

Das Plugin merkt sich, wer abgelehnt hat oder aus der Zielgruppe entfernt wurde.

- **Was er enthält:** die gehashten Kennungen der Person (E-Mail, Telefon, Name) und im Klartext die Kunden-ID (die interne Nummer des Kundendatensatzes im Shop, nicht die Kundennummer) sowie Postleitzahl und Land (diese nur bei „Name + Adresse übertragen“). Keine E-Mail-Adresse, kein Name und keine Telefonnummer im Klartext und kein Bestellbezug. Der Reiter „Status“ zeigt die Zahl der Vermerke.
- **Wann er entsteht:** bei einer Ablehnung im Checkout (auch als Gast und bei ausgeschalteter Synchronisierung), bei einer Ablehnung angemeldeter Kund:innen (jeweils, sofern es verwertbare Daten gibt), wenn Google eine Entfernung bestätigt hat, und wenn eine Entfernung 90 Tage lang nicht an Google gehen konnte (außer sie gehörte zu einer Kontolöschung); seine Aufbewahrung beginnt dann. An Google geht für den Vermerk nichts.
- **Was er bewirkt:** Solange er besteht, übertragen weder die Karte „Käufer:innen der letzten Tage“ noch der klassische Backfill noch eine Bestellung ohne ausdrückliche Einwilligung die Person.
- **Wie lange:** so lange, wie die Einstellung „Aufbewahrung übertragener Einträge (Tage)“ sagt, gerechnet ab dem Tag, an dem er entsteht oder die Person erneut ablehnt; danach wird er gelöscht.
- **Was ihn aufhebt:** Eine neue Bestellung mit Zustimmung zum Dienst „Google Ads Kundenabgleich“ hebt ihn auf. Bei einer Kontolöschung im Frontend und wenn die Zeile des Kontos in der Kundentabelle ganz fehlt, entfernt das Plugin die Vermerke mit der Kunden-ID des Kontos (bei der Löschung im Frontend auch die mit seiner E-Mail-Adresse). Vermerke unter einer anderen Kennung (etwa einer Telefonnummer oder der anderen Gmail-Schreibweise) und Vermerke von Konten, die über die Wawi gelöscht oder von der Datenschutz-Bereinigung des Shops anonymisiert wurden (der Kundendatensatz bleibt dabei bestehen), bleiben bis zum Ende ihrer Aufbewahrung.
- **Ablehnung im Checkout:** Seit 1.8.0 entfernt sie auch Gäste aus der Zielgruppe (bisher nur angemeldete Kund:innen). Gefunden werden Einträge über Kunden-ID, E-Mail-Adresse (beide Gmail-Schreibweisen) oder den Schlüssel, unter dem das Plugin die Person aus der Bestellung einreihen würde; überträgt Ihr Shop keine E-Mail, ist das meist die Telefonnummer. Einträge unter einer anderen Telefonnummer oder einer früheren Adresse findet die Ablehnung nicht. Wer nie hochgeladen wurde, löst keine Entfernung bei Google aus, sondern bekommt einen Sperrvermerk.

## Aufbewahrung

Die Einstellung „Aufbewahrung übertragener Einträge (Tage)“ legt fest, wie lange gesendete Einträge und Sperrvermerke erhalten bleiben. Das Plugin braucht sie, um jemanden nach einem Widerruf wieder aus der Zielgruppe zu entfernen. Der Wert liegt zwischen 30 und 540 Tagen; nach dem Update auf 1.8.0 steht er auf 540 (früher löschte das Plugin gesendete Einträge fest nach 30 Tagen). Tragen Sie die Mitgliedschaftsdauer Ihrer Liste in Google Ads ein. Fehlgeschlagene Einträge werden nach 30 Tagen gelöscht, nicht gesendete nach 90 Tagen. Ausnahme: Ein fehlgeschlagener oder zu alter Eintrag einer Person, die schon bei Google ist, bleibt als gesendeter Eintrag erhalten, damit sie später noch entfernt werden kann.

## Grenzen

- Gastdatensätze, die der Shop schon anonymisiert hat (eigene Datenschutz-Bereinigung), lassen sich nicht übertragen: Die Vorschau zählt sie unter „Ohne protokollierte Cookie-Entscheidung“, der Lauf meldet sie als „ohne verwertbare Daten“. In Shops mit vielen Gastbestellungen kann ein Lauf deshalb weit weniger Personen übertragen, als die Vorschau zeigt.
- Eine protokollierte Entscheidung gibt es nur aus Besuchen, in denen die Person angemeldet war. In Shops mit vielen Gastbestellungen ist die Gruppe „alle Cookies akzeptiert“ klein.
- Auf JTL-Shop 5.3 gibt es kein Cookie-Protokoll: Dort ist ein Lauf nur mit dem Schalter und beiden Bestätigungen möglich.
- Bei mehr als 250.000 Kund:innen mit protokollierter Cookie-Entscheidung lehnen Vorschau und Lauf ab.
- Der Sperrvermerk kennt nur Ablehnungen, die das Plugin seit 1.8.0 gesehen hat. Ablehnungen vor 1.8.0 (Gäste, nicht angemeldete Besuche) kennt es nicht.
- Mit ausgeschalteter Einstellung „E-Mail übertragen“ erkennt das Plugin eine Person nur an Telefonnummer oder Kundenkonto wieder. Eine Newsletter-Abmeldung erkennt es dann an Einträgen in der Warteschlange nicht: Bereits übertragene bleiben bei Google, wartende werden noch übertragen. Neue Bestellungen und die Karte schließen die Person trotzdem aus, solange ihre Adresse auf der Abmeldeliste steht; das prüft das Plugin an der gespeicherten Adresse, unabhängig von dieser Einstellung.
- Gmail-Schreibweisen: Die Karte prüft beide Schreibweisen (gmail.com und googlemail.com). Eine Bestellung oder ein klassischer Backfill auf Newsletter-Basis unter der anderen Schreibweise wird vom Sperrvermerk nicht aufgehalten.
- Wer vor 1.8.0 übertragen wurde und dessen Eintrag schon nach 30 Tagen gelöscht war, kann bei einer späteren Ablehnung nicht mehr entfernt werden; er verlässt die Liste mit dem Ende der Mitgliedschaft bei Google. Das Plugin frischt Mitgliedschaften nicht auf.
- Ein abgelaufener Sperrvermerk ist weg: Ein späterer Lauf mit längerem Zeitraum kennt die Ablehnung dann nur noch, wenn sie im Cookie-Protokoll des Shops steht (Ablehnungen bei angemeldeten Besuchen, rund ein Jahr lang). Eine Ablehnung als Gast im Checkout kennt das Plugin dann nicht mehr.
- Die Vorschau zählt Kundendatensätze: Wer als Gast zweimal bestellt hat, zählt zweimal und wird einmal übertragen.
- Besucher:innen, die den Banner vor der Installation des Plugins beantwortet haben, kennen den Dienst noch nicht und gelten für die Einwilligungs-Regeln als „nicht entschieden“. Ein „Alle akzeptieren“ aus dieser Zeit umfasste den Dienst nicht, kann aber bei der Übertragung der Käufer:innen der letzten Tage als „alle Cookies akzeptiert“ zählen. Das deckt die erste Bestätigung ab.
- Ein gemeinsamer Schlüssel (zum Beispiel dieselbe Telefonnummer bei ausgeschalteter E-Mail-Übertragung) kann dazu führen, dass die Ablehnung einer Person auch den Eintrag einer anderen im Haushalt entfernt.
- Nach einer Änderung der E-Mail-Adresse entfernt der stündliche Abgleich den alten übertragenen Eintrag; das hinterlässt einen Sperrvermerk. Die Karte überspringt dieses Kundenkonto deshalb als „gesperrt (Widerruf oder Entfernung)“, bis der Vermerk abläuft; eine neue Bestellung mit ausdrücklicher Einwilligung wird trotzdem übertragen.
- Das Cookie-Protokoll wird je Verarbeitungsabschnitt einmal gelesen. Eine Ablehnung in den Sekunden dazwischen sieht dieser Abschnitt nicht; die Person wird bei ihrem nächsten Besuch entfernt.
- Fehlt die Zeile eines Kundenkontos ganz in der Kundentabelle (sie wurde gelöscht, nicht nur anonymisiert) und lehnt dieselbe Person ab, bevor das Aufräumen des Plugins seit dieser Löschung gelaufen ist (beim Cronjob ns_gads_sync, in der Regel stündlich), stellt die Ablehnung den Eintrag dieses Kontos zwar auf Entfernung bzw. Sperrvermerk um; das nächste Aufräumen behandelt ihn aber wie die Löschung: Ein Vermerk wird gelöscht, eine Entfernung verschwindet nach Googles Bestätigung. Für diesen Eintrag bleibt dann kein Vermerk.

## Hinweise

- Plugin-Update: Bei jedem Update setzt JTL-Shop den Consent-Eintrag des Plugins zurück und erhöht die Consent-Version des Shops. Je nach Template werden danach alle Besucher:innen erneut nach ihrer Einwilligung gefragt.
- Die Bestätigungstexte der Karte „Käufer:innen der letzten Tage übertragen“ sind keine Rechtsberatung. Lassen Sie die Rechtsgrundlage für Ihren Shop prüfen.
- Bitte legen Sie die Datenweitergabe an Google in Ihrer Datenschutzerklärung offen und prüfen Sie den Rechtsgrund.

Support: https://help.neusued.de/support/
