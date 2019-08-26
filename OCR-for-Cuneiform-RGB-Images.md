# OCR for Cuneiform RGB Images - GSoC 2019 with CDLI

## About the project

Previously work had been done on extracting and classifying cuneiform characters which involved the use of scanned 3d cuneiform dataset [1](https://arxiv.org/pdf/1802.05908.pdf)[2](http://www.cuneiform.de/fileadmin/user_upload/documents/scch2013_fisseler.pdf)[3](https://www.researchgate.net/publication/220955304_GigaMesh_and_Gilgamesh_-_3D_Multiscale_Integral_Invariant_Cuneiform_Character_Extraction). These 3d datasets are large in size and have limited number of samples for particular cuneiform characters. Also in some cases after individual wedges were extracted, manual post-processing was needed to specify the affiliation of the wedges to the cuneiform signs/characters which required a lot of time. 

The goal of the project involves developing a system:
1. That takes as input: Cuneiform transliterated text and image to generate segments equivalent to the number of lines of transliteration. Appropriate segment indexing should enable us to further map the text and segments. 

2. Detects and recognises Cuneiform characters. 

## Objectives
The objective of the project
   

## Team
- Vishal - Student Developer
- [Jayanth Jaiswal](https://github.com/jayanthjaiswal) - Mentor

## Technologies Used
- Blender
- Python 
- TensorFlow
- OpenCV


## Important Links

- [Wiki link for more detail explanation of the methods used]()
- [CODE LINK]()

## Future Plans 

- Dockerize the current character and line detection system and deploy it in a web interface.
- Write a Research Paper about the OCR for RGB Cuneiform images.

## Possible Improvements 

- The main deciding factor for the model to recognise cuneiform characters is it's shape. Currently 78 cuneiform signs were manually cropped from cuneiform svg line drawings from CDLI's [downloads](). These signs were then augmented (elastic distortion, 

## Experience
