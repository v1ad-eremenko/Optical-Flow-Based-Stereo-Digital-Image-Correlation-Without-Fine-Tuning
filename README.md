# Optical Flow Based Stereo Digital Image Correlation Without Fine Tuning

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Python: 3.8+](https://img.shields.io/badge/Python-3.8%2B-blue.svg)
![Framework: PyTorch](https://img.shields.io/badge/Framework-PyTorch-ee4c2c.svg)

This repository contains an implementation of the 3D Stereo Digital Image Correlation (DIC) method integrated with the SEA-RAFT (Simple, Efficient, Accurate RAFT) optical flow architecture. The project is designed for high-precision measurement of displacement and strain fields in experimental mechanics.

## Project Description
This approach replaces traditional iterative matching algorithms with deep learning-based optical flow estimation. The system is capable of analyzing both planar and complex curvilinear surfaces, including additive lattice structures.

## Key Advantages
* High Precision: The relative error in determining the elastic modulus (Young's modulus) is less than 1%, with average displacement errors ranging between 0.5–1.0% compared to industry-standard commercial software.

* Noise Robustness: The implementation of the Mixture of Laplace loss function ensures stable performance under varying lighting conditions and sensor noise.

* Support for Large Deformations: Includes an efficient incremental mode specifically designed for tracking significant geometric distortions and shear.

## Dataset Description
The repository includes validation datasets featuring 9 different loading scenarios.

Data Composition:
Tensile Testing (5 specimens): Standard "dog-bone" specimen tests (labels a-e, g, h) used for evaluating Young's modulus.

Lattice Structure Shear (4 specimens): Analysis of effective mechanical parameters and local deformations at lattice junctions (labels m-s).

Compression (1 specimen): Upsetting test (label f).
<p align="center">
  <img src="https://github.com/v1ad-eremenko/Optical-Flow-Based-Stereo-Digital-Image-Correlation-Without-Fine-Tuning/blob/main/Demo/Figure_2.png"></p>
  
## Link to comparison results

For each test, the following data is provided: synchronized image pairs (left and right views), calibration parameters, and comparison results against commercial DIC software (provided in both pixels and millimeters).

Data Links:
* [**Dataset: Images**](https://drive.google.com/drive/folders/13fLGCHYduk7g5VbKmmEdw31Q33-vmUSS?usp=drive_link)
* [**Calibration**](https://drive.google.com/drive/folders/13fLGCHYduk7g5VbKmmEdw31Q33-vmUSS?usp=drive_link)
* [**Results of DIC**](https://drive.google.com/drive/folders/1K5j9lI1yOZabto8HfQrlPGUQZ2x8R1nB?usp=drive_link)

## Contact and support
Eremenko Vladislav: eremk0.v1ad1slav@gmail.com.

I appreciate your comments and ratings to help me further improve this code. If you have other questions, feel free to email me.
##

<p align="center">
  <img src="https://github.com/v1ad-eremenko/Optical-Flow-Based-Stereo-Digital-Image-Correlation-Without-Fine-Tuning/blob/main/Demo/Figure_4_2.png"></p>

<p align="center">
  <img src="https://github.com/v1ad-eremenko/Optical-Flow-Based-Stereo-Digital-Image-Correlation-Without-Fine-Tuning/blob/main/Demo/Figure_7_2.png"></p>
