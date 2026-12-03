{\rtf1\ansi\ansicpg1252\cocoartf2870
\cocoatextscaling0\cocoaplatform0{\fonttbl\f0\fswiss\fcharset0 Helvetica;}
{\colortbl;\red255\green255\blue255;\red0\green0\blue0;}
{\*\expandedcolortbl;;\cssrgb\c0\c0\c0;}
\margl1440\margr1440\vieww11520\viewh8400\viewkind0
\pard\tx720\tx1440\tx2160\tx2880\tx3600\tx4320\tx5040\tx5760\tx6480\tx7200\tx7920\tx8640\pardirnatural\partightenfactor0

\f0\fs24 \cf0 # Cross-Language Pok\'e9mon Trading Card Image Retrieval\
\
Written by Kira Damo\
CSC418 - Introduction to Image Processing, Autumn 2026\
\
## Project Objectives\
\
This project implements a local feature matching image retrieval system using computer vision and image processing. \
\
This project extracts local image features from query images of Pok\'e9mon card with different artwork and languages and compares them against a reference database of 151 English Pok\'e9mon cards\
\
## Concepts and Techniques\
\
The following techniques were used:\
\
- Image Processing (reading, binarization, corner detection, perspective transformation, cropping ROI)\
- Scale-Invariant Feature Transform (SIFT)\
- Fast Library for Approximate Nearest Neighbors (FLANN)\
- Bag of Visual Words (BoVW)\
- Term Frequency - Inverse Document Frequency (TF-IDF)\
- Random Sample Consensus (RANSAC)\
\
## Dataset\
\
The reference data is obtained from Kaggle.\
\
\pard\pardeftab720\partightenfactor0
{\field{\*\fldinst{HYPERLINK "https://www.kaggle.com/code/alexandrelesaux/pokemon-tcg-computer-vision"}}{\fldrslt \cf0 \expnd0\expndtw0\kerning0
\ul \ulc0 https://www.kaggle.com/datasets/ellimaaac/pokemon-tcg-all-image-cards?select=Pokemon+TCG}}\expnd0\expndtw0\kerning0
\ul \
\
\pard\pardeftab720\partightenfactor0
\cf0 \ulnone This project only references the 151 standard English Pok\'e9mon cards from the Scarlet & Violet\'97151 expansion.\
\
This dataset is NOT included in the submission and the code provided will connect to Kaggle and locate the specific folder of cards needed for reference.\
\
The query images used are:\
Image Test 1 - Charizard (Spanish)\
Image Test 2 - Machamp (Japanese)\
Image Test 3 - Raichu (Japanese)\
Image Test 4 - Gengar (Japanese)\
Image Test 5  - Blissey (Traditional Chinese)\
\
*Blissey is used to examine Pok\'e9mon that are not in the reference database and to see how the model performs accordingly.*\
\
## Libraries\
\
The project is built in Python and uses the following libraries and modules:\
- OpenCV\
- NumPy\
- scikit-learn\
- Matplotlib\
- tqdm\
- KaggleHub\
\
Additional Python standard-library modules used include:\
- os\
- pickle\
- gc\
- re\
\
\
The project was also developed in Google Colab.\
\
## Instructions - How to Run\
\
- Open the Jupyter Notebook in Google Colab\
- Load the five provided query images. If using different query images, ensure they have relatively plain backgrounds for successful preprocessing.- Run the dataset downloading code in the notebook. KaggleHub will download the dataset and locate the required reference images. A Kaggle account may be required.- Update the corresponding Pok\'e9mon names if the query images are changed.\
- **Run Notebook cells in order**\
- Evaluation sections will generate rankings and metrics of performance\
\
## Evaluation Metrics\
\
This project was evaluated using\
- Top-1 Accuracy\
- Top-5 Accuracy\
- Mean Reciprocal Rank (MRR@100)\
\
Different BoVW Visual Vocabulary sizes were also compared using:\
- 100 visual words\
- 500 visual words\
- 2,000 visual words\
}