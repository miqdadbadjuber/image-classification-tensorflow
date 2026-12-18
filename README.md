<div align="center">

![Project Banner](assets/banner.png)

# Natural Scene Image Classification with TensorFlow

![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.20-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![TFLite](https://img.shields.io/badge/TFLite-Mobile_Ready-4285F4?style=flat-square)
![TensorFlow.js](https://img.shields.io/badge/TensorFlow.js-Browser_Ready-F7DF1E?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

</div>

A 4-block Convolutional Neural Network trained on the 6-class Intel Image Classification dataset (buildings, forest, glacier, mountain, sea, and street at 150 x 150 x 3 RGB) and exported to TensorFlow SavedModel, TensorFlow Lite, and TensorFlow.js runtimes.

## Model Summary & Saved Colab Results

Training ran on a Google Colab Tesla T4 GPU across 12,632 training images, 1,402 validation images (a 10% partition from the 14,034-image `seg_train` directory), and evaluated on 3,000 unseen test images (`seg_test`).

| Metric | Observed Colab Run (seg_test, n = 3,000) |
| :--- | :---: |
| Test Accuracy | 88.00% |
| Test Loss | 0.3406 |
| Total Parameters | 6,814,534 (26.00 MB) |

<p align="center">
  <img src="assets/training-history.png" alt="Training and validation accuracy and loss curves" width="760">
</p>

<p align="center">
  <img src="assets/sample-prediction.png" alt="Sample TFLite prediction on glacier test image (97.64% confidence)" width="360">
</p>

During the saved Colab run, validation images shared the augmented `train_datagen` generator. In the current [notebook.ipynb](notebook.ipynb), validation now uses a dedicated `val_datagen` (pixel rescaling without augmentation), and hardcoded Colab Drive paths were replaced with portable relative directories.

## Architecture & Exported Runtimes

| Stage / Export | Details | Location |
| :--- | :--- | :--- |
| Feature extractor | 4 Conv2D blocks (32, 64, 128, 256 filters, 3x3, ReLU) + MaxPooling2D(2x2) | [notebook.ipynb](notebook.ipynb) |
| Classifier head | Flatten + Dropout(0.5) + Dense(512, relu) + Dropout(0.3) + Dense(6, softmax) | [notebook.ipynb](notebook.ipynb) |
| TensorFlow SavedModel | Serving graph for Python and microservice inference | `models/saved_model/` |
| TensorFlow Lite | Flatbuffer runtime (27.3 MB) + label index | `models/tflite/` |
| TensorFlow.js | Graph model (`model.json` + 7 weight shards) for browser inference | `models/tfjs_model/` |

## Setup

Because the 17,034-image archive is not stored in Git, download the Intel Image Classification dataset from Kaggle into `data/intel-data/` (or set the `INTEL_DATA_DIR` environment variable) before running:

```bash
pip install -r requirements.txt
jupyter notebook notebook.ipynb
```

LICENSE: [MIT](LICENSE)
