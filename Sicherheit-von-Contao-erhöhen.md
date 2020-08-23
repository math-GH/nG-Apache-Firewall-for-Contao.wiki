# gesammelte Notizen, welche Einstellungen die Sicherheit von Contao erhöhen
## Allgemeines
* Mit Updates Contao aktuell halten. Contao Manager macht die Update sehr einfach. Der Release-Plan findet sich hier: https://contao.org/de/release-plan.html
* Backups regelmäßig erstellen (lassen)
* ungenutze Erweiterungen deinstallieren
* Login nur über gesicherte SSL (HTTPS) Verbindungen
* Passwörter nicht weitergeben usw.
## Apache Server absichern
* z.B. mit dieser 7G Firewall
## Contao spezifisch
### 2FA (2-Faktor-Authentifizierung)
#### für Backenduser ("Benutzer"): optional/freiwilig
im Backend, rechts oben auf den Usernamen klicken und Menüpunkt "Sicherheit" auswählen
#### für Backenduser ("Benutzer"): Pflicht für alle
config/config.yml bzw. app/config/config.yml:
```
contao:
    security:
        two_factor: enforce_backend
```
siehe: https://community.contao.org/de/showthread.php?75729-2-Faktor-Authentifizierung-f%C3%BCr-User-einrichten
#### für Frontenduser ("Mitglieder"): Pflicht für alle
in der Root-Page aktivieren

