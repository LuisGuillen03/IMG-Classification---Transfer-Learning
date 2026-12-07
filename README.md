# Luxury Handbag Brand Classification · Transfer Learning

Image classification of handbags from **12 luxury brands**, comparing transfer learning with **VGG16** and **VGG19** against a convolutional network trained from scratch and an **SVM** baseline.

**Classes:** Fendi · Balenciaga · Chanel · Hermès · Celine · Dior · Jacquemus · Givenchy · Louis Vuitton · Prada · Bottega Veneta · YSL

## Notebooks

| Notebook | What it does |
|---|---|
| `Base_CNN.ipynb` | Baseline convolutional experiments |
| `CNN.ipynb` | CNN built with `Conv2D` layers, trained from scratch |
| `SVM_1.ipynb` | SVM classifier (scikit-learn `SVC`) |
| `TL_VGG16.ipynb` | Transfer learning with VGG16 |
| `TL_VGG19.ipynb` | Transfer learning with VGG19 (5 epochs), saved as a Keras model |

The notebooks keep their training logs and classification reports in the saved outputs.

## Data

The preprocessed images were stored in Google Drive and loaded from Colab; they are not included in this repository.

## Related work

The bag image classification case study with transfer learning is also the use case of my paper *A Novel Ethical Design Framework Applied to Image Classification Challenges in the Fashion Industry* (COMIA 2025, Springer) · [DOI](https://doi.org/10.1007/978-3-031-97907-1_26).
