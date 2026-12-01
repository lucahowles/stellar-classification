# Stellar Classification ML

A learning project in machine learning for astronomy. The goal is to classify SDSS objects as stars, galaxies or quasars, first from a catalogue table and then from raw survey images.

## Stages
- **Stage 0: tabular classifier** (`classifier/stellarclassification.ipynb`). A Random Forest trained on SDSS `u g r i z` magnitudes and redshift.
- **Stage 1: FITS image pipeline** (`image-pipeline/pipeline.ipynb`). Downloads SDSS images with `astroquery`, converts pixels to sky coordinates with WCS, and runs aperture photometry with `photutils`, checked against SDSS catalogue magnitudes.
- **Planned:** automated source detection, multi-band photometry, and classifying the sources the pipeline detects.

## Data
The tabular data is the **Stellar Classification Dataset - SDSS17** by fedesoriano on Kaggle (100,000 objects, 18 columns):

https://www.kaggle.com/datasets/fedesoriano/stellar-classification-dataset-sdss17

Download `star_classification.csv` and put it in `data/`. It isn't in the repo because of its size. FITS images are downloaded by the pipeline notebook and aren't committed either.

## Requirements
Python 3 with pandas, numpy, matplotlib, scikit-learn, astropy, photutils and astroquery. Anaconda includes most of these. Install photutils and astroquery with `pip` or `conda`.
