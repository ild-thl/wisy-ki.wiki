# Anbietermaske WISY@KI Parametereinstellungsmöglichkeiten

In dieser Dokumentation werden die neuen Möglichkeiten für die Parameteranpassung in der Anbietermaske aufgelistet. Dabei können die Texte individuell angepasst und bestimmte Bereiche der Maske deaktiviert werden. Viele Parameter verfügen bereits über einen grundlegenden Text und müssen nicht erneut aufgerufen werden, sofern dieser für das jeweilige Portal ausreichend ist. Portale, die eigene Texte für bestimmte Parameter festlegen möchten, müssen diese explizit aufrufen. 
```
Parameter-Bezeichnung= Eigenen Text hier!
```

In Bereichen, in denen ein Portal keinen Text haben möchte, muss der entsprechende Parameter ebenfalls aufgerufen und leer gesetzt werden.
 
```
Parameter-Bezeichnung=
```

In der folgenden Tabellen werden die Parameter und ob diese Bereits ein Basic Text haben oder gesetzt werden müssen gezeigt.

### Anbietermaske Stichwortvorschläge direkt ohne Redaktion speichern
;Stichwortvorschläge direkt ohne Redaktion speichern
| Parameter-Bezeichnung | direkt speichern | redaktion schaut drauf |
| --- | --- | --- |
| useredit.suggestionKompetenzen | useredit.suggestionKompetenzen=0 | useredit.suggestionKompetenzen=1 |

### Anbietermaske Kategorie 
;Beispiel-Texte zur der Hilfe

| Parameter-Bezeichnung | Basic Text vorhanden und kann geändert werden | Text kann gesetzt werden |
| --- | --- | --- |
| useredit.kategoriehelp | X |  | 


;Beispiel-Texte zu der jeweiligen Kategorie
| Parameter-Bezeichnung | Basic Text vorhanden und kann geändert werden | Text kann gesetzt werden |
| --- | --- | --- |
| useredit.kategorieBK |  | X | 
| useredit.kategorieSK |  | X | 
| useredit.kategorieAK |  | X | 

### Anbietermaske Titel
;Beispielt-Texte im Eingabefeld
| Parameter-Bezeichnung | Basic Text vorhanden und kann geändert werden | Text kann gesetzt werden |
| --- | --- | --- |
| useredit.courseTitlePH | X |  | 

### Anbietermaske Beschreibung
;Beispielt-Texte im Eingabefeld
| Parameter-Bezeichnung | Basic Text vorhanden und kann geändert werden | Text kann gesetzt werden |
| --- | --- | --- |
| useredit.courseDesciptionExample | X |  | 

### Anbietermaske Lernziel
;Beispielt-Texte zur Hilfe
| Parameter-Bezeichnung | Basic Text vorhanden und kann geändert werden | Text kann gesetzt werden |
| --- | --- | --- |
| useredit.learninggoalhelp | X |  | 

;Beispielt-Texte im Eingabefeld
| Parameter-Bezeichnung | Basic Text vorhanden und kann geändert werden | Text kann gesetzt werden |
| --- | --- | --- |
| useredit.learninggoalExample | X |  | 

### Anbietermaske Thema
;Thema Ein-/Ausschalten
| Parameter-Bezeichnung | Einschalten |
| --- | --- |
| useredit.courseTopicStatus | useredit.courseTopicStatus=1 |

;Beispielt-Texte zur Hilfe
| Parameter-Bezeichnung | Basic Text vorhanden und kann geändert werden | Text kann gesetzt werden |
| --- | --- | --- |
| useredit.courseTopichelp | X |  | 

;Beispielt-Texte zu Allgemeinen-, Hauptthema- und Unterthemafragen
| Parameter-Bezeichnung | Basic Text vorhanden und kann geändert werden | Text kann gesetzt werden |
| --- | --- | --- |
| useredit.courseTopicQuestion | X |  | 
| useredit.courseMainTopicQuestion | X |  | 
| useredit.courseSubTopicQuestion | X |  | 

