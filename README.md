# Stellar Classification ML

Machine learning for astronomy: classifying SDSS objects as stars, galaxies or quasars, first from a catalogue table and then from raw survey images.

## Results

Random Forest classifier on 100,000 SDSS DR17 objects. The model with redshift uses the `u g r i z` magnitudes plus redshift; the photometry-only model uses the colours `u-g`, `g-r`, `r-i`, `i-z` plus the `r` magnitude, with no redshift:

| Model | Accuracy | Notes |
|---|---|---|
| With spectroscopic redshift | 98% | Quasar F1 0.95 |
| Photometry only (no redshift) | 89% | Quantifies how much the classifier depends on redshift |

- **Without redshift, quasars and stars are confused with each other**, and their recall falls to 81% and 78%.
- **A 300-object sample of the dataset was checked against SDSS DR17** with SQL queries, and all 300 matched.
- **The image pipeline** measures brightness from raw survey images, with results checked against SDSS catalogue magnitudes.

## Stages
- **Stage 0: tabular classifier** (`classifier/stellarclassification.ipynb`). A Random Forest trained on SDSS `u g r i z` magnitudes and redshift, plus a photometry-only model that doesn't use redshift. The photometry-only model is the one that can later be run on measurements taken from images, since images can't provide redshift. Includes the SQL validation against SDSS DR17.
- **Stage 1: FITS image pipeline** (`image-pipeline/pipeline.ipynb`). Downloads SDSS images with `astroquery`, converts pixels to sky coordinates with WCS, and runs aperture photometry with `photutils`, checked against SDSS catalogue magnitudes.
- **Next:** run the photometry-only model on magnitudes measured from images, to quantify the drop from catalogue to real data. After that: automated source detection, multi-band photometry, and classifying the sources the pipeline detects.

## Getting started

### 1. Clone and install
The notebooks are tested with **Python 3.13** and the exact package versions in `requirements.txt`.

```sh
git clone https://github.com/lucahowles/stellar-classification.git
cd stellar-classification
```

Then pick one of the two routes below.

#### Option A: Anaconda (recommended on Windows)
With [Anaconda or Miniconda](https://www.anaconda.com/download) installed, create a new environment for the project, so your `base` environment is left alone. The first command installs the compiled packages from Anaconda's own channel. The `pip` step then adds `photutils` and `astroquery`, and leaves the rest as they are because they already match `requirements.txt`:

```sh
conda create -n stellar-classification --override-channels -c defaults python=3.13 numpy=2.3.5 pandas=2.3.3 matplotlib=3.10.6 scikit-learn=1.7.2 scipy=1.16.3 astropy=7.1.1 jupyter
conda activate stellar-classification
pip install -r requirements.txt
```

On Windows, run these in the Anaconda Prompt (or any terminal where `conda` works).

#### Option B: pip and a virtual environment
With Python 3.13 installed (for example from [python.org](https://www.python.org/downloads/)):

```sh
python -m venv .venv
# Windows: .venv\Scripts\activate    macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

### 2. Download the data
The tabular data is the **Stellar Classification Dataset - SDSS17** by fedesoriano on Kaggle (100,000 objects, 18 columns):

https://www.kaggle.com/datasets/fedesoriano/stellar-classification-dataset-sdss17

Create a `data/` folder in the repo root, download the dataset (a free Kaggle account is needed), unzip it, and put `star_classification.csv` in `data/`:

```
stellar-classification/
├── data/
│   └── star_classification.csv
├── classifier/
└── image-pipeline/
```

The CSV isn't in the repo because of its size. FITS images are downloaded by the pipeline notebook and aren't committed either.

### 3. Run the notebooks
Start Jupyter from the repo root with `jupyter lab` (or `jupyter notebook`), open a notebook, pick a Python 3 kernel from the environment you installed into, and run all cells from the top. The notebooks use paths relative to their own folder (for example `../data/`), so open them from where they are rather than moving them.

Suggested order:
1. `classifier/stellarclassification.ipynb` (Stage 0). Needs `data/star_classification.csv`. Every section except 12 runs offline. Section 12 queries SDSS DR17 over the internet in small batches, with pauses to respect SkyServer's rate limit. That usually takes a minute or two, longer if the server asks it to back off. It saves the result to `data/magtype_check.csv` and reuses that file on later runs, so it only needs internet the first time. Section 13 saves the photometry-only model and its metadata to `models/` (created if missing; not committed, because the notebook regenerates it).
2. `image-pipeline/pipeline.ipynb` (Stage 1). Doesn't use the CSV. It needs internet throughout: it queries SDSS and downloads a FITS image on every run. Some cells run `%pip install` for the packages they use; with the environment above these find everything already installed.

The two notebooks are independent, so you can also run the pipeline on its own.

### Internet access, in short
| Step | Internet? |
|---|---|
| Installing packages (conda or pip) | Yes |
| Downloading the Kaggle CSV | Yes |
| Classifier, every section except 12 | No |
| Classifier, Section 12 | First run only (then cached in `data/magtype_check.csv`) |
| Image pipeline | Yes, every run |

SDSS's servers sometimes rate-limit or time out. If a query cell fails, wait a minute and run it again.

## Troubleshooting (Windows)
- **Keep the path short.** Windows limits file paths to 260 characters unless long paths are enabled, and one of Jupyter's dependencies installs some very deeply nested files. If installation fails with `No such file or directory` and a hint about long paths, clone into a short folder such as `C:\code\stellar-classification`, or [enable long paths](https://learn.microsoft.com/en-us/windows/win32/fileio/maximum-file-path-limitation#enable-long-paths-in-windows-10-version-1607-and-later).
- **Smart App Control.** Windows 11 can block compiled Python extensions it doesn't recognise. You'll see `ImportError: DLL load failed ... An Application Control policy has blocked this file`, often when importing `astropy`. Whether it happens depends on where the package came from: in testing with Smart App Control on, the conda-forge channel's builds and a brand-new astropy release from pip were blocked, but Option A and the exact versions in `requirements.txt` were not. Try that before turning Smart App Control off: turning it off weakens your PC's protection, and on many Windows versions it can't be turned back on without resetting Windows.
