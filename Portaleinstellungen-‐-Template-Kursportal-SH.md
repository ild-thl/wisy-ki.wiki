# WISY@KI Portaleinstellungen am Beispiel für das Kursportal SH

Die nachfolgenden Portaleinstellungen wurden in dieser Form im Testsystem für das Kursportal SH eingesetzt um das Portal für den Einsatz der neuen WISY@KI Features vorzubereiten, und können als template dienen um ein neues Portal einzurichten. Die gezeigten Features enthalten nur diejenigen Einstellungen die für die WISY@KI Features relevant sind. Für das einrichten eines komplett neuen Portal werden eventuell weitere Einstellungen benötigt.

```
; --- Allgemeinses
; Aktiviere den WISY@KI Kern.
core=ki

; API-Key für die Durchführung von Cron-Jobs wie der maschinellen Annotation von Kompetenzen.
wisykiapikey=8lFbHdfWiVJvV4XA2o7RZPDioIwq9sWv

;portal.inframe = 1 fuer Invite-Toolcheck aktiv, erlaubt die Einbettung des Portals als IFrame in andere Seiten.

; Die ESCO-Version die als Basis für Autocomplete-Empfehlungen dienen soll.
esco.version = v1.1.2

; --- WISY@KI Redaktionsmasken Einstellungen.
wisyki=100
minrel=0.2
maxpop=10
kibot=2

; --- WISY@KI - Account
account = 0
account_url = https://invite.wb-hessen.de/account/
account_apikey = X0IDXFub061ASd9tpvYZ4U1gCE721

; --- Scout-Einstellungen

; Portal spezifische Language Strings / Texte im Scout
scout.langFilesDir = files/sh/scout/lang/

; Pfad zu den Portalspezifische Anpassungen an den HTML Templates des Scouts
scout.templatesDir = files/sh/templates/

; Scout-Filter
; Wenn manche dieser Filter nicht zur Verfügung stehen sollen, können die Namen der Filter aus der nachstehenden Liste ausgeschlossen werden.
; scout.activeFilters = CoursemodeFilter, LocationFilter, DurationFilter, FundingFilter, PriceFilter, DegreeFilter, TimeofdayFilter

; Kursempfehlungen
scout.suggestMostSkillMatches = 1
scout.suggestTopClusterMatches = 1
scout.suggestMostRelevantMatches = 1
; scout.relevantCourseCutoff hat nur eine Wirkung wenn scout.suggestMostRelevantMatches = 1
; Kurse mit einem niedrigeren Relevanz-Wert, sind keine Kandidaten für die KI-Kursempfehlung
scout.relevantCourseCutoff = 0.83
scout.maxCourseSuggestions = 10
; Wenn scout.maxSearchResults > 0, dann werden Ergebnislisten ab dieser Anzahl abgeschnitten und ein Link zur erweiterten Suche wird eingeblendet.
scout.maxSearchResults = 10

; Anzahl der initial maximal angezeigten Tätigkeitesskills.
scout.occupationSkillsCount = 10

; Glossareinträge, die im Footer des Scouts dargestellt werden können. Nur ggesetzte Parameter werden dargestellt.
scout.impressum = g2208
scout.datenschutz = g11791
scout.agb = g7831
scout.showOpenCookieButton = 1

; scout.logo muss mit einem gültigen Pfad zu einem Logo definiert werden, das im Scout Header dargestellt wird.
scout.logo = files/sh/responsiv/img/kursportal-sh-logo.png
; Anpassbarer Link für das Logo des Scouts. Standardmäßig wird auf die Homepage des Portals verlinkt. Alternativ könnte mit folgender Zeile auf den ersten Schritt des Scouts verwiesen werden.
;scout.logoLink = /scout?step=0

; Wenn der folgende Parameter gesetzt ist, wird im Scout ein Link zu einem externen Feedbacktool angezeigt.
scout.feedbackLink = https://forms.office.com/Pages/ResponsePage.aspx?id=mPcvi8q8gkaS3NOc6oL2YIMHv4itGkVKkUHcqisb_WNUOUxTVlBKUlFMWlUzVE5ZREJXQk1FRkUyWC4u

; In der Datei die bei scout.js genannt wird, kann das Standard-Verhalten des Scouts überschrieben werden, zum Beispiel um eizustellen welche Art von Schritten je Pfad angezeigt werden.
scout.js = files/sh/module/2022/custom_scout.js

; /files/sh/responsiv/responsiv-wisyki.css baut auf /files/sh/responsiv/responsiv.css auf und erweitert diese um CSS-Eigenschaften für die Anpassung der Kursübersichtsseiten an den SH-WISY@KI Scout und für das Styling der neuen Features wie den Beratungs und Fördermöglichkeitlinks in der Kursübersicht.
head.css = /files/sh/responsiv/responsiv.css, /files/sh/responsiv/responsiv-wisyki.css

; Einstellungen für die Anbietermaske
useredit.kategorieBK = (Bsp.: Pflege, Excel-Grundlagen, etc.)
useredit.kategorieSK = (Bsp.: Englisch, Französisch, Deutsch, etc.)
useredit.kategorieAK = (Bsp.: Yoga, Sport, etc.)


; Positive-Liste Förderungen: 16311 - Aktivierungsgutschein, 2827 - BAföG (Meister Techniker u.a.), 2826 - BAföG (Schüler), 16851 - BAföG (Studenten), 3207 - Bildungsgutschein, 1 - Bildungsurlaub, 831461 - DeuFöV, 9774 - Integrationskurs, 846831 - Integrationskurs für Zweitschriftlernende, 7093 - Integrationskurs (Intensivkurs), 20371 - Integrationskurs (mit Alphabetisierung), 7094 - Integrationskurs (zu speziellem Förderbedarf), 7074 - Orientierungskurs, 628 - Rehabilitation

;useredit.foerderungen = 16311, 2827, 2826, 16851, 3207, 1, 831461, 9774, 846831, 7093, 20371, 7094, 7074, 628
useredit.foerderungen = 16311, 2827, 2826, 16851, 3207, 1, 9774, 628

; Positiv-Liste Unterrichtsart: 7430 - Blended Learning, 806311 - E-Learning, 28351 - Exkursion, 7720 - Fernstudium, 17261 - Präsenzunterricht, 5469 - Sprachreisen, 1472 - Studienreisen, 3101 - Vortrag, 7639 - Web-Seminar, 858701 - Hybrid Learning

;useredit.unterrichtsarten = 7430, 806311, 28351, 7720, 17261, 5469, 1472, 3101, 7639, 858701

useredit.themaON = 1
useredit.themafrage = Welchem Thema soll Ihr Kurs zugeordnet werden?
useredit.themahauptfrage = Wählen Sie zunächst eine Haupt- und anschließend eine Unterkategorie aus.
useredit.themaunterfrage = Die angezeigten Unterkategorien variieren je nach gewählter Hauptkategorie. Sollte das passende nicht dabei sein, wählen Sie ggf. eine andere Hauptkategorie.

;Alle Lernformen im Thesaurus
useredit.lernform = 1472, 3101, 5464, 5469, 7430, 7639, 7720, 7721, 17261, 28351, 805111, 806311, 858701, 852931, 860931
;useredit.lernformhelp = Wählen Sie die Lernform Ihres Angebots aus.
;useredit.lernformfrage = In welcher Lernform wird Ihr Kurs durchgeführt?

;Anbietermaske Niveaustufen
;useredit.niveaustufenfrage = Welches Kompetenzniveau erlangen die Teilnehmenden nach Abschluss Ihres Kurses?

;Anbietermaske Kurs-Url-Titelbezeichnung
useredit.KursUrlTitel = Hier Anmelden

;Anbietermaske Nachricht an Redaktion
useredit.nachrichtRedaktion = 1

;useredit.unterrichtsartenratgeber = 

;Vom Anbieter vergebene Unterrichtsarten nur als Vorschläge:
useredit.unterrichtsartenspeichern = 0  

;Vom Anbieter Stichwoerter vergeben
useredit.stichwoerter = 14, 15, 16

;kursansicht-kachel Förderungen
useredit.kursfoerderung = Fördernavigator | https://weiterbilden-sh.de/foerdernavigator/, Aufstiegsfortbildungsförderungsgesetz | g2224, Bildungsfreistellung (Bildungsurlaub) | g2257, Bildungsgutschein (Arbeitsagentur) | g2255, Qualifizierungsoffensive WEITERBILDUNG! | g13501, Weiterbildungsbonus SH | g3337

;kursansicht-kachel Beratungsstellen
useredit.kursberatung = Weiterbildungsberatung für Bürger/innen | https://weiterbilden-sh.de/standorte-und-kontakte/, Bundesagentur für Arbeit - Berufsberatung im Erwerbsleben | https://www.arbeitsagentur.de/vor-ort/hamburg/berufsberatung-erwerbsleben, Alphabetisierung - Informations- und Beratungsstellen in SH | https://www.vhs-sh.de/thema/grundbildung/, Beratungsstellen FRAU & BERUF-berufliche Beratung für Frauen | https://www.frau-und-beruf-sh.de/unser-angebot-fuer-sie-1/, Informationen zum Fachkräfteeinwanderungsgesetz | g14261

;useredit.loginmsg=<br><h3>Willkommen im internen Bereich f&uuml;r Weiterbildungsanbieter!</h3> <br><b>Sch&ouml;n, dass Sie sich entschieden haben, Ihre Kursdaten online zu aktualisieren!</b><br><br><b>Aktualisierung: </b>Termine, Preise und Kursbeschreibungen können Sie online mit sofortiger Wirkung aktualisieren. <br><b>Neue Weiterbildungsangebote:</b> Legen Sie neue Kurse an, sind diese im Status "In Vorbereitung" und vorerst nicht im Portal sichtbar. Die Freischaltung durch die Datenredaktion erfolgt am nächsten Arbeitstag, daraufhin sind die Kurse in der Kurssuche auffindbar.<br><br><b>Eine Anleitung zur Online-Datenpflege</b> finden Sie hier als <a href="/files/sh/onlinedatenpflege.pdf" target="_blank">PDF-Download</a>.<br><br><b>Kein Passwort?</b> Sie können ein neues Passwort über die "Passwort-Vergessen"-Funktion erhalten.<br><br><b>Weitere Fragen?</b> Kontaktieren Sie uns unter 04101 / 80 89-0 oder per E-Mail <a href="mailto:kursportal@vhs-pinneberg.de">kursportal@vhs-pinneberg.de</a>. <br><br>
```