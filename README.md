<div align="center">

# Facial Recognition with PCA and SVD

### Eigenfaces: recognising faces with linear algebra

**Faces are flattened to 22,500-pixel vectors, centred on the mean face and projected onto 150 principal components (eigenfaces). A new face is recognised as the stored face nearest to it in that space.**

[![Python](https://img.shields.io/badge/Python-3-3776AB?style=for-the-badge&logo=python&logoColor=white)](#)
[![OpenCV](https://img.shields.io/badge/OpenCV-images-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)](#)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-PCA-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)](#)
[![Ask DeepWiki](https://img.shields.io/badge/Ask-DeepWiki-1F6FEB?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik00IDRoMTF2MmgtMTF6TTQgOWgxNnYyaC0xNnpNNCAxNGgxNnYyaC0xNnpNNCAxOWgxMXYyaC0xMXoiLz48L3N2Zz4=&logoColor=white)](https://deepwiki.com/Keerthivasan-Venkitajalam/facial-recognition-pca-svd)

[How it works](#how-it-works) • [Run it](#run-it) • [Files](#files)

</div>

---

## How it works

`FaceRecogPreload.py` builds the face space:

1. Loads every image in a folder, converts it to grey and resizes it to 150 × 150.
2. Subtracts the **mean face** from every image.
3. Fits PCA with 150 components (computed through the singular value decomposition). The components are the **eigenfaces**.
4. Projects each known face onto the eigenfaces and keeps its 150 coefficients and its label (taken from the file name, `First_Last_*.jpg`).

`FaceRecogRun.py` projects a test image the same way and finds the known face with the smallest Euclidean distance. It reports a match only if that distance is below a threshold.

## Run it

```bash
pip install numpy opencv-python scikit-learn
python FaceRecogRun.py
```

Set `images_path` in `FaceRecogPreload.py` to a folder of face images named `First_Last_n.jpg`, and `test_image` in `FaceRecogRun.py` to the image to recognise. The threshold (`0.5`) is on the scale of the raw coefficients; you will probably want to tune it for your images.

## Files

| File | What it is |
|---|---|
| `FaceRecogPreload.py` | builds the eigenface space from the known faces |
| `FaceRecogRun.py` | recognises one test image |
| `MFC Project Report Group 6 AIE A Batch.docx`, `.pptx` | the report and presentation: the linear algebra of PCA and SVD |

A group course project. No licence has been chosen, so the default copyright applies.
