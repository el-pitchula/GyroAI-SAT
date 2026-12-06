
<h1 align="center">GyroAI-SAT</h1>

<p align="center">
  <strong>Intelligent Attitude Analysis & Gimbal Lock Prediction</strong>
  <br>
  <em>Exploring AI-driven approaches to satellite attitude analysis and singularity prediction.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/DOMAIN-AEROSPACE-3E1317?style=flat-square">
  <img src="https://img.shields.io/badge/AI-MACHINE%20LEARNING-FC302F?style=flat-square">
  <img src="https://img.shields.io/badge/STATUS-RESEARCH%20PROTOTYPE-EFD3C7?style=flat-square">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3E1317?style=flat-square&logo=python&logoColor=FEF3EE">
  <img src="https://img.shields.io/badge/Jupyter-3E1317?style=flat-square&logo=jupyter&logoColor=FEF3EE">
  <img src="https://img.shields.io/badge/MATLAB-3E1317?style=flat-square&logo=mathworks&logoColor=FEF3EE">
  <img src="https://img.shields.io/badge/License-MIT-FC302F?style=flat-square">
</p>

---

## 01. Overview

**GyroAI-SAT** is an experimental aerospace engineering and artificial intelligence project investigating the application of machine learning to satellite attitude analysis, with particular emphasis on Gimbal Lock detection and prediction.

The project explores the relationship between orbital information, attitude representations, quaternion mathematics and recurrent neural networks to investigate how temporal patterns can help identify potentially critical orientation conditions.

Rather than relying exclusively on Euler angles, GyroAI-SAT explores quaternion-based representations as a foundation for more robust attitude analysis.

### Research objectives

- Investigate Gimbal Lock conditions in satellite attitude representations.
- Explore quaternion-based orientation modeling.
- Develop machine learning approaches for temporal anomaly classification.
- Evaluate LSTM architectures for sequential attitude data.
- Establish a foundation for future sensor-fusion and autonomous attitude-control research.

---

## 02. Mathematical Foundations

The project is built around three important concepts:

### Quaternion representation

A quaternion represents three-dimensional orientation using four components:

\[
q = q_0 + q_1i + q_2j + q_3k
\]

Where:

- \(q_0\): scalar component.
- \(q_1,q_2,q_3\): vector components.

For a normalized quaternion:

\[
\|q\| = \sqrt{q_0^2+q_1^2+q_2^2+q_3^2}=1
\]

Quaternions avoid the Euler-angle representation singularity associated with Gimbal Lock.

### Euler angles

Orientation can also be represented through three rotational angles:

- Roll (\(\phi\))
- Pitch (\(\theta\))
- Yaw (\(\psi\))

For the ZYX rotation convention, the singularity occurs when:

\[
\cos(\theta)=0
\]

Or equivalently:

\[
\theta = \pm 90^\circ
\]

Near this condition, the Euler representation loses one independent rotational degree of freedom.

### Temporal prediction

The project investigates the use of Long Short-Term Memory networks to identify temporal patterns in attitude-related data.

An LSTM processes sequences of observations:

\[
X_t = [x_{t-n+1},\ldots,x_t]
\]

Where each observation may contain quaternion components and derived orientation variables.

The objective is to investigate the classification of orientation states over time.

---

## 03. Conceptual Architecture

```mermaid
flowchart TD
    A["Orbital Data / TLE"] --> B["Orbital Propagation"]
    B --> C["Attitude Scenario Modeling"]
    C --> D["Quaternion Representation"]
    D --> E["Euler Angle Analysis"]
    D --> F["Data Preprocessing"]
    E --> F
    F --> G["Temporal Windowing"]
    G --> H["LSTM Model"]
    H --> I["Risk Classification"]
    I --> J["Analysis & Visualization"]

    style A fill:#3E1317,color:#FEF3EE
    style H fill:#FC302F,color:#FFFFFF
    style I fill:#3E1317,color:#FEF3EE
    style J fill:#EFD3C7,color:#3E1317
```

*Conceptual representation of the research pipeline. The implementation and data-generation stages are subject to ongoing development.*

---

## 04. Data Structure

The experimental datasets use temporal observations with the following variables:

| Variable | Description |
|:---|:---|
| `tempo` | Temporal sample |
| `q0` – `q3` | Quaternion components |
| `roll` | Rotation around X |
| `pitch` | Rotation around Y |
| `yaw` | Rotation around Z |
| `status` | Experimental classification label |

