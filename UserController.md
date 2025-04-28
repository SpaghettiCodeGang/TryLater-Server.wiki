## Übersicht

| Methode | Pfad                | Beschreibung                            |
|---------|---------------------|-----------------------------------------|
| GET     | /api/user/me        | Eigene Benutzerdaten abfragen           |
| GET     | /api/user/{id}      | Daten eines Nutzers nach id abrufen     |
| GET     | /api/user/search    | Einen Nutzer nach Name oder Email suchen|
| POST    | /api/user/me        | Benutzerkonto anlegen                   |
| PATCH   | /api/user/me        | Eigene Benutzerdaten aktualisieren      |
| DELETE  | /api/user/me        | Benutzerkonto löschen                   |

---

## Details

### 1. GET /api/user/me

**Beschreibung:**  
Liefert die eigenen Benutzerdaten zurück.

**Antwort:**  
`200 OK`

```json
{
  "id": "abc123",
  "userName": "max123",
  "displayName":  "max456",
  "email": "max@123.de",
  "imgPath": "abc123"
}
```

**Fehlerfälle:**

`401 Unauthorized` – Benutzer nicht angemeldet

`404 Not Found` – Benutzer nicht gefunden

### 2. GET /api/user/{id} | GET /api/user/search

**Beschreibung:**  
Liefert einen bestimmten Nutzer zurück.

**Query-Parameter:**
| Parameter | Typ   | Beschreibung       |
|-----------|-------|--------------------|
| user | String | `username` oder `email` |

**Antwort:**  
`200 OK`

```json
[
  {
    "id": "abc123",
    "userName": "max123",
    "displayName":  "max456",
    "imgPath": "abc123"
  }
]
```

**Fehlerfälle:**

`401 Unauthorized` – Benutzer nicht angemeldet

`404 Not Found` – Benutzer nicht gefunden

### 3. POST /api/user/me

**Beschreibung:**  
Erstellt ein neues Benutzerkonto.

**Request Body:**

```json
{
  "userName": "max123",
  "displayName":  "max456",
  "email": "max@123.de",
  "password": "abc123"
  "imgId": "abc123"
}
```

**Antwort:**  
`201 CREATED`

**Fehlerfälle:**

`400 Bad Request` – ungültige Eingabe


### 4. PATCH /api/user/me

**Beschreibung:**  
Ändert die Benutzerdaten des eigenen Kontos. Es können einzelne oder alle Felder geändert werden.

**Request Body:**

```json
{
  "userName": "max123",
  "displayName":  "max456",
  "email": "max@123.de",
  "currentPassword": "abc123",
  "newPassword": "abc123"
  "imgPath": "abc123"
}
```

**Antwort:**  
`200 OK`

```json
{
  "id": "abc123",
  "userName": "max123",
  "displayName":  "max456",
  "email": "max@123.de",
  "imgPath": "abc123"
}
```

**Fehlerfälle:**

`401 Unauthorized` – Benutzer nicht angemeldet

`404 Not Found` – Benutzer nicht gefunden

### 5. DELETE /api/user/me

**Beschreibung:**  
Löscht das eigene bestehende Benutzerkonto.

**Request Body:**

```json
{
  "password": "abc123"
}
```

**Antwort:**  
`204 NO CONTENT`

**Fehlerfälle:**

`401 Unauthorized` – Benutzer nicht angemeldet

`404 Not Found` – Benutzer nicht gefunden
