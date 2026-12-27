<h1 align="center">Cross-Domain Skin Disease Classification</h1>

<p align="center">
  <strong>10 CNN implementations &nbsp;·&nbsp; 3 image collections &nbsp;·&nbsp; 27,662 images</strong>
</p>
<p align="center">
  <a href="#benchmark-results">Results</a> &nbsp;·&nbsp;
  <a href="auxiliary/">Notebooks</a> &nbsp;·&nbsp;
  <a href="#running-the-notebooks">Setup</a> &nbsp;·&nbsp;
  <a href="#paper">Paper</a>
</p>

**Does the best model for dermoscopy also lead on smartphone photographs?** ResNet-50 ranked first on ISIC 2019 and fourth on PAD-UFES-20. DermaVision-X was the only model to finish in the top three on all three datasets.

![Accuracy ranks among eight models. ResNet-50 placed first, fourth and third. DermaVision-X placed third, first and second. OmniNet placed fifth, second and first.](assets/rankings.svg)

Each model was trained separately on each dataset. Among the original eight models, accuracy rankings agreed more closely between ISIC and PAD (Spearman ρ = 0.69) than between ISIC and the auxiliary collection (ρ = 0.33).

## Benchmark results

Each cell gives **accuracy (%) / macro F1** from Table III. Model names link to the corresponding nine-class auxiliary notebooks.

| Model | ISIC 2019 | PAD-UFES-20 | Auxiliary |
|:---|---:|---:|---:|
| [Simple CNN](auxiliary/simple-cnn.ipynb) | 62.23 / 0.2627 | 53.87 / 0.2564 | 51.38 / 0.4765 |
| [VGG16](auxiliary/vgg16.ipynb) | 69.13 / 0.4678 | 66.79 / 0.6268 | 60.77 / 0.5907 |
| [Xception](auxiliary/xception.ipynb) | 83.40 / 0.7545 | 69.00 / 0.5151 | 64.64 / 0.6421 |
| [MobileNetV2](auxiliary/mobilenet-v2.ipynb) | 67.59 / 0.3697 | 64.94 / 0.3912 | 72.93 / 0.7318 |
| [UltraNet](auxiliary/ultranet.ipynb) | 66.79 / 0.3794 | 66.42 / 0.5347 | 81.77 / 0.8174 |
| [ResNet-50](auxiliary/resnet50.ipynb) | **83.99 / 0.7563** | 68.63 / 0.5917 | 83.43 / 0.8321 |
| [DermaVision-X](auxiliary/dermavision-x.ipynb) | 72.39 / 0.5537 | **75.65 / 0.6630** | 85.64 / 0.8565 |
| [OmniNet](auxiliary/omninet.ipynb) | 68.66 / 0.4601 | 71.22 / 0.6443 | 86.19 / 0.8602 |
| [ResNet-18](auxiliary/resnet18-normal.ipynb) | 64.73 / 0.3491 | 68.63 / 0.5015 † | 85.08 / 0.8484 ‡ |
| [Inception-v3](auxiliary/inception-v3-final.ipynb) | 62.46 / 0.2649 | 58.67 / 0.3366 † | **86.74 / 0.8656 ‡** |

† ResNet-18 and Inception-v3 used a reconstructed patient-disjoint PAD split. The class counts match the original split, but patient assignments may differ. The three-dataset ranking excludes these two runs.

‡ The two earlier auxiliary runs are included for comparison. Inception-v3 classified 157 of 181 images correctly, just one more than OmniNet.

<details>
<summary><strong>Dataset sizes and partitions</strong></summary>

| Collection | Image type | Classes | Images | Partition sizes |
|:---|:---|---:|---:|:---|
| ISIC 2019 | Dermoscopic | 8 | 25,331 | 16,211 / 4,053 / 5,067 |
| PAD-UFES-20 subset | Smartphone clinical | 5 | 1,453 | 955 / 227 / 271 |
| Auxiliary | Clinical and dermoscopic | 9 | 878 | 697 / 181 |

ISIC uses an image-level split, so multiple images of one lesion may occur in different partitions. PAD-UFES-20 separates patients across training, validation and test sets. Patient identifiers were unavailable for the auxiliary collection.

</details>

## Running the notebooks

The ten [PyTorch notebooks](auxiliary/) cover the **auxiliary collection**. The ISIC and PAD columns above report the paper's results for comparison.

1. Open a model notebook in Kaggle or Jupyter with PyTorch, torchvision, timm, NumPy, scikit-learn, Matplotlib, seaborn and tqdm installed.
2. Use the [Skin Disease Classification Image Dataset](https://www.kaggle.com/datasets/riyaelizashaju/skin-disease-classification-image-dataset) cited in the paper. Select the 697-image `train/` and 181-image `val/` split, each with the same nine class folders. Update every dataset path in the notebook and choose a writable checkpoint directory.
3. Run the cells in order. Pretrained models need access to their ImageNet weights. The final cells report classification metrics and display the confusion matrix.

> **How to interpret the auxiliary scores**  
> All ten notebooks monitor the same 181 images during training. Nine select the checkpoint with the highest accuracy on those images. ResNet-18 uses the final epoch. These are validation results, so an independent test set would be needed to estimate performance on unseen cases.

<details>
<summary><strong>Implementation details for the archived runs</strong></summary>

The notebooks preserve the original training code. Input resolution varies by model. Inception-v3 uses 299 × 299 pixels, UltraNet and OmniNet use 380 × 380, and the others use 224 × 224. The ResNet-18 notebook retains a 23-output classifier for the nine observed labels. UltraNet uses hidden layers of 1,024 and 512 units. The DermaVision-X and OmniNet optimizers update the classifier only.

</details>

## Paper

**Cross-Domain Benchmarking of CNN Implementations for Multiclass Skin Disease Classification**  
Raghav Agarwal, Tiara Thettayil, Nitesh Thakur and Satishkumar Chavan  
Dwarkadas J. Sanghvi College of Engineering, Mumbai

This study compares model performance for research purposes. It does not establish clinical readiness.
