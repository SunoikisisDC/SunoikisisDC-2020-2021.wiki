### Sunoikisis Digital Classics, Fall 2020
## Session 7. Using Treebanks

Thursday Nov 19, 15:30 UK = 16:30 CET

Convenors: Francesca Dell’Oro (University of Lausanne), Vanessa Gorman (University of Nebraska-Lincoln), Marja Vierros (Helsinki), Polina Yordanova (Helsinki)

YouTube link: https://youtu.be/EfHnR0nl9tE

Slides: [Part 1 (Yordanova)](https://github.com/SunoikisisDC/SunoikisisDC-2020-2021/blob/master/Fall-2020-slides/Sunoikisis2020-Session7-UsingTreebanks-PY.pdf); [Part 2 (Vierros)](https://github.com/SunoikisisDC/SunoikisisDC-2020-2021/blob/master/Fall-2020-slides/Sunoikisis%202020%2C%20session%207%20MV.pdf); [Part 3 (DellOro)](https://github.com/SunoikisisDC/SunoikisisDC-2020-2021/raw/master/Fall-2020-slides/TreebanksAutomaticAnnotation.pdf)

### Session outline

1. Welcome and intro to treebanking (PY)
1. Treebanks to study specific linguistic phenomena in Greek papyri (MV & PY)
1. Stylometric study and authorship attribution on Xenophon (VG)
1. Automatic annotation of Latin and Greek texts: lemmatisation, morphological analysis and dependency parsing (FDO)
1. Presentation of exercise (PY)

### Seminar readings

* Francesca Dell'Oro, Helena Bermúdez Sabel & Paola Marongiu. 2020. “Implemented to Be Shared: the WoPoss Annotation of Semantic Modality in a Latin Diachronic Corpus.” _Sharing the Experience: Workflows for the Digital Humanities. Proceedings of the DARIAH-CH Workshop 2019_. Available: https://zenodo.org/record/3739440#.XzqoTZMzZTZ
* Vierros, M. 2018. “Linguistic Annotation of the Digital Papyrological Corpus: Sematia.” In Nicola Reggiani (Editor), _Digital Papyrology II: Case Studies on the Digital Edition of Ancient Greek Papyri_. Berlin, Boston: De Gruyter. Pp. 105–118. Available: https://doi.org/10.1515/9783110547450-006

[[For discussion in this forum thread](https://github.com/SunoikisisDC/SunoikisisDC-2020-2021/issues/13)]

### Further reading

* Celano Giuseppe. 2014. “A Computational Study on Preverbal and Postverbal Accusative Object Nouns and Pronouns in Ancient Greek.” _The Prague Bulletin of Mathematical Linguistics_ 101, pp. 97–110. Available: https://doi.org/10.2478/pralin-2014-0006.
* Vanessa B. Gorman & Robert J. Gorman. 2016. “Approaching Questions of Text Reuse in Ancient Greek Using Computational Syntactic Stylometry.” _Open Linguistics_ 2, 500-510. Available: https://doi.org/10.1515/opli-2016-0026
* Robert J. Gorman. 2019. “Author Identification of Short Texts Using Dependency Treebanks without Vocabulary.”  _Digital Scholarship in the Humanities_. Available: https://doi.org/10.1093/llc/fqz070
* Dag Haug. 2015. “Treebanks in historical linguistic research.” In Carlotta Viti (ed.), _Perspectives on Historical Syntax_, Benjamins, pp. 188-202. http://folk.uio.no/daghaug/historical-treebanks.pdf
* Alek Keersmaekers et al. 2019. “Creating, Enriching and Valorising Treebanks of Ancient Greek: the ongoing Pedalion-project.” Paris. Available at: https://syntaxfest.github.io/syntaxfest19/proceedings/papers/paper_68.pdf
* Francesco Mambrini. 2019. “Nominal vs Copular Clauses in a Diachronic Corpus of Ancient Greek Historians.” _Journal of Greek Linguistics_ 19, 90-113. Available: https://doi.org/10.1163/15699846-01901003
* Francesco Mambrini & Marco Passarotti. 2016. "Subject-Verb Agreement with Coordinated Subjects in Ancient Greek. A Treebank-Based Study." _Journal of Greek Linguistics_ 16 (2016:1), 87–116. Available: https://doi.org/10.1163/15699846-01601003
* Marco Passarotti. 2019. "The Project of the Index Thomisticus Treebank." In Monica Berti (ed), _Digital Classical Philology: Ancient Greek and Latin in the Digital Revolution_. De Gruyter. Pp. 299–320. Available: https://doi.org/10.1515/9783110599572-017

### Exercise

In groups, attempt one of the following exercises:

1. Familiarise yourself with the [Paratypa Variations](https://papygreek.hum.helsinki.fi/variations) tool.
   * The diphthong /οι/ has occasionally been replaced with /υ/ by the writers in papyrus texts. This reflects the pronunciation of the diphthong. Try to find with the Paratypa tool how many instances there are where /οι/ has been written as /υ/… 
      1. anywhere within a word 
      1. preceded by /ν/ and followed by /κ/? What word is the most common and is there a common factor in these cases? 
      1. at the beginning of the word? How many of these are the the plural masculine article οἱ? 
      1. at the end of the word? 
      1. how many of the instances in each of the previous queries are dated BCE? 
      1. (extra) try out the regex mode for searching simultaneously this variation preceded by any stop (κ, π, τ,) with their aspirated (χ, φ, θ) and voiced  (γ, β, δ) variants.

2. Second option:
   * Use one or more of the following resources to learn about the [Iliados Structural Search](http://www.iliados.com/) tool:
     * [Nick Kallen's overview of Iliados query language](https://github.com/nkallen/pseudw/wiki/Structural-Search)
     * [Nick Kallen's description of Perseus Treebank](https://github.com/nkallen/treebank-greek/blob/master/docs/guidelines.pdf?raw=true) (PDF)
     * [Francesco Mambrini's demo (Sunoikisis 2020)](https://youtu.be/FiYnT-nnHd8?t=3403) (20 minutes starting at 56:43)
   * In Ancient Greek, neuter plural subjects trigger either plural or singular agreement with the verb. This is supposed to be a relic of an old Indo-European collective number. How frequently does this happen in Homer? And in Aeschylus? Which agreement pattern is more frequent? Use Iliados to answer these questions. Remember to:
     * formulate the problem as clearly as possible
     * define the features of the treebank tokens that you want to consider (number, gender, syntactic relation...)
     * find out how to build a query that selects these features using the syntax of the query language implemented by Iliados

3. Optional advanced exercise (automatic annotation):
   * Visit the [WoPoss Github repository](https://github.com/WoPoss/automatic_annotation) and click on the **Launch Binder** button, to launch the code environment in your browser. It will take a few minutes to load, but then you may select either the `Greek.ipynb` or `Latin.ipynb` notebook. Follow the in-line instructions and run the code snippets, and see if you can work out how the annotations are being generated. How good are the results? How does this compare to the manual annotation of morphology and syntax in Arethusa?

[[If you have any technical or practical problems with any of these exercises, you can ask questions in this forum thread, where the tutors or your peers may be able to help](https://github.com/SunoikisisDC/SunoikisisDC-2020-2021/issues/14)]