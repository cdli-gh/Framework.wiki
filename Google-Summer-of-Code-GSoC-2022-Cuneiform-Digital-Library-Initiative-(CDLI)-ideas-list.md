

On this page you will find project ideas for applications to the Google Summer of Code 2022. We encourage creativity; applicants are welcome to propose their own ideas in CDLI realm.

See our issues tracker for tasks: https://gitlab.com/cdli/framework/issues   
See our codebase here: https://gitlab.com/cdli/framework  
  
To join the community [visit here](https://docs.google.com/forms/d/e/1FAIpQLSeHPVb0actA8DDE1NFLgDCCYs2F2HbYy563MJFJcbFYyy3ivQ/viewform).
    
If the main mentor on your prefered project idea is not technical person but a domain specialist, a technical co-mentor or mentors or the other running projects will support you and evaluate your code.   

# About the Cuneiform Digital Library Initiative
The Cuneiform Digital Library Initiative (CDLI) is driven by the mission to enable collection, preservation and accessibility of information— image files, textual annotation, and metadata—concerning all ancient Near Eastern artifacts inscribed with cuneiform. With over 334,000 artifacts in our catalogue, we house information about approximately two-thirds of all sources from cuneiform collections around the world. Our data are publicly available at https://cdli.ucla.edu, and our audience comprises primarily scholars, students, museum staff, and informal learners. 

Through its long history, CDLI is now integral to the Assyriological discipline fabric itself. It is used as a tertiary source, a data hub and a research data repository. Based on Google Analytics reports, CDLI's website is visited on average by 3,000 monthly users in 10,000 sessions and 100,000 pageviews. 78% of these users are recurring visitors. The majority of users access CDLI collections and associated tools seeking information about a specific text or group of texts; insofar as these are available to us, CDLI has authoritative records about where the physical document is currently located, when and where is was originally created and deposited in ancient times, what is inscribed on the artifact and where it has been published. Search results display artifact images and associated linguistic annotations when available.

CDLI is a collaboration of developers, language scientists, machine learning engineers and cuneiform specialists who are creating a software infrastructure to process and analyze curated data. To this effect, we are actively developing two projects: [Framework Update](https://cdli.ucla.edu/?q=news/cdli-core-update) and [Machine Translation and Automated Analysis of Cuneiform Languages](https://cdli-gh.github.io/mtaac/). As part of these endeavors, we are building a natural language processing platform to empower specialists of ancient languages to undertake translation of Sumerian language texts, thus enabling data-driven study of the languages, culture, history, economy and politics of ancient Near Eastern civilizations. In this platform we are focusing on data normalization using Linked Open Data to foster best practices in data exchange, standardization and integration with other projects in digital humanities and computational philology.

The CDLI offers catalogue and text data that are downloadable from our [Github data repository](https://github.com/cdli-gh/data), image files that can be simply harvested online or obtained on demand (including higher resolution images, for research purposes only), and textual annotations that are currently being prepared by the [MTAAC research team](https://cdli-gh.github.io/mtaac/about/).  

# List of potential project ideas
* [Apertium - Phrase-based MT system](#apertium---phrase-based-mt-system)
* [Dependency parser for Sumerian](#dependency-parser-for-sumerian)
* [Digital Library Management](#digital-library-management)
* [Morphological Parser for Sumerian](#morphological-parser-for-sumerian)

MORE TO COME ;-)

# Description of potential projects 

## Apertium - Phrase-based MT system

Mentor(s): Rachit Bansal, supported by Christian Chiarcos

Current statistical and neural models face sparsity issues. For low-resource languages, symbolic machine translation is a viable alternative, and with annotations and annotation tools for Sumerian developed in the last years by CDLI/MTAAC, this becomes now a realistic possibility. 

*Proposal:*
- Develop a Sumerian-English language pair of the Apertium machine translation platform (https://www.apertium.org/). 
- Apertium is relatively widely used for this purpose, it is free software and released under the terms of the GNU General Public License.

*Starting points:*
- https://wiki.apertium.org/wiki/Apertium_New_Language_Pair_HOWTO 
- https://wiki.apertium.org/wiki/How_to_bootstrap_a_new_pair

For this project, it is possible to reach out to the Apertium community, as well (also active on GSoC): 
- http://wiki.apertium.org/wiki/IRC

*Requirements:*
- background in NLP or linguistics
- programming in Python, Java or Perl
- XML

## Dependency parser for Sumerian
Mentor(s): Christian Chiarcos, Max Ionov

As a result of the MTAAC project, we have morphological annotations and syntactic dependencies (and baseline parsers ["pre-annotators"] for them), but morphological analysis is performed independently from (before) syntactic parsing. However, case markers are sensitive to the phrase structure so that both should be predicted in a joint fashion.

*Proposal*: 
- Create a dependency parser that performs syntactic and morphological annotation in parallel. 
- At its most elementary level, this involves the application and evaluation of existing machine learning-based parsers.

*Detailed description*:
- Train and evaluate parsers that performs *joint* morphological and syntactic parsing. 
- Because characters in the Sumerian transliteration do not directly correspond to morphemes, morphological annotations are added as empty nodes in the syntactic parse. This has the advantage of supporting the annotation of texts where morphology is systematically omitted. 
- Corpus and additional description can be found in [a designated GitHub repository](https://github.com/cdli-gh/conjoint-parsing/).
- Proposals should start from the data and instructions in this GitHub directory (e.g., also using [its expanded version](https://github.com/cdli-gh/conjoint-parsing/tree/main/data/expanded)). 

*Pre-requisites*:
- robust programming experience in Python and/or Java
- some background on NLP, machine learning or syntactic parsing
- passing our introductory test: To be considered a candidate, we would ask you to get one parser running on the provided training data and share your evaluation results. Because of its simplicity, we recommend [UDpipe](https://github.com/ufal/udpipe) for this purpose. For UDpipe v.1, see instructions at the [Apertium wiki](https://wiki.apertium.org/wiki/UDPipe).

*Materials*:
- We provide training, development and test data for the GSoC 2022 task for conjoint morphological and syntactic parsing under [https://github.com/cdli-gh/conjoint-parsing](https://github.com/cdli-gh/conjoint-parsing). 
- The format is designed to be processable by standard dependency parsers. The goal is to apply, adjust and evaluate an ensemble of 4-6 off-the-shelf parsers of your choice.

Feel free to reach out to us via Slack channel `#annotation`. Also, please get in touch if you want to propose another topic related to parsing.

## Digital Library Management
Mentor(s): [Jacob L. Dahl ](mailto:jacob.dahl@orinst.ox.ac.uk)   
Topics: Full stack, PHP, images management    

This project is about preparing a dashboard that can show an admin the visual assets of the digital library for each artifact but also add, edit, delete, images using our archival images serve as a source of better quality images to prepare their web counterpart. Access to images should also be managed there (some images are not public).  

**Objectives**  

_Primary_  
* Develop a dashboard and a series of workflows so admins can manage the digital library (dl)
* Populate the tables with information from the current dl 
* Keep the system flexible so we can create an extension for crowdsourcing of images in the future

_Secondary_  
* Assist in setting up an automated grab of archival and raw images from the VM, to the archival server. These images will have been uploaded through the images manager or the minio interface.   
* Set up a granular access to images at the image level (instead of at the artifact level)  

**Operations handled by the images manager**
* Create web version of images for an artifact using the archival version
* Change the type for an image (main, detail, envelope, lineart, lineart detail, etc)
* Associate existing images with a different artifact (when an error was made)
* Associate images with artifacts, images which are currently associated with no artifact
* Overview of assets for one artifact
* Overview of assets for all artifacts (stats, also per collection)
* Granular access for images management

**Skills**  
* Familiarity with tiff / jpg  and vector handling libraries
* Familiarity with managing larger sets of files
* Understanding of Docker, linux
* PHP / CakePHP/HTML/CSS
* Able to communicate complex ideas to non-specialists

## Morphological Parser for Sumerian
Mentor(s): Christian Chiarcos

*Proposal*: 
- Create an FST-parser that performs morphological annotation 
- At its most elementary level, this requires fleshing out the existing [SFST prototype](https://github.com/cdli-gh/sumor), but depending on choice, any FST framework can be used. 

*Detailed description*:
- Morphological parsing for Sumerian is challenging because it requires three (rather than conventional) two levels of morphological analysis, i.e.,
   - morphological rules (features <-> morphemes), e.g., `ruler<N><ERG>` <-> `ensik-e`, `ruler<N><ABS>` <-> `ensik-0`
   - morphophonological rules (morphemes <-> transcription), e.g.,  `ensik-e` <-> `ensike`, `ensik-0` <-> `ensik`
   - transliteration rules (transcription <-> transliteration), e.g., `ensike` <-> *ensi2-ke*, `ensik` <-> *ensi2* 
- Available solutions for Sumerian morphology so far are lookup-based (e.g., in ORACC) or statistical (e.g., in CDLI). A rule-based system does not exist yet. 
- Given a textbook grammar such as [Jagersma (2010)](https://scholarlypublications.universiteitleiden.nl/handle/1887/16107).
  - Implement grammatical rules in an FST system
  - Bootstrap a lexicon from existing CDLI resources
  - Implement morphophological and orthographic rules
  - Evaluate against textbook glosses, optionally also against CDLI corpora
- In the end, you should aim to provide a grammar that can analyze and generate basic nominal and verbal forms. You should support full nominal morphology including [case stacking](https://en.wikipedia.org/wiki/Suffixaufnahme#Sumerian) and document the remaining gaps.

*Pre-requisites*:
- basic programming experience
- some background on NLP or linguistics
- passing our introductory test: 
   - *Either* clone the [sumor repository](https://github.com/cdli-gh/sumor) and extend it with one additional example from Jagersma (2010) 
   - *or* (if you prefer) write a similarly small-scale generator (3-5 forms) in an FST engine of your choice, e.g., [HFST](https://wiki.apertium.org/wiki/Starting_a_new_language_with_HFST), [FOMA](https://wiki.apertium.org/wiki/Foma), etc.

*Materials*:
- recommended textbook: [Jagersma (2010)](https://scholarlypublications.universiteitleiden.nl/handle/1887/16107)
- SFST prototype: [SuMor](https://github.com/cdli-gh/sumor)
- optionally: morphological annotations of [MTAAC](https://github.com/cdli-gh/mtaac_gold_corpus/tree/workflow/morph/to_dict) and [ETCSRI/ORACC](https://github.com/cdli-gh/mtaac_gold_corpus/tree/workflow/morph/external)

Feel free to reach out to us via Slack channel `#annotation`. Also, please get in touch if you want to propose another topic related to morphology or parsing.
