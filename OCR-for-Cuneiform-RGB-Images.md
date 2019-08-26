# OCR for Cuneiform RGB Images - GSoC 2019 with CDLI

## About the project

Previously work had been done on extracting and classifying cuneiform characters which involved the use of scanned 3d cuneiform dataset [Nils M. Kriege et al.](https://arxiv.org/pdf/1802.05908.pdf), [D. Fisseler et al.](http://www.cuneiform.de/fileadmin/user_upload/documents/scch2013_fisseler.pdf), [Hubert Mara et al.](https://www.researchgate.net/publication/220955304_GigaMesh_and_Gilgamesh_-_3D_Multiscale_Integral_Invariant_Cuneiform_Character_Extraction). These 3d datasets are large in size and have limited number of samples for particular cuneiform characters. Also in some cases after individual wedges were extracted, manual post-processing was needed to specify the affiliation of the wedges to the cuneiform signs/characters which required a lot of time. 

The goal of the project involves developing a system:
1. That takes as input: Cuneiform transliterated text and image to generate segments equivalent to the number of lines of transliteration. Appropriate segment indexing should enable us to further map the text and segments. 

2. Detects and recognises Cuneiform characters. 

## Objectives completed
- Creating a cuneiform template that contains signs with variations and line indentations, and also it's corresponding labelled annotation file.
- Generating synthetic cuneiform images using the templates on blender.
- Detecting lines containing cuneiform characters
  - Detection using ad-hoc/traditional image processing techniques.
  - Detection using deep learning based techniques (Mask-RCNN)
  - Mapping cuneiform image line to corresponding transliterated text line (currently only works when supplied with individual atf files and hence not pushed. Need to make it work with pyoracc on cdliatf_unblocked.atf)
-    

## Team
- Vishal - Student Developer
- [Jayanth Jaiswal](https://github.com/jayanthjaiswal) - Mentor

## Technologies Used
- Blender
- Python 
- TensorFlow
- OpenCV


## Important Links

- [Wiki link for more detailed explanation of the methods used]()
- [CODE LINK]()

## Possible Improvements 

- The main deciding factor for the model to recognise cuneiform characters is it's shape. Currently 78 cuneiform signs were manually cropped from cuneiform svg line drawings from CDLI's [downloads](). These signs were then augmented using the following operations: elastic distortion, scaling in x or y(stretching), and rotation. The problem is these operations are not applied for individual wedges, but for the whole sign. But in many real cases for a particular cuneiform sign, wedge shapes could be drastically different even for the same wedge class across different cuneiform tablets.
  A method that could take care of this problem (augment in svg format?) could help the model learn better.

- 

## Future Plans 

- Dockerize the current character and line detection system and deploy it in a web interface.
- Write a Research Paper about the OCR for RGB Cuneiform images.



## Experience
