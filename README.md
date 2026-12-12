# Semantic Segmentation of Aerial Imagery Using U-Net

## Project Overview

Semantic segmentation is a computer vision task that assigns a class label to every pixel in an image. This project focuses on identifying **roads and buildings** from high-resolution aerial images of Dubai using a deep learning-based U-Net architecture.

Automating the identification of roads and buildings can support urban planning, infrastructure monitoring, map updating, and post-disaster damage assessment.

## Problem Statement

Manually extracting roads and buildings from aerial imagery is time-consuming and difficult, particularly when working with large-scale satellite images. This project aims to automate the process by developing a semantic segmentation model that classifies individual pixels into background, road, and building categories.

## Dataset

The project uses the **Semantic Segmentation of Aerial Imagery** dataset, which contains high-resolution aerial images of Dubai captured by MBRSC satellites and corresponding color-coded segmentation masks annotated by Humans in the Loop.

The dataset consists of multiple image tiles, each containing aerial images and their corresponding masks.

### Mask Classes

The original masks contain six color-coded categories:

| Class | RGB Color | Label |
|---|---|---|
| Building | (60, 16, 152) | 2 |
| Land (unpaved) | (132, 41, 246) | 0 |
| Road | (110, 193, 228) | 1 |
| Vegetation | (254, 221, 58) | 0 |
| Water | (226, 169, 41) | 0 |
| Unlabeled | (155, 155, 155) | 0 |

For this project, the original categories are grouped into three classes:

- **0 – Background:** Land, vegetation, water, and unlabeled areas.
- **1 – Road**
- **2 – Building**

## Data Preprocessing

The following preprocessing steps were performed:

1. **Image and Mask Loading:** Loaded aerial images and their corresponding segmentation masks from the dataset.
2. **Image Cropping:** Cropped large images into smaller 256 × 256 patches to make processing more manageable.
3. **Normalization:** Scaled image pixel values from 0–255 to 0–1.
4. **Mask Encoding:** Converted RGB mask colors into integer class labels.
5. **Train-Test Split:** Divided the patches into 80% training data and 20% testing data.
6. **One-Hot Encoding:** Converted segmentation labels into categorical format for model training.

By default, the notebook uses the first 400 patches to reduce memory requirements and training time.

## Model Architecture: U-Net

A U-Net convolutional neural network was implemented for pixel-level image segmentation.

The architecture consists of:

- **Encoder (Contracting Path):** Extracts spatial features through convolutional layers and progressively reduces image dimensions.
- **Decoder (Expanding Path):** Reconstructs the segmentation map by progressively increasing spatial dimensions.
- **Skip Connections:** Connect corresponding encoder and decoder layers to preserve spatial information and fine-grained details.
- **Output Layer:** Uses softmax activation to generate pixel-wise class probabilities for three output classes.

The model contains approximately 1 million trainable parameters and incorporates dropout for regularization.

### Model Configuration

| Parameter | Configuration |
|---|---|
| Architecture | U-Net |
| Input Shape | 256 × 256 × 3 |
| Output Classes | 3 |
| Optimizer | Adam |
| Loss Function | Masked Categorical Cross-Entropy |
| Batch Size | 4 |
| Epochs | 50 |
| Training Data | 80% |
| Testing Data | 20% |

## Model Training

The U-Net model was trained using a custom masked categorical cross-entropy loss function.

The loss function ignores background pixels (class 0) and calculates the training loss only for road and building pixels.

Training and validation loss were monitored to observe the model's learning behavior.

## Prediction and Visualization

After training, the model generates segmentation maps for test images.

The notebook visualizes:

- Original aerial images
- Ground-truth segmentation masks
- Predicted segmentation maps
- Error maps comparing predictions with ground truth

These visualizations help examine how the model distinguishes roads and buildings in aerial imagery.

## Evaluation and Limitations

The notebook tracks training and validation loss but does not originally report quantitative segmentation metrics such as Intersection over Union (IoU), Dice coefficient, or pixel accuracy.

An additional evaluation procedure can calculate pixel accuracy and class-wise IoU for road and building pixels, excluding background pixels.

**Important model limitation:** Since background pixels are ignored in the loss function and predictions are restricted to road and building classes, the model does not learn to distinguish background areas during training. Consequently, it assigns every predicted pixel to either road or building, even when the actual area is vegetation, water, or land.

Other limitations include:

- Only 400 patches are used by default.
- No data augmentation is applied.
- The model uses a relatively small U-Net architecture.
- Background classification is not learned explicitly.
- Quantitative segmentation performance has not been established.

Therefore, the current implementation demonstrates road-versus-building classification on known foreground pixels rather than complete semantic segmentation of previously unseen aerial scenes.

## Future Improvements

Potential improvements include:

- Increasing the number of training patches.
- Applying data augmentation techniques such as random flips and rotations.
- Including background as a properly learned class in the loss function.
- Evaluating performance using mean IoU, Dice coefficient, and pixel accuracy.
- Experimenting with pretrained encoder architectures such as ResNet or EfficientNet.
- Extending the model to classify all six original dataset categories.

## Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- OpenCV
- Matplotlib
- Scikit-learn
- Pillow
- Patchify
- tqdm

## Project Structure

```text
Semantic-Segmentation/
│
├── semantic_segmentation_aerial_jupyter.ipynb
│
└── Semantic segmentation dataset/
    ├── Tile 1/
    │   ├── images/
    │   └── masks/
    ├── Tile 2/
    │   ├── images/
    │   └── masks/
    └── ...
```

## Credits and References

- **Dataset:** Semantic Segmentation of Aerial Imagery – Dubai, MBRSC.
- **Annotation:** Humans in the Loop.
- **Model Architecture:** U-Net for Biomedical Image Segmentation, adapted for aerial imagery.

Dataset license and usage terms should be checked on the original dataset source before redistribution.

