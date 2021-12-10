
On this page you will find project ideas for applications to the Google Summer of Code 2021. We encourage creativity; applicants are welcome to propose their own ideas in CDLI realm.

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
* [Aggregating components into a phrase-based MT system - Apertium](#aggregating-components-into-a-phrase-based-mt-system---apertium)
* [Dependency parser for Sumerian](#dependency-parser-for-sumerian)
* [Digital Library Management](#digital-library-management)


# Description of potential projects 



## Aggregating components into a phrase-based MT system - Apertium

Mentor(s): Rachit Bansal, supported by Christian Chiarcos

Current statistical and neural models face sparsity issues. For low-resource languages, symbolic machine translation is a viable alternative, and with annotations and annotation tools for Sumerian developed in the last years by CDLI/MTAAC, this becomes now a realistic possibility. 

Proposal: Develop a Sumerian-English language pair of the Apertium machine translation platform (https://www.apertium.org/). 

Apertium is relatively widely used for this purpose, it is free software and released under the terms of the GNU General Public License.

Starting points:

- https://wiki.apertium.org/wiki/Apertium_New_Language_Pair_HOWTO 
- https://wiki.apertium.org/wiki/How_to_bootstrap_a_new_pair

For this project, it is possible to reach out to the Apertium community, as well (also active on GSoC): 

- http://wiki.apertium.org/wiki/IRC

Requirements:
- background in NLP or linguistics
- programming in Python, Java or Perl
- XML

## Dependency parser for Sumerian
Mentor(s): Christian Chiarcos, Max Ionov

As a result of the MTAAC project, we have morphological annotations and syntactic dependencies (and baseline parsers ["pre-annotators"] for them), but morphological analysis is performed independently from (before) syntactic parsing. However, case markers are sensitive to the phrase structure so that both should be predicted in a joint fashion.

Proposal: Create a dependency parser that performs syntactic and morphological annotation in parallel. This involves two main tasks: Data preparation and machine learning.

Requirements:
- programming in Python or Java

Detailed description:
Goal is to develop a parser that performs joint morphological and syntactic parsing. Because characters in the transliteration do not directly correspond to morphemes, morphological annotations are added as empty nodes in the syntactic parse. This has the advantage of supporting the annotation of texts where morphology is systematically omitted.

Steps:
- Take current MTAAC dependencies and transform them to phrase structures. Create an `NP` node for every noun that has a dependent and a `CL` node for every verb that has a dependent. Mark the head with the relation `HD`, link all dependencies to the newly created phrase by means of their dependency relation.

	Example:

		# tr.en: ruler of Lagasz built his E-dura
		1       ...-x-x _[_]    u       u       7       dep     _
		2       ensi2   ensi2[ruler]    N       N       7       ERG     _
		3       lagasz{ki}-ke4  lagasz{ki}[1]   SN      SN.GEN.ERG      2       GEN     _
		4       e2      e2[house]       N       N       6       nmod       _
		5       ansze   _       N       N       6       nmod       _
		6       dur9{ur3}-ka-ni e2-{ansze}du24-ur3[1]   TN      TN.3-SG-H-POSS.ABS      7       ABS     _
		7       mu-na-du3       du3[build]      V       VEN.3-SG-H.DAT.3-SG-H-A.V.3-SG-P        0       root    _

	Expected result:

		# tr.en: ruler of Lagasz built his E-dura
		(CL
		  (u-dep       ...-x-x)
		  (NP-ERG
		    (N-HD      ensi2)
		    (SN-GEN    lagasz{ki}-ke4) )
		  (NP-ABS
		    (N-nmod    e2)
		    (N-nmod    ansze)
		    (TN-HD     dur9{ur3}-ka-ni) )
		  (V-HD        mu-na-du3) )

- Integrate the morphosyntactic analysis into the tree structure. Every `.`-separated element of the morphological analysis should become a separate node in the phrase node that represents the original token. The word itself is treated like an opaque string and positioned in accordance with its POS tag in the morphological analysis and marked as the head. All other morphology nodes receive the empty string (`*`).

	Expected result:

		# tr.en: ruler of Lagasz built his E-dura
		(CL
		  (u-dep          ...-x-x)
		  (NP-ERG
		    (N-HD          ensi2)
		    (SN-GEN                           # phrase = original word 
		      (SN-HD       lagasz{ki}-ke4)	# insert token to the position of its POS
		      (GEN         *) 
		      (ERG         *) ) )             # segmentation follows original annotation 
		  (NP-ABS
		    (N-nmod
		      (N-HD         e2) )              # no additional morphology given
		    (N-nmod    
		      (N-HD         ansze) )           # no additional morphology given
		    (TN-HD
		      (TN-HD        dur9{ur3}-ka-ni)   # insert token into the position of its POS
		      (3-SG-H       *
		      (POSS         *)
		      (ABS          *) ) )
		  (V-HD
		    (VEN            *)
		    (3-SG-H         *)
		    (DAT            *) 
		    (3-SG-H-A       *)
		    (V-HD           mu-na-du3)          # insert token into the position of its POS
		    (3-SG-P         *) ) )

	Remark: This transformation should *strictly mirror* the original format. A more correct analysis would be to attach the `ERG` node to `NP-ERG`, but such linguistically informed interpretation is beyond the scope of this task. 
- Convert to a dependency representation, with `HD`-marked nodes as heads and terminal nodes as tokens

	Expected result
	
		1  ...-x-x         u        16 dep
		2  ensi2           N        16 ERG
		3  lagasz{ki}-ke4  SN       2  GEN
		4  *               GEN      3  _
		5  *               ERG      3  _
		6  e2              N        8  nmod
		7  ansze           N        8  nmod
		8  dur9{ur3}-ka-ni TN       16 ABS
		9  *               3-SG-H   8  _
		10 *               POSS     8  _
		11 *               ABS      8  _
		12 *               VEN      16 _
		13 *               3-SG-H   16 _
		14 *               DAT      16 _ 
		15 *               3-SG-H-A 16 _
		16 mu-na-du3       V        0  root
		17 *               3-SG-P   16 _
- Replicate (and possibly, improve) a state-of-the-art approach on dependency parsing with empty categories (see https://www.aclweb.org/anthology/K17-1035/) on the resulting parses.

### Update on available training and test data

We now provide training, development and test data for the GSoC 2021 task for conjoint morphological and syntactic parsing under [https://github.com/cdli-gh/conjoint-parsing](https://github.com/cdli-gh/conjoint-parsing). Note that the expanded data (with one morpheme per line) is slightly different from the format described above:
- Instead of creating empty nodes, we repeat the full word for every morpheme.
- We  include placeholders for all morphemes ("slots") that are *possible* for a given part of speech, including those that are empty. These are marked by the entry in their part-of-speech column (`N1`..`N6` for nouns and proper nouns, `V1`..`V16` for verbs), the morphological head carries the original part of speech (in place of `N1` and `V12`) and the syntactic dependencies. 
- The motivation for providing the data also in this way is that we can experiment with standard dependency parsers (in addition to those that support empty category parsing). Again, this setting is slightly different from the one sketched above, as off-the-shelf parsers can be directly applied.

Proposals can either start either from the [original task description above](https://github.com/cdli-gh/Framework/wiki/Google-Summer-of-Code-GSoC-2021-Cuneiform-Digital-Library-Initiative-(CDLI)-ideas-list#dependency-parser-for-sumerian) (and work along these lines, including expanding the data) or with the data and instructions in this GitHub directory (e.g., also using [its expanded version](https://github.com/cdli-gh/conjoint-parsing/tree/main/data/expanded)). In either case, the base data for three subcorpora is now under [data/classical](https://github.com/cdli-gh/Framework/wiki/Google-Summer-of-Code-GSoC-2021-Cuneiform-Digital-Library-Initiative-(CDLI)-ideas-list#dependency-parser-for-sumerian) and [the associated Readme](https://github.com/cdli-gh/conjoint-parsing/blob/main/data/Readme.md) contains some instructions on evaluation and how this data was compiled. Feel free to reach out to us via Slack channel #annotation.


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

## Discovery search and advanced search features
Mentors(s): [Vedant Wakalkar](https://www.linkedin.com/in/karna98/)  
Skills : CakePHP, ElasticSearch, JS, HTML.  

### Objectives

#### Main objectives
* Enable search inscription with sign value permutation
* Add the "IDs" search field to both Simple & Advanced Search.
* “Keywords” in Simple (default) & Advanced Search
* Filter search result by RTI, Image, Transliterations, 3D data.

#### Secondary objectives
* Improve backend core
    1. Port elasticsearch to the cakephp elasticsearch plugin
    1. On Successful implementation of plugin, pagination implementation can be updated by using \Cake\Datasource\Paginator.
    1. Port request to ElasticSearch from cURL to HttpClient.

* Search inscription with sign value permutation
    1. Provide a switch for the user to enable the feature
    1. Restrict sign values list to values with no periods associated and with the period(s) selected by the user
    1. On add or edit, save a sanitized version of an inscription as a list of sign names without word boundaries
    1. Sanitize search input to remove word boundaries and convert to sign names, to search against sign name list in inscriptions
    1. In search results, match sign name with sign value and highlight sign values in atf display  

* Input flexibility enhancement
    1. Convert inscription search input to C-ATF
    1. Convert metadata fields search input to UTF-8

### Reference Links
(Refer comments for more clarity)   
* https://gitlab.com/cdli/framework/-/merge_requests/156
* https://gitlab.com/cdli/framework/-/merge_requests/169
* https://gitlab.com/cdli/framework/-/issues/348 
