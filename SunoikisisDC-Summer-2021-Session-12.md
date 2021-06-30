### Sunoikisis Digital Classics, Summer 2021
## Session 12. The Digital Latin Library

Thursday July 1, 17:15-18:45 CEST

Convenors: Samuel J. Huskey (The University of Oklahoma)

YouTube link: https://youtu.be/CL-J-QSj4uA

Slides: <https://docs.google.com/presentation/d/1aadsUJ2fGj6pp2GeM7FCLkxUqy_mLy1uvvxjM8ctEAk/edit?usp=sharing>

### Session outline

This session will begin with an overview of the two main components of the [Digital Latin Library](https://digitallatin.org/) project (DLL): the [DLL Catalog](https://catalog.digitallatin.org/) and the [_Library of Digital Latin Texts_](https://ldlt.digitallatin.org/).

The first half of the session will focus on the evolution of the DLL Catalog. The original purpose of the DLL Catalog was to be a Linked Open Data hub, providing access to as many Latin texts as possible. However, a number of developments in the field and discoveries in our team's research during the first stages of the project prompted us to set a more modest goal of building authority and work records to facilitate connections between existing projects. Accordingly, this half of the session will describe the issues and challenges of implementing a comprehensive Linked Open Data catalog of texts, and it will detail the strategies and methods we have developed to accomplish our goals.

The _Library of Digital Latin Texts_ (LDLT), the DLL's publishing wing, is an example of how the DLL Catalog can be used to facilitate the creation of new knowledge. Accordingly, the LDLT will be the topic of the second half of the session. The goal of the LDLT is to provide a platform for publishing new, peer-reviewed, born-digital critical editions of Classical, Medieval, and Neo-Latin texts. This part of the session will define what a born-digital critical edition is, at least within the scope of the LDLT. It will also demonstrate how such editions are openning new avenues for research and scholarship.

The session will conclude with an overview of current short- and long-term goals for the project.

### Seminar readings

1. [About the Digital Latin Library's Catalog](https://catalog.digitallatin.org/info/about-catalog).
2. [The DLL's Authority Records](https://catalog.digitallatin.org/info/authority-records).
3. [Individual Records in the DLL's Catalog](https://catalog.digitallatin.org/info/individual-items-catalog).
4. [The DLL's _Library of Digital Latin Texts_](https://digitallatin.org/library-digital-latin-texts).
5. [Gudius](https://digitallatin.org/blog/gudius): A blog post with an example of how the DLL hopes to improve upon traditional critical editions in print.
6. [Demster](https://digitallatin.org/blog/demster): Another blog post to show how the two part of the DLL's mission complement each other.

### Further Reading

1. Berners-Lee, Tim. 2006. "Linked Data - Design Issues". W3.Org. <https://www.w3.org/DesignIssues/LinkedData.html>.
2. Blaney, Jonathan. 2021. "Introduction To The Principles Of Linked Open Data". Programminghistorian.Org. <https://programminghistorian.org/en/lessons/intro-to-linked-data>.
3. Cayless, Hugh A. 2018. "Critical Editions and the Data Model as Interface." In: _Digital Scholarly Editions as Interfaces_, pp. 249-263. Norderstedt: BoD. <https://kups.ub.uni-koeln.de/9119/>
4. Monella, Paolo. 2018. "Why are there no comprehensively digital scholarly editions of classical texts?" In: _Digital Philology: New Thoughts on Old Questions_, pp. 141–159. Padova: libreriauniversitaria.it edizioni. <https://iris.unipa.it/retrieve/handle/10447/294132/580748/monella2018why.pdf>

### Other resources

#### Linked Data

1. The Linked Open Data Cloud. <https://www.lod-cloud.net/>. 
2. "What Are Linked Data And Linked Open Data? | Ontotext Fundamentals". 2021. Ontotext. <https://www.ontotext.com/knowledgehub/fundamentals/linked-data-linked-open-data/>.
3. "What Is Metadata? | Ontotext Fundamentals Series". 2021. Ontotext. https://www.ontotext.com/knowledgehub/fundamentals/metadata-fundamental/.
4. "What Is Semantic Technology? | Ontotext Fundamentals". 2021. Ontotext. https://www.ontotext.com/knowledgehub/fundamentals/semantic-web-technology/.

#### Cross-Disciplinary Standards

- [Dublin Core](https://dublincore.org/resources/metadata-basics/)
- [Schema.org](https://schema.org/)
- [Simple Knowledge Organization System (SKOS)](https://www.w3.org/2004/02/skos/)

#### Domain-Specific Standards

- [Linked Ancient Word Data (LAWD)](https://github.com/lawdi/LAWD)
- [Text Encoding Initiative (TEI)](https://tei-c.org)
- [PeriodO](https://perio.do/en/)
- [CIDOC CRM](http://www.cidoc-crm.org/)

#### Controlled Vocabularies

- [Virtual International Authority File (VIAF)](https://viaf.org/)
- [Cultural Objects Name Authority (CONA)](http://www.getty.edu/research/tools/vocabularies/cona/index.html)
- [Getty Thesaurus of Geographic Names](http://www.getty.edu/research/tools/vocabularies/tgn/index.html)

#### Applications and Software

- [Protégé](https://protege.stanford.edu/): Graphical user interface for designing ontologies.
- [JSON-LD Playground](https://json-ld.org/playground/)

### Exercise

In this exercise, you will manually create an authority record in JSON-LD for the Latin author Publius Ovidius Naso.

Go to <https://catalog.digitallatin.org/authority-record/31097> and gather the following information: 
- Authorized Name - Author Name Latin 
- Author Name Abbreviation 
- Author Name English 
- Author Name Native Language 
- Author Birth Date 
- Author Death Date 
- Perseus Name 
- Floruit/Active 
- Modern Geographic Identity 
- Ancient Geographic Identity 
- L(ibrary) o(f) C(ongress) Source 
- Library of Congress ID 
- VIAF Source 
- L(ibrary) o(f) C(ongress) URI 
- VIAF ID - PHI Number 
- Stoa Number 
- CTS URN 
- Wikipedia URL 
- Wikidata URL 
- ISNI URL 
- BNF URL 
- DNB URL 
- ICCU URL 
- WorldCat Identity 
- Time Period 
- DLL Identifier 
- DLL Page Link

In addition, use <https://viaf.org/> to look up Ovid's name in French, German, Italian, Spanish.

Using the template below, turn that data into JSON-LD by inserting it into the `@graph` segment. I have given you some hints in some places. You can use any text editor (e.g., Notepad, [Atom](https://atom.io/), [VS Code](https://code.visualstudio.com/), etc.) to do this.

```
{
    "@context": {
        "@base": "https://catalog.digitallatin.org/",
        "Abbreviation": "madsrdf:hasAbbreviationVariant",
        "AlsoKnownAs": "madsrdf:variantLabel",
        "AuthorizedName": "madsrdf:authoritativeLabel",
        "BNE": "rdf:resource",
        "BNF": "rdf:resource",
        "BirthDate": "madsrdf:birthDate",
        "CTS": "madsrdf:idValue",
        "DLLid": "madsrdf:idValue",
        "DNB": "rdf:resource",
        "Date": "dcmi:date",
        "DeathDate": "madsrdf:deathDate",
        "EnglishVariant": "madsrdf:variantLabel",
        "ExactExternalAuthority": {
            "@id": "madsrdf:hasExactExternalAuthority",
            "@type": "@id"
        },
        "Floruit": "madsrdf:temporal",
        "FrenchName": "madsrdf:variantLabel",
        "GermanName": "madsrdf:variantLabel",
        "ICCU": "rdf:resource",
        "ISNI": "rdf:resource",
        "ISNIName": "madsrdf:variantLabel",
        "Identifier": {
            "@id": "madsrdf:Identifier",
            "@type": "@id"
        },
        "ItalianName": "madsrdf:variantLabel",
        "LCCN": "rdf:resource",
        "LOC": "rdf:resource",
        "LOCid": "madsrdf:idValue",
        "LatinVariant": "madsrdf:variantLabel",
        "Name": "madsrdf:PersonalName",
        "NativeLanguageVariant": "madsrdf:variantLabel",
        "PHIid": "madsrdf:idValue",
        "PerseusName": "madsrdf:variantLabel",
        "STOAid": "madsrdf:idValue",
        "SpanishName": "madsrdf:variantLabel",
        "TimePeriod": "dcterms:coverage",
        "VIAF": "rdf:resource",
        "VIAFid": "madsrdf:idValue",
        "Variant": "madsrdf:hasVariant",
        "Wikidata": "rdf:resource",
        "WorldCat": "rdf:resource",
        "dcterms": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
        "madsrdf": "http://www.loc.gov/mads/rdf/v1#",
        "rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#"
    },
    "@graph": [
        {
            "@id": "https://catalog.digitallatin.org/dll-author/A5522",
            "Date": {
                "BirthDate": "",
                "DeathDate": "",
                "Floruit": ""
            },
            "ExactExternalAuthority": {
                "BNF": "",
                "DNB": "",
                "ICCU": "",
                "ISNI": "",
                "LCCN": "[Insert "LoC Source" here]",
                "LOC": "[Insert LofC URI" here]",
                "VIAF": "",
                "Wikidata": "",
                "Wikipedia": "",
                "Worldcat": ""
            },
            "Identifier": {
                "CTS": "",
                "DLLid": "",
                "LOCid": "[Insert "Library of Congress ID" here]",
                "PHIid": "",
                "STOAid": "",
                "VIAFid": ""
            },
            "Name": {
                "AuthorizedName": "",
                "Variant": {
                    "Abbreviation": "",
                    "EnglishVariant": "",
                    "FrenchName": "",
                    "GermanName": "",
                    "ItalianName": "",
                    "LatinVariant": "[Insert "Author Name Latin" here]",
                    "NativeLanguageVariant": "",
                    "PerseusName": "",
                    "SpanishName": ""
                }
            },
            "TimePeriod": ""
        },
    ]
}
```
Congratulations! You've created a graph database.😀

Now go to the [JSON-LD Playground](https://json-ld.org/playground/) and paste your work (i.e., everything from the first curly bracket to the last one) into the window "Enter your JSON-LD markup here …" If you have succeeded, you'll be able to view your data in a variety of different serializations by clicking on the tabs below that window. Note that "Signed with RSA" and "Signed with Bitcoin" are not relevant to this exercise.

Finally, ponder the following questions:

1. What are the potential uses for this information?
2. What biases are evident in this data? How could those biases be moderated, if not removed altogether?
3. What role, if any, do human judgment and expertise play in organizing, compiling, and publishing this information in this format? 