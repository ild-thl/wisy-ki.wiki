# Anbietermaske WISY@KI Parametereinstellungsmöglichkeiten

In dieser Dokumentation werden die neuen Möglichkeiten für die Parameteranpassung in der Anbietermaske aufgelistet. Dabei können die Texte individuell angepasst und bestimmte Bereiche der Maske deaktiviert werden. Viele Parameter verfügen bereits über einen grundlegenden Text und müssen nicht erneut aufgerufen werden, sofern dieser für das jeweilige Portal ausreichend ist. Portale, die eigene Texte für bestimmte Parameter festlegen möchten, müssen diese explizit aufrufen. ("Parameter-Bezeichnung= Eigenen Text hier!") In Bereichen, in denen ein Portal keinen Text haben möchte, muss der entsprechende Parameter ebenfalls aufgerufen und leer gesetzt werden. ("Parameter-Bezeichnung=") In der folgenden Tabelle werden die Parameter und ob diese Bereits ein Basic Text haben oder gesetzt werden müssen.

### ;Anbietermaske Kategorie 
### ;Beispiel-Texte zur der Hilfe


***

| Parameter-Bezeichnung | Basic Text vorhanden und kann geändert werden | Test muss gesetzt werden |
| --- | --- | --- |
| useredit.kategoriehelp | X | X | 

| Command | Description |
| --- | --- |
| `git status` | List all *new or modified* files |
| `git diff` | Show file differences that **haven't been** staged |