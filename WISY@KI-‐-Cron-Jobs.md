# Klassifizierung Kompetenzniveau und ESCO-Skills

## Endpunkt
/wisykisync?wisykiapikey={}&classifyLearningOutcome&userid={}

## Parameter

* wisykiapikey, string: Pflicht. API-Key der in den Portaleinstellungen hinterlegt ist.
* userid, int: Pflicht. ID des Nutzers, der als modified_by in der DB eingetragen wird.
* courseid, int: Optional. Wenn courseid gesetzt dann wird nur der Kurs mit dieser ID klassifiziert.
* doCompLevel, 0 oder 1: Optional. Standard 1. Wenn 0, dann wird das CompLevel nicht bestimmt.
* doESCO, 0 oder 1: Optional. Standard 1. Wenn 0, dann werden ESCO Kompetenzen nicht klassifiziert.
* doEmbedding, 0 oder 1: Optional. Standard 1. Wenn 0, dann werden keine Embeddings für den Kurs generiert.
* batchsize, int: Optional. Standardmäßig alle passenden Kurse. Ansonsten werden in zufälliger Reihenfolge eine fixe Menge von Kursen selektiert im Umfang von batchsize.
* asSuggestion, 0 oder 1: Optional. Standard 0. Wenn 0 dann werden klassifizierte Kompetenzen direkt mit dem Kurs verbunden und so freigegeben. Wenn 1, dann werden Kompetenzen nur als Empfehlung mit Kursen verbunden. Redaktionelle Validierung über die Redaktionsmaske ist nötig um die Kompetenzen freizugeben.
* strict, 0, 1, 2 oder 3: Optional. Standard 2. Bestimmt das Level der Zurückhaltung mit der Kompetenzen klassifiziert werden. 0 bedeutet so viele Kompetenzen wie möglich, 3 bedeutet wenige Kompetenzen mit hoher Genauigkeit.
* minrequiredscore, float: Optional. Standard 0.7. Dieser Wert bestimmt die minimale nötige Sicherheit, mit der ein Kompetenzniveau vergeben werden soll. Liegt die Sicherheit der Niveauempfehlung darunter, dann wird kein Niveau vergeben.
* onlyBeruflich, 0 oder 1: Optional, Standard 1. Wenn 1 dann werden nur Kurse klassifiziert, die das Stichwort "Berufliche Bildung" haben. Wenn 0, wird nach anderen Kriterien gefiltert.

## Beschreibung

Der Corn-Job nutzt den /chatsearcher Endpunkt um Kompetenzen basierend auf der Kursbeschreibung zu generieren.
Dieser Endpunkt nutzt ein OPENAI Sprachmodell um die Lernziele aus dem Beschreibungstext zu extrahieren.
Daher wird ein OPENAI API Key benötigt, um die voll Funktionalität des /chatsearcher Endpunktes nutzen zu können.
Der API Key muss in der admin/config/config.inc.php folgendermaßen kofiguriert werden:

```
define('OPENAI_API_KEY', 'myopenapikey');
```

Wenn der API_Key nicht existiert, wird eine einfache Vektor-suche an der vollen Kursbeschreibung durchgeführt. 
Die Vorteile /chatsearcher ohne API-Key zu nutzen sind, dass hierbei keine witeren Kosten anfallen und dass die Antwortzeit des Endpunktes wesentlich kürzer ist als mit LO-Extraktion. Dafür ist die Qualität der Ergebnisse in der Regel weniger passgenau.

# Erstellung/Aktualisierung der Vektor-Embeddings für Kurse

## Endpunkt

/wisykisync?wisykiapikey={}&updateCourseEmbeddings&userid={}

## Parameter

