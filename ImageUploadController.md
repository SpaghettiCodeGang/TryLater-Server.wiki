## Übersicht

| Methode | Pfad                | Beschreibung                            |
|---------|---------------------|-----------------------------------------|
| POST    | /api/image          | Bild hochladen                          |
| DELETE  | /api/image/{imgPath}          | Bild löschen                            |

---

## Details

### 1. POST /api/image

**Beschreibung:**  
Lädt die bereitgestellte Bilddatei hoch. Es werden nur jpeg, png und webp akzepiert. Die maximale Uploadgröße ist 10MB. Im Body als form-data/File senden.

**Query-Parameter:**
| Parameter | Typ   | Beschreibung       |
|-----------|-------|--------------------|
| imageFile    | MultipartFile  | Bilddatei |

**Antwort:**  
`201 Created`

```json
[
{
    "imgPath": "6fe4293c-e653-4b01-8300-14bf51f7ae28.jpg",
}
]
```

**Fehlerfälle:**

`400 Bad Request` – ungültige Eingabe


### 3. DELETE /api/image/{imgPath}

**Beschreibung:**  
Löscht die mittels Id angegebene Bilddatei.

**Query-Parameter:**
| Parameter | Typ   | Beschreibung       |
|-----------|-------|--------------------|
| imgPath    | String  | Name der Bilddatei |

**Antwort:**  
`200 Ok`

**Fehlerfälle:**

`400 Bad Request` – ungültige Eingabe
`404 Not Found` – keine Bilddatei mit dem imgPath gefunden
