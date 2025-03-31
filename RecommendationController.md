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
    "status": "SENT",
    "tagGroups": [
      {
        "tagGroupid": 1,
        "tagGroupName": "Zubereitung",
        "tags": [
          {
            "tagId": 1,
	    "tagName": "schnell"
          },
          {
	    "tagId": 2,
	    "tagName": "wenig Zutaten"
          }
        ]
      },
      {
        "tagGroupId": 2,
        "tagGroupName": "Ernährungspräferenz",
        "tags": [
          {
            "tagId": 3,
	    "tagName": "vegan"
          },
          {
            "tagId": 4,
	    "tagName": "vegetarisch"
          }
        ]
      }
    ]
  },
  {
    ...
  }
]
```

### 2. GET /api/recommendation/{id}

**Beschreibung:**  
Liefert eine bestimmte Empfehlung zurück.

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
    "status": "SENT",
    "tagGroups": [
      {
        "tagGroupid": 1,
        "tagGroupName": "Zubereitung",
        "tags": [
          {
            "tagId": 1,
	    "tagName": "schnell"
          },
          {
	    "tagId": 2,
	    "tagName": "wenig Zutaten"
          }
        ]
      },
      {
        "tagGroupId": 2,
        "tagGroupName": "Ernährungspräferenz",
        "tags": [
          {
            "tagId": 3,
	    "tagName": "vegan"
          },
          {
            "tagId": 4,
	    "tagName": "vegetarisch"
          }
        ]
      }
    ]
  }
]
```

### 3. POST /api/recommendation

**Beschreibung:**  
Erstellt eine neue Empfehlung und sendet sie an andere Nutzer.

**Request Body:**

```json
{
  "title": "Veganes Curry123",
  "description": "Lecker und schnell!",
  "url": "www.leckeres-und-schnelles-veganes-curry.de",
  "imgId": "abc123",
  "category": "RECIPE",
  "receiverIds": [2, 3],
  "tagIds": [1, 3, 4]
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
