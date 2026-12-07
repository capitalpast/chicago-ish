# Chicago-Zitate maschinell korrekt erzeugen: das Regelwerk

Ein Chicago-Skill braucht im Kern **eine einzige Element-Grammatik, die in fünf Ausgabeformen gerendert wird**: Vollnote, Kurznote, Bibliografieeintrag, Author-Date-Klammerzitat und Referenzlisteneintrag. Beide Chicago-Systeme „use the same style for author names, titles, and other citation elements“. Sie unterscheiden sich nur darin, wo das Jahr steht und ob Kommas oder Punkte die Elemente trennen ([CMOS Quick Guide](https://www.chicagomanualofstyle.org/tools_citationguide.html)). Die 18. Auflage (2024) ändert gegenüber der 17. (2017) vor allem fünf Regeln, die ein Generator kennen muss. **Der Verlagsort entfällt** (Ausnahme: Bücher vor 1900). **Monat oder Jahreszeit bei Zeitschriften entfallen.** **„et al.“ greift in Noten schon ab drei Autor:innen.** Im Literaturverzeichnis gilt **„bis sechs nennen, ab sieben die ersten drei + et al.“**. Und **der 3-em-Strich für wiederholte Namen ist abgeschafft** ([CMOS What's New](https://www.chicagomanualofstyle.org/help-tools/what-s-new.html)). Für Primärquellen liefert der Library-of-Congress-Leitfaden eine brauchbare Checkliste, welche Elemente zu erfassen sind. Seine Formatierung ist aber kein verlässliches CMOS. Für KI-Inhalte gilt CMOS 18 §14.112: Nachweis in Fußnote oder Fließtext, ein Eintrag im Verzeichnis nur bei öffentlichem Teilen-Link. Berlin Universities Publishing (BUP) übernimmt diese Kernregel und ergänzt Offenlegungspflichten. Wichtig vorab: Die offiziellen Quick-Guide-Unterseiten der 18. Auflage sind hinter einem Login. Einige 18.-Auflage-Formen unten sind deshalb aus 17.-Auflage-Originaltext plus offiziellen Änderungsregeln **rekonstruiert** und als solche markiert.

Konvention in diesem Bericht: In Code-Blöcken steht `*…*` für Kursivsatz. Typografische Anführungszeichen (“ ” ’) und Halbgeviertstriche (–) sind wie in den Quellen übernommen. In Vollnoten ist die Notennummer weggelassen.

## Drei Quellen, ungleich belastbar: was wörtlich belegt und was rekonstruiert ist

Der **CMOS Citation Quick Guide** ist die Primärquelle für die Standardtypen. Öffentlich zugänglich ist allerdings nur die Landingpage. Die Unterseiten für Notes-Bibliography (citation-guide-1.html) und Author-Date (citation-guide-2.html) leiteten am 3.12.2026 per 302 auf einen Login um ([N-B-Unterseite](https://www.chicagomanualofstyle.org/tools_citationguide/citation-guide-1.html), [A-D-Unterseite](https://www.chicagomanualofstyle.org/tools_citationguide/citation-guide-2.html)). Der Wortlaut stammt deshalb aus vier Spiegelungen. Ein vollständiger Ausdruck der 17. Auflage liegt auf eScholarship ([eScholarship 17th](https://escholarship.org/cms-assets/20396e6ba4c46bd334a4c8519ffe3ed0ff04782b966a7658f1409c2cebc9c015)). Zwei LibGuides geben die Quick-Guide-Beispiele in der Fassung der 18. Auflage wieder, also ohne Verlagsort und ohne Monat ([UCO](https://library.uco.edu/c.php?g=1438755&p=10684258); [Hagerstown CC](https://hagerstowncc.libguides.com/Citations/chicago-18)). Dazu kommt eine Author-Date-Wiedergabe der 17. Auflage ([CSCC](https://library.cscc.edu/chicago/authordate)). Die 18. Auflage hat die Beispielquellen erkennbar beibehalten (Smith, Grazer & Fishman, Thoreau, Lahiri, Satterfield, Keng et al., Bay et al. usw.). Sichtbar geändert hat sie nur die Punkte, die die offizielle Änderungsliste nennt. Wo beide 18er-Spiegel übereinstimmen, gilt eine Form als bestätigt. Wo sie nur per Regel abgeleitet ist, steht **[rekonstruiert]**. Die UCO-Fassung enthält lokale Fehler, die ein Skill nicht übernehmen darf: „Keng, et al,“ in einer Kurznote und einen Bay-Eintrag mit allen neun Namen samt Monat.

Der **Library-of-Congress-Leitfaden** existiert in zwei Fassungen. Version A (/programs/teachers/…) zitiert ausdrücklich CMOS **15. Auflage** (§17.270 usw.) ([LOC A](https://www.loc.gov/programs/teachers/getting-started-with-primary-sources/citing/chicago/)). Version B (/teachers/usingprimarysources/chicago.html) ist auf die **18. Auflage** umetikettiert (§14.161, 14.104 usw.). Sie hat Abrufdaten vom „September 26, 2025“ und vollständige loc.gov-URLs ([LOC B](https://www.loc.gov/teachers/usingprimarysources/chicago.html)). Beide Fassungen geben nur **einen einzigen Eintragstyp in invertierter Namensform**. Sie unterscheiden nicht zwischen Fußnote und Bibliografie und bieten keine Kurznote. Mehrere Beispiele aus B ließen sich nur aus Fragmenten zusammensetzen.

Die **BUP-Handreichung** zu KI ist wörtlich gut belegt. Sie hat jedoch kleine Interpunktionsfehler, die ein Generator normalisieren statt kopieren sollte ([BUP EN Chicago](https://www.berlin-universities-publishing.de/en/ueber-uns/policies/ki-leitlinie/ki-handreichung/chicago.html)). Der Paragraf CMOS 18 §14.112 selbst ist paywalled. Sein Wortlaut stammt aus Universitätsleitfäden, die ihn zitieren ([Brandeis](https://guides.library.brandeis.edu/citeai/chicago); [McMaster](https://libguides.mcmaster.ca/cite-gen-ai/chicago)).

## Fünf Ausgabeformen folgen einer Grammatik aus Kommas, Punkten und Klammern

### Formgrammatik

Die **Vollnote** nennt den Namen in natürlicher Reihenfolge und trennt alle Elemente durch **Kommas**. Die Publikationsangaben stehen **in runden Klammern**. Die Seitenzahl folgt ohne „p.“, DOI/URL oder Datenbank stehen am Ende, abgeschlossen mit Punkt. Der **Bibliografieeintrag** invertiert **nur den ersten Namen** und trennt die Hauptelemente durch **Punkte**. Klammern um die Verlagsangaben gibt es dort nicht. Eine Seitenzahl erscheint nur als Gesamtumfang bei Artikeln (bei Kapiteln optional). Die **Kurznote** besteht aus Nachname, Kurztitel und Seite. Der Kurztitel hat höchstens etwa vier Wörter, ein einleitender Artikel fällt weg (*A Curious Mind* → *Curious Mind*, *The Chicago Guide to Fact-Checking* → *Fact-Checking*). Der **Referenzlisteneintrag** (Author-Date) entspricht dem Bibliografieeintrag, nur wandert das **Jahr direkt hinter den Namen**. Das **Klammerzitat** lautet `(Author Year, page)`, **ohne Komma zwischen Name und Jahr** und vor dem Satzpunkt ([UCO](https://library.uco.edu/c.php?g=1438755&p=10684258); [Trinity A-D 18th](https://lib.trinity.edu/wp-content/uploads/2025/04/18th-Edition_Chicago_Author_Date-Style.pdf)).

| Form | Muster (Buch) |
|---|---|
| Vollnote | `Firstname Lastname, *Title: Subtitle* (Publisher, Year), page.` |
| Kurznote | `Lastname, *Short Title*, page.` |
| Bibliografie | `Lastname, Firstname. *Title: Subtitle*. Publisher, Year.` |
| Referenzliste | `Lastname, Firstname. Year. *Title: Subtitle*. Publisher.` |
| Klammerzitat | `(Lastname Year, page)` |

### Kursiv, Anführungszeichen, recte

**Kursiv** stehen eigenständige Werke: Bücher, Zeitschriften, Zeitungen, Magazine, Sendungen und Podcasts. In **Anführungszeichen** stehen Teile und unveröffentlichte Werke: Artikel, Kapitel, Hochschulschriften, Webseiten-Titel und Social-Media-Posts. **Recte ohne Auszeichnung** stehen Website-Namen und Betreiber (Yale University, Privacy & Terms), Datenbanknamen (ProQuest Ebrary, Project MUSE) und Formatangaben (Kindle). Werktitel innerhalb eines Titels behalten ihre eigene Auszeichnung: `“Livy and the *Pax Deum*”`, `“*King Lear* and Its Folktale Analogues”`. Bei Periodika entfällt ein führendes „The“ (*New Yorker*, *New York Times*) ([UCO](https://library.uco.edu/c.php?g=1438755&p=10684258); [eScholarship 17th](https://escholarship.org/cms-assets/20396e6ba4c46bd334a4c8519ffe3ed0ff04782b966a7658f1409c2cebc9c015)). Bei verschachtelten Anführungszeichen wird das innere Paar einfach gesetzt (`“From ‘F-Bomb’ to ‘Photobomb,’ …”`). Komma und Punkt stehen nach amerikanischer Regel **innerhalb** der schließenden Anführungszeichen.

### Herausgeber, Übersetzer, Großschreibung

In Noten stehen abgekürzt **„ed.“ / „eds.“ / „trans.“**. In der Bibliografie werden sie ausgeschrieben: **„Edited by“ / „Translated by“**. Steht der Herausgeber an Autorposition, wird er abgekürzt: `D’Agata, John, ed.` beziehungsweise `Kurland, Philip B., and Ralph Lerner, eds.` ([Hagerstown CC](https://hagerstowncc.libguides.com/Citations/chicago-18)). Zusätze wie „accessed“, „last modified“ oder „filmed“ beginnen in Noten klein und nach einem Punkt in der Bibliografie groß.

### Namen und „et al.“

Die wichtigste Neuerung der 18. Auflage betrifft mehrere Autor:innen. Wörtlich: „Bibliography entries list up to six authors. For more than six, the first three are listed, followed by ‘et al.’ Notes and author-date citations list up to two authors, and ‘et al.’ follows the first author when there are more than two.“ (§13.23, §13.107) ([CMOS What's New](https://www.chicagomanualofstyle.org/help-tools/what-s-new.html); bestätigt von [Widener](https://widener.libguides.com/Chicago18/New)). In der 17. Auflage galt „et al.“ in Noten und im Text **ab vier** Personen. In Bibliografie und Referenzliste wurden **bis zu zehn** Personen genannt, ab elf die ersten sieben plus et al. ([CSCC](https://library.cscc.edu/chicago/authordate)).

| Anzahl | Note / Klammerzitat (18.) | Bibliografie / Referenzliste (18.) | 17. Aufl. Note | 17. Aufl. Bibliografie |
|---|---|---|---|---|
| 1 | Smith | Smith, Zadie. | gleich | gleich |
| 2 | Grazer and Fishman | Grazer, Brian, and Charles Fishman. | gleich | gleich |
| 3 | Keng et al. | alle drei, `…, and Peter F. Orazem.` | alle drei | alle drei |
| 4–6 | Erste/r et al. | alle | Erste/r et al. | alle |
| 7–10 | Erste/r et al. | erste drei + `et al.` | Erste/r et al. | alle |
| 11+ | Erste/r et al. | erste drei + `et al.` | Erste/r et al. | erste sieben + et al. |

Hier gibt es einen **offenen Konflikt**. Hagerstown druckt für die 18. Auflage die Keng-Kurznote noch mit drei Namen (`Keng, Lin, and Orazem, “Expanding College Access,” 23.`). Wörtlich gelesen verlangt §13.23 aber `Keng et al.`. Der Skill sollte die wörtliche 18er-Regel umsetzen, also „et al.“ ab drei Personen auch in der Vollnote, und den Punkt als zu prüfen kennzeichnen. Ob vor „et al.“ in der Bibliografie ein Komma steht (`Barrett, et al.`), ist aus keinem 18er-Quick-Guide-Beispiel belegt. Das Komma folgt der Reihen-Konvention und ist **[rekonstruiert]**. Namen in ostasiatischer Reihenfolge werden nicht invertiert (§13.75) ([CMOS What's New](https://www.chicagomanualofstyle.org/help-tools/what-s-new.html)). Wiederholte Autorennamen werden in Bibliografie und Referenzliste **ausgeschrieben** statt durch „———“ ersetzt (§13.72, §13.113).

### DOI, URL, Abrufdatum und Ort

Die Rangfolge ist eindeutig: **DOI als `https://doi.org/…`** geht vor der Browser-URL, die geht vor dem Datenbanknamen. „A DOI forms a permanent URL beginning https://doi.org/, which is preferable to the browser address-bar URL“ ([UCO](https://library.uco.edu/c.php?g=1438755&p=10684258); [CSCC](https://library.cscc.edu/chicago/authordate)). Kurz-URLs wie Bitly oder shortDOI sind zu vermeiden ([SJSU 18th](https://www.sjsu.edu/writingcenter/docs/handouts/Chicago%20Citation%20Guide_18th%20Edition.pdf)). Ein **Abrufdatum („accessed Month D, YYYY“)** gehört nur zu Online-Quellen **ohne Veröffentlichungs- oder Änderungsdatum**. Im Quick Guide steht es genau einmal, bei der undatierten Yale-Seite. Es steht dann **vor** der URL. Formal veröffentlichte Quellen brauchen keines ([CSUCI 17th](https://libguides.csuci.edu/citations/chicagoNB)). Der **Verlagsort entfällt** ab der 18. Auflage (§14.30). Für Bücher vor 1900 wird er weiterhin empfohlen ([SJSU 18th](https://www.sjsu.edu/writingcenter/docs/handouts/Chicago%20Citation%20Guide_18th%20Edition.pdf)). Undatierte Werke erhalten **„n.d.“**. Im Klammerzitat steht dann ein Komma davor: `(Yale University, n.d.)`.

### Weitere Änderungen der 18. Auflage

Die 18. Auflage ändert außerdem mehrere Einzelregeln ([CMOS What's New](https://www.chicagomanualofstyle.org/help-tools/what-s-new.html)). Die Kapitel-Seitenspanne in der Bibliografie ist **optional** (§14.8). Statt „ibid.“ sind drei **Kurzformen** ausdrücklich vorgesehen: Autor-Titel, nur Autor oder nur Titel (§13.37). „Ibid.“ bleibt zulässig ([SJSU](https://www.sjsu.edu/writingcenter/docs/handouts/Chicago%20Citation%20Guide_18th%20Edition.pdf)). „Published by the author“ ersetzt „self-published“ (§14.36). Vortragsangaben stehen in Noten nicht mehr in Klammern (§14.115). „A Novel“ darf im Titel entfallen (§13.91). Akzessionsnummern von Museen werden bei Kunstwerken angegeben (§14.133). Neu sind Regeln für Wayback-Machine-Quellen (§14.104), Preprints (§14.75–76), indigene Quellen (§14.136–37), Datensätze (§14.157) und KI (§14.112). Eine Fußnote darf Elemente weglassen, die schon im Text genannt sind; eine Endnote in der Regel nicht (§13.47).

## Muster je Quellentyp: Notes-Bibliography und Author-Date nebeneinander

Die folgenden Beispiele sind Quick-Guide-Wortlaut in der 18er-Form. Sie sind durch die 18er-Spiegel ([UCO](https://library.uco.edu/c.php?g=1438755&p=10684258), [Hagerstown CC](https://hagerstowncc.libguides.com/Citations/chicago-18)) belegt, sofern nichts anderes vermerkt ist. Die Author-Date-Formen stammen wörtlich aus der 17er-Wiedergabe ([CSCC](https://library.cscc.edu/chicago/authordate)) und sind um Ort und Monat bereinigt. Diese Bereinigung ist eine Regelanwendung **[rekonstruiert]**.

### Bücher: Einzelautor, zwei Autoren, Herausgeber, Übersetzung, Kapitel

```
Buch, 1 Person
N:   Zadie Smith, *Swing Time* (Penguin Press, 2016), 315–16.
KN:  Smith, *Swing Time*, 320.
B:   Smith, Zadie. *Swing Time*. Penguin Press, 2016.
R:   Smith, Zadie. 2016. *Swing Time*. Penguin Press.           [rekonstruiert]
K:   (Smith 2016, 315–16)
17.: (New York: Penguin Press, 2016) / New York: Penguin Press, 2016.

Buch, 2 Personen
N:   Brian Grazer and Charles Fishman, *A Curious Mind: The Secret to a Bigger Life* (Simon & Schuster, 2015), 12.
KN:  Grazer and Fishman, *Curious Mind*, 37.
B:   Grazer, Brian, and Charles Fishman. *A Curious Mind: The Secret to a Bigger Life*. Simon & Schuster, 2015.
R:   Grazer, Brian, and Charles Fishman. 2015. *A Curious Mind: The Secret to a Bigger Life*. Simon & Schuster.
K:   (Grazer and Fishman 2015, 12)

Herausgegebener Band (Hg. an Autorposition)
N:   John D’Agata, ed., *The Making of the American Essay* (Graywolf Press, 2016), 177–78.
KN:  D’Agata, *American Essay*, 182.
B:   D’Agata, John, ed. *The Making of the American Essay*. Graywolf Press, 2016.
R:   D’Agata, John, ed. 2016. *The Making of the American Essay*. Graywolf Press.
K:   (D’Agata 2016, 177–78)

Kapitel in Sammelband
N:   Henry David Thoreau, “Walking,” in *The Making of the American Essay*, ed. John D’Agata (Graywolf Press, 2016), 177–78.
KN:  Thoreau, “Walking,” 182.
B:   Thoreau, Henry David. “Walking.” In *The Making of the American Essay*, edited by John D’Agata, 167–95. Graywolf Press, 2016.
     (18.: Seitenspanne optional → …edited by John D’Agata. Graywolf Press, 2016.)
R:   Thoreau, Henry David. 2016. “Walking.” In *The Making of the American Essay*, edited by John D’Agata, 167–95. Graywolf Press.
K:   (Thoreau 2016, 177–78)

Übersetzung
N:   Jhumpa Lahiri, *In Other Words*, trans. Ann Goldstein (Alfred A. Knopf, 2016), 146.
KN:  Lahiri, *In Other Words*, 184.
B:   Lahiri, Jhumpa. *In Other Words*. Translated by Ann Goldstein. Alfred A. Knopf, 2016.
R:   Lahiri, Jhumpa. 2016. *In Other Words*. Translated by Ann Goldstein. Alfred A. Knopf.
K:   (Lahiri 2016, 146)
```

Bei Kapiteln fällt die Logik der Seitenangaben auf. Die Note nennt die **zitierte Seite**, die Bibliografie den **Gesamtumfang**. Dieser steht hinter dem Herausgeber und vor dem Verlag.

### E-Books: Locator statt Seitenzahl, Plattform am Ende

E-Books erhalten das Buchmuster. Hinten wird die **URL, die Datenbank oder das Format** angehängt. Ohne stabile Seitenzählung werden Kapitel- oder Dokumentlokatoren verwendet (`chap. 3`, `chap. 10, doc. 19`) ([UCO](https://library.uco.edu/c.php?g=1438755&p=10684258)).

```
N:   Jane Austen, *Pride and Prejudice* (Penguin Classics, 2007), chap. 3, Kindle.
N:   Brooke Borel, *The Chicago Guide to Fact-Checking* (University of Chicago Press, 2016), 92, ProQuest Ebrary.
N:   Philip B. Kurland and Ralph Lerner, eds., *The Founders’ Constitution* (University of Chicago Press, 1987), chap. 10, doc. 19, http://press-pubs.uchicago.edu/founders/.
N:   Herman Melville, *Moby-Dick; or, The Whale* (Harper & Brothers, 1851), 627, http://mel.hofstra.edu/moby-dick-the-whale-proofs.html.
KN:  Austen, *Pride and Prejudice*, chap. 14. / Borel, *Fact-Checking*, 104–5. / Kurland and Lerner, *Founders’ Constitution*, chap. 4, doc. 29. / Melville, *Moby-Dick*, 722–23.
B:   Austen, Jane. *Pride and Prejudice*. Penguin Classics, 2007. Kindle.
B:   Borel, Brooke. *The Chicago Guide to Fact-Checking*. University of Chicago Press, 2016. ProQuest Ebrary.
B:   Kurland, Philip B., and Ralph Lerner, eds. *The Founders’ Constitution*. University of Chicago Press, 1987. http://press-pubs.uchicago.edu/founders/.
B:   Melville, Herman. *Moby-Dick; or, The Whale*. Harper & Brothers, 1851. http://mel.hofstra.edu/moby-dick-the-whale-proofs.html.
K:   (Austen 2007, chap. 3) / (Borel 2016, 92) / (Kurland and Lerner 1987, chap. 10, doc. 19) / (Melville 1851, 627)
```

Melville erschien 1851. Nach der Vor-1900-Empfehlung wäre hier `(New York: Harper & Brothers, 1851)` angebracht, und Hagerstown behält den Ort tatsächlich bei ([Hagerstown CC](https://hagerstowncc.libguides.com/Citations/chicago-18)). Der Skill sollte den Ort bei Büchern vor 1900 daher standardmäßig ausgeben, sofern er bekannt ist.

### Zeitschriftenartikel: Jahrgang, Heft, Jahr, Doppelpunkt, Seiten

Das Kernmuster lautet `*Journal* Volume, no. Issue (Year): pages`. Vor den Seiten steht ein **Doppelpunkt**. Die DOI folgt als URL am Schluss. In der 18. Auflage fällt der **Monat beziehungsweise die Jahreszeit** in der Klammer in der Regel weg (§13.26). In der 17. Auflage hieß es `(April 2016)` oder `(Spring 2017)` ([CMOS What's New](https://www.chicagomanualofstyle.org/help-tools/what-s-new.html)).

```
1 Person
N:   Susan Satterfield, “Livy and the *Pax Deum*,” *Classical Philology* 111, no. 2 (2016): 170.
KN:  Satterfield, “Livy,” 172–73.
B:   Satterfield, Susan. “Livy and the *Pax Deum*.” *Classical Philology* 111, no. 2 (2016): 165–76.
R:   Satterfield, Susan. 2016. “Livy and the *Pax Deum*.” *Classical Philology* 111, no. 2: 165–76.   [rekonstruiert]
K:   (Satterfield 2016, 170)

Datenbank statt DOI
N:   Peter LaSalle, “Conundrum: A Story about Reading,” *New England Review* 38, no. 1 (2017): 95, Project MUSE.
B:   LaSalle, Peter. “Conundrum: A Story about Reading.” *New England Review* 38, no. 1 (2017): 95–109. Project MUSE.
R:   LaSalle, Peter. 2017. “Conundrum: A Story about Reading.” *New England Review* 38 (1): 95–109. Project MUSE.
K:   (LaSalle 2017, 95)

3 Personen (mit DOI)
N:   Shao-Hsun Keng, Chun-Hung Lin, and Peter F. Orazem, “Expanding College Access in Taiwan, 1978–2014: Effects on Graduate Quality and Income Inequality,” *Journal of Human Capital* 11, no. 1 (2017): 9–10, https://doi.org/10.1086/690235.
     (wörtliche 18er-Regel: Shao-Hsun Keng et al., …   [rekonstruiert, zu prüfen])
KN:  Keng et al., “Expanding College Access,” 23.   [per Regel; 17. Aufl.: Keng, Lin, and Orazem, …]
B:   Keng, Shao-Hsun, Chun-Hung Lin, and Peter F. Orazem. “Expanding College Access in Taiwan, 1978–2014: Effects on Graduate Quality and Income Inequality.” *Journal of Human Capital* 11, no. 1 (2017): 1–34. https://doi.org/10.1086/690235.
K:   (Keng et al. 2017, 9–10)   [17. Aufl.: (Keng, Lin, and Orazem 2017, 9–10)]

7+ Personen (Bay et al., 9 Personen)
N:   Rachel A. Bay et al., “Predicting Responses to Contemporary Environmental Change Using Evolutionary Response Architectures,” *American Naturalist* 189, no. 5 (2017): 465, https://doi.org/10.1086/691233.
KN:  Bay et al., “Predicting Responses,” 466.
B:   Bay, Rachael A., Noah Rose, Rowan Barrett, et al. “Predicting Responses to Contemporary Environmental Change Using Evolutionary Response Architectures.” *American Naturalist* 189, no. 5 (2017): 463–73. https://doi.org/10.1086/691233.   [rekonstruiert]
K:   (Bay et al. 2017, 465)
17.: Bibliografie mit allen neun Namen und „(May 2017)“.
```

Die Bay-Beispiele selbst sind uneinheitlich: Die Note schreibt „Rachel“, die Bibliografie „Rachael“ ([eScholarship 17th](https://escholarship.org/cms-assets/20396e6ba4c46bd334a4c8519ffe3ed0ff04782b966a7658f1409c2cebc9c015)). Ein Skill sollte solche Schreibweisen aus der Quelle übernehmen und nicht aus dem Beispiel. Für Zeitschriften in der Referenzliste gibt es in Author-Date-Materialien zwei Schreibweisen ohne Monat, `111, no. 2: 165–76` und `111 (2): 165–76`. Der Trinity-Leitfaden zur 18. Auflage nutzt die Klammerform `Configurations 2 (1): 59–71` ([Trinity A-D 18th](https://lib.trinity.edu/wp-content/uploads/2025/04/18th-Edition_Chicago_Author_Date-Style.pdf)). Welche Variante der offizielle 18er-Quick-Guide verwendet, ist **ungeklärt**. Wichtig ist, innerhalb eines Dokuments konsistent zu bleiben.

### Zeitungen, Magazine, Rezensionen, Interviews

Bei Zeitungen und Magazinen folgt auf den kursiven Titel des Periodikums das **volle Datum**. Seitenzahlen sind in Noten möglich und entfallen in der Bibliografie. Ohne URL wird die Datenbank angegeben ([UCO](https://library.uco.edu/c.php?g=1438755&p=10684258)).

```
N:   Rebecca Mead, “The Prophet of Dystopia,” *New Yorker*, April 17, 2017, 43.
N:   Farhad Manjoo, “Snap Makes a Bet on the Cultural Supremacy of the Camera,” *New York Times*, March 8, 2017, https://www.nytimes.com/2017/03/08/technology/snap-makes-a-bet-on-the-cultural-supremacy-of-the-camera.html.
N:   Rob Pegoraro, “Apple’s iPhone Is Sleek, Smart and Simple,” *Washington Post*, July 5, 2007, LexisNexis Academic.
KN:  Mead, “Dystopia,” 47. / Manjoo, “Snap.” / Pegoraro, “Apple’s iPhone.” / Pai, “History of Peeps.”
B:   Mead, Rebecca. “The Prophet of Dystopia.” *New Yorker*, April 17, 2017.
B:   Manjoo, Farhad. “Snap Makes a Bet on the Cultural Supremacy of the Camera.” *New York Times*, March 8, 2017. https://www.nytimes.com/2017/03/08/technology/snap-makes-a-bet-on-the-cultural-supremacy-of-the-camera.html.
R:   Manjoo, Farhad. 2017. “Snap Makes a Bet …” *New York Times*, March 8, 2017. https://….   (18.: Jahr nach Datum darf entfallen → March 8.)
K:   (Manjoo 2017) / (Mead 2017, 43)
Leserkommentar (nur Note bzw. Text):
N:   Eduardo B (Los Angeles), March 9, 2017, comment on Manjoo, “Snap.”
K:   (Eduardo B [Los Angeles], March 9, 2017, comment on Manjoo 2017)

Rezension
N:   Michiko Kakutani, “Friendship Takes a Path That Diverges,” review of *Swing Time*, by Zadie Smith, *New York Times*, November 7, 2016.
KN:  Kakutani, “Friendship.”
B:   Kakutani, Michiko. “Friendship Takes a Path That Diverges.” Review of *Swing Time*, by Zadie Smith. *New York Times*, November 7, 2016.
K:   (Kakutani 2016)

Interview (Rundfunk/Podcast)
N:   Kory Stamper, “From ‘F-Bomb’ to ‘Photobomb,’ How the Dictionary Keeps Up with English,” interview by Terry Gross, *Fresh Air*, NPR, April 19, 2017, audio, 35:25, http://www.npr.org/2017/04/19/524618639/from-f-bomb-to-photobomb-how-the-dictionary-keeps-up-with-english.
KN:  Stamper, interview.
B:   Stamper, Kory. “From ‘F-Bomb’ to ‘Photobomb,’ How the Dictionary Keeps Up with English.” Interview by Terry Gross. *Fresh Air*, NPR, April 19, 2017. Audio, 35:25. http://www.npr.org/….
K:   (Stamper 2017)
```

Im Referenzlisteneintrag darf die 18. Auflage das Jahr bei Monats-Tag-Datum weglassen (§14.89). Das ist eine **Option, keine Pflicht** ([CMOS What's New](https://www.chicagomanualofstyle.org/help-tools/what-s-new.html)). Die Rezensions- und Interviewbeispiele sind nur aus der 17. Auflage wörtlich belegt. Sie enthalten aber weder Ort noch Monat und gelten daher wahrscheinlich unverändert ([eScholarship 17th](https://escholarship.org/cms-assets/20396e6ba4c46bd334a4c8519ffe3ed0ff04782b966a7658f1409c2cebc9c015)).

### Hochschulschriften, Webseiten, Social Media, persönliche Mitteilungen

```
Dissertation (Titel in Anführungszeichen, nicht kursiv)
N:   Cynthia Lillian Rutz, “*King Lear* and Its Folktale Analogues” (PhD diss., University of Chicago, 2013), 99–100.
KN:  Rutz, “*King Lear*,” 158.
B:   Rutz, Cynthia Lillian. “*King Lear* and Its Folktale Analogues.” PhD diss., University of Chicago, 2013.
R:   Rutz, Cynthia Lillian. 2013. “*King Lear* and Its Folktale Analogues.” PhD diss., University of Chicago.
K:   (Rutz 2013, 99–100)

Webseite mit Änderungsdatum / ohne Datum / Video
N:   “Privacy Policy,” Privacy & Terms, Google, last modified April 17, 2017, https://www.google.com/policies/privacy/.
N:   “About Yale: Yale Facts,” Yale University, accessed May 1, 2017, https://www.yale.edu/about-yale/yale-facts.
N:   Katie Bouman, “How to Take a Picture of a Black Hole,” filmed November 2016 at TEDxBeaconStreet, Brookline, MA, video, 12:51, https://www.ted.com/talks/katie_bouman_what_does_a_black_hole_look_like.
KN:  Google, “Privacy Policy.” / “Yale Facts.” / Bouman, “Black Hole.”
B:   Google. “Privacy Policy.” Privacy & Terms. Last modified April 17, 2017. https://www.google.com/policies/privacy/.
B:   Yale University. “About Yale: Yale Facts.” Accessed May 1, 2017. https://www.yale.edu/about-yale/yale-facts.
B:   Bouman, Katie. “How to Take a Picture of a Black Hole.” Filmed November 2016 at TEDxBeaconStreet, Brookline, MA. Video, 12:51. https://www.ted.com/….
R:   Yale University. n.d. “About Yale: Yale Facts.” Accessed May 1, 2017. https://www.yale.edu/about-yale/yale-facts.
R:   Google. 2017. “Privacy Policy.” Privacy & Terms. Last modified April 17, 2017. https://www.google.com/policies/privacy/.
K:   (Yale University, n.d.) / (Google 2017) / (Bouman 2016)

Social Media (Posttext bis 160 Zeichen als Titel, Originalschreibung)
N:   Pete Souza (@petesouza), “President Obama bids farewell to President Xi of China at the conclusion of the Nuclear Security Summit,” Instagram photo, April 1, 2016, https://www.instagram.com/p/BDrmfXTtNCt/.
N:   Chicago Manual of Style, “Is the world ready for singular they? We thought so back in 1993,” Facebook, April 17, 2015, https://www.facebook.com/ChicagoManual/posts/10152906193679151.
KN:  Souza, “President Obama.”
Kommentar: Michele Truty, April 17, 2015, 1:09 p.m., comment on Chicago Manual of Style, “singular they.”
B:   Chicago Manual of Style. “Is the world ready for singular they? We thought so back in 1993.” Facebook, April 17, 2015. https://www.facebook.com/ChicagoManual/posts/10152906193679151.
K:   (@ConanOBrien, April 22, 2015)   – nur im Text, kein Referenzlisteneintrag

Persönliche Mitteilung (nur Note/Text)
N:   Sam Gomez, Facebook message to author, August 1, 2017.
```

Bei Webseiten gilt: Ohne genannte Autorin wird der **Betreiber** in der Bibliografie zum Autor (Google., Yale University.). Ein Titel kann ebenfalls an Autorstelle rücken, etwa `(“Statistics for Water Rights” n.d.)` ([Trinity A-D 18th](https://lib.trinity.edu/wp-content/uploads/2025/04/18th-Edition_Chicago_Author_Date-Style.pdf)). Social Media und persönliche Mitteilungen werden im Author-Date-System **nur im Text** belegt. Im N-B-System stehen sie in der Regel nur in Noten ([CSCC](https://library.cscc.edu/chicago/authordate)). Ob der 18er-Quick-Guide das Google-, das Social-Media- oder das Interviewbeispiel ersetzt hat, ließ sich nicht verifizieren. Die Muster selbst gelten unabhängig davon.

## Primärquellen: LOC liefert die Checkliste, CMOS die Form

### Das LOC-Einheitsmuster

Der LOC-Leitfaden erklärt sein Ziel offen. Online-Material ist oft „without a clear indication of author, title, publisher or copyright date“ veröffentlicht, also gilt: „Look for available clues and give as much information as possible, including the URL and date accessed.“ ([LOC A](https://www.loc.gov/programs/teachers/getting-started-with-primary-sources/citing/chicago/)). Sein Einheitsmuster ist im Kern `Creator. Title. Format. City: Publisher, date. From Library of Congress, *Collection*. URL (accessed date).` Für einen Skill ist das vor allem als **Erfassungsliste** wertvoll. Zu erfassen sind Urheber (mit Rolle wie „photographer“ oder „performer“), Titel oder Beschreibung, Formatwort, Entstehungsdatum, Sammlung, Repositorium und URL.

| Typ | LOC-Beispiel (Version A, wörtlich, CMOS 15) | Abweichung in Version B (18. Aufl.) |
|---|---|---|
| Illustration | `Franklin, Benjamin. "Join or Die." Illustration. The Pennsylvania Gazette, May 9, 1754. From Library of Congress Prints and Photographs Online Catalog. (accessed January 10, 2006).` | URL `https://www.loc.gov/pictures/item/2002695523/` |
| Film | `Armitage, Frederick S., photographer. *Bargain Day, Fourteenth Street, New York*. 35 mm film. United States: American Mutoscope and Biograph Co, 1905. From Library of Congress, Early Motion Pictures, 1897-1920. RealMedia, MPEG, Quick Time, (accessed January 9, 2006).` | Dateiformate entfallen; `https://www.loc.gov/item/00694373 (accessed September 26, 2025)` |
| Brief/Manuskript | `Keller, Helen. *Helen Keller to John Hitz, August 29, 1893*. Letter. From Library of Congress, *The Alexander Graham Bell Family Papers, 1862-1939*. (accessed January 11, 2006).` | URL `https://www.loc.gov/item/magbellbib004020` |
| Karte | `Ashmun, Jehudi. *Map of the West Coast of Africa from Sierra Leone to Cape Palmas, including the Colony of Liberia.* Map. Philadelphia: A. Finley, 1830. From Library of Congress, Map Collections. (accessed January 9, 2006).` | `https://www.loc.gov/item/96680499 (accessed September 26, 2025).` |
| Hist. Zeitung | `*The Stars and Stripes*, "Services Plan to Aid Returned Men in Securing Jobs." Dec. 13, 1918. From Library of Congress. (accessed Feb. 10, 2012).` | Zeitung an Autorposition; Chronicling America |
| Oral History | `"Gwendolyn M. Patton oral history interview conducted by Joseph Mosnier in Montgomery, Alabama, 2011-06-01." From the Library of Congress, Civil Rights Oral History Project. Film. (accessed Jan. 15, 2016).` | URL `https://www.loc.gov/item/afc2010039_crhp0020/` |
| Foto | `Askew, Thomas E. "Four African American women seated on steps of building at Atlanta University, Georgia." Photograph. Atlanta, Georgia, 1899. [or 1900] From Library of Congress: African American Photographs Assembled for 1900 Paris Exposition..` | URL `https://www.loc.gov/item/95507126/` |
| Tonaufnahme | `Mann, Thomas, performer. "Haste to the Wedding." Sound recording. Ortonville, Iowa: Sidney Robertson Cowell, July, 1937. From Library of Congress, California Gold: Northern California Folk Music from the Thirties. Real Audio, MP3, Wave. (accessed August 14, 2020).` | URL ohne `https://`, Formate entfallen |
| Regierungsdokument | `"Proceedings December 17, 1792". *Annals of Congress*. House of Representatives, 2nd Congress, 2nd Session. Washington: Gales and Seaton, 1849, pg. 747-748. From Library of Congress, *A Century of Lawmaking for a New Nation …*` | `United States Congress. House. Enlargement of the Capitol Grounds. … Pdf. Washington, D.C.: U.S. Government Printing Office, 1926.` |
| Website | `Library of Congress. (accessed January 5, 2006).` | `Library of Congress, "Teachers." accessed September 26, 2025, https://www.loc.gov/teachers` |

Quellen: [LOC A](https://www.loc.gov/programs/teachers/getting-started-with-primary-sources/citing/chicago/), [LOC B](https://www.loc.gov/teachers/usingprimarysources/chicago.html). Die Beispiele aus B sind teils aus Fragmenten zusammengesetzt.

Version B ergänzt mehrere Regeln für Material mit unvollständigen Angaben ([LOC B](https://www.loc.gov/teachers/usingprimarysources/chicago.html)). Angaben **aus dem Katalogeintrag stehen in eckigen Klammern**. Ungefähre Daten erhalten „c.“, undatierte „n.d.“. Fehlt der Urheber, beginnt der Eintrag mit dem Titel. Bei Zeitungen rückt dann der kursive Zeitungsname an die Autorposition. Gibt es keine Regisseurin, wird der Kameramann mit Rolle genannt. Albumtitel sind kursiv, Songtitel stehen in Anführungszeichen. Lange Kartentitel dürfen gekürzt werden. Bei Fotos gibt es einen Sonderfall: Der Katalog führt den Askew-Titel als vom Katalogisierer ergänzten Titel in eckigen Klammern. Das LOC-Zitat setzt ihn stattdessen in Anführungszeichen ([LOC item 95507126](https://lcweb2.loc.gov/item/95507126/)).

### Wo LOC von CMOS abweicht

Als Formvorlage taugt LOC nicht, denn es weicht an mehreren Stellen erkennbar von CMOS 17/18 ab. Das Abrufdatum steht bei LOC in Klammern am Ende und wird auch bei datierten Objekten gesetzt. CMOS setzt es nur bei fehlendem Datum und dann **vor** die URL. LOC listet Dateiformate („RealMedia, MPEG“), schreibt „From Library of Congress“ statt Repositorium plus Ort und verwendet „c.“ statt CMOS-„ca.“. Briefbeschreibungen setzt LOC kursiv. LOC enthält zudem Tippfehler wie doppelte Punkte und fehlende Leerzeichen. Achtung: Die CMOS-Konventionen zu „ca.“, zu recte gesetzten Beschreibungstiteln und zur Platzierung des Abrufdatums stammen aus allgemeiner CMOS-Kenntnis. Sie waren in dieser Recherche wegen der Paywall nicht am Primärtext überprüfbar.

### Archivgut nach CMOS 18

Für Archiv- und Manuskriptquellen gibt CMOS 18 (§14.119–14.130) die eigentliche Struktur vor ([UQ Library](https://guides.library.uq.edu.au/referencing/chicago-18th-edition-notes-and-bibliography/manuscript)). In der Note steht **zuerst das konkrete Stück**, dann folgen Mappe/Box, Sammlung und Repositorium mit Ort. In der Bibliografie steht **die Sammlung** (oder der Urheber bzw. das Repositorium). Das Einzelstück erscheint dort nur, wenn es das einzige zitierte Stück der Sammlung ist. Das CMOS-Beispiel dazu:

```
N:  James Oglethorpe to the Trustees, 13 January 1733, Phillipps Collection of Egmont Manuscripts, 14200:13, University of Georgia Library (hereafter cited as Egmont MSS).
B:  Egmont Manuscripts. Phillipps Collection. University of Georgia Library.
```

Das UCD-Beispiel zur 18. Auflage zeigt dieselbe Reihenfolge mit Signatur ([UCD Library](https://libguides.ucd.ie/chicagostyle/archives)):

```
N:  Mairin Mitchell to Desmond Ryan, 2 February 1940, UCDA LA10/146, Desmond Ryan Papers, UCD Archives, University College Dublin Library, Ireland.
```

Tagebücher erhalten „Diary entry“ plus Datum. Stücke außerhalb von Archiven erhalten „in author’s possession“ oder „private collection“. Undatierte Stücke erhalten „n.d.“. Unveröffentlichte Manuskripte, die andere nicht einsehen können, gehören nach der 18. Auflage in der Regel **nicht** ins Verzeichnis (§14.114) ([CMOS What's New](https://www.chicagomanualofstyle.org/help-tools/what-s-new.html)). Die einschlägigen Paragrafen sind §14.121 (spezifische vs. generische Titel), §14.122 (Datierung), §14.133 (Fotos, Gemälde), §14.135 (Karten), §14.163–167 (Ton, Film, Online-Video), §14.110 (veröffentlichte Interviews) sowie §14.182/14.193 (Regierungs- und US-Archivdokumente) ([CMOS 18 ch. 14 TOC](https://www.chicagomanualofstyle.org/book/ed18/part3/ch14/toc.html)).

Übertragen auf das LOC-Keller-Beispiel ergibt sich daraus folgende Synthese. Sie ist **kein Wortlaut aus LOC oder CMOS**, sondern abgeleitet:

```
N:  Helen Keller to John Hitz, August 29, 1893, Alexander Graham Bell Family Papers, Library of Congress, Washington, DC, https://www.loc.gov/item/magbellbib004020.
B:  Bell, Alexander Graham, Family Papers, 1862–1939. Library of Congress, Washington, DC.
```

## KI-Inhalte: Fußnote immer, Verzeichniseintrag nur mit öffentlichem Link

### CMOS 18 §14.112

CMOS 18 behandelt KI-Ausgaben wie **persönliche Mitteilungen**. „AI-generated text is not usually listed in a bibliography or reference list“; nachgewiesen wird in Fließtext oder Note. Wird doch ein Eintrag erstellt, dann **unter dem Entwickler** (OpenAI, Google) **mit öffentlich zugänglicher URL**. Steht der Prompt nicht im Text, kann er in die Note. Datum und Versionsnummer gehören dazu. Längere Dialoge dürfen zusammengefasst werden ([McMaster](https://libguides.mcmaster.ca/cite-gen-ai/chicago); [Brandeis](https://guides.library.brandeis.edu/citeai/chicago)). Die kanonischen Beispiele:

```
Text: The following recipe for pizza dough was generated on December 9, 2023, by ChatGPT-3.5.
N:    Text generated by ChatGPT-3.5, OpenAI, December 9, 2023, https://chat.openai.com/share/90b8137d-ff1c-4c0c-b123-2868623c4ae2.
N:    Response to “Explain how to make pizza dough from common household ingredients,” ChatGPT-3.5, OpenAI, December 9, 2023, edited for style and accuracy.
B:    Google. Response to “How many copyeditors does it take to fix a book-length manuscript?” Gemini 1.0, February 10, 2024. https://g.co/gemini/share/cccc26abdc19.
B:    OpenAI. Response to “Explain how to make pizza dough from common household ingredients.” ChatGPT-3.5, December 9, 2023. https://chat.openai.com/share/90b8137d-ff1c-4c0c-b123-2868623c4ae2.
Bild: Image generated by Microsoft Bing Image Creator, DALL-E 3, August 26, 2024, from the prompt …
```

Quellen: [Brandeis](https://guides.library.brandeis.edu/citeai/chicago), [TCU](https://wrt.tcu.edu/wp-content/uploads/2026/06/Generative-AI-References-in-Chicago-Style-18th-Edition.pdf), [McMaster](https://libguides.mcmaster.ca/cite-gen-ai/chicago).

Ein Interpunktionsdetail ist hier wichtig. In der Note steht das Komma **innerhalb** der Prompt-Anführungszeichen (`ingredients,”`). In der Bibliografie steht dort ein Punkt (`ingredients.”`), oder es bleibt beim Fragezeichen des Prompts. Bearbeitete KI-Texte erhalten den Zusatz **„edited for style and accuracy“** am Notenende oder im Text. Die ältere CMOS-Q&A von 2023 (Ära der 17. Auflage) stellte das Tool an den Anfang: `ChatGPT, response to “…,” OpenAI, March 7, 2023.`, Kurznote `ChatGPT response, March 7, 2023.` ([Macquarie](https://libguides.mq.edu.au/chicago18_referencing/AI)). Für die **17. Auflage** ist das die maßgebliche Form, weil die 17. Auflage keinen eigenen KI-Paragrafen hat. Ein offizielles CMOS-Beispiel für die Author-Date-Referenzliste bei KI wurde nicht gefunden. Die Graduate-Institute-Form des Klammerzitats `(ChatGPT-3.5, March 7, 2023)` folgt der Logik der persönlichen Mitteilung ([Graduate Institute Geneva](https://libguides.graduateinstitute.ch/citing_sources/AI)). Daraus abgeleitet und **nicht als CMOS-Wortlaut belegt** ist der Referenzlisteneintrag `OpenAI. 2023. Response to “…” ChatGPT-3.5, December 9. https://….`. Die Trinity-Form `(ChatGPT-4, OpenAI 2025)` ist nicht kanonisch ([Trinity A-D 18th](https://lib.trinity.edu/wp-content/uploads/2025/04/18th-Edition_Chicago_Author_Date-Style.pdf)).

### Die BUP-Variante

BUP übernimmt die Kernregel wörtlich: „inclusion in the list of references is only recommended if the prompt and response of the AI tool can be made accessible via an individual link.“ Dazu kommt die Bearbeitungsregel: „Modifications to the AI-generated text must be indicated in the same way as modifications to verbatim quotations“. Eingriffe werden also mit eckigen Klammern und Auslassungspunkten markiert statt mit einem „edited“-Vermerk ([BUP EN Chicago](https://www.berlin-universities-publishing.de/en/ueber-uns/policies/ki-leitlinie/ki-handreichung/chicago.html)). Die BUP-Beispiele lauten wörtlich (EN):

```
A. Fußnote:
³ Answer by ChatGPT to the prompt „Regarding EU health statistics and related research on dietary behavior, is there any evidence that sugar and fat intakes are related to body weight?”, OpenAI, March 7th, 2024.
Bibliografie:
ChatGPT, answer to the prompt „Regarding EU health statistics … related to body weight?” OpenAI, March 7th, 2024. https://chat.openai.com/share/5ea85ee7-06a9-4760-ab5c-65ee3e8f54aa
B. Im Text:  … the obesity epidemic (ChatGPT, March 7th, 2024).
Referenz:  ChatGPT. 2024. Answer to the prompt „Regarding EU health statistics … related to body weight?” OpenAI, March 7th https://chat.openai.com/share/5ea85ee7-06a9-4760-ab5c-65ee3e8f54aa
```

Die deutsche Seite verwendet „Antwort von ChatGPT auf den Prompt „…”, OpenAI, 7. März 2024.“, im Verzeichnis „ChatGPT, Antwort auf den Prompt …“ und im Text „(ChatGPT, 7. März 2024)“. Der Prompt bleibt in der Originalsprache, ein „abgerufen am“ gibt es nicht ([BUP DE Chicago](https://www.berlin-universities-publishing.de/ueber-uns/policies/ki-leitlinie/ki-handreichung/chicago.html)).

BUP weicht in vier Punkten von CMOS 18 ab. Das Tool steht an Autorstelle statt des Entwicklers. Die Versionsnummer fehlt. Das Datum ist ordinal („March 7th“) statt „March 7, 2024“. Und die Anführungszeichen mischen deutsche und englische Zeichen („…”). Hinzu kommen Satzfehler: Die Fußnote hat ein Komma nach „”“, der Bibliografieeintrag nicht, und der Referenzeintrag hat weder Satzzeichen nach „March 7th“ noch einen Schlusspunkt. Ein Skill sollte diese Eigenheiten **normalisieren, nicht kopieren**.

### Offenlegungspflichten bei BUP

Über das reine Zitieren hinaus verlangt BUP eine **Offenlegung** ([BUP Handreichung](https://www.berlin-universities-publishing.de/en/ueber-uns/policies/ki-leitlinie/ki-handreichung/index.html); [BUP KI-Leitlinie](https://www.berlin-universities-publishing.de/en/ueber-uns/policies/ki-leitlinie/index.html)). Sie umfasst das *Was* (welche Teile: Text, Abbildungen, Tabellen, Daten), das *Womit* (Tool, Anbieter, Modell, URL), das *Wann* (Datum, Version) und das *Wie* (Prompt, Konfiguration, Chatverlauf). Ort dafür sind Einleitung oder Methodenteil; lange Chatverläufe gehören in einen Anhang. KI-Tools können keine Autor:innen sein. Reine Formhilfen wie Rechtschreibprüfung, Literaturverwaltung und Übersetzung brauchen „not necessarily“ eine ausdrückliche Nennung, ein allgemeiner Hinweis wird aber empfohlen. Eine Textvorlage für die Offenlegung liefert BUP nicht. CMOS selbst kennt keine Methodenteil-Pflicht. Dort ist der Nachweis selbst die Anforderung.

## Entscheidungslogik für den Skill

Aus dem Material ergibt sich eine klare Pipeline. Der Skill **klassifiziert** die Eingabe zuerst nach Quellentyp. Dabei helfen DOI, ISBN, Domain (Zeitung, Social Media, loc.gov, KI-Share-Link) und Hinweise wie „PhD diss.“ oder „trans.“. Danach **extrahiert** er die Elemente in ein Feldschema: Personen mit Rolle, Titel und Untertitel, Container, Jahrgang/Heft, Datum, Verlag, Ort nur vor 1900, Seiten oder Lokator, DOI/URL/Datenbank, Änderungs- oder Abrufdatum, Sammlung/Repositorium sowie bei KI Prompt, Tool-Version und Entwickler. Erst dann **rendert** er alle fünf Formen aus demselben Datensatz. So bleiben die Formen untereinander konsistent.

| Entscheidung | Regel (18. Aufl.) | Schalter 17. Aufl. |
|---|---|---|
| Verlagsort | weglassen; bei Erscheinen vor 1900 angeben | immer `City: Publisher` |
| Zeitschriftenmonat | weglassen | `(Month Year)` / `(Season Year)` |
| et al. in Note und Klammer | ab 3 Personen | ab 4 Personen |
| et al. im Verzeichnis | ≤ 6 alle; ≥ 7 erste 3 + et al. | ≤ 10 alle; ≥ 11 erste 7 + et al. |
| wiederholter Name | ausschreiben | 3-em-Strich `———.` |
| Kapitelumfang in Bibliografie | optional | Pflicht |
| Folgezitat | Kurznote (Autor-Titel, nur Autor oder nur Titel); ibid. optional | ibid. erlaubt, Kurznote bevorzugt |
| Link | DOI > URL > Datenbank; keine Kurz-URLs | gleich |
| Abrufdatum | nur ohne Veröffentlichungs- oder Änderungsdatum, vor der URL | gleich |
| KI | §14.112: Note oder Text; Eintrag unter Entwickler nur mit öffentlichem Link | 2023-FAQ: `ChatGPT, response to …` |
| Social Media, persönliche Mitteilung | nur Note oder Text | gleich |
| Archivstück | Note: Stück → Ort → Sammlung → Repositorium; Bibliografie: Sammlung | gleich |

Quellen: [CMOS What's New](https://www.chicagomanualofstyle.org/help-tools/what-s-new.html), [Widener](https://widener.libguides.com/Chicago18/New), [SJSU](https://www.sjsu.edu/writingcenter/docs/handouts/Chicago%20Citation%20Guide_18th%20Edition.pdf), [CSCC](https://library.cscc.edu/chicago/authordate). Die ibid.-Angabe für die 17. Auflage beruht auf allgemeiner Kenntnis und wurde nicht erneut geprüft.

Fotos und Screenshots von Titelseiten erfordern eine zusätzliche Regel. Was auf dem Objekt steht, wird unverändert übernommen, also Schreibweise, Untertitel und Herausgeberrolle. Was der Skill aus Katalogen oder durch Schlussfolgerung ergänzt, gehört nach LOC- und CMOS-Logik in **eckige Klammern** oder wird mit „ca.“ bzw. „n.d.“ gekennzeichnet ([LOC B](https://www.loc.gov/teachers/usingprimarysources/chicago.html)). Fehlen Pflichtangaben wie Jahr, Seiten oder Heft, sollte der Skill **nachfragen oder Platzhalter markieren**, statt Werte zu erfinden. Für deutschsprachige Arbeiten kann ein BUP-Modus Datum und Wortlaut lokalisieren („7. März 2024“, „Antwort auf den Prompt“). Die Grundstruktur sollte dabei CMOS 18 bleiben.

Vor dem produktiven Einsatz sind folgende Punkte am lizenzierten CMOS-Original zu prüfen:

- die Vollnote für drei Personen (alle drei Namen oder „Keng et al.“),
- das Komma vor „et al.“ in der Bibliografie,
- die Zeitschriftenform in der Referenzliste (`no. 2:` oder `(2):`),
- der genaue Wortlaut von §14.112 und §13.37,
- die Archivparagrafen §14.119–14.130,
- und ob der 18er-Quick-Guide eigene KI- oder Website-Beispiele eingeführt hat.

## Fazit

Ein Chicago-Skill lässt sich weniger als Sammlung von 30 Vorlagen bauen, sondern besser als **ein Datenmodell mit fünf Renderern und einem Versionsschalter**. Fast alle Unterschiede zwischen Note, Bibliografie und Referenzliste sind mechanisch: Namensinversion nur für die erste Person, Komma gegen Punkt, Klammern um die Verlagsangaben und die Position des Jahres. Die Fehler entstehen anderswo, und zwar in drei Bereichen. Der erste ist die **Typerkennung**: Website-Name recte oder Zeitung kursiv, Archivstück oder veröffentlichte Edition. Der zweite sind **Schwellenregeln**, die sich zwischen 17. und 18. Auflage verschoben haben (et al., Ort, Monat). Der dritte ist die **Frage, ob überhaupt ein Verzeichniseintrag entsteht**. Bei Social Media, persönlichen Mitteilungen, nicht zugänglichen Manuskripten und KI-Ausgaben ohne öffentlichen Link lautet die Antwort „nein“. Gerade dieser letzte Punkt macht KI-Nachweise im Chicago-Stil handhabbar, weil sie dieselbe Logik wie die persönliche Mitteilung nutzen.

Die drei Grundlagen sind unterschiedlich verlässlich, und der Skill sollte das abbilden. Der Quick Guide ist maßgeblich, aber nur über Spiegel und Regelanwendung in der 18er-Form verfügbar. LOC zeigt, welche Daten bei Primärquellen zu sammeln sind, formatiert aber nach CMOS 15 und uneinheitlich. Für Archivgut ist deshalb die CMOS-Logik „Stück in der Note, Sammlung im Verzeichnis“ maßgeblich. BUP setzt CMOS nicht außer Kraft, sondern ergänzt Offenlegungspflichten auf Verlagsebene. Wer für BUP schreibt, braucht also beides: den CMOS-18-konformen Nachweis und einen separaten Offenlegungsabsatz.
