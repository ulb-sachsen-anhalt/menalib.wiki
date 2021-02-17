# GroundTruth guidelines for Arabic
The Speczialized Information Service Middle East (FID) found it necessary to set up some GroundTruth guidelines for the start of its work, because there seemed to be no standards for Arabic OCR at the point. At the same time, the use of standardized GroundTruth is the basis for creating training data, to reach comparability and reusability, which were defined goals.
The basis for forming these rules was taken from the [OCR-D GroundTruth Guidelines](https://ocr-d.de/gt//trans_documentation/index.html), which were then fitted to the peculiarities of the Arabic script. This was especially important for ligatures, eulogies and the use of vocalization.
The Arabic script is one of the more difficult scripts for OCR and the generation of GroundTruth. This is due to the high similarity between some letter base forms which are only differentiated by diacritics (which further marks the importance of high quality scans for OCR). At the same time, the cursive script decreases the individual recognition of letters within a word, as the connecting lines may have different lengths, leading to misinterpretation. Because of that, some fonts may lead to worse OCR results.


## generation of GroundTruth
A central topic for the generation of trainable data is the creation of an exact copy of the letters shown in the pages, so there must be no "corrections" made compared to the printed version. The data is saved in UTF-8 encoding, to ensure the letters are displayed correctly.


### OCR-D Groundtruth guidelines as a basis
We concentrated on using the [Level 2 OCR-D guidelines](https://ocr-d.de/de/gt-guidelines/trans/level_2_2.html) and fit that for the special requirements of Arabic script and Arabic printing practices:

* Drucktechnische Gegebenheiten des Originals werden soweit möglich wiedergegeben. Allerdings werden auch abhängig vom Druck grammatikalische Sachverhalte unterschiedlich dargestellt.
  * So wird bspw. das Tanwīn im Akkusativ mit der Nunation *-an* nach einschlägigen Grammatiklehrbüchern über dem Konsonanten gedruckt, in modernen Drucken hingegen befindet diese sich über dem Alif.
  * Die Ligatur *lām-alif* (ursprünglich ist der linke Schaft das lām und der rechte alif, so dass bei Dopplung des lām das šadda auf dem linken Schaft liegen sollte. In der modernen Orthographie ist dies weitgehend hinfällig, wird aber teilweise doch noch dargestellt.
* Die Interpretation von Zeichen orientiert sich an ihrem Gebrauch im Sprach- und Schriftsystem.
* Ligaturen werden in ihre Einzelbuchstaben aufgespalten. Ausnahme bilden besondere Ligaturen wie الله, die automatisch generiert werden und nicht aufgebrochen werden können.
* Leerzeichen werden ausschließlich zur Trennung von Wörtern verwendet.
* Satzzeichen werden als eigene Einheit erfasst. Die Fehlerquote bei der Anbindung an das vorhergehende Wort ist recht hoch, da z.B. Kommata dann häufig als Hamza interpretiert werden, was den Wortsinn verfälschen kann.
* Allgemein gilt: Sind Unicode-Zeichen vorhanden, sollten diese zur Darstellung verwendet werden.

### Zahlen, Klammern und Schmuckelemente
Die Darstellung von Zahlen, Klammern und Schmuckelemente erwies sich als problematisch, da hier verschiedene Faktoren aufeinander treffen:
* Hochgestellte Zahlen und Klammern sind bei sehr kleinem Druck schlecht von Vokalisierungszeichen unterscheidbar.
  * Für die Erfassung und zur Unterscheidung werden sie in den Fließtext aufgenommen, dies verringert aber ggf. die Erkennungsrate.
* Zahlen tauchen sowohl als arabische wie auch als indische Zahlen auf und werden entsprechend der Vorlagenform erfasst - dadurch verdoppelt sich aber die Menge der Zahlzeichen.
* Klammern werden als solche erfasst, Schmuckklammern werden gesondert aufgenommen, da es hierfür ein eigenes Unicode-Zeichen gibt.

## Modelltraining
### Workflow
* Bildbearbeitung mit Gimp (Binarisierung, Bildausrichtung)
* Erstellung der ALTO-Dateien mithilfe von [Tesseract](https://github.com/tesseract-ocr/tesseract)
* Nachkorrektur der ALTO-Daten in [Transkribus](https://transkribus.eu/) und Erzeugung von Daten im PAGE-XML-Format, die für das Modelltraining benutzt werden können.
* automatisierte Erzeugung von zeilenweisen Bildern und Texten für das Training
  * hierfür werden in Transkribus auch die Zeilen- und Wortboxen nachkorrigiert, so dass ein automatisches Schneiden möglichtst wenig Fehler produziert
  * Problem beim Erstellen des Textes: Transkribus ordnet die *Reading Order* immer von links nach rechts. Damit sind für linksläufige Schriften die Wörter spiegelverkehrt angeordnet. Bevor ein Training erfolgen kann, muss die Reading Order also angepasst werden.
* Die Erkennungsrate von Buchstaben ist in Tesseract bereits mit vorhandenen Modellen recht gut (auf Basis von Texten aus dem 20. Jh.). Vokalisierungen, Satzzeichen und Zahlen werden hingegen nur schlecht erkannt, wodurch die Gesamtgenauigkeit sinkt.
  * Kommata werden häufig als Hamzas erkannt, ebenso wie Klammern.
  * Da es sich bei Arabisch um eine Konsonantenschrift handelt, kann eine fehlerhaft interpretierte Vokalisation, wenn vorhanden, zu einer falschen Lesart führen und dadurch den Textsinn verfälschen (z.B. aktiv/passiv).
  * Eine falsche Darstellung von Zahlen führt zu Problemen bei der Zuordnung von Fußnoten und Anmerkungen.
* Um diese Erkennung gezielt zu trainieren werden diese Zeichen daher zunächst vollständig als eigene Entität erfasst.
  * Fragestellung: Kann durch die exakte Transkription einzelner Zeichen die automatische Erkennung verbessert werden?
