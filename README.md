# 📊 Access to the Fetal Head Ultrasound Dataset

This dataset contains prenatal ultrasound images collected for fetal head segmentation research. The data was collected and curated by our research team under realistic clinical conditions. The dataset includes both labeled fetal head ultrasound images and unlabeled routine prenatal ultrasound scans. Each labeled image is accompanied by a corresponding segmentation mask that outlines the fetal head circumference.

## 📋 Dataset Specification

- **Task:** Fetal head segmentation and circumference measurement
- **Imaging modality:** Prenatal ultrasound
- **Ultrasound system:** Voluson E8

## 🔬 Dataset Features

The dataset covers a wide range of gestational ages and includes expert-annotated fetal head images and unlabeled scans from routine examinations.

![Fetal head ultrasound examples with segmentation masks and overlays](images/sample.png)

*Fetal ultrasound images, segmentation masks, and overlays from the study.*

## 📊 Dataset Statistics

- Total labeled images: 582 fetal head ultrasound images
- Total unlabeled images: 3,241 ultrasound scans
- Total labeled subjects: 59 pregnant women
- Total unlabeled subjects: 104 subjects
- Imaging modality: Prenatal ultrasound
- Ultrasound system: Voluson E8

The dataset covers a wide range of gestational ages including early, mid, and late pregnancy, which introduces diversity in fetal head shapes and ultrasound image quality. All ultrasound scans were performed by an experienced obstetrician-gynecologist specialized in maternal–fetal medicine. Prior to data collection, ethical approval was obtained and written informed consent was collected from all participants. All images were anonymized and assigned coded identifiers in strict adherence to privacy and ethical guidelines.

### Dataset Structure

```
open_fetus/
├── images/                 # 582 ultrasound images (PNG)
├── labels/                 # 582 corresponding label images (PNG)
└── masks/                  # 582 corresponding mask images (PNG)
```

The three directories contain matching filenames. The local dataset contains the labeled subset; the 3,241 unlabeled scans described above are not present in this copy.

### Data Collection

All ultrasound scans were acquired using a Voluson E8 ultrasound system at a medical center. The scans include a wide spectrum of gestational stages, covering early, mid, and late pregnancy. The inclusion of different gestational ages increases dataset variability in terms of fetal head size, shape, and ultrasound imaging conditions. All images were anonymized before inclusion in the dataset. No personally identifiable information is included.

### Labeled Data

The labeled dataset contains 582 two-dimensional fetal head ultrasound images collected from 59 pregnant women. Each image is associated with a binary segmentation mask that delineates the fetal head circumference. These annotations were created by an expert and serve as ground truth for training and evaluation. The images correspond to standard clinical planes that are commonly used in fetal biometric measurements such as Head Circumference (HC).

The study reports that two medical-imaging analysts annotated DICOM exports using 3D Slicer, and a board-certified fetal imaging specialist verified the segmentations. Maternal ages ranged from 19 to 41 years; the reported mean gestational age was approximately 27 weeks.

### Unlabeled Data

The unlabeled dataset contains 3,241 anonymized ultrasound scans collected from 104 subjects during routine prenatal screening examinations. Unlike the labeled subset, the unlabeled scans may include various anatomical views and are not restricted to fetal head images. This portion of the dataset is intended for self-supervised or unsupervised learning methods, allowing models to better capture the variability present in real-world clinical ultrasound imaging.

### Study Evaluation

The paper describes an 80:20 subject-level train/test split and five-fold cross-validation grouped by subject. Its self-supervised dual-backbone ensemble reports a Dice score of 97.16% and mean absolute head-circumference error of 0.91 ± 1.32 mm. These are study results; the local files do not include the paper's split assignments.

## 💻 Code & Resources

See [Dataset Structure](#dataset-structure) for the available files and their organization.

## 📥 How to Access

To request access to the Fetal Head Ultrasound Dataset, please use the following form:

**🔗 [Contact Form via Google Forms](https://forms.gle/8FL7oxanCF5ZMv23A)**

## 🏥 Ethical Considerations

The study was approved by the Research Ethics Committee of the Vice-Chancellor in Research Affairs, Shahid Beheshti University of Medical Sciences (approval code: **IR.SBMU.RETECH.REC.1404.170**). Participants provided written informed consent. Images were anonymized and assigned coded identifiers.

## 📜 Usage Policy

By accessing the dataset, you agree to:

✅ Use the dataset **solely for academic and non-commercial research purposes**

✅ Properly **cite the related publication** in any resulting research outputs

✅ **Not redistribute** the dataset to third parties without explicit permission

✅ Comply with all **ethical standards and regulations** regarding medical data usage

✅ Protect patient privacy and **not attempt to re-identify individuals**

## 📧 Official Contact

**Ali Karimi**

School of Electrical and Computer Engineering, College of Engineering, University of Tehran, Tehran, Iran

- 📧 **Email:** [aliiikarimi@ut.ac.ir](mailto:aliiikarimi@ut.ac.ir), [alikarimi120@gmail.com](mailto:alikarimi120@gmail.com)
- 🐙 **GitHub:** [@alikarimi120](https://github.com/alikarimi120)
- 💼 **LinkedIn:** [alikarimi120](https://www.linkedin.com/in/alikarimi120/)

## 📚 Citation

If you use this dataset in your research, please cite the following paper:

```bibtex
@article{sarcheshmeh2026robust,
  title={A robust stacking ensemble of dual backbones and self-supervised pretraining for automatic fetal head circumference measurement},
  author={Sarcheshmeh, Fatemeh Mirzadeh and Karimi, Ali and Rahmati, Nayereh},
  journal={Discover Artificial Intelligence},
  volume={6},
  number={1},
  pages={920},
  year={2026},
  publisher={Springer}
}
```

## 📄 License

Academic use is permitted. For commercial use, please contact us for permission.
