WETTER V0.5 – ZENTRALE GOOGLE-DRIVE-ANBINDUNG (PWA)

STATUS: lauffähige lokale App; bestehende öffentliche Client-ID aus dem GitHub-Repository stobi153/wetter-app ist bereits eingetragen. Kein Client-Secret und keine Cloud-Datenbank. Die Drive-Logik ist unverändert.

1. UPDATE / EIGENE MESSWERTE
- In der bisherigen App zuerst alle Geräte synchronisieren (falls Drive schon genutzt wird) und unter Einstellungen eine aktuelle JSON-Sicherung exportieren.
- Die ZIP enthält absichtlich keine privaten Startmesswerte. Bei gleicher HTTPS-Origin bleiben bestehende lokale Daten erhalten, sofern Browser/App-Speicher nicht gelöscht werden. Bei neuer Origin oder Neuinstallation aktuelle JSON-Sicherung importieren. Die separate Datei mit 621 ursprünglichen Messtagen ist nur ein Rückfallstand; sie enthält keine späteren Änderungen.
- Vor einem Import in eine bereits synchronisierte Bibliothek den aktuellen Stand sichern. Der Import ersetzt die lokale Bibliothek und kann beim Abgleich auch Löschungen übertragen.
- Bei Wechsel von der alten individuellen OAuth-Kennung: Dateien des alten Projekts sind möglicherweise nicht zugänglich. Erst alte Daten vollständig synchronisieren/exportieren. Neue zentrale App auf einem Hauptgerät einrichten; erst danach andere Geräte verbinden. Alte Drive-Datei nicht vorschnell löschen. Falls zwei gleichnamige Dateien sichtbar sind, App stoppt; Dubletten erst nach Sicherung prüfen.

