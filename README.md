# Malaria Cell Classification

This project focuses on binary classification of red blood cell images to identify malaria infection.

## Project structure

- `malaria_capstone_clean.ipynb` → main notebook
- `data/` → dataset folder (not included in the repository)
- `.gitignore`

## Dataset

Expected structure:

```text
data/
└── cell_images/
    ├── train/
    │   ├── uninfected/
    │   └── parasitized/
    └── test/
        ├── uninfected/
        └── parasitized/
```

The notebook compares a custom CNN with transfer learning using VGG16.

## Main steps

1. Data loading and preprocessing
2. Exploratory analysis
3. Baseline CNN training
4. Transfer learning with VGG16
5. Model evaluation and comparison

## Requirements

Main libraries used:

- numpy
- pandas
- matplotlib
- seaborn
- opencv-python
- scikit-learn
- tensorflow / keras

## Notes

Paths were cleaned and made generic so the project can be uploaded to GitHub without personal directories or local machine references.
