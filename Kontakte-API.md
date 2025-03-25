# Kontakte API

## Übersicht

| Methode | Pfad                | Beschreibung                            |
|---------|---------------------|-----------------------------------------|
| GET     | /api/contacts       | Kontakte des Nutzers abrufen            |
| POST    | /api/contacts       | Neue Kontaktanfrage stellen             |
| PATCH   | /api/contacts/{id}  | Kontaktanfrage blockieren               |
| DELETE  | /api/contacts/{id}  | Kontakt oder Anfrage löschen            |

---

## Details

### 1. GET /api/contacts

**Beschreibung:**  
Liefert alle Kontakte des angemeldeten Nutzers. Optional filterbar nach Status.

**Query-Parameter:**
| Parameter | Typ   | Beschreibung       |
|-----------|-------|--------------------|
| status    | Enum  | `PENDING`, `ACCEPTED` |

**Antwort:**  
`200 OK`

```json
[
  {
    "contactId": "abc123",
    "status": "PENDING",
    "user": {
      "id": "u456",
      "username": "max123",
      "displayname": "max456"
    }
  }
]
```

### 2. POST /api/contacts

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