### Classification states

| State | Meaning |
|:---|:---|
| `ok` | Normal orientation condition |
| `alerta` | Potentially critical orientation condition |
| `gimbal_lock` | Identified singularity condition |

The labels are associated with the project's experimental classification methodology and should not be interpreted as independently verified spacecraft fault states.

---

## 05. Technologies

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,matlab,tensorflow,sklearn,jupyter&theme=dark" />
</p>

| Technology | Application |
|:---|:---|
| Python | Data processing and modeling |
| Jupyter Notebook | Mathematical experimentation |
| MATLAB | Planned numerical modeling and simulation |
| TensorFlow / Scikit-learn | Machine learning experimentation |

---

## 06. Getting Started

### Requirements

- Python 3.10 or later (compatibility to be verified).
- pip.
- Git.
- Jupyter Notebook or JupyterLab.

### Installation

Clone the repository:

```bash
git clone https://github.com/el-pitchula/GyroAI-SAT.git

cd GyroAI-SAT
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate it:

**Windows**
```bash
.venv\Scripts\activate
```

**Linux / macOS**
```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### Running the notebooks

Start JupyterLab:

```bash
jupyter lab
```

Open the notebooks directory and select the experiment you want to explore.

> Note: The repository is currently organized around notebooks. A simplified command-line interface for preprocessing, training and simulation is planned.

---

## 07. Research Notebooks

The notebooks contain the mathematical and experimental foundations of GyroAI-SAT.

| Notebook | Description |
|:---|:---|
| `modelagem.ipynb` | Mathematical modeling, physical foundations and system analysis |
| `GimbalLock_IA_Classifier.ipynb` | Experimental classification of Gimbal Lock conditions |
| `tests.ipynb` | Experimental testing and validation |

### Mathematical study

[Open the complete modeling notebook in Google Colab](https://colab.research.google.com/drive/14xkAJb2e-92LwjhuEXTaQgWPzdYtDk8e)

Topics include:

- Mathematical and physical derivations.
- Transfer function analysis.
- Quaternion and Euler-angle transformations.
- LSTM architecture considerations.

---

## 08. Experimental Results

Quantitative evaluation is an important part of the research.

This section will be expanded with verified experimental results, including:

- Classification performance.
- Confusion matrix.
- Precision, recall and F1-score.
- Training and validation loss.
- Temporal prediction behavior.
- Comparison between orientation representations.

No performance figures are reported here until the experiments and evaluation methodology have been consolidated.

---

## 09. Development Roadmap

- [x] Initial mathematical investigation.
- [x] Quaternion and Euler-angle modeling studies.
- [x] Initial LSTM classification experiments.
- [ ] Consolidate preprocessing and training workflows.
- [ ] Simplify model execution and configuration.
- [ ] Integrate MATLAB implementations.
- [ ] Establish reproducible evaluation metrics.
- [ ] Develop attitude simulation and visualization tools.
- [ ] Investigate IMU-based sensor fusion.
- [ ] Explore real-time attitude monitoring.

---

## 10. Future Directions

GyroAI-SAT is intended to evolve beyond an isolated classification experiment.

Potential research directions include:

- Inertial Measurement Unit (IMU) integration.
- Camera-assisted attitude estimation.
- Quaternion-based sensor fusion.
- Autonomous attitude monitoring.
- Application to robotic and aerospace control systems.

These directions represent future research opportunities, not necessarily existing features.

---

## References & Documentation

- [Quaternion mathematics](https://en.wikipedia.org/wiki/Quaternion)
- [Gimbal Lock](https://en.wikipedia.org/wiki/Gimbal_lock)
- [Two-Line Element Sets](https://en.wikipedia.org/wiki/Two-line_element_set)
- [TensorFlow Documentation](https://www.tensorflow.org/)
- [MATLAB Documentation](https://www.mathworks.com/help/matlab/)

---

## License

This repository currently includes an MIT License. See [LICENSE](LICENSE) for details.

---

<p align="center">
  <strong>GyroAI-SAT</strong>
  <br>
  <em>Bridging orbital mechanics, attitude representation and intelligent systems.</em>
  <br><br>
  <sub>Developed by <a href="https://github.com/el-pitchula">Jaysa Gabrielly</a></sub>
</p>
