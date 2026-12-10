# Báo cáo Đánh giá Script Kiểm tra Tự động — Vòng 1 (`ket-qua/checks.py`)

## 1. Tổng quan & Chỉ số Toàn cục (`script_eval_r1.json`)

- **Snapshots đã chạy (6 tệp):** `r1_L1_T.csv`, `r1_L1_K1.csv`, `r1_L2_T.csv`, `r1_L2_K1.csv`, `r1_L3_T.csv`, `r1_L3_K1.csv`
- **Tổng số lỗi audit so được (`audit_so_duoc`):** `18` (`audit_ngoai_mau`: `{}`)
- **Tổng số cờ sinh ra (`co`):** `524`
- **Số cờ khớp audit (`khop`):** `14`
- **Recall toàn cục:** `14 / 18 = 0.778` (77.8%)
- **Precision tối thiểu (`precision_toi_thieu`):** `14 / 524 = 0.027` (2.7%)
  - *Giải thích giá trị `null`:* Ở mã lỗi `E8`, script chưa có luật phát hiện nên số cờ sinh ra `co = 0` (mẫu số bằng `0`), do đó `precision_toi_thieu = null`. Tương tự, `R_OVERLAP` không sinh cờ nào trên dữ liệu thực (`co = 0`) vì các hộp trùng lặp `BEV-IoU > 0.30` đã được lọc sạch ở bước Author (`T`).

---

## 2. Bảng theo Mã lỗi (`E1`–`E8`)

| Mã lỗi | Audit (`audit`) | Cờ (`co`) | Khớp (`khop`) | Recall | Precision tối thiểu | Ghi chú |
|---|---:|---:|---:|---:|---:|---|
| **E1** | 3 | 62 | 0 | 0.000 (`0/3`) | 0.000 (`0/62`) | `R_YAW_PCA` sinh 62 cờ trên xe chỉ thấy 1 cạnh L-shape |
| **E2** | 6 | 11 | 6 | 1.000 (`6/6`) | 0.545 (`6/11`) | `R_DAY` bắt 100% lỗi `ground_z` |
| **E3** | 3 | 3 | 3 | 1.000 (`3/3`) | 1.000 (`3/3`) | `R_SIZE` đạt 100% recall & 100% precision |
| **E4** | 1 | 2 | 1 | 1.000 (`1/1`) | 0.500 (`1/2`) | `R_CAR_TRUCK` bắt đúng `s03f22 p10` (`Truck` nhỏ) |
| **E5** | 0 | 0 | 0 | — | — | Không có trong `audit_log_r1.csv` |
| **E6** | 3 | 6 | 3 | 1.000 (`3/3`) | 0.500 (`3/6`) | `R_PTS` bắt 100% hộp ít điểm (`< 5` điểm) |
| **E7** | 1 | 440 | 1 | 1.000 (`1/1`) | 0.002 (`1/440`) | `R_CENTER_OFFSET` quá nhạy (lệch tâm LiDAR tự nhiên do chỉ quét mặt trước) |
| **E8** | 1 | 0 | 0 | 0.000 (`0/1`) | `null` (`0/0`) | Chưa có luật cho `E8` (mẫu số `co = 0`) |

---

## 3. Bảng theo Luật (`theo_luat`)

| Luật | Mã lỗi | Cờ (`co`) | Khớp (`khop`) | Precision tối thiểu |
|---|---|---:|---:|---:|
| `R_DAY` | `E2` | 11 | 6 | 0.545 (`6/11`) |
| `R_SIZE` | `E3` | 3 | 3 | 1.000 (`3/3`) |
| `R_PTS` | `E6` | 6 | 3 | 0.500 (`3/6`) |
| `R_OVERLAP` | `E6` | 0 | 0 | `null` (`0/0`) |
| `R_YAW_PCA` | `E1` | 62 | 0 | 0.000 (`0/62`) |
| `R_CENTER_OFFSET` | `E7` | 440 | 1 | 0.002 (`1/440`) |
| `R_CAR_TRUCK` | `E4` | 2 | 1 | 0.500 (`1/2`) |

