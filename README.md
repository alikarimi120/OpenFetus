# 📊 Access to the Fetal Head Ultrasound Dataset

This dataset contains prenatal ultrasound images collected for fetal head segmentation research. The data was collected and curated by our research team under realistic clinical conditions. The dataset includes both labeled fetal head ultrasound images and unlabeled routine prenatal ultrasound scans. Each labeled image is accompanied by a corresponding segmentation mask that outlines the fetal head circumference.

## 📋 Dataset Specification

- **Task:** Fetal head segmentation and circumference measurement
- **Imaging modality:** Prenatal ultrasound
- **Ultrasound system:** Voluson E8

## 🔬 Dataset Features

- **Gestational diversity:** Scans cover early, mid, and late pregnancy, with varying fetal positions and image quality.
- **Expert annotations:** Two medical-imaging analysts annotated the images using 3D Slicer, and a fetal imaging specialist verified the segmentations.
- **Complementary data:** Labeled standard fetal-head planes have segmentation masks; unlabeled routine scans include other anatomical views for self-supervised learning.

<p align="center">
  <img src="images/sample.png" alt="Fetal head ultrasound examples with segmentation masks and overlays" width="600"><br>
  <em>Fetal ultrasound images, segmentation masks, and overlays from the study.</em>
</p>

## 📊 Dataset Statistics

- Total labeled images: 582 fetal head ultrasound images
- Total unlabeled images: 3,241 ultrasound scans
- Total labeled subjects: 59 pregnant women
- Total unlabeled subjects: 104 subjects
- Maternal age: 19–41 years; mean approximately 29 years
- Mean gestational age: approximately 27 weeks
- Local copy: 582 labeled images, 582 labels, and 582 masks; the unlabeled scans are not present

## 🗂️ Dataset Structure

```
open_fetus/
├── images/                 # 582 ultrasound images (PNG)
├── labels/                 # 582 corresponding label images (PNG)
└── masks/                  # 582 corresponding mask images (PNG)
```

## 💻 Code & Resources

Sample codes, experimental results, and pre-trained models are described as available in this repository:

**🔗 [OpenFetus repository](https://github.com/alikarimi120/OpenFetus)**

The paper describes an 80:20 subject-level train/test split and five-fold cross-validation grouped by subject. Its self-supervised dual-backbone ensemble reports a Dice score of 97.16% and mean absolute head-circumference error of 0.91 ± 1.32 mm. The local files do not include the paper's split assignments.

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
