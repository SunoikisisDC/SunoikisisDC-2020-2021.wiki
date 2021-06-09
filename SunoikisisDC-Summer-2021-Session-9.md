### Sunoikisis Digital Classics, Summer 2021
## Session 9. Named Entity Recognition and Prosopography

Thursday June 10, 17:15-18:45 CEST

Convenors: Monica Berti (University of Leipzig) and Gabriel Bodard (ICS London)

YouTube link: https://youtu.be/VYSVaK_cLWs

Slides:

### Session outline

In this session we will present the history of collecting names and lives of ancient persons (onomastics and prosopography), including historical and in databases or other digital forms, including discussion of the [Lexicon of Greek Personal Names](http://www.lgpn.ox.ac.uk/), the [SNAP:DRGN Project](https://snapdrgn.net/), and linking information between person-databases. We will then look at the concept of Named Entity Recognition (NER), and how this methodology can be used to create annotations of canonical individuals, including authors and subjects of ancient works, for digital research.

### Seminar readings

* M. Berti et al. “Documenting Homeric Text-Reuse in the _Deipnosophistae_ of Athenaeus of Naucratis”. In _Digital Approaches and the Ancient World_. Ed. by G. Bodard, Y. Broux, and S. Tarte. BICS Themed Issue 59(2), 2016, pp. 121-139. DOI: https://doi.org/10.1111/j.2041-5370.2016.12042.x 
* M. Berti. “Historical Fragmentary Texts in the Digital Age”. In _Digital Classical Philology. Ancient Greek and Latin in the Digital Revolution_. Ed. by M. Berti. Series “Age of Access? Grundfragen der Informationsgesellschaft” 10. Berlin and Boston: De Gruyter, 2019, pp. 257-276. DOI: https://doi.org/10.1515/9783110599572-015
* M. Berti. “Named Entity Annotation for Ancient Greek with INCEpTION”. In _Proceedings of CLARIN Annual Conference 2019_. Ed. by K. Simov and M. Eskevich. Leipzig, Germany: CLARIN 2019, pp. 1-4. Available https://office.clarin.eu/v/CE-2019-1512_CLARIN2019_ConferenceProceedings.pdf

### Further readings

* S. Bird, E. Klein, E. Loper. _Natural Language Processing with Python. Analyzing Text with the Natural Language Toolkit_. O'Reilly 2009. Available https://www.nltk.org/book/ and http://www.nltk.org/book_1ed/
* G. Bodard. 2021. “Linked Open Data for Ancient Names and People,” in _Linked Open Data for the Ancient Mediterranean: Structures, Practices, Prospects_ (edd. Bond, Dilley, Horne). _ISAW Papers_ 20 (2021). Available: http://dlib.nyu.edu/awdl/isaw/isaw-papers/20-4/
* G. Bodard, Hugh Cayless, Mark Depauw, Leif Isaksen, K. Faith Lawrence, Sebastian Rahtz†. 2017. “Standards for Networking Ancient Person-data: Digital approaches to problems in prosopographical space.” _Digital Classics Online_ 3.2 (2017). Available: http://dx.doi.org/10.11588/dco.2017.0.37975
* Jing Li, Aixin Sun, Jianglei Han, Chenliang Li. “A Survey on Deep Learning for Named Entity Recognition.” [arXiv:1812.09449](https://arxiv.org/abs/1812.09449)
* E. Matthews & S. Rahtz. 2013. “The Lexicon of Greek Personal Names and classical web services.” In _The Digital Classicist 2013_, es. S. Dunn & S. Mahony, Bulletin of the Institute of Classical Studies Supplement 122. Pp. 107–124. Available: <https://ora.ox.ac.uk/objects/uuid:7fb942c1-ffd7-415f-942c-6d5a75808434>.
* D. Nouvel, M. Ehrmann, S. Rosset. _Named Entities for Computational Linguistics_. Wiley 2016. DOI: [10.1002/9781119268567](https://onlinelibrary.wiley.com/doi/book/10.1002/9781119268567)
* Verboven, K., Carlier, M. & Dumolyn, J. 2007. “A Short Manual to the Art of Prosopography.” In Keats-Rohan (ed.) _Prosopography Approaches and Applications: A Handbook_. Oxford: Oxford University Press. Pp. 35–69. Available: <https://prosopography.history.ox.ac.uk/images/01%20Verboven%20pdf.pdf>

### Reference materials

* [Digital Athenaeus](http://www.digitalathenaeus.org/)
* [INCEpTION - Digital Athenaeus](https://inception-project.github.io//use-cases/digital-athenaeus/)
* [Lexicon of Greek Personal Names](https://www.lgpn.ox.ac.uk/)
* [Standards for Networking Ancient Prosopographies](https://snapdrgn.net/)

### Exercise

**Option 1**

Search lemmata and inflected forms of ancient Greek NEs in the [Named Entities Digger](http://www.digitalathenaeus.org/tools/KaibelText/named_entities_digger.php) and in the [Named Entities Concordance](http://www.digitalathenaeus.org/tools/KaibelText/named_entities_concordance.php) of the _Digital Athenaeus_ project. Explore how they are annotated and the kind of data displayed in the output.

**Option 2**

1. Look at the instructions and example query given on [this SNAP:DRGN page](http://snapdrgn.net/archives/380). Try not to be scared by the complex query language, all you need to do is add identifiers and copy and paste the rest!
1. Go to the [SNAP Sparql query page](https://snap.dighum.kcl.ac.uk/query/), and copy the sample piece of code from the page about into the query box, just to check that it works.
1. The search results will be in the form of a snippet of RDF downloaded onto your computer; you will need to open this in a text editor and copy the URL from there into your browser to see the page.
1. Visit at least one (ideally all three) of [LGPN](https://www.lgpn.ox.ac.uk/), [Trismegistos](https://trismegistos.org.) and [PIR](https://pir.bbaw.de/) and search or browse for a person on each.
1. Using the instructions to construct a SNAP identifier for your person, try to find them in the SNAP query form. Pay careful attention to spaces, upper- and lower-case, and other things that might break the code!
1. As above, copy the URL from the text file on your desktop, and look at the web page it returns. Does the SNAP page contain more or less information than you expected. Can you speculate as to why?