### Anbietermaske Niveaustufe nach Kurs bearbeiten möglich
;Niveaustufe nach Kurs bearbeiten möglich Ein-/Ausschalten
| Parameter-Bezeichnung | Einschalten | Ausschalten |
| --- | --- | --- |
| useredit.niveaustufenEdit | useredit.niveaustufenEdit=1 | useredit.niveaustufenEdit=0 |

### Anbietermaske Niveaustufe
;Beispielt-Texte zur Hauptfrage und Niveaustufenbezeichnungen und Empfehlungestext
| Parameter-Bezeichnung | Basic Text vorhanden und kann geändert werden | Text kann gesetzt werden |
| --- | --- | --- |
| useredit.niveaustufenfrage | X |  | 
| useredit.niveauA | X |  | 
| useredit.niveauB | X |  | 
| useredit.niveauC | X |  | 
| useredit.recommandationtxt | X |  | 

### Anbietermaske Stichwortvorschläge
;Stichwortvorschläge Ein-/Ausschalten
| Parameter-Bezeichnung | Einschalten |
| --- | --- |
| useredit.keywordSuggestionStatus | useredit.keywordSuggestionStatus=1 |

;Beispielt-Texte zur Hilfe
| Parameter-Bezeichnung | Basic Text vorhanden und kann geändert werden | Text kann gesetzt werden |
| --- | --- | --- |
| useredit.keywordSuggestionhelp | X |  |

;Beispielt-Texte für Stichwörter, Kompetenzen und Auto. Generierung von Kompetenzen
| Parameter-Bezeichnung | Basic Text vorhanden und kann geändert werden | Text kann gesetzt werden |
| --- | --- | --- |
| useredit.keywordSuggestionExample | X |  |
| useredit.keywordSuggestionEscoExample | X |  |
| useredit.keywordSuggestionEscoQuestion | X |  |

### Anbietermaske Lernform/Unterrichtsart nach Kurs bearbeiten möglich
;Lernform/Unterrichtsart nach Kurs bearbeiten möglich Ein-/Ausschalten
| Parameter-Bezeichnung | Einschalten | Ausschalten |
| --- | --- | --- |
| useredit.lernformEdit | useredit.lernformEdit=1 | useredit.lernformEdit=0 |

### Anbietermaske Lernform/Unterrichtsart
;Beispielt-Texte zur Hilfe
| Parameter-Bezeichnung | Basic Text vorhanden und kann geändert werden | Text kann gesetzt werden |
| --- | --- | --- |
| useredit.learningformhelp | X |  | 

;Beispielt-Texte zur Frage
| Parameter-Bezeichnung | Basic Text vorhanden und kann geändert werden | Text kann gesetzt werden |
| --- | --- | --- |
| useredit.learningformQuestion | X |  | 

### Anbietermaske Förderungen nach Kurs bearbeiten möglich
;Förderungen nach Kurs bearbeiten möglich Ein-/Ausschalten
| Parameter-Bezeichnung | Einschalten | Ausschalten |
| --- | --- | --- |
| useredit.foerderungenEdit | useredit.foerderungenEdit=1 | useredit.foerderungenEdit=0 |

### Anbietermaske Förderungen
;Beispielt-Texte zur Hilfe
| Parameter-Bezeichnung | Basic Text vorhanden und kann geändert werden | Text kann gesetzt werden |
| --- | --- | --- |
| useredit.fundinghelp | X |  | 

;Beispielt-Texte zur Frage
| Parameter-Bezeichnung | Basic Text vorhanden und kann geändert werden | Text kann gesetzt werden |
| --- | --- | --- |
| useredit.fundingQuestion | X |  | 

### Anbietermaske Nachricht an Redaktion
;Nachricht an Redaktion Ein-/Ausschalten
| Parameter-Bezeichnung | Einschalten |
| --- | --- |
| useredit.nachrichtRedaktion | useredit.nachrichtRedaktion=1 |

