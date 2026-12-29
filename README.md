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

---

## Tiếng Việt

### Bộ dữ liệu

SHG-IMU là bộ dữ liệu nhận dạng cử chỉ sử dụng cảm biến IMU đeo cổ tay, phục vụ điều khiển nhà thông minh, cá nhân hóa người dùng và phân biệt các hoạt động nền.

- **Số người tham gia:** 10
- **Tổng số mẫu:** 7.102
- **Số lớp cử chỉ điều khiển:** 15 (5.402 mẫu)
- **Số lớp hoạt động nền:** 5 (1.700 mẫu)
- **Tần số lấy mẫu:** 50 Hz
- **Thời lượng mỗi mẫu:** 4 giây
- **Kích thước đầu vào:** 201 × 6

[Tải bộ dữ liệu SHG-IMU (Google Drive)](https://drive.google.com/file/d/1O6u2lCl8elrZvw_SfCSXNGFJDLcrVc06/view?usp=sharing)

### Hướng dẫn chạy

1. Tải file [Train.zip](./Train.zip) từ repository này.
2. Tải file `dataset.zip` từ đường dẫn phía trên.
3. Mở [Colab_SHG.ipynb](./Colab_SHG.ipynb) bằng [Google Colab](https://colab.research.google.com/).
4. Chọn môi trường CPU và nhấn **Run all**.
5. Tải lên đồng thời hai file `Train.zip` và `dataset.zip` khi được yêu cầu.

Không cần giải nén thủ công.

### Cấu hình

- `FULL_BENCHMARK = True`: Chạy toàn bộ thực nghiệm, bao gồm DPK-IMU, 12 phương pháp đối sánh, ablation study và đánh giá hiệu năng CPU.
- `FULL_BENCHMARK = False`: Chỉ chạy DPK-IMU, đánh giá few-shot (0–20 shots) và ablation study.

Tất cả mô hình được huấn luyện từ đầu. Kết quả được tạo tự động trong quá trình chạy.
