On this page you will find project ideas for applications to the Google Summer of Code 2018. Applicants are however welcome to propose their own ideas.

## About the Cuneiform Digital Library Initiative
The mission of the Cuneiform Digital Library Initiative (CDLI) is to collect, preserve and make available images, text and metadata of all artifacts inscribed with cuneiform and related ancient Near Eastern scripts. It is the sole project with this mission and we estimate that our 331,000 catalogue entries cover some two-thirds of all sources in collections around the world. Our data are available publicly at https://cdli.ucla.edu and our audiences comprise primarily scholars and students, but with growing numbers of informal learners.

The CDLI, through its long history, is now part of the Assyriological discipline fabric itself. According to Google Analytics, the CDLI website is visited on average by 3,000 monthly users through 10,000 sessions and 100,000 pageviews. 78% of these users are recurring visitors. The CDLI collection and its related tools are used in varied ways, but a majority of users is seeking information about a specific text or group of texts; the CDLI informs them about where the physical document is currently located, when and where is was originally created and deposited in ancient times, what is inscribed on the artifact and where it has been published. Search results display artifact images and associated annotation when available.

The CDLI currently has two research projects on the way, the [CDLI Framework Update](https://cdli.ucla.edu/?q=news/cdli-core-update) and the [Machine Translation and Automated Analysis of Cuneiform Languages](https://cdli-gh.github.io/mtaac/)

To follow our research, see [an overview](https://cdli-gh.github.io/research_introduction.html) of the tools we use to track our work.

The CDLI data comprises catalogue (340 000 entries) and text data that can be downloaded from our [Github data repository](https://github.com/cdli-gh/data), images which can be harvested or obtained on demand (including higher resolution images, for research purposes only) and textual annotations which are currently being prepared by the [MTAAC research team](https://cdli-gh.github.io/mtaac/about/).


## Potential project ideas

 * [API for data retrieval](#api-for-data-retrieval-on-cdli-easy)
 * [Integrating CDLI corpora to CLTK/NLTK](#integrating-cdli-corpora-to-cltknltk-easy)
 * [Computer vision challenge for the cuneiform script](#)
 * [Multiple layer annotations querying](#)
 * [Textual annotations visualization](#)
 * [Textual data validation](#)
 * [Catalogue and text data visualization](#)
 * [Sumerian Stemmer challenge](#)
 * [Your own project](#)



### API for data retrieval on CDLI (easy)
Description (2-5 sentences)
Expected outcomes
Skills required/preferred 
Possible mentors

### Integrating CDLI corpora to CLTK/NLTK (easy)
Developing new tools and resources for research is amazing but even more when it is reusable and uses recognized standards. There currently exist no off-the-shelf tool to perform basic natural language processing tasks on cuneiform transliteration such as calculating average text length, line length, tokens (words, signs) frequencies, etc. Those are the most basic operations one should have access to perform to start evaluating a corpus for further processing ans analysis.  

One of the challenges here is to deal with the fact that the cuneiform corpus is always evolving: We know less about the Sumerian and Akkadian languages than Hindi or Ancient Geek so each new research can bring improvements to the corpus. the Classical language toolkit (CLTK) deals with fixed versions of corpora, so a process must be set up to address this particularity of our corpus.

This work can be done for a specific language (Sumerian or Akkadian) or all languages, or for a specific corpus, as long as developpement is thought with the expansion to the whole corpus of cuneiform texts in mind. 

Getting started : 
- [NLTK](http://www.nltk.org/) 
- [CLTK](https://github.com/cltk/cltk)
- [How to add a corpus to the CLTK](https://github.com/cltk/cltk/wiki/How-to-add-a-corpus-to-the-CLTK)
- [CDLI textual data and catalogue](https://github.com/cdli-gh/data)

Tasks:
- Choose which methods should be implemented (with justification)
- Develop a system for corpus versioning and integration to the CLTK
- Implement, test and fine-tune the chosen methods.

Outcomes : 
The deliverables of the projects are a chosen corpus accessible to the CTLK, chosen basic NLP function available to apply to the corpus and a whole field of research finally getting access to primary, essential tools to process their primary sources.

Skills required/preferred: 
- Familiarity with Python
- Familiarity with the NLTK and the CLTK
- Interest in Natural Language Processing

Possible mentors:
- Jayanth
- Émilie Pagé-Perron

### Computer vision challenge for the cuneiform script (medium)
Description
Expected outcomes
Skills required/preferred 
Possible mentors

### Multiple layer annotations querying (hard)
Description
Expected outcomes
Skills required/preferred 
Possible mentors

### Annotation viz from RDF  -> dot - > GraphViz (hard)
Description
Expected outcomes
Skills required/preferred 
Possible mentors

### PyOracc development (medium)
Description
Expected outcomes
Skills required/preferred 
Possible mentors


### Functionalities enhancement (easy)
Design implementation
Description
Expected outcomes
Skills required/preferred 
Possible mentors

### Stemmer challenge for the Sumerian Language (medium)
Description
Expected outcomes
Skills required/preferred 
Possible mentors


### Your own project (easy-medium-hard)
We are interested in expanding our capacity in processing, analyzing and distributing (including visualization and accessibility) of our catalog and textual derived data. If you have an idea of which the deliverable could be reused either to reproduce your research or employed for further developpements in the disciplines of Assyriology, Computational Linguistics or Computer Science, reach out to us and we can work on preparing a project suitable for GSoC.

cdli@ucla.edu