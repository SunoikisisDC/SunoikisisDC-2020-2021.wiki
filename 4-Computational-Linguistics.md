### Sunoikisis Digital Classics, Fall 2020
## Session 4. Computational Linguistics

Thursday Oct 29, 16:00 UK = 17:00 CET

Convenors: Alek Keersmaekers (KU Leuven), Marton Ribary (Surrey), Thea Sommerschield (Oxford)

YouTube link: https://youtu.be/zjkyZUpvhAQ

Slides: [Combined slides](https://github.com/SunoikisisDC/SunoikisisDC-2020-2021/raw/master/Fall-2020-slides/SunoikisisDC_Fall2020-4.pdf)

### Session outline

This session will give a broad overview computation linguistics as applied to ancient languages, and illustrate some of the methods and techniques through a series of short case studies, by the authors of the projects shown. Dr Ribary will discuss the importance of pre-processing texts, and show a specific case study of semantic clustering and vector representation in Latin text. Dr Sommerschield will talk about the concept of machine learning and discuss her own Pythia project on machine-assisted restoration of damaged Greek inscriptions. Dr Keersmaekers will walk through a pipeline to automatically analyze Greek papyrus texts and their specific problems.

### Seminar readings

[[For discussion in this forum thread.](https://github.com/SunoikisisDC/SunoikisisDC-2020-2021/issues/7)]

* Mike Kestermont & Justin A. Stover. 2016. "The Authorship of the _Historia Augusta_: Two new computational studies." _Bulletin of the Institute of Classical Studies_ 59.2. Pp. 140–157. Available: https://onlinelibrary.wiley.com/doi/epdf/10.1111/j.2041-5370.2016.12043.x
* Marton Ribary & Barbara McGillivray. 2020. “A Corpus Approach to Roman Law Based on Justinian’s Digest.” _Informatics_ 7, 44. Available: https://doi.org/10.3390/informatics7040044

### Further reading

* Yannis Assael, Thea Sommerschield & Jonathan Prag. 2019. “Restoring ancient text using deep learning: a case study on Greek epigraphy.” _Proceedings of the 2019 Conference on Empirical Methods in Natural Language Processing and the 9th International Joint Conference on Natural Language Processing_, pp. 6368–6375. Available: https://arxiv.org/abs/1910.06262
* John Bodel. 2012. “Latin Epigraphy and the IT revolution.” _Epigraphy and the Historical Sciences_, edited by John Davies & John Wilkes. Proceedings of the British Academy 177. Pp. 275–296. Available: https://www.academia.edu/2389348/Latin_Epigraphy_and_the_IT_Revolution_2012
* Giuseppe G. A. Celano, Gregory Crane & Saeed Majidi, 2016. “Part of Speech Tagging for Ancient Greek.” _Open Linguistics_ 1. Available: https://doi.org/10.1515/opli-2016-0020
* Kristina Gulordava. 2018. _Word order variation and dependency length minimisation : a cross-linguistic computational approach._ Thèse de doctorat : Univ. Genève. Available: https://doi.org/10.13097/archive-ouverte/unige:106855. (Esp. chapter 3, “The DLM principle and word order variability at the language level,” pp. 64-106).
* Alek Keersmaekers. 2020. “Automatic Semantic Role Labeling in Ancient Greek Using Distributional Semantic Modeling.” _Proceedings of 1st Workshop on Language Technologies for Historical and Ancient Languages_, pp. 59–67. Available: https://www.aclweb.org/anthology/2020.lt4hala-1.9
* Alek Keersmaekers, 2020. “Creating a richly annotated corpus of papyrological Greek: The possibilities of natural language processing approaches to a highly inflected historical language.” _Digital Scholarship in the Humanities_ 35-1, pp. 67–82. DOI: https://doi.org/10.1093/llc/fqz004 (not open access)
* Francesco Mambrini & Marco Passarotti, 2012. “Will a Parser Overtake Achilles? First experiments on parsing the Ancient Greek Dependency Treebank.” _ Proceedings of the Eleventh International Workshop on Treebanks and Linguistic Theories (TLT11). 30 November – 1 December 2012, Lisbon, Portugal._ Available: https://publicatt.unicatt.it/handle/10807/37956
* Barbara McGillivray. 2013. _Methods in Latin Computational Linguistics._ Brill. (Not open access.)
* Marton Ribary. 2020. “A Relational Database of Roman Law Based on Justinian’s Digest.” _Journal of Open Humanities Data_, 6(1), p.5. Available: http://doi.org/10.5334/johd.17

### Other resources

* Pythia notebooks and tutorials
  * [Jupyter notebooks](https://colab.research.google.com/drive/16RfCpZLm0M6bf3eGIA7VUPclFdW8P8pZ)
  * [How-to on Github](https://github.com/sommerschield/ancient-text-restoration)
  * [Documentation and further links on DC Wiki](https://wiki.digitalclassicist.org/Pythia)
* [Linking Latin project](https://lila-erc.eu/) (and especially [Latin word embeddings](https://embeddings.lila-erc.eu))
* [Marton's Justinian Digest project](https://gitlab.eps.surrey.ac.uk/mr0048/pydigest), including [demo codes](https://gitlab.eps.surrey.ac.uk/mr0048/pydigest/-/tree/master/demo) and [Collab notebook](https://colab.research.google.com/drive/1fBsLYLeuh4raQ1CGfvlWAZe2ftKRzHXR)
* [Pedalion](https://github.com/alekkeersmaekers/PRL), Alek's semantic role labeller on Github

### Exercise

1. Using one (or more) of the following resources, familiarise yourself with the principles of treebanking in either Greek or Latin.
   * Print guidelines:
      * [Latin Guidelines (Bamman et al. 2007)](https://github.com/PerseusDL/treebank_data/blob/master/v1/latin/docs/guidelines.pdf)
      * [Ancient Greek Guidelines (Celano 2018)](https://github.com/PerseusDL/treebank_data/blob/master/AGDT2/guidelines/Greek_guidelines.md)
   * Video tutorials: 
      * [Vanessa Gorman's Treebanking playlist](https://www.youtube.com/playlist?list=PLZUQZ95zNNL8S4NrfT7KgdlmtBEgHIq5D)
      * [Treebanking with Arethusa I](https://www.youtube.com/watch?v=FbRRoVnVuDs) and [Treebanking with Arethusa II](https://www.youtube.com/watch?v=hp-bhasd96g)
      * [Polina Yordanova & Vanessa Gorman's SunoikisisDC session (2019)](https://youtu.be/dVaybNt5Dgw) on Youtube
2. Looking at the exercise described in this [Treebanking session](https://github.com/SunoikisisDC/SunoikisisDC-2019-2020/wiki/DC-Session-6-Treebanking-1#user-content-exercise), create an account on Perseids and attempt to Treebank the first few sentences in either: Phaedrus _Fable_ 1.1, Aesop _Fable_ 38, **or** a Greek or Latin text of your choice that you know very well. Compare your trees with your teammate·s before bringing the results to class next week.

* If you have any technical problems or questions about Treebanking or Arethusa, you may ask in [this forum thread](https://github.com/SunoikisisDC/SunoikisisDC-2020-2021/issues/8) and we or your colleagues may be able to help.
