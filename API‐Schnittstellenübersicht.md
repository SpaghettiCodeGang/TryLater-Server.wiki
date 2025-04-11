
Diese Seite gibt einen Überblick über alle verfügbaren REST-APIs im System.  
Jede Schnittstelle ist unterteilt in thematische Controller und in einer separaten Seite detailliert dokumentiert.

---

## Authentifizierung & Sicherheit

Alle API-Endpunkte (außer Login/Registrierung) sind durch Authentifizierung geschützt.

- Die Authentifizierung erfolgt über einen **JWT (JSON Web Token)**, der in einem **HTTP-Only Cookie** gespeichert wird.
- Ist der Benutzer **nicht eingeloggt** oder fehlt der gültige Token:
  - gibt der Server einen **HTTP 403 Forbidden**-Status zurück
- Cookies werden bei jedem Request automatisch mitgesendet (sofern gleiche Domain / CORS richtig konfiguriert ist)

---

## Verfügbare REST-Controller

| Ressource          | Beschreibung                         | Dokumentation                             |
|--------------------|--------------------------------------|-------------------------------------------|
| Benutzer | Verwaltung von Nutzerdaten | [UserController](https://github.com/SpaghettiCodeGang/TryLater-Server/wiki/UserController) |
| Authentifizierung | Login, Logout | [AuthController](https://github.com/SpaghettiCodeGang/TryLater-Server/wiki/AuthController) |
| Kontakte | Verwaltung von Kontaktdaten |[ContactController](https://github.com/SpaghettiCodeGang/TryLater-Server/wiki/ContactController) |
| Empfehlungen | Verwaltung von Empfehlungen | [RecommendationController](https://github.com/SpaghettiCodeGang/TryLater-Server/wiki/RecommendationController) |
| Tags | Verwaltung von Tags, Tag-Gruppen und Kategorien | [TagController](https://github.com/SpaghettiCodeGang/TryLater-Server/wiki/TagController) |
| Bilder | Hochladen und Löschen von Bildern | [ImageUploadController](https://github.com/SpaghettiCodeGang/TryLater-Server/wiki/ImageUploadController)
| ...                | Weitere folgen bei Bedarf            | –                                         |

---

## Weitere Hinweise

- Alle APIs geben strukturierte JSON-Antworten zurück
- Fehlerantworten enthalten standardmäßig ein `message`-Feld

---

Für detaillierte Informationen siehe die jeweilige Controller-Seite.
