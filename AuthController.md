## Übersicht

| Methode | Pfad                | Beschreibung                            |
|---------|---------------------|-----------------------------------------|
| POST    | /api/auth/login     | Benutzer am System anmelden             |
| POST    | /api/auth/logout    | Benutzer am System abmelden             |

---

## Details

### 1. POST /api/auth/login

**Beschreibung:**  
Der Benutzer kann sich entweder mit seinem Benutzernamen oder seiner Email-Adresse und seinem Passwort am System Authentifizieren. Das System übertragt, zur Authentifizierung weiterer Anfragen, einen JSON Web Token (JWT) in einem HTTP Only Cookie an den Nutzer.

**Request Body:**

```json
{
  "loginName": "max123 | max@123.de",
  "password": "abc123"
}
```

**Antwort:**  
`200 OK`

```json
{
  "id": "abc123",
  "userName": "max123",
  "displayName":  "max456",
  "email": "max@123.de",
  "imgId": "abc123"
}
```

**Fehlerfälle:**

`400 Bad Request` – ungültige Eingabe

`404 Not Found` – Name oder Passwort ungültig.

### 2. POST /api/auth/logout

**Beschreibung:**  
Der Benutzer kann sich vom System abmelden.

**Antwort:**  
`204 NO CONTENT`
