# Pokémon Trading Card Image Retrieval Using AWS and PySpark

## Project Overview

This project implements a distributed image retrieval system for Pokémon trading cards using Amazon Web Services (AWS) and Apache Spark. The objective is to explore how distributed computing and machine learning techniques can be applied to large-scale image processing and content-based image retrieval.

The project uses a dataset containing approximately 3.46 GB of Pokémon trading card images. Images are stored in Amazon S3 and processed using PySpark on an Amazon Elastic MapReduce (EMR) cluster.

Local image features are extracted using the Scale-Invariant Feature Transform (SIFT). These features are used to construct a visual vocabulary through K-Means clustering with Spark MLlib. The resulting visual representations are used to retrieve visually similar cards from the reference dataset.

## Technologies and Tools

- **Amazon S3:** Cloud storage for the raw Pokémon card image dataset.
- **Amazon EMR:** Distributed processing environment for executing PySpark workloads.
- **Apache Spark / PySpark:** Distributed data processing and transformation.
- **Spark MLlib:** K-Means clustering for visual vocabulary generation.
- **OpenCV:** Image processing and SIFT feature extraction.
- **NumPy:** Numerical operations and feature manipulation.
- **Matplotlib:** Data visualization and evaluation plots.
- **Python:** Primary programming language.

## Project Architecture

The project follows a distributed image retrieval pipeline:

1. **Data Storage:** The Pokémon card image dataset is uploaded to Amazon S3.
2. **Distributed Processing:** Amazon EMR runs PySpark jobs to process the image dataset.
3. **Feature Extraction:** SIFT extracts local keypoints and 128-dimensional descriptors from the images.
4. **Visual Vocabulary Generation:** Spark MLlib K-Means clusters the extracted descriptors into 250 visual words.
5. **Image Representation:** Bag of Visual Words histograms represent each image using the generated visual vocabulary.
6. **TF-IDF Transformation:** Term Frequency-Inverse Document Frequency weighting is applied to the image representations.
7. **Image Retrieval:** Cosine similarity is used to compare query images against the reference database.
8. **Evaluation:** Retrieval performance is evaluated using ranking results and Mean Reciprocal Rank at 100 (MRR@100).

## Machine Learning Approach

### SIFT Feature Extraction

SIFT is used to identify distinctive local features in Pokémon card images. Each detected keypoint is represented by a 128-dimensional descriptor.

### K-Means Clustering

Spark MLlib K-Means is used to generate a visual vocabulary containing 250 visual words.

To reduce computational requirements, a 1% sample of the extracted descriptors is used for training, with a random seed of 42.

### Bag of Visual Words and TF-IDF

Extracted descriptors are assigned to their nearest visual words to generate Bag of Visual Words histograms.

TF-IDF weighting is subsequently applied to emphasize distinctive visual features and reduce the influence of frequently occurring visual words.

### Image Retrieval

Cosine similarity compares the TF-IDF representations of query images and reference images. Images are ranked according to their similarity scores.

FLANN-based feature matching is also explored as an alternative retrieval approach, using approximate nearest-neighbor matching and Lowe's Ratio Test.

## Evaluation

The retrieval system is evaluated using 11 query images.

The primary evaluation metric is Mean Reciprocal Rank at 100 (MRR@100), which measures how highly the correct reference image is ranked among the first 100 retrieval results.

Additional evaluation includes retrieval rankings, visualizations, and comparisons between retrieval approaches.

## Requirements

The project requires:

- Python 3
- PySpark
- Apache Spark
- OpenCV
- NumPy
- Matplotlib
- Amazon Web Services account
- Amazon S3 bucket containing the dataset
- Amazon EMR cluster with the required Spark environment

## Running the Project

1. Download or clone this repository.
2. Configure AWS credentials and permissions.
3. Upload the Pokémon card image dataset to an Amazon S3 bucket.
4. Configure the project to reference the appropriate S3 dataset location.
5. Create or access an Amazon EMR cluster with PySpark support.
6. Upload the project code to the EMR environment.
7. Execute the PySpark processing pipeline.
8. Review the generated retrieval results, evaluation metrics, and visualizations.

**Important:** The dataset is not included in this repository because of its size. The appropriate S3 storage location and AWS permissions must be configured before execution.

## AWS Resources and Permissions

The project uses the following AWS services:

- Amazon S3 for dataset storage.
- Amazon EMR for distributed computation.
- AWS IAM for managing access permissions between AWS services.

The AWS environment must have the necessary permissions to access the S3 dataset and execute EMR workloads.

## Limitations

- Processing a large image dataset requires significant computational resources.
- SIFT feature extraction generates a large number of descriptors.
- K-Means training uses a 1% descriptor sample to reduce computational overhead.
- Retrieval performance depends on the quality of extracted local features and the visual vocabulary.
- The project focuses on visual similarity rather than text-based card recognition.

## Project Objectives

This project demonstrates the application of:

- Big data processing using Apache Spark.
- Distributed image processing using PySpark.
- Unsupervised machine learning using
