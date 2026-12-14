Wetter V0.5.4 – Google Drive Wiederverbindung

Update: index.html, sw.js, manifest.webmanifest, icon-192.png, icon-512.png und icon-maskable.png gemeinsam bei GitHub ersetzen. App-ID, Startadresse, Client-ID und Datenstruktur unverändert. Keine persönlichen Messdaten im Paket.

In Einstellungen > Google Drive Sync „Google Drive automatisch wiederverbinden“ einschalten (standardmäßig aus; pro Gerät). Bei gültigem Token startet der Abgleich wie zuvor. Bei abgelaufenem Token wird bei der nächsten passenden echten Nutzerinteraktion (Messungen öffnen, Eintrag öffnen, Speichern) ein Google OAuth-Aufruf mit prompt=none versucht, sofern ein bekanntes verbundenes Google-Konto vorhanden ist und die Google-Bibliothek bereit ist. Kein garantierter lautloser Login; Popup kann kurz sichtbar sein. Falls Google ablehnt oder Browser Popup blockiert: manuell Google-Zugriff erneuern. Nach einem Fehlversuch kein weiteres automatisches Popup in derselben App-Sitzung, bis manuell versucht oder Einstellung neu aktiviert wird. Abgleich wartet auf das Schließen der Eingabemaske. Keine neue Cloud-Einrichtung, keine Refresh-Tokens.

Überarbeitetes Wolkensymbol für Web/PWA; Chrome/Android kann installierte Icons verzögert aktualisieren. APK separat neu bauen, um native Launcher-Ressourcen zu ändern.

Hinweis: V0.5.4 enthält das neue Wolkensymbol
