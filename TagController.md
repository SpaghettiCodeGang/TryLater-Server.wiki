## Übersicht

| Methode | Pfad                | Beschreibung                            |
|---------|---------------------|-----------------------------------------|
| GET     | /api/recommendation/tag        | Verfügbare Tags abrufen            |

---

## Details

### 1. GET /api/recommendation/tag

**Beschreibung:**  
Liefert alle verfügbaren Tags in Tag-Gruppen einer bestimmten Kategorie zurück. Filterbar nach Kategorie.

**Query-Parameter:**
| Parameter | Typ   | Beschreibung       |
|-----------|-------|--------------------|
| status    | Enum  | `RECIPE`, `MEDIA`, `LOCATION`, `PRODUCT` |

**Antwort:**  
`200 OK`

```json
[
  {
    "groupName": "Zubereitung",
    "id": 1
    "tags": [
      {
        "id": 1,
	"label": "schnell"
      },
      {
	"id": 2,
	"label": "wenig Zutaten"
      }
    ]
  },
  {
    "groupName": "Ernährungspräferenz",
    "id": 2
    "tags": [
      {
        "id": 3,
	"label": "vegan"
      },
      {
        "id": 4,
	"label": "vegetarisch"
      }
    ]
  }
]
```

Weitere Routen für Erstellung und Bearbeitung der Tags folgen.