# Aufbau
* Server-seitig
	* wisyki-scout-renderer-class.inc.php - Verarbeitet Anfrage an /scout, liefert head, link, script, header und footer html aus.
	* wisyki-scout-search-class.inc.php - Scout-Suche, Generierung der Kursvorschläge, Erweiterung von WISY_INTELLISEARCH_CLASS
	* wisyki-sync-renderer-class.inc.php - Definition von Cron-Jobs zur Klassifikation von Kompetenzen und Kompetenzeniveaus und Berechnung von Embeddings für Kursbeschreibungen
* Client-seitig
	* core51/wisyki/css/scout.css - Css Dateien für den Scout
	* core51/wisyki/js/
		* main.js - Einstiegspunkt für den Scout. Initialisiert die benötigten Klassen.
		* scout.js - Bibliothek aller Klassen die im Scout Anwendung finden.
			* Account - Account-Verwaltung, Schnittstelle zu LocalStorage und in der DB gespeicherte Daten
			* Scout - Steuert und initialisiert Pfade
			* Path - Steuert und initialisiert die dem Pfad zugeortneten Scout-Schritte
				* OccupationPath - Pfad der Schritte definiert, die die Auswahl einer Tätigkeit einbeziehen
				* SkillPath - Pfad der Schritte definiert die, die Auswahl von Kompetenzen in den Vorfergrund stellt ohne Tätigkeitswahl
			* Step - Oberklasse für Scout-Schritte, rendert Interaktionselemente eines Schrittes
				* PathStep - Wahl zwischen den verfügbaren Pfaden
				* OccupationStep - Tätigkeitswahl
				* OccupationSkillsStep - Auwahl von berufsspezifischen Kompetenzen
				* SkillsStep - Suche und Auswahl von Kompetenzen (nicht berufsspezifisch)
				* LevelGoalStep - Auswahl des Lerziels je ausgewähltem Skill
				* CourseListStep - Ansicht und Filterung der erzeugten Kursvorschläge
			* Filter - Oberklasse für Filter, die zur Filterung der Kursvorschlägen Anwendung finden
				* CheckboxFilter Oberklasse für Filter, die nur Checkboxen nutzen
					* CoursemodeFilter
					* Timeofday Filter
					* FundingFilter
				* LocationFilter - Autocomplete-Suche nach Orten, Postleitzahlen und Radio-Wahl eines Umkreises
				* PriceFilter - Radio-Wahl von Preisgrenzen
			* FilterMenu - Menü, das alle Filter rendert und die Interaktion mit den Kursvorschlägen steuert
			* Autocompleter - Logik für Autocomplete-Felder, standardmäßig werden Kompetenzen und oder Tätigkeiten vorgeschlagen und wählbar gemacht.
				* LocationAutocompleter - Erweiterung der Autocompleter Klasse für Vorschläge zu Orten und Postleitzahlen, die WISY bekannt sind
			* Lang - Schnittstelle zu Language-Strings in core51/wisyki/lang/
	* core51/wisyki/lang/de.json - Deutsche Language-Strings
	* core51/wisyki/templates/ - Verzeichnis aller HTML/Mustache-Templates, die von den Scout-Klassen zum Rendern von HTML genutzt werden
	* files/sh/module/2022
		* custom_scout.js Portalspezifische Änderungen am Kern-Scout, umsetzbar durch das Überschreiben von Scout-Klassen
		* sh_scout.css Portalspezifische CSS-Regeln überschreiben css/scout.css
# Portaleinstellungen - Beispiele:
* scout.logo = files/sh/responsiv/img/kursportal-sh-logo.png
* scout.css = files/sh/module/2022/sh_scout.css
* scout.js = files/sh/module/2022/custom_scout.js