> **Kiểm chứng có kiểm soát cho `R_OVERLAP`:** Vì toàn bộ snapshot Vòng 1 đã loại bỏ các cặp trùng lặp `BEV-IoU > 0.30`, `R_OVERLAP` có `co = 0` trên dữ liệu thực. Khi kiểm thử tổng hợp với 2 hộp `Car` lệch tâm `(0.5m, 0.2m)` (`BEV-IoU > 0.30`), `rule_overlap(b1, ctx)` trả về đúng `["E6"]`.

## 5. Replay vòng 2 (`script_eval_r2.json`)

Vì CVAT local không chạy, các snapshot vòng 2 được dựng bằng replay script và chạy qua cổng tự động. Đây là phép đo trên các ca scripted, không phải audit quan sát được của thành viên.

| Chỉ số | Kết quả replay |
| --- | ---: |
| Audit có thể đối chiếu | 4 |
| Cờ | 450 |
| Cờ khớp audit | 2 |
| Recall | 2/4 = 50% |
| Precision tối thiểu | 2/450 = 0,4% |
| E3 | 2/2 khớp (100%) |
| E1 | 0/1 khớp (0%); `R_YAW_PCA` sinh 52 cờ không khớp |
| E6 | 0/1 khớp (0%); hộp ma `s05f40/p12` do AI review ghi nhận |
| E7 | 396 cờ lệch tâm không khớp audit |

Kết quả củng cố rằng `R_SIZE` có ích trên các ca kích thước ngoài dung sai v1, trong khi PCA yaw và lệch tâm cần người xác minh. Không diễn giải precision thấp là lỗi thật đã xác nhận; đây là cận dưới so với audit replay.

---

## 4. Ví dụ Cờ Đúng (True Positives) & Cờ Sai / Chưa Khớp (False Positives)

### 3 Ví dụ True Positive (`khop_audit = 1`)
1. `r1_L1_K1.csv, s01f05, p4, E2, R_DAY` — Phát hiện chính xác lỗi `E2` do K1 nâng nhầm `z` lên `+0.36m`.
2. `r1_L2_K1.csv, s03f22, p10, E4, R_CAR_TRUCK` — Phát hiện chính xác xe `Truck` kích thước `4.97 x 1.92 x 1.86m` ở ranh giới `Car/Truck`.
3. `r1_L3_K1.csv, s04f10, p5, E3, R_SIZE` — Phát hiện chính xác lỗi `E3` do K1 sửa `w = 1.4000m < 1.445m`.

### 2 Ví dụ False Positive / Chưa khớp Audit (`khop_audit = 0`)
1. `r1_L1_K1.csv, s01f05, p1, E7, R_CENTER_OFFSET` — LiDAR chỉ quét được một mặt của xe nên tâm cụm điểm lệch tự nhiên `> 0.55m` so với tâm hộp, không phải lỗi `E7` thực sự.
2. `r1_L1_K1.csv, s01f05, p16, E1, R_YAW_PCA` — Cụm điểm chỉ nằm trên một cạnh xe khiến trục chính PCA quay gần 90° so với `yaw` thật của xe.

## Tái lập số đo theo phiên bản guideline

- Vòng 1 được đo theo guideline v0 với dung sai kích thước ±15%. Chạy lại đúng ngưỡng này tái lập `script_eval_r1.json`: 524 cờ, 14/18 khớp audit, recall 0,778 và precision tối thiểu 0,027.
- Vòng 2 được đo theo guideline v1: ±5% cho Car/Truck/Bus và ±10% cho Pedestrian/Cyclist. Chạy lại bằng `checks.py` hiện tại tái lập `script_eval_r2.json`: 450 cờ, 2/4 khớp audit, recall 0,500 và precision tối thiểu 0,004. Finding E5 từ quét frame được xử lý riêng, không đưa vào phép đo script.
- `checks.py` hiện tại chứa ngưỡng v1. Vì vậy không dùng trực tiếp mã hiện tại để tái lập vòng 1: làm vậy sinh 553 cờ (32 cờ E3 thay vì 3). Số đo vòng 1 ở trên đã được xác nhận bằng biến thể ngưỡng v0; việc này chỉ tái lập phép đo script, không xác nhận các thao tác review là thật.
