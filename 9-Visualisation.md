### Sunoikisis Digital Classics, Fall 2020
## Session 9. Visualisation

Thursday Dec 3, 16:00 UK = 17:00 CET

Convenors: Aurélien Berra (Paris Nanterre), Gabriel Bodard (University of London), Naomi Wells (University of London)

YouTube link: https://youtu.be/1nDK1DqMp_g

Slides: tba

### Session outline

This session will follow up on the approaches discussed in previous sessions on [computational lingustics](https://github.com/SunoikisisDC/SunoikisisDC-2020-2021/wiki/4-Computational-Linguistics) and [using treebanks](https://github.com/SunoikisisDC/SunoikisisDC-2020-2021/wiki/7-Using-Treebanks) to present a third digitally assisted or “distant reading” method to text analysis. We will begin with an introduction to the [Voyant Tools](https://voyant-tools.org/) suite, and a discussion and demonstration of its use for analysing texts and corpora visually. We will then move to a discussion of visualisations of text and data more generally, including research and communication issues, and round off with a discussion of a few interesting examples of visualisations.

### Seminar readings

For [[discussion in this forum thread](https://github.com/SunoikisisDC/SunoikisisDC-2020-2021/issues/17)]

* Drucker, Johanna, “Humanities Approaches to Graphical Display”, *Digital Humanities Quarterly* 5.1, 2011, http://www.digitalhumanities.org/dhq/vol/5/1/000091/000091.html.
* Glinka K., Pietsch C. and Dörk M., “Past Visions and Reconciling Views: Visualizing Time, Texture and Themes in Cultural Collections”, *Digital Humanities Quarterly* 11, 2017. Available: http://digitalhumanities.org/dhq/vol/11/2/000290/000290.html.

### Further reading

* Hawkins, Laura F., “Computational Models for Analyzing Data Collected from Reconstructed Cuneiform Syllabaries”, *Digital Humanities Quarterly* 12.1, 2018, http://digitalhumanities.org:8081/dhq/vol/12/1/000368/000368.html.
* Rockwell, Geoffrey and Sinclair, Stéfan, “The Swallow Flies Swiftly Through: An Analysis of Humanist”, in *Hermeneutica. Computer-Assisted Interpretation in the Humanities*, Cambridge, Massachusetts, MIT Press, 2016, http://hermeneuti.ca/swallow-flies.
* Friendly, Michael, “A Brief History of Data Visualization”, in *Handbook of Computational Statistics: Data Visualization*, Springer Verlag, 2006, 15-56. Available: http://www.datavis.ca/papers/hbook.pdf.
* Risam, R. (2019). “Beyond the Migrant ‘Problem’: Visualizing Global Migration.” _Television & New Media_ 20(6), 566–580. ([abstract](https://doi.org/10.1177/1527476419857679))
* Rockwell, Geoffrey, “What is Text Analysis, Really?”, *Literary and Linguistic Computing* 18.2, 2003, 209-219. Available: http://www.geoffreyrockwell.com/publications/WhatIsTAnalysis.pdf.
* Schöch, Christof, “Big? Smart? Clean? Messy? Data in the Humanities”, *Journal of Digital Humanities* 2.3, 2013, http://journalofdigitalhumanities.org/2-3/big-smart-clean-messy-data-in-the-humanities/.
* Tufte, Edward R., *The Visual Display of Quantitative Information*, Cheshire, Connecticut, Graphic Press, 2nd ed., 2001.

### Resources

* Sinclair, Stéfan and Rockwell, Geoffrey, *Voyant Tools*, 2016, http://voyant-tools.org/. Tutorial: https://voyant-tools.org/docs/#!/guide/tutorial.
* Data visualisation galleries
    * Holtz, Yan and Healy, Conor, *From Data to Viz*, https://www.data-to-viz.com, 2018.
    * Holtz, Yan, *The R Graph Gallery*, http://r-graph-gallery.com, 2018.
    * Holtz, Yan, *The Python Graph Gallery*, https://python-graph-gallery.com, 2017.
    * Kucher, Kostiantyn and Kerren, Andreas, *Text Visualization Browser*, https://textvis.lnu.se/, 2015.
* Healy, Kieran, *Data Visualization: A Practical Introduction*, Princeton, Princeton University Press, 2019, https://press.princeton.edu/books/hardcover/9780691181615/data-visualization – online draft, 2018, http://socviz.co/.
* Wilke, Claus O., *Fundamentals of Data Visualization: A Primer on Making Informative and Compelling Figures*, Sebastopol, CA, O’Reilly Media, 2019. Website version, 2019, https://serialmentor.com/dataviz/ – see especially chap. 5, “Directory of visualizations”, https://serialmentor.com/dataviz/directory-of-visualizations.html.
* *Seeing Data. Developing Visualisation Literacy*, 2016, http://seeingdata.org/.
* Dombrowski, Q., 2020. Preparing Non-English Texts for Computational Analysis. _Modern Languages Open_, (1), p.45. DOI: http://doi.org/10.3828/mlo.v0i0.294.

### Exercise

#### 1. Voyant Tools

* Select an Ancient Greek or Latin (or translated) text to analyse and import it into [Voyant Tools](https://voyant-tools.org/)
* Explore several types of visualisation, and test the effect of applying a stopword list to understand the interest of this typical pre-processing step (Voyant provides customisable lists for several languages)
    * Visualise and reflect: What do you observe? Which types of visualisation were most useful to get insights into this corpus, and why? Which visualisation seemed most obscure or least useful?
* Do the same analysis again on a lemmatised text (if you have used one of the texts suggested below, we also provide lemmatised versions): What is the impact of such linguistic pre-processing on the visualisations produced by Voyant?

* Suggested texts (if you have no preferences):
    * *Iliad*: [Monro-Allen 1920 edition in Perseus](https://github.com/PerseusDL/canonical-greekLit/raw/master/data/tlg0012/tlg001/tlg0012.tlg001.perseus-grc2.xml) (XML); [Lemmatised version of this edition](https://github.com/SunoikisisDC/SunoikisisDC-2019-2020/raw/master/2020-Digital-Classics-slides/sunoikisisdc-data-visualisation_files/iliad_perseus_lemmatised.txt) (TXT)
    * *Odyssey*: [Murray 1919 edition in Perseus](https://github.com/SunoikisisDC/SunoikisisDC-2019-2020/raw/master/2020-Digital-Classics-slides/sunoikisisdc-data-visualisation_files/odyssey_perseus.txt) (TXT) and [compressed file with separate files for the books](https://github.com/SunoikisisDC/SunoikisisDC-2019-2020/raw/master/2020-Digital-Classics-slides/sunoikisisdc-data-visualisation_files/odyssey_perseus_books_01-24.zip) (ZIP, can be loaded into Voyant to get one “document” per book); [Lemmatised version of Murray edition in Perseus](https://github.com/SunoikisisDC/SunoikisisDC-2019-2020/raw/master/2020-Digital-Classics-slides/sunoikisisdc-data-visualisation_files/odyssey_perseus_lemmatised.txt) (TXT); [lemmatised files for the same edition](https://github.com/SunoikisisDC/SunoikisisDC-2019-2020/raw/master/2020-Digital-Classics-slides/sunoikisisdc-data-visualisation_files/odyssey_perseus_lemmatised_books_01-24.zip) (ZIP)
    * Sallust: [Ahlberg 1919 edition](https://github.com/SunoikisisDC/SunoikisisDC-2019-2020/raw/master/2020-Digital-Classics-slides/sunoikisisdc-data-visualisation_files/phi0631.phi001.perseus-lat1.txt) (TXT); [Lemmatised version of Ahlberg edition](https://github.com/SunoikisisDC/SunoikisisDC-2019-2020/raw/master/2020-Digital-Classics-slides/sunoikisisdc-data-visualisation_files/phi0631.phi001.perseus-lat1_lemmatised.txt) (TXT)

#### 2 Tableau and Rawgraphs

* Use one or more of the following tutorials to familiarise yourself with **either** [Tableau Public](https://www.tableau.com/) or [RawGraphs](https://rawgraphs.io/):
    * [Tableau Basics for Beginners Video](https://youtu.be/jEgVto5QME8 )
    * [Tableau's own resources/tutorials](https://www.tableau.com/en-gb/support/help)
    * [Miriam Posner's Tableau Public tutorial](http://miriamposner.com/classes/dh201w19/tutorials-guides/data-visualization/getting-started-with-tableau-public/)
    * [Michele Mauri's RAWGraphs introduction](https://www.youtube.com/watch?v=Yfac2CZJrP0)
    * [RAWGraph's reference guides](https://rawgraphs.io/learning/)
* Choose one of the datasets provided (or – **advanced** – another dataset you are familiar with), and familiarise yourself with the data (e.g. open the CSV in Excel, Numbers or GoogleSheets):
    * [Roman Amphitheaters](https://raw.githubusercontent.com/sfsheath/roman-amphitheaters/master/roman-amphitheaters.csv)
    * [Early Women Graduates](https://github.com/SASDigitalHumanitiesTraining/Visualisation/raw/master/datasets/RHUL-early-graduates.csv)
    * [Roman Mithraea](https://raw.githubusercontent.com/SASDigitalHumanitiesTraining/Visualisation/master/datasets/Mithraea.csv) (incomplete)
    * [London street trees](https://github.com/SASDigitalHumanitiesTraining/Visualisation/blob/master/datasets/london-street-trees-sample.csv) (sample)
* Open the dataset in Tableau/RAWgraphs
* Discuss and share with your group practice visualisations or questions about the dataset
* Particularly in Tableau, there are many different ways to export or share your visualisations (e.g. you may want to experiment with creating a public dashboard) but for the purposes of this exercise, it will be easiest to post your image/vector files to the discussion forum to share with the larger group

[[If you have any technical problems with this exercise, you may ask for help in this forum thread.](https://github.com/SunoikisisDC/SunoikisisDC-2020-2021/issues/18)]
