# GroundTruth guidelines for Arabic
The Speczialized Information Service Middle East (FID) found it necessary to set up some GroundTruth guidelines for the start of its work, because there seemed to be no standards for Arabic OCR at the point. At the same time, the use of standardized GroundTruth is the basis for creating training data, to reach comparability and reusability, which were defined goals.
The basis for forming these rules was taken from the [OCR-D GroundTruth Guidelines](https://ocr-d.de/gt//trans_documentation/index.html), which were then fitted to the peculiarities of the Arabic script. This was especially important for ligatures, eulogies and the use of vocalization.
The Arabic script is one of the more difficult scripts for OCR and the generation of GroundTruth. This is due to the high similarity between some letter base forms which are only differentiated by diacritics (which further marks the importance of high quality scans for OCR). At the same time, the cursive script decreases the individual recognition of letters within a word, as the connecting lines may have different lengths, leading to misinterpretation. Because of that, some fonts may lead to worse OCR results.


## generation of GroundTruth
A central topic for the generation of trainable data is the creation of an exact copy of the letters shown in the pages, so there must be no "corrections" made compared to the printed version. The data is saved in UTF-8 encoding, to ensure the letters are displayed correctly.


### OCR-D Groundtruth guidelines as a basis
We concentrated on using the [Level 2 OCR-D guidelines](https://ocr-d.de/de/gt-guidelines/trans/level_2_2.html) and fit that for the special requirements of Arabic script and Arabic printing practices:
* printed peculiarities of the original are depicted as closely as possible. Grammatical peculiarities might be depicted differently due to the original print.
  * e.g. the original tanwīn in accusative with *-an* nunation is printed on top of the consonant according to grammatics books, but is printed above the alif in modern prints.
  * The ligature *lām-alif* (originally, the left line is the lām and the right the alif, so the šadda should be on the left line. This does not occur in modern orthography anymore, but sometimes still occurs.)
* The interpretation of letters is oriented at its use in the language and writing system.
* Ligatures are split into their singular letters. Exceptions are special ligatures like الله, which are generated automatically and cannot be broken up.
* Spaces are only used to separate words.
* Punctuation marks are recorded as an extra unit. The error rate is relatively high if they are attached to the word before them, because commas are often recognized as hamza, which may change the meaning of a word.
* In general: If unicode letters are available, they must be used.

### numbers, brackets and decorative elements
The depiction of numbers, brackets and decorative elements was problematic due to different factors:
* Superscript numbers and brackets are hard to differentiate from vocalization.
  * are recorded as regular text to better differentiate, even though this may decrease recognition rates.
* Numbers appear as Arabic as well as Indian numbers and are transcripted according to the print. This doubles the numbers within the model.
* Brackets are transcribed as they are. Decorative brackets are transcribed with the according unicode letter.


## model training
### workflow
* image preprocessing with Gimp (binarization, image layout)
* generation of ALTO files with [Tesseract](https://github.com/tesseract-ocr/tesseract)
* postcorrection of ALTO files using [Transkribus](https://transkribus.eu/) and generation of PAGE-XML files, usable for the model training
* automated generation of line images and texts for model training
  * Transkribus is used to correct the line and word boxes, so automated cutting creates less errors.
* Problems when generating text: Transkribus always sets the *reading order* from left to right. For RTL languages, this means all the words are mirrored the wrong way. The reading order has to be corrected before training can be done.
* The recognition rate of Arabic letters in Tesseract is already quite good with the standard model (based on texts from the 20th century). Vocalization, punctuation and numbers are not recognized well, though, decreasing the overall recognition rates.
  * commas and brackets are often recognized as Hamzas
  * As Arabic is a consonant script, wrong vocalization can possibly lead to a wrong meaning of the text (e.g. active/passive)
  * wrong recognition of numbers leads to problems with the order of footnotes etc.
* To train recognition specifically, these items are recognized as singular entities
  * question: Can exact transcription of singular letters increase automatic recognition?