2. EINMALIG FÜR DEN ENTWICKLER
- Öffne https://console.cloud.google.com/ und lege ein separates Projekt für Wetter an.
- Aktiviere Google Drive API unter APIs & Dienste > Bibliothek.
- Google Auth Platform: Branding mit App-Name, Supportadresse; Zielgruppe extern; zunächst Testing und eigene Google-Adresse als Testnutzer hinzufügen. Datenzugriff: https://www.googleapis.com/auth/drive.file (dateibezogener Zugriff).
- Clients > Client erstellen > Webanwendung. Autorisierte JavaScript-Ursprünge: exakte HTTPS-Origin (z.B. https://meinname.github.io, ohne Pfad oder Slash am Ende); für lokalen Test optional http://localhost:8000. GIS-Popup benötigt keine Redirect-URL. Die endgültige Origin muss vorab feststehen.
- Öffne index.html im Texteditor. Für das bestehende Projekt ist APP_GOOGLE_CLIENT_ID bereits korrekt vorbelegt; nur bei einer anderen OAuth-Anwendung ersetzen. Keine Secrets, keine API-Keys, keine privaten Schlüssel in der App speichern.
- Alle Web-Dateien aus der ZIP auf dem HTTPS-Host bereitstellen (index.html, manifest.webmanifest, sw.js, Icons, datenschutz.html). README und ENTWICKLER-HINWEISE sind nicht erforderlich. Falls du HTTP-Header setzt: Cross-Origin-Opener-Policy: same-origin-allow-popups, nicht same-origin, damit die Google-Anmeldung funktioniert.
- Teste mit eigenem Konto: Einstellungen > Google Drive > Mit Google Drive verbinden. Teste danach ein zweites Gerät, Offline-Eingabe, Korrektur und Löschen.
- Für öffentliche Veröffentlichung Google Auth Platform von Testing auf Production umstellen, Google-Vorgaben für Branding, autorisierte Domains, Datenschutz und gegebenenfalls Verifizierung abschließen. Datenschutzhinweise sind ein Entwurf, Betreiber/Kontakt und Hosting müssen ergänzt werden. Die App muss weiterhin den kostenlosen API-Tarif bzw. die verfügbaren Kontingente berücksichtigen. Keine kostenpflichtigen Dienste ungeprüft aktivieren.

3. FÜR NUTZER
- Ohne Konto nutzbar. Einstellungen > Mit Google Drive verbinden > Konto auswählen und Zugriff bestätigen. Nutzer brauchen kein eigenes Google-Cloud-Projekt.
- Wetter-Sync.json wird im persönlichen Drive (Meine Ablage) erstellt. Nicht umbenennen, verschieben oder manuell bearbeiten. Dieselbe zentrale App-Kennung und dasselbe Konto auf allen Geräten nutzen.
- Lokal zuerst speichern. Abgleich beim Start mit gültigem Zugriff, nach Änderungen, bei wiederhergestellter Verbindung und Rückkehr in die App (mit Mindestabstand).
- Nach Ablauf des Google-Tokens oder Ende der Browsersitzung ist ggf. erneut ein Klick auf Verbinden nötig. Kein Backend/Refresh-Token. Die Datei wird nur geschrieben, wenn sich die Daten geändert haben.
- Drei-Wege-Abgleich pro Datum mit letztem gemeinsamen Stand. Beim ersten Verbinden werden beide Bestände vereinigt; widersprüchliche Werte erfordern eine Auswahl. Löschungen auf bereits gekoppelten Geräten werden anhand des gemeinsamen Stands berücksichtigt. Zeitgleiche Datei-Schreibvorgänge sind nicht vollständig transaktional abgesichert. Kontozuordnung bleibt beim Pausieren erhalten; anderes Konto erfordert bewusstes Zurücksetzen. Vor Kontowechsel Daten sichern und ggf. getrennt halten.
- Für eine vollständige Trennung kann die Google-Freigabe in den Google-Kontoeinstellungen widerrufen werden. Pausieren in der App löscht weder die lokale Bibliothek noch die Cloud-Datei.

4. INSTALLATION / TEST
- HTTPS-Version in Chrome öffnen und über Browser-Menü installieren. Erste Öffnung online. Lokal per file:// sind Messungen möglich, keine Drive-Anmeldung und keine PWA-Installation.
- Falls nach Update alte Version sichtbar: App schließen und erneut öffnen/neu laden. NICHT die Website-Daten löschen, ohne Sicherung.
- Die öffentliche ZIP ist Web-Basis für einen späteren Capacitor-Android-Build; keine APK enthalten. Native OAuth- und Speicheranbindung werden dafür gesondert umgesetzt.

Google-Dokumentation:
https://developers.google.com/identity/oauth2/web/guides/use-token-model
https://developers.google.com/workspace/drive/api/guides/api-specific-auth

5. APP-UPDATE V0.5
- Vorher aktuelle JSON-Sicherung exportieren. Keine Browserdaten löschen.
- Im vorhandenen Repository index.html und sw.js gemeinsam ersetzen (ein Commit). Die übrigen Dateien bleiben unverändert; .nojekyll behalten. Die volle ZIP enthält alle App-Dateien. README nicht als Startseite hochladen.
- V0.3 besitzt noch keine Update-Anzeige. Nach erfolgreicher Bereitstellung online App neu öffnen/neu laden. V0.5 erscheint oben unter Wetter. Bei Bedarf alle App-Fenster schließen und erneut öffnen.
- Ab V0.5: Prüfung beim Start, Rückkehr zur App (30 s Mindestabstand), Wiederverbindung und alle fünf Minuten im Vordergrund. Einstellungen > Über die App > Auf Updates prüfen.
- Updates werden im Hintergrund vorbereitet. Nach erfolgreichem Cache-Aufbau erscheint die Update-Karte; Jetzt aktualisieren aktiviert den neuen Worker und lädt die Seite neu. Später verschiebt die Meldung bis zum nächsten App-Start bzw. manueller Prüfung. Wenn alle App-Fenster geschlossen sind, kann der Browser ein vorbereitetes Update automatisch aktivieren. Kein Zwangsreload während einer Eingabe.
- Zum Test erst V0.5 vollständig öffnen und dann das separate V0.5-Testupdate (index.html und sw.js zusammen) veröffentlichen. In der weiterhin geöffneten V0.5 auf Updates prüfen; ggf. nach abgeschlossener GitHub-Bereitstellung nochmals prüfen. V0.5 ändert nur Versionsnummer und Update-Hinweise.
- Jede zukünftige Veröffentlichung muss APP_VERSION in index.html und VERSION in sw.js gemeinsam erhöhen. Die Cache-Namen werden daraus gebildet. Keine Datenmigration in V0.5; bisherige lokale Schlüssel, Drive-Dateiname, OAuth und Datenformat unverändert.


Neu in V0.5:
- Eindeutige Wetter-App-Kennung für Installation auf dem PC
- Update-Kachel direkt im Einstellungsbereich nach der Update-Prüfung