* wisykiapikey, string: Pflicht. API-Key der in den Portaleinstellungen hinterlegt ist.
* userid, int: Pflicht. ID des Nutzers, der als modified_by in der DB eingetragen wird.
* courseid, int: Optional. Wenn courseid gesetzt dann wird nur für den Kurs mit dieser ID ein Embedding generiert.
* batchsize, int: Optional. Standardmäßig alle passenden Kurse. Ansonsten werden in zufälliger Reihenfolge eine fixe Menge von Kursen selektiert im Umfang von batchsize.
* updateAll, bool: Optional. Wenn updateAll gesetzt ist und nicht false ist, dann werden alle Embeddings neuberechnet. Wenn updateAll nicht gesetzt ist oder auf false gesetzt ist dann werden nur fehlende Embeddings oder solche die äter sind als das date_modified Datum des Kurses neuberechnet. Wenn sich das Embedding-Modell ändert, das für die Berechnung der semantischen Ähnlichkeiten genutzt wird, dann sollten alle Embeddings neuberechnet werden, da alte Embeddings nicht mit den Embeddings von anderen Modellen kompatibel sind.
* customTime, Date String im Format wie 2023-08-26 19:02:27: Optional. Wenn ein customTime gesetzt ist, werden Embeddings neukalkuliert die älter sind als customTime, anstatt solche die äter sind als das date_modified Datums des Kurses.

## Beschreibung
Für die Generierung der KI-Kursempfehlungen anhand von semantischer Ähnlichkeit werden mittels eines Sprachmodells (instructor-large) Vektor-Embeddings von den Kursdaten und den bekannten Nutzerinformationen erstellt und mittels Cosinus-Berechnung semantisch ähnlichsten Kurse berechnet. Die Erstellung der Vektor-Embeddings muss auf dem KI-Server durchgeführt werden, da hier das benötigte Sprachmodell installiert ist und im Arbeitsspeicher des KI-Servers am Leben gehalten werden kann. Zur Berechnung der Vektorembeddings müssen alle bekannten und nützlichen Kursinformationen an den KI-Server in Textform übermittelt werden. Da es ineffizient ist diese Datenmengen bei jeder Suche im Scout für jeden gefundenen Kurs an den Server zu übermitteln und wiederholt die selben Embeddings für die selben Kurse zu berechnen, wurde ein Cron-Job und eine neue Datenbanktabelle eingerichtet, um diesen Vorgang einmal vorzubereiten und die Embeddings persistent in der Datenbank zu speichern. So muss bei der suche nur das Nutzerprofil an den Server übermittelt werden, um dafür ein passendes Vektor-Embedding zurückzuliefern. Die Embeddings für die zu empfehlenden Kurse können direkt aus der datenbank geladen werden und die Cosinus-Berechung zur Bestimmung der passensten Kurse, kann direkt auf dem WISY-Server stattfinden. Dieses Vorgehen ist weitaus effizienter und spart etwa 15 bis 120 Sekunden pro Suche im Scout. Die Embeddings werden in einer neuen Datenbanktabelle namens "kurse_embedding" gespeichert. Folgender SQL Query erstellt die Tabelle inklusiver der benötigten Spalten:

```
CREATE TABLE `kurse_embedding` (
  `kurs_id` int(11) NOT NULL,
  `embedding` longtext CHARACTER SET utf8mb4 COLLATE utf8mb4_bin NOT NULL,
  `date_modified` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP
);

ALTER TABLE `kurse_embedding`
  ADD PRIMARY KEY (`kurs_id`),
  ADD KEY `date_modified` (`date_modified`);
```

Der CronJob frägt für alle Kurse die dem folgenden Statement entsprechen ein Vektor-Embedding vom KI-Server an und speichert diese in der Datenbank.

```
WHERE k.freigeschaltet IN (1, 4) -- Freigegebene oder dauerhafte Kurse
AND (
	-- Courses without embedding or with old embedding
	ke.kurs_id IS NULL -- No embedding present
	OR ke.date_modified < k.date_modified -- Embedding older than kurs
)
AND (
	-- Courses that are relevant for the scout
	(s.tag_eigenschaften IN (0, 524288, 1048576) AND s.tag_type = 0) -- Sachstichwort OR ESCO-Kompetenz OR ESCO-Tätigkeit
	OR s.tag_id IN (288, 258, 107, 354, 350, 349) -- Sprachniveaus A1-C2
)
```
# Erstellung/Aktualisierung der Vektor-Embeddings für ESCO-Kompetenze

## Endpunkt

/wisykisync?wisykiapikey={}&updateTagEmbeddings&userid={}

## Parameter

