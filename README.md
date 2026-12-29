# SHG-IMU

Official implementation and dataset for the paper:

**Personalized IMU Gesture Recognition for Smart Homes: A New Dataset and Adaptive Few-Shot Learning**

## English

### Dataset

SHG-IMU is a wrist-worn IMU gesture dataset designed for personalized smart home control and background rejection.

- **Participants:** 10
- **Total windows:** 7,102
- **Command classes:** 15 (5,402 windows)
- **Background classes:** 5 (1,700 windows)
- **Sampling rate:** 50 Hz
- **Window duration:** 4 seconds
- **Input shape:** 201 × 6

[Download SHG-IMU Dataset (Google Drive)](https://drive.google.com/file/d/1O6u2lCl8elrZvw_SfCSXNGFJDLcrVc06/view?usp=sharing)

### How to Run

1. Download [Train.zip](./Train.zip) from this repository.
2. Download `dataset.zip` from the link above.
3. Open [Colab_SHG.ipynb](./Colab_SHG.ipynb) in [Google Colab](https://colab.research.google.com/).
4. Select a CPU runtime and click **Run all**.
5. Upload both `Train.zip` and `dataset.zip` when prompted.

No manual extraction is required.

### Configuration

- `FULL_BENCHMARK = True`: Run all experiments, including DPK-IMU, 12 baselines, ablation studies and CPU performance evaluation.
- `FULL_BENCHMARK = False`: Run DPK-IMU, few-shot evaluation (0–20 shots) and ablation studies only.

All models are trained from scratch. Results are generated automatically during execution.
