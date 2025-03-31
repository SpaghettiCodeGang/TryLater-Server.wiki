## Branches 

- Neue Branches werden immer vom main-Branch erstellt. Vor dem Abzweigen sollte ein aktueller Pull (git pull) durchgeführt werden.
- Branch-Namen folgen dem Schema: Tickername-<Ticketnummer> 
> Bspw: Tolles-neues-Feature-30

## Commit

- Commits bestehen aus einem Prefix, der den Typ der Änderung angibt, gefolgt von einer kurzen Beschreibung der Änderung.


| Typ         | Beschreibung                                                                 |
|--------------|------------------------------------------------------------------------------|
| `feat:`     | Neue Features oder Funktionalität, die dem Nutzer zur Verfügung stehen       |
| `fix:`      | Bugfixes – behebt Fehler im bestehenden Verhalten                            |
| `docs:`     | Änderungen an Dokumentation (z. B. JavaDoc, README, Wiki)                    |
| `style:`    | Änderungen an Formatierung, Whitespaces, Linting – **ohne** Code-Logik       |
| `refactor:` | Code-Umstrukturierungen **ohne Änderung** des Verhaltens                     |
| `test:`     | Neue oder angepasste Tests (Unit, Integration, etc.)                         |
| `chore:`    | Wartung, Build-Tools, CI/CD, Dependency-Updates – alles "Drumherum"         |


> Bspw: 

> feat: add user registration endpoint

> fix: correct email validation regex

> docs: update JavaDoc in UserService

> build: add Dockerfile for production

