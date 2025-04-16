## Übersicht

| Methode | Pfad                | Beschreibung                            |
|---------|---------------------|-----------------------------------------|
| GET     | /api/recommendation/assignment        | Empfehlungen des Nutzers abrufen             |
| POST    | /api/recommendation                   | Neue Empfehlung  erstellen                   |
| PATCH     | /api/recommendation/assignment{id}    | Empfehlung annehmen                          |
| DELETE  | /api/recommendation/assignment{id}    | Empfehlung ablehnen                          |

---

## Details

### 1. GET /api/recommendation/assignment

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
    "rating": 3,
    "category": "RECIPE",
    "creatorDisplayName": "max123"
    "creatorId": "u123",
    "recommendationAssignmentStatus": "SENT",
    "recommendationAssignmentId": "abc123",
    "tagGroups": [
      {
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

### 2. POST /api/recommendation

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

### 3. PATCH /api/recommendation/assignment/{id}

**Beschreibung:**  
Ändert den Zuordnungsstatus einer Empfehlung von SENT auf ACCEPTED 

**Request Body:**

```json
{
  "recommendationAssignmentStatus": "ACCEPTED",
}
```

**Antwort:**  
`200 OK`

```json
{
  "id": "abc123",
  "title": "title123",
  "description": "description123",
  "imgId": "abc123",
  "rating": 3,
  "category": "RECIPE",
  "creatorDisplayName": "max123"
  "creatorId": "u123",
  "recommendationAssignmentStatus": "ACCEPTED",
  "recommendationAssignmentId": "abc123",
  "tagGroups": [
    {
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
```

### 4. DELETE /api/recommendation/assignment/{id}

**Beschreibung:**  
Lehnt eine Empfehlung endgültig ab. Die Empfehlungszuordnung wird endgültig gelöscht.

**Antwort:**  
`204 NO CONTENT`
