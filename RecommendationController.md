## Übersicht

| Methode | Pfad                | Beschreibung                            |
|---------|---------------------|-----------------------------------------|
| GET     | /api/recommendation        | Empfehlungen des Nutzers abrufen            |
| GET     | /api/recommendation/{id}   | Empfehlungen des Nutzers nach id abrufen     |
| POST    | /api/recommendation        | Neue Empfehlung  erstellen             |
| PUT     | /api/recommendation/{id}   | Empfehlung annehmen oder ablehnen |

---

## Details

### 1. GET /api/recommendation

**Beschreibung:**  
Liefert alle Empfehlungen des angemeldeten Nutzers zurück. Optional filterbar nach Status.

**Query-Parameter:**
| Parameter | Typ   | Beschreibung       |
|-----------|-------|--------------------|
| status    | Enum  | `SENT`, `ACCEPTED` |

**Antwort:**  
`200 OK`

```json
[
  {
    "id": "abc123",
    "title": "title123",
    "description": "description123",
    "imgId": "abc123",
    "category": "RECIPE",
    "creatorDisplayName": "max123"
    "creatorId": "u123",
    "status": "SENT"
    "user": {
      "id": "u456",
      "username": "max123",
      "displayname": "max456"
    }
  }
]
```

### 2. GET /api/contact/{id}

**Beschreibung:**  
Liefert einen bestimmten Kontakt zurück.

**Antwort:**  
`200 OK`

```json
[
  {
    "contactId": "abc123",
    "status": "ACCEPTED",
    "user": {
      "id": "u456",
      "username": "max123",
      "displayname": "max456"
    }
  }
]
```

### 3. POST /api/contact

**Beschreibung:**  
Erstellt eine neue Kontaktanfrage an einen anderen Nutzer.

**Request Body:**

```json
{
  "targetUserId": "u456"
}
```

**Antwort:**  
`201 CREATED`

**Fehlerfälle:**

`400 Bad Request` – ungültige Eingabe

`404 Not Found` – User nicht gefunden

`409 Conflict` – Kontakt existiert bereits

### 4. PUT /api/contact/{id}

**Beschreibung:**  
Ändert den Kontaktstatus einer Kontaktanfrage. Über den Query-Parameter `status` kann die Kontaktanfrage angenommen oder blockiert werden.

**Query-Parameter:**
| Parameter | Typ   | Beschreibung       |
|-----------|-------|--------------------|
| status    | Enum  | `ACCEPTED`, `BLOCKED` |

**Antwort:**  
`200 OK`

```json
{
  "message": "Der Kontaktstatus wurde erfolgreich bearbeitet."
}
```

### 5. DELETE /api/contact/{id}

**Beschreibung:**  
Löscht einen bestehenden Kontakt. Wird auch verwendet um Kontaktanfragen abzulehnen. 

**Antwort:**  
`204 NO CONTENT`
