# VGG16 Pre-Trained Model Task

## Contents

* `VGG16\_Pretrained\_Model.ipynb`

## How to run

1. Install dependencies: `pip install tensorflow scikit-image pillow matplotlib`
2. Open the notebook in Jupyter and run all cells.

## Notes

* Sample images are loaded directly from `skimage.data` (bundled with scikit-image), so no external image files are needed.
* VGG16 is loaded with `weights='imagenet'` via `tensorflow.keras.applications.VGG16`, which downloads the pre-trained weights on first run.

