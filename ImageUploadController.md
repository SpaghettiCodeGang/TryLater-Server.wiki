## Übersicht

| Methode | Pfad                | Beschreibung                            |
|---------|---------------------|-----------------------------------------|
| POST    | /api/images         | Bild hochladen                          |
| POST    | /api/images/scaling | Bild hochladen und im Backend skalieren |
| DELETE  | /api/images         | Bild löschen                            |

---

## Details

### 1. POST /api/images

**Beschreibung:**  
Lädt die bereitgestellte Bilddatei hoch. Es werden nur jpeg, png und webp akzepiert. Die maximale Uploadgröße ist 10MB. Im Body als form-data/File senden.

**Query-Parameter:**
| Parameter | Typ   | Beschreibung       |
|-----------|-------|--------------------|
| image    | MultipartFile  | Bilddatei |

**Antwort:**  
`201 Created`

```json
[
{
    "imageId": "6fe4293c-e653-4b01-8300-14bf51f7ae28.jpg",
    "imagePath": "data/images/6fe4293c-e653-4b01-8300-14bf51f7ae28.jpg"
}
]
```

**Fehlerfälle:**

`400 Bad Request` – ungültige Eingabe

### 2. POST /api/images/scaling

**Beschreibung:**  
Lädt die bereitgestellte Bilddatei hoch und skaliert diese entsprechend den mitgelieferten Werten. Es werden nur jpeg, png und webp akzepiert. Die maximale Uploadgröße ist 10MB. Datei im Body als form-data/File senden, Breite und Höhe als form-data/Text.

**Query-Parameter:**
| Parameter | Typ   | Beschreibung       |
|-----------|-------|--------------------|
| image    | MultipartFile  | Bilddatei |
| width    | int  | gewünschte Bildbreite |
| height    | int  | gewünschte Bildhöhe |

**Antwort:**  
`201 Created`

```json
[
{
    "imageId": "6fe4293c-e653-4b01-8300-14bf51f7ae28.jpg",
    "imagePath": "data/images/6fe4293c-e653-4b01-8300-14bf51f7ae28.jpg"
}
]
```

**Fehlerfälle:**

`400 Bad Request` – ungültige Eingabe

### 3. DELETE /api/images

**Beschreibung:**  
Löscht die mittels Id angegebene Bilddatei.

**Query-Parameter:**
| Parameter | Typ   | Beschreibung       |
|-----------|-------|--------------------|
| imageId    | String  | Name der Bilddatei |

**Antwort:**  
`200 Ok`

**Fehlerfälle:**

`400 Bad Request` – ungültige Eingabe
`404 Not Found` – keine Bilddatei mit der Id gefunden
