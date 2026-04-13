# Optical-Flow-Based-Stereo-Digital-Image-Correlation-Without-Fine-Tuning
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

Link to comparison results
<p align="center">
  <img src="https://github.com/v1ad-eremenko/Optical-Flow-Based-Stereo-Digital-Image-Correlation-Without-Fine-Tuning/blob/main/Demo/Figure_2.png"></p>

For each test, the following data is provided: synchronized image pairs (left and right views), calibration parameters, and comparison results against commercial DIC software (provided in both pixels and millimeters).

Data Links:
* [**Dataset: Images**](https://drive.google.com/drive/folders/13fLGCHYduk7g5VbKmmEdw31Q33-vmUSS?usp=drive_link) — Images.
* [**Calibration**](https://drive.google.com/drive/folders/13fLGCHYduk7g5VbKmmEdw31Q33-vmUSS?usp=drive_link) — Calibration.
* [**Results of DIC**](https://drive.google.com/drive/folders/1K5j9lI1yOZabto8HfQrlPGUQZ2x8R1nB?usp=drive_link) — Results of DIC.

Link to comparison results
<p align="center">
  <img width="538" height="301" src="https://github.com/v1ad-eremenko/Optical-Flow-Based-Stereo-Digital-Image-Correlation-Without-Fine-Tuning/blob/main/Demo/Figure_2.png"></p>





# 3D-DIC-SEA-RAFT 🚀
### Neural Network Integrated Stereo Digital Image Correlation

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Python: 3.8+](https://img.shields.io/badge/Python-3.8%2B-blue.svg)
![Framework: PyTorch](https://img.shields.io/badge/Framework-PyTorch-ee4c2c.svg)

Репозиторий содержит реализацию метода **3D Stereo Digital Image Correlation (DIC)**, интегрированного с архитектурой оптического потока **SEA-RAFT** (Simple, Efficient, Accurate RAFT). Проект ориентирован на высокоточное измерение полей перемещений и деформаций в задачах экспериментальной механики.

---

## 📝 Описание проекта

Данный подход заменяет традиционные итерационные алгоритмы поиска соответствий на глубокое обучение. Система предназначена для анализа как плоских, так и сложных криволинейных поверхностей, включая аддитивные решетчатые структуры.



## ✨ Основные преимущества

* **🎯 Прецизионная точность:** Относительная погрешность определения модуля упругости составляет **< 1%**, а средняя ошибка перемещений — в пределах **0.5–1.0%** относительно коммерческого ПО.
* **🛡️ Устойчивость к шуму:** Использование функции потерь *Mixture of Laplace loss* обеспечивает стабильную работу при вариациях освещения и сенсорном шуме.
* **🔄 Поддержка больших деформаций:** Реализован эффективный **инкрементальный режим** для отслеживания значительных искажений и сдвига.
* **⚡ Скорость:** Инференс нейронной сети значительно превосходит классические методы по времени обработки кадров.

---

## 📊 Описание датасета

В репозитории представлены наборы данных для валидации алгоритма, включающие **9 типов испытаний** с различными сценариями нагружения.

### Состав данных

| Тип испытания | Кол-во | Метки образцов | Цель анализа |
| :--- | :---: | :--- | :--- |
| **Растяжение** | 5 | `a-e`, `g`, `h` | Оценка модуля Юнга (dog-bone specimens) |
| **Сдвиг (Lattice)** | 4 | `m-s` | Эффективные параметры и локальные деформации |
| **Сжатие** | 1 | `f` | Испытание на осадку (upsetting test) |

> [!IMPORTANT]
> Для каждого испытания доступны синхронизированные пары изображений, параметры калибровки и результаты сравнения с коммерческим ПО (в пикселях и миллиметрах).

---

## 🔗 Ссылки на данные

* 📂 [**Dataset: Images & Calibration**](https://your-link-here.com) — исходные кадры и параметры камер.
* 📈 [**Validation: Comparison Results**](https://your-link-here.com) — файлы верификации (CSV/Excel).

---

## 🛠️ Визуализация

Для корректного отображения результатов рекомендуется использовать:
* **Colormap:** `jet`
* **Font:** `Tahoma`

```python
# Пример визуализации поля деформаций
figure_scatter(x, y, c=strains, img_path='bg.jpg', name='Shear Strain Analysis')




This repository contains an implementation of the 3D Stereo Digital Image Correlation (DIC) method integrated with the SEA-RAFT (Simple, Efficient, Accurate RAFT) optical flow architecture. The project is designed for high-precision measurement of displacement and strain fields in experimental mechanics.

Project Description
This approach replaces traditional iterative matching algorithms with deep learning-based optical flow estimation. The system is capable of analyzing both planar and complex curvilinear surfaces, including additive lattice structures.

Key Advantages
High Precision: The relative error in determining the elastic modulus (Young's modulus) is less than 1%, with average displacement errors ranging between 0.5–1.0% compared to industry-standard commercial software.

Noise Robustness: The implementation of the Mixture of Laplace loss function ensures stable performance under varying lighting conditions and sensor noise.

Support for Large Deformations: Includes an efficient incremental mode specifically designed for tracking significant geometric distortions and shear.

Dataset Description
The repository includes validation datasets featuring 9 different loading scenarios.

Data Composition:
Tensile Testing (5 specimens): Standard "dog-bone" specimen tests (labels a-e, g, h) used for evaluating Young's modulus.

Lattice Structure Shear (4 specimens): Analysis of effective mechanical parameters and local deformations at lattice junctions (labels m-s).

Compression (1 specimen): Upsetting test (label f).

For each test, the following data is provided: synchronized image pairs (left and right views), calibration parameters, and comparison results against commercial DIC software (provided in both pixels and millimeters).

Data Links:
Link to images and calibration data

Link to comparison results
<p align="center">
  <img width="538" height="301" src="https://github.com/v1ad-eremenko/Optical-Flow-Based-Stereo-Digital-Image-Correlation-Without-Fine-Tuning/blob/main/Demo/Figure_2.png"></p>


