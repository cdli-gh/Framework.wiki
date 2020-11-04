On this page you will find project ideas for applications to the Google Summer of Code 2021. We encourage creativity; applicants are welcome to propose their own ideas in CDLI realm.

See our issues tracker for tasks: https://gitlab.com/cdli/framework/issues

To join the community  [visit here](https://docs.google.com/forms/d/e/1FAIpQLSeHPVb0actA8DDE1NFLgDCCYs2F2HbYy563MJFJcbFYyy3ivQ/viewform).
    

# About the Cuneiform Digital Library Initiative
The Cuneiform Digital Library Initiative (CDLI) is driven by the mission to enable collection, preservation and accessibility of information— image files, textual annotation, and metadata—concerning all ancient Near Eastern artifacts inscribed with cuneiform. With over 334,000 artifacts in our catalogue, we house information about approximately two-thirds of all sources from cuneiform collections around the world. Our data are publicly available at https://cdli.ucla.edu, and our audience comprises primarily scholars, students, museum staff, and informal learners. 

Through its long history, CDLI is now integral to the Assyriological discipline fabric itself. It is used as a tertiary source, a data hub and a research data repository. Based on Google Analytics reports, CDLI's website is visited on average by 3,000 monthly users in 10,000 sessions and 100,000 pageviews. 78% of these users are recurring visitors. The majority of users access CDLI collections and associated tools seeking information about a specific text or group of texts; insofar as these are available to us, CDLI has authoritative records about where the physical document is currently located, when and where is was originally created and deposited in ancient times, what is inscribed on the artifact and where it has been published. Search results display artifact images and associated linguistic annotations when available.

CDLI is a collaboration of developers, language scientists, machine learning engineers and cuneiform specialists who are creating a software infrastructure to process and analyze curated data. To this effect, we are actively developing two projects: [Framework Update](https://cdli.ucla.edu/?q=news/cdli-core-update) and [Machine Translation and Automated Analysis of Cuneiform Languages](https://cdli-gh.github.io/mtaac/). As part of these endeavors, we are building a natural language processing platform to empower specialists of ancient languages to undertake translation of Sumerian language texts, thus enabling data-driven study of the languages, culture, history, economy and politics of ancient Near Eastern civilizations. In this platform we are focusing on data normalization using Linked Open Data to foster best practices in data exchange, standardization and integration with other projects in digital humanities and computational philology.

The CDLI offers catalogue and text data that are downloadable from our [Github data repository](https://github.com/cdli-gh/data), image files that can be simply harvested online or obtained on demand (including higher resolution images, for research purposes only), and textual annotations that are currently being prepared by the [MTAAC research team](https://cdli-gh.github.io/mtaac/about/).  

# Potential mentors
* Émilie Pagé-Perron Domain specialist / Web design (full stack) / NLP
* Jacob L. Dahl Domain specialist
* Nisheal John
* Willis Monroe Domain specialist / Python
* Logan Born
* Vedant Wakalkar
* Rune Rattenborg Domain specialist
* Max Ionov NLP / LOD
* Aman Singh


# List of potential project ideas
* [Prepare a universal transliterations converter](#prepare-a-universal-transliterations-converter)
* [Expanding our management of the journals with an open review system](#expanding-our-management-of-the-journals-with-an-open-review-system)
* [Images management 2](#images-management-2)
* [Search added features](#search-added-features)
* [Aggregating components into a phrase-based MT system - Apertium](#aggregating-components-into-a-phrase-based-mt-system---apertium)
* [Dependency parser for Sumerian](#dependency-parser-for-sumerian)
* [Your own project (bring 'em on!)](#your-own-project-bring-em-on)


# Description of potential projects 

## Prepare a universal transliterations converter

issue: 
* https://gitlab.com/cdli/framework/issues/  

Outcomes:
The deliverable for this project is a piece of software which can be used as a standalone, although it should also me implemented in the cdli framework as a service, through API call and through a form for users. THe tool should be written in Python. 


Skills required/preferred: Python, NLP


## Expanding our management of the journals with an open review system


issue: https://gitlab.com/cdli/framework/issues/

Outcomes: 

## Images management 2
This project has two major objectives : 
1) Prepare an image management dashboard for cdli artifacts
2) Set up the collections download feature

### Prepare an image management dashboard for cdli artifacts
We need a dashboard which can show an admin which assets we have for each artifacts but also add, edit, delete, images using our archival images server. Access to images should also be managed there (some images are not public)

### Set up the collections download feature
We have a feature on the current cdli where collections owners can get a package of their images generated and a link sent by email to download the packages of images. We need to implement this feature in Framework. 


## Search added features
- Search per sign name / try all sign reading for each sign in search query
- Search for artifacts with transliterations only
- Search for artifacts with images only

## Aggregating components into a phrase-based MT system - Apertium

## Dependency parser for Sumerian


## Your own project (bring 'em on!)
We are interested in expanding our technological capabilities in processing, analyzing and distributing (including visualization and accessibility) our catalogue and textual derived data. If you have an idea that could be reused either to reproduce your research or enhance further developments in the disciplines of Assyriology, Computational Linguistics or Computer Science, reach out to us and we can work together on preparing a project suitable for you, CDLI and GSoC.

epp@ucla.edu