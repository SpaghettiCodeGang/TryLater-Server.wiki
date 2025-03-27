## Übersicht

| Methode | Pfad                | Beschreibung                            |
|---------|---------------------|-----------------------------------------|
| GET     | /api/group          | Gruppen des Nutzers abrufen             |
| GET     | /api/group/[id}     | Gruppe des Nutzers nach id abrufen      |
| POST    | /api/contact        | Neue Kontaktanfrage stellen             |
| PATCH   | /api/contact/{id}   | Kontaktanfrage annehmen oder blockieren |
| DELETE  | /api/contact/{id}   | Kontakt oder Anfrage löschen            |

---

## Details

### 1. GET /api/group

**Beschreibung:**  
Liefert alle Gruppen des angemeldeten Nutzers.

**Antwort:**  
`200 OK`

```json
[
  {
    "groupId": "abc123",
    "groupName": "group123",
    "groupOwner": "max123",
    "imgId": "abc123"
  }
]
```

### 2. GET /api/group/{id}

**Beschreibung:**  
Liefert eine bestimmte Gruppe zurück.

**Antwort:**  
`200 OK`

```json
{
  "groupId": "abc123",
  "groupName": "group123",
  "groupOwner": "max123",
  "imgId": "abc123"
}

```

### 3. POST /api/group

**Beschreibung:**  
Erstellt eine neue Gruppe.

**Request Body:**

```json
{
  "groupName": "group123",
  "imgId": "abc123"
}
```

**Antwort:**  
`201 CREATED`

**Fehlerfälle:**

`400 Bad Request` – ungültige Eingabe

`404 Not Found` – User nicht gefunden

`409 Conflict` – Kontakt existiert bereits

### 4. PATCH /api/contact/{id}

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
  "message": "Der Kontakt wurde erfolgreich angenommen."
}
```

### 5. DELETE /api/contact/{id}

**Beschreibung:**  
Löscht einen bestehenden Kontakt. Wird auch verwendet um Kontaktanfragen abzulehnen. 

**Antwort:**  
`204 NO CONTENT`