* wisykiapikey, string: Pflicht. API-Key der in den Portaleinstellungen hinterlegt ist.
* userid, int: Pflicht. ID des Nutzers, der als modified_by in der DB eingetragen wird.
* tagid, int: Optional. Wenn tagid gesetzt dann wird nur für diesen Tag mit dieser ID ein Embedding generiert.
* batchsize, int: Optional. Standardmäßig alle passenden Tags. Ansonsten werden in zufälliger Reihenfolge eine fixe Menge von Tags selektiert im Umfang von batchsize.
* updateAll, bool: Optional. Wenn updateAll gesetzt ist und nicht false ist, dann werden alle Embeddings neu kalkuliert. Wenn updateAll nicht gesetzt ist oder auf false gesetzt ist dann werden nur fehlende Embeddings neuberechnet. Wenn sich das Embedding-Modell ändert, das für die Berechnung der semantischen Ähnlichkeiten genutzt wird, dann sollten alle Embeddings neuberechnet werden, da alte Embeddings nicht mit den Embeddings von anderen Modellen kompatibel sind.

## Beschreibung
Für die sortierung von berufsspezifischen Kompetenzen nach semantischer Passung werden mittels eines Sprachmodells (instructo-large) Vektor-Embeddings von den Stichworten erstellt und mittels Cosinus-Berechnung semantisch ähnlichsten Tags berechnet. Die Embeddings werden in einer neuen Datenbanktabelle namens "scout_stichwoerter" gespeichert. Folgender SQL Query erstellt die Tabelle inklusiver der benötigten Spalten:

```
CREATE TABLE `scout_stichwoerter` (
  `stichwort_id` int(11) NOT NULL,
  `embedding` longtext CHARACTER SET utf8mb4 COLLATE utf8mb4_bin NOT NULL,
  `search_count` INT NOT NULL DEFAULT 0
  `date_modified` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
) ENGINE=InnoDB DEFAULT CHARSET=latin1 COLLATE=latin1_german1_ci;

--
-- Indexes for table `scout_stichwoerter`
--
ALTER TABLE `scout_stichwoerter`
  ADD PRIMARY KEY (`stichwort_id`);
```

# Aktualisierung der WISY@KI spezifischen Suchtabellen

## Endpunkt

/wisykisync?wisykiapikey={}&kurseSlow

## Parameter

* wisykiapikey, string: Pflicht. API-Key der in den Portaleinstellungen hinterlegt ist.

## Beschreibung

Dieser Sync Lauf ergänzt den normalen /sync?apikey={}&kurseSlow Job. Seine Aufgabe ist es alternativ zur Tabelle x_tags_freq eine x_scout_tags_freq Tabelle zu pflegen. In dieser Tabelle wird gezählt welche Stichworte wie oft bei Kursen vorkommen die nicht nur freigegeben und dauerhaft sind, sondern neu auch zu Kursen gehören, die entweder der Kategorie "Berufliche Bildung" oder "Sprache" angehören. Diese Tabelle wird benötigt, sodass im Scout nur Stichworte auswählbar sind für die es Kurse gibt, die für den Scout relevant sind.
Dieser Job sollte immer dann ausgeführt werden, wenn sich die Stichworte von Kursen, die den Scout-relevanten Kategorien angehören mit Stichworten ergänzt wurden. Bestenfalls jede Nacht und nach jedem Aufruf des Jobs zur automatischen Kalssifikation von Kompetenzen und Niveaus.

Wenn die Tabelle x_scout_tags_freq noch nicht existiert, kann diese mit folgendem Befehl angelegt werden:

```
CREATE TABLE `x_scout_tags_freq` (
  `tag_id` int(11) NOT NULL,
  `portal_id` int(11) NOT NULL,
  `tag_freq` int(11) NOT NULL
)
```

# Empfohlene Reihenfolge zur Anwendung der Cron-Jobs

Die Reihenfolge, in welcher die Cron-Jobs aufgeruen werden sollten, gilt es zu beachten
1. Kompetenzen und Niveaus klassifizieren: /wisykisync?wisykiapikey={}&classifyLearningOutcome&userid={}&batchsize={}
2. Vektor-Embeddings für Stichworte generieren: /wisykisync?wisykiapikey={}&updateTagEmbeddings&userid={}
3. Aktualisierung der Suchtabellen von x_kurse, x_tags, etc.: /sync?apikey={}&kurseFast oder /sync?apikey={}&kurseSlow
4. Aktualisierung der Suchtabelle x_scout_tags_freq: /wisykisync?wisykiapikey={}&kurseSlow
