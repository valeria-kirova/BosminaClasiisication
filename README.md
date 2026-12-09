
> **Data Availability:** The microscopy image dataset is publicly available in the BioImage Archive.
>
> - **Dataset:** [BioImage Archive — S-BIAD4602](https://www.ebi.ac.uk/biostudies/bioimages/studies/S-BIAD4602)
> - **DOI:** [10.6019/S-BIAD4602](https://doi.org/10.6019/S-BIAD4602)


# Bosmina Longirostris Classification

This repository contains the deep learning code associated with the research article:

**Application of modern mathematical methods for species discrimination in the water fleas (Cladocera: Branchiopoda): case of Bosmina (Bosmina) longirostris (O.F. Müller, 1776) from Europe and Sakhalin Island.**

Published in *Ecologica Montenegrina*, 100, 126–137 (2026).

- [Published article](https://doi.org/10.37828/em.2026.100.4)
- [bioRxiv preprint](https://doi.org/10.64898/2026.05.20.726562)

## Research Overview

This study investigates the applicability of computer vision and deep learning methods to the identification of subtle intraspecific morphological differences in zooplankton.

The main objective is to determine whether convolutional neural networks can distinguish morphologically similar specimens of *Bosmina longirostris* based on their geographic origin and developmental stage.

The study combines two complementary approaches:

- Traditional geometric morphometrics, including Procrustes analysis, PCA, and canonical variate analysis (CVA).
- Deep learning-based image classification using convolutional neural networks of different architectural complexity.

## Dataset

The dataset consists of microscopic images of *Bosmina longirostris* specimens collected from 14 freshwater sampling locations:

- 7 locations in Europe.
- 7 locations on Sakhalin Island, Russian Far East.

The original dataset contains 165 microscopic images. Following data augmentation, the dataset was expanded to 1,182 images, as reported in the article.

The classification problem includes four target classes:

| Geographic origin | Developmental stage |
|---|---|
| Europe | Adult |
| Europe | Juvenile |
| Sakhalin Island | Adult |
| Sakhalin Island | Juvenile |

Only parthenogenetic females were included in the study.

## Repository Structure

| Notebook | Description |
|---|---|
| `classifier_ResNet.ipynb` | Classification using ResNet-18 |
| `Classifier_MobNet.ipynb` | Classification using MobileNetV3 |
| `Classifier_ShuffleNet.ipynb` | Classification using ShuffleNetV2 |

## Methodology

Three convolutional neural network architectures were evaluated under a unified training protocol:

- ResNet-18
- MobileNetV3
- ShuffleNetV2

All models were initialized with pretrained ImageNet weights and fine-tuned for the four-class classification task.

### Training Configuration

| Parameter | Value |
|---|---|
| Input image size | 224 × 224 |
| Training/validation split | 80/20 |
| Number of epochs | 30 |
| Batch size | 16 |
| Optimizer | AdamW |
| Learning rate | 0.0001 |
| Weight decay | 0.0001 |
| Loss function | Cross-entropy |
| Learning rate scheduler | Cosine annealing |
| Random seed | 42 |

## Results

The following results were obtained on the validation dataset:

| Model | Parameters | Accuracy | ROC-AUC (Micro) | ROC-AUC (Macro) |
|---|---:|---:|---:|---:|
| ShuffleNetV2 | 1,257,704 | 0.83 | 0.95 | 0.95 |
| MobileNetV3 | 4,207,156 | 0.82 | 0.96 | 0.96 |
| ResNet-18 | 11,178,564 | 0.82 | 0.94 | 0.94 |

Despite substantial differences in architectural complexity, all three models demonstrated comparable classification performance.

The results suggest that deep learning methods can capture fine-grained morphological differences within a single nominal species, highlighting their potential applications in biological systematics, biodiversity research, and ecological monitoring.

These results represent validation performance. No independent external test dataset was used.

## Data Availability

This repository currently provides the classification notebooks. The original microscopy image dataset is not included.


## Citation

If you use this work or its implementation in your research, please cite the following publication:

P. G. Garibian, V. V. Rubleva, A. A. Burlakov, V. V. Valeyev, A. S. Kasatkina, and V. O. Kirova,
"Application of modern mathematical methods for species discrimination in the water fleas (Cladocera: Branchiopoda): case of Bosmina (Bosmina) longirostris (O.F. Müller, 1776) from Europe and Sakhalin Island,"
*Ecologica Montenegrina*, vol. 100, pp. 126–137, 2026.

- **Paper:** [Ecologica Montenegrina](https://doi.org/10.37828/em.2026.100.4)
- **DOI:** [10.37828/em.2026.100.4](https://doi.org/10.37828/em.2026.100.4)

### Dataset

The microscopy image dataset associated with this study is publicly available in the BioImage Archive.

- **Repository:** BioImage Archive (EMBL-EBI)
- **Accession number:** S-BIAD4602
- **Dataset:** [S-BIAD4602](https://www.ebi.ac.uk/biostudies/bioimages/studies/S-BIAD4602)
- **DOI:** [10.6019/S-BIAD4602](https://doi.org/10.6019/S-BIAD4602)

### BibTeX

```bibtex
@article{garibian2026bosmina,
  author  = {Garibian, Petr G. and Rubleva, Vitaliia V. and Burlakov, Aleksei A. and Valeyev, Vladimir V. and Kasatkina, Anna S. and Kirova, Valeriya O.},
  title   = {Application of modern mathematical methods for species discrimination in the water fleas ({Cladocera}: {Branchiopoda}): case of {Bosmina (Bosmina) longirostris} (O.F. Müller, 1776) from Europe and Sakhalin Island},
  journal = {Ecologica Montenegrina},
  volume  = {100},
  pages   = {126--137},
  year    = {2026},
  doi     = {10.37828/em.2026.100.4},
  url     = {https://doi.org/10.37828/em.2026.100.4}
}
```

#### Dataset

```bibtex
@misc{bosmina2026dataset,
  author       = {AUTHOR_LIST},
  title        = {DATASET_TITLE},
  year         = {2026},
  publisher    = {BioImage Archive, EMBL-EBI},
  doi          = {10.6019/S-BIAD4602},
  url          = {https://doi.org/10.6019/S-BIAD4602},
  howpublished = {BioImage Archive},
  note         = {Dataset, accession number S-BIAD4602}
}
```

```

## Acknowledgments

This research was supported by the Russian Science Foundation (grant No. 25-74-00070).

## Keywords

Computer Vision · Deep Learning · Fine-Grained Image Classification · Geometric Morphometrics · Intraspecific Morphological Variability · Zooplankton · Biodiversity · AI for Ecology
