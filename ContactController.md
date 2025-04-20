## Übersicht

| Methode | Pfad                | Beschreibung                            |
|---------|---------------------|-----------------------------------------|
| GET     | /api/contact        | Kontakte des Nutzers abrufen            |
| GET     | /api/contact/[id}   | Kontakt des Nutzers nach id abrufen     |
| POST    | /api/contact        | Neue Kontaktanfrage stellen             |
| PATCH   | /api/contact/{id}   | Kontaktanfrage annehmen oder blockieren |
| DELETE  | /api/contact/{id}   | Kontakt oder Anfrage löschen            |

---

## Details

### 1. GET /api/contact

**Beschreibung:**  
Liefert alle Kontakte des angemeldeten Nutzers. Filterbar nach Status und für PENDING nach Rolle.

**Query-Parameter:**
| Parameter | Typ   | Beschreibung       |
|-----------|-------|--------------------|
| status    | Enum  | `PENDING`, `ACCEPTED`, `BLOCKED` |
| role      | String| `receiver`, `requester` |

**Antwort:**  
`200 OK`

```json
[
  {
    "contactId": "abc123",
    "contactStatus": "PENDING",
    "contactPartner": {
      "id": "u456",
      "username": "max123",
      "displayname": "max456",
      "imgPath": "/assets/user.webp"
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
{
  "contactId": "abc123",
  "contactStatus": "ACCEPTED",
  "contactPartner": {
    "id": "u456",
    "username": "max123",
    "displayname": "max456"
    "imgPath": "/assets/user.webp"
  }
}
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

```json
{
  "contactId": "abc123",
  "contactStatus": "PENDING",
  "contactPartner": {
    "id": "u456",
    "username": "max123",
    "displayname": "max456"
    "imgPath": "/assets/user.webp"
  }
}
```

**Fehlerfälle:**

`400 Bad Request` – ungültige Eingabe

`404 Not Found` – User nicht gefunden

### 4. PATCH /api/contact/{id}

**Beschreibung:**  
Ändert den Kontaktstatus einer Kontaktanfrage. Dafür muss im Body das entsprechende Enum mitgeschickt werden.

| Key       | Typ   | Value              |
|-----------|-------|--------------------|
| contactStatus    | Enum  | `ACCEPTED`, `BLOCKED` |

**Request Body:**
```json
{
  "contactStatus": "ACCEPTED",
}
```

**Antwort:**  
`200 OK`

```json
{
  "contactId": "abc123",
  "contactStatus": "ACCEPTED",
  "contactPartner": {
    "id": "u456",
    "username": "max123",
    "displayname": "max456"
    "imgPath": "/assets/user.webp"
  }
}
```

**Fehlerfälle:**

`400 Bad Request` – ungültige Eingabe

`404 Not Found` – User nicht gefunden

### 5. DELETE /api/contact/{id}

**Beschreibung:**  
Löscht einen bestehenden Kontakt. Wird auch verwendet um Kontaktanfragen abzulehnen. 

**Antwort:**  
`204 NO CONTENT`
