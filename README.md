# Fetal Head Ultrasound Dataset

This dataset contains prenatal ultrasound images collected for fetal head segmentation research. The data was collected and curated by our research team under realistic clinical conditions. The dataset includes both labeled fetal head ultrasound images and unlabeled routine prenatal ultrasound scans. Each labeled image is accompanied by a corresponding segmentation mask that outlines the fetal head circumference.

## Dataset Details

- Total labeled images: 582 fetal head ultrasound images
- Total unlabeled images: 3,241 ultrasound scans
- Total labeled subjects: 59 pregnant women
- Total unlabeled subjects: 104 subjects
- Imaging modality: Prenatal ultrasound
- Ultrasound system: Voluson E8

The dataset covers a wide range of gestational ages including early, mid, and late pregnancy, which introduces diversity in fetal head shapes and ultrasound image quality. All ultrasound scans were performed by an experienced obstetrician-gynecologist specialized in maternal–fetal medicine. Prior to data collection, ethical approval was obtained and written informed consent was collected from all participants. All images were anonymized and assigned coded identifiers in strict adherence to privacy and ethical guidelines.

## Dataset Structure

```
FetalHead_Ultrasound_Dataset/
├── Labeled/
│   ├── Images/
│   │   ├── 1.png
│   │   ├── 2.png
│   │   └── ...
│   └── Masks/
│       ├── 1.png
│       ├── 2.png
│       └── ...
└── Unlabeled/
    ├── 1.png
    ├── 2.png
    └── ...
```

## Data Collection

All ultrasound scans were acquired using a Voluson E8 ultrasound system at a medical center. The scans include a wide spectrum of gestational stages, covering early, mid, and late pregnancy. The inclusion of different gestational ages increases dataset variability in terms of fetal head size, shape, and ultrasound imaging conditions. All images were anonymized before inclusion in the dataset. No personally identifiable information is included.

## Labeled Data

The labeled dataset contains 582 two-dimensional fetal head ultrasound images collected from 59 pregnant women. Each image is associated with a binary segmentation mask that delineates the fetal head circumference. These annotations were created by an expert and serve as ground truth for training and evaluation. The images correspond to standard clinical planes that are commonly used in fetal biometric measurements such as Head Circumference (HC).

## Unlabeled Data

The unlabeled dataset contains 3,241 anonymized ultrasound scans collected from 104 subjects during routine prenatal screening examinations. Unlike the labeled subset, the unlabeled scans may include various anatomical views and are not restricted to fetal head images. This portion of the dataset is intended for self-supervised or unsupervised learning methods, allowing models to better capture the variability present in real-world clinical ultrasound imaging.

## Contact

For further information about the dataset, please contact:

- Email: alikarimi120@gmail.com
- Form: https://forms.gle/8FL7oxanCF5ZMv23A

## Citation

If you use this dataset in your research, please cite the following paper:

```bibtex
@article{fetalhead_dataset,
  title={title},
  author={Authors},
  journal={Journal/Conference},
  year={2025}
}
```

## License
