## Übersicht

| Methode | Pfad                | Beschreibung                            |
|---------|---------------------|-----------------------------------------|
| GET     | /api/recommendation/tags        | Verfügbare Tags abrufen            |

---

## Details

### 1. GET /api/recommendation/tags

**Beschreibung:**  
Liefert alle verfügbaren Tags in Tag-Gruppen einer bestimmten Kategorie zurück. Filterbar nach Kategorie.

**Query-Parameter:**
| Parameter | Typ   | Beschreibung       |
|-----------|-------|--------------------|
| category    | Enum  | `RECIPE`, `MEDIA`, `LOCATION`, `PRODUCT` |

**Antwort:**  
`200 OK`

```json
[
  {
    "tagGroupId": 1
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
    "tagGroupid": 2,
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
```

Weitere Routen für Erstellung und Bearbeitung der Tags folgen.