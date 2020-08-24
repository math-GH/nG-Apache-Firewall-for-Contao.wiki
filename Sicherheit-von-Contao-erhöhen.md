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
        two_factor: 
            enforce_backend: true
```
siehe: https://community.contao.org/de/showthread.php?75729-2-Faktor-Authentifizierung-f%C3%BCr-User-einrichten

Backup-Codes:
Die generierten 6zeichen-minus-6Zeichen sind 1mal Codes (wie eine TAN-Liste). Sie können 1Mal (bestehend aus 6Zeichen-Minus-6Zeichen) für den Login als Ersatz zum TOTP-Token verwendet werden. Somit kann man sich auch ohne 2FA-Code-Generierung einloggen und die 2FA-Authentifizierung neu einrichten.
#### für Frontenduser ("Mitglieder"): Pflicht für alle
in der Root-Page aktivieren

