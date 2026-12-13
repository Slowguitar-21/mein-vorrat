MEIN VORRAT – ERSTE PROTOTYP-VERSION

Enthalten:
- Eigene Lagerorte mit optionalem Foto
- Lebensmittel mit Menge, Einheit, Lagerort, MHD und optionalem Foto
- Suche und Filter über Lagerorte
- Lokale Speicherung in IndexedDB
- Backup als JSON-Datei inklusive Fotos (Base64)
- Wiederherstellung aus einer JSON-Sicherungsdatei
- PWA-Grundgerüst für Installation und Offline-Caching

WICHTIG:
1. Eine PWA muss über HTTPS oder localhost bereitgestellt werden. Direktes Öffnen der index.html reicht für Installation/Service Worker nicht.
2. Diese erste Version ist ein funktionsfähiger Grundprototyp, noch keine geprüfte Store-App.
3. Die Google Fonts-Zeile ist nur optische Ergänzung; bei Offlinebetrieb werden Systemschriften verwendet.
4. Backup-Datei sicher außerhalb des Smartphones aufbewahren. App-Daten im Browser können bei Geräte-/Browserbereinigung verloren gehen.
5. Die Datenbank ist lokal pro Browser/Installation. Ein Backup kann auf einem anderen Gerät importiert werden.

Für den nächsten Ausbauschritt vorgesehen:
- Lebensmittel bearbeiten und löschen
- Bestandsmenge reduzieren/entnehmen
- MHD-Warnungen und Sortierung
- Foto-Kategorien und schönere Fotokarten
- Backup-Verschlüsselung und automatische Erinnerung
- bessere iOS-/Android-Installationshinweise


Version 2: Bearbeiten/Löschen, Entnahme, Verschieben, MHD-Ampel und Bestandsstatistik.
Die bestehende IndexedDB-Struktur und das Backup-Format bleiben kompatibel.


Version 3: „Alle anzeigen“ setzt Lagerortfilter und Suche zurück. Beim Verschieben wird der Ziel-Lagerort direkt aus einer Auswahlliste gewählt. Die lokale Datenbank und das Backup-Format bleiben unverändert.


Version 4: Überarbeitete, kontrastreichere Oberfläche mit größeren Schriften, deutlich hervorgehobenen Hauptbuttons und beschrifteten Aktionen bei jedem Lebensmittel. Bestehende Datenbank und Backup-Struktur unverändert.

Version 5:
- Die Statistik „Bald fällig / abgelaufen“ ist anklickbar und filtert die betroffenen Lebensmittel.
- Lagerorte und Lebensmittel können über vollständige Formulare bearbeitet werden; vorhandene Fotos bleiben erhalten, wenn kein neues Foto gewählt wird.
- Eigene Kategorien können angelegt und Lebensmitteln zugeordnet werden.
- Backups enthalten jetzt auch Kategorien; ältere Backups ohne Kategorien bleiben importierbar.
- Nach dem Erstellen eines Backups wird der Dateiauswahlbereich eingeklappt.
- IndexedDB wird auf Version 2 aktualisiert; bestehende Lagerorte und Lebensmittel bleiben erhalten.


Version 10: Vor dem Erstellen eines Backups kann der Dateiname direkt in der App eingegeben werden. Auf iPhone/iPad wird die benannte Datei anschließend über das Teilen-Menü gespeichert.
