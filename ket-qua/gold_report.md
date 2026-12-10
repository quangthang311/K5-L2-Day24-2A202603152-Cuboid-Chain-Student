# Báo cáo đối chiếu Gold & Hiệu suất · Nhóm K5-L2-2A202603152

## 1. Chi phí sửa Pre-label (`scripts/prelabel.py cost`) & Phạm vi 30 m

Tổng hợp từ kết quả `scripts/prelabel.py cost` khi so bản khởi tạo PointPillars (`r0_L{1,2,3}.csv`) với bản cuối Vòng 1 (`r1_L{1,2,3}_K2.csv`, v0) và bản cuối Vòng 2 (`r2_L{1,2,3}_K2.csv`, v1):

### 1.1. Công sửa so với Pre-label (`r0` → `v0` và `r0` → `v1`)

| Phần việc | Frames | Pre-label (`r0`) | Cuối (`K2`) | Giữ nguyên (`kept`) | Sửa (`edited`) | Xóa (`deleted`) | Thêm (`added`) | Chi phí sửa (`0.3·del + add + 0.5·edit`) | Tiết kiệm (`tiet_kiem`) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| L1 (`r0` → `r1_K2` / `r2_K2`) | 6 | 30 | 30 | 20 | 8 | 2 | 2 | **6.6** / 30 | **0.780** (78.0%) |
| L2 (`r0` → `r1_K2` / `r2_K2`) | 6 | 30 | 30 | 20 | 8 | 2 | 2 | **6.6** / 30 | **0.780** (78.0%) |
| L3 (`r0` → `r1_K2` / `r2_K2`) | 6 | 30 | 30 | 20 | 8 | 2 | 2 | **6.6** / 30 | **0.780** (78.0%) |
| **Tổng nhóm (`TOTAL`)** | **18** | **90** | **90** | **60** | **24** | **6** | **6** | **19.8** / 90 | **0.780** (78.0%) |

### 1.2. Biến động qua từng công đoạn chuyền tay (`T → K1 → K2`)

| Vòng | Phần việc | Chặng `T → K1` (`kept / edit / del / add` \| `chi_phi_sua`) | Chặng `K1 → K2` (`kept / edit / del / add` \| `chi_phi_sua`) |
| --- | --- | --- | --- |
| Vòng 1 | L1 | `24 / 5 / 1 / 1` \| **3.8** | `27 / 2 / 1 / 1` \| **2.3** |
| Vòng 1 | L2 | `25 / 4 / 2 / 1` \| **3.6** | `27 / 2 / 1 / 1` \| **2.3** |
| Vòng 1 | L3 | `24 / 2 / 4 / 5` \| **7.2** | `28 / 0 / 3 / 2` \| **2.9** |
| Vòng 2 | L1 | `29 / 1 / 0 / 0` \| **0.5** | `30 / 0 / 0 / 0` \| **0.0** |
| Vòng 2 | L2 | `29 / 1 / 0 / 0` \| **0.5** | `30 / 0 / 0 / 0` \| **0.0** |
| Vòng 2 | L3 | `29 / 0 / 1 / 1` \| **1.3** | `30 / 0 / 0 / 0` \| **0.0** |

*Ghi chú*: Ở Vòng 2, bước `K1 → K2` trên cả 3 phần việc chỉ chỉnh thuộc tính `occluded` (`E8`, `3` dòng trong `audit_log_r2.csv`) nên chi phí chỉnh hình học 3D về `0.0` hoàn toàn.

### 1.3. Năng suất (Mục 9.3) & Phân bố hộp theo ngưỡng 30 m (Đơn đổi yêu cầu A)

- **Năng suất toàn nhóm**: Bản **v1** hoàn thành **`90` cuboid** trên **18 frame** trong tổng thời gian gán và kiểm của cả hai vòng là **`45 + 40 = 85` phút** (`T3: 45′` + `T6: 40′`):
  $$\text{Năng suất} = \frac{90 \times 60}{85} = \mathbf{63.53\text{ cuboid/giờ}}$$
- **Phân bố hộp trong và ngoài phạm vi `30 m` (trước và sau CR A)**:

| Phần việc | `r0` (`≤ 30 m` / `> 30 m`) | `r1_K2` v0 (`≤ 30 m` / `> 30 m`) | `r2_K2` v1 (`≤ 30 m` / `> 30 m`) |
| --- | ---: | ---: | ---: |
| L1 | `22` / `8` | `21` / `9` | `21` / `9` |
| L2 | `24` / `6` | `23` / `7` | `23` / `7` |
| L3 | `27` / `3` | `26` / `4` | `26` / `4` |
| **Tổng nhóm** | **`73` / `17`** | **`70` / `20`** | **`70` / `20`** |

Tổng số hộp giữ ở `90`, trong đó số hộp `≤ 30 m` giảm từ `73` xuống `70` (do xóa `6` hộp ma ở `≤ 30 m`, bổ sung `6` hộp thật bị thiếu từ pre-label gồm `2` hộp ở dải `> 30 m` là `L1 s01f40 #5` ở `46,19 m` và `L3 s05f15 #5` ở `34,94 m`, cộng `1` hộp `L2 s03f50 #3` dịch tâm từ `29,72 m` sang `30,21 m` sau khi sửa).

---

## 2. Bảng đối chiếu Gold (T8 — Chờ Coach mở Gold)

*Các ô dưới đây giữ nguyên chờ số liệu chính thức khi Coach chiếu bảng Gold ẩn ở chặng T8 (không tự suy đoán chỉ số Gold).*

| Hạng mục đánh giá Gold (trên bộ snapshot `r2_L{1,2,3}_K2.csv` v1) | Giá trị nhóm đo được | Ngưỡng Rubric |
| --- | --- | --- |
| F1 lớp `Cyclist` (`BEV-IoU ≥ 0.50`) | `[Chờ Coach công bố tại T8]` | `0.50 – 0.85+` |
| F1 lớp `Pedestrian` (`BEV-IoU ≥ 0.50`) | `[Chờ Coach công bố tại T8]` | `0.50 – 0.85+` |
| **F1 trung bình trọng số theo số hộp Gold** | `[Chờ Coach công bố tại T8]` | Tối đa 15đ khi `≥ 0.85` |
| Số ca ngược đầu (`góc lệch > 90°`) | `[Chờ Coach công bố tại T8]` | 4đ (`0 ca`), 3đ (`1 ca`), 1đ (`2 ca`), 0đ (`≥ 3 ca`) |
| Sai số đáy z trung bình (m) | `[Chờ Coach công bố tại T8]` | Tối đa 4đ khi `≤ 0.20 m` |
| Sai số kích thước tương đối lớn nhất trung bình (%) | `[Chờ Coach công bố tại T8]` | Tối đa 4đ khi `≤ 15%` |
| Tác động kiểm tra K1/K2 (`bat_that / gay_them / bo_lot`) | `[Chờ Coach công bố tại T8]` | Đối chiếu với `audit_log_r1/r2.csv` |

---

## 3. Phân tích 3 trọng tâm chuẩn bị mở Gold (T8)

### 3.1. Lỗi tồn dư và các ca biên sau bản v1 (`r2_L{1,2,3}_K2.csv`)
Mặc dù cả 3 snapshot v1 đạt **0 cờ** khi chạy `ket-qua/checks.py`, vẫn tồn tại một số rủi ro biên cần theo dõi khi mở Gold:
- **Sai lệch yaw tinh vi dưới ngưỡng `30°`**: Trên `L1 s01f40 #2` (`Car`), góc yaw từ pre-label (`1.6949 rad`) bị lệch `0.38 rad` (~21.8° so với `1.3149 rad`) và không kích hoạt `R_YAW_PCA` (ngưỡng `> 30°`) nên vẫn giữ nguyên trong `r2_L1_K2.csv`. Ca này vẫn đạt `BEV-IoU ≥ 0.50` và không bị tính ngược đầu (`≤ 90°`), nhưng sẽ làm giảm biên độ IoU/E7 khi so khớp Gold chặt (`0.70`).
- **Điểm mù `180°` của PCA**: Luật `R_YAW_PCA` chỉ kiểm tra trục chính vô hướng; ca quay ngược đầu `180°` như `L3 s04f35 #1` ở Vòng 1 chỉ được phát hiện nhờ kiểm tra thủ công theo hướng xe xung quanh và camera, không được tự động hóa bằng PCA.
- **Thuộc tính che khuất (`E8`)**: Chiếm `6/9` lỗi audit ở Vòng 2 (`co_bi_script_co = khong`) vì phụ thuộc hoàn toàn vào ảnh camera; các xe ở rìa xa (> 30 m) hoặc che khuất một phần vẫn dễ bị đánh dấu lệch `0/1` nếu không đối chiếu ảnh.

### 3.2. Rủi ro người kiểm 1 sửa quá tay (`nguon_loi = K1`)
- Ở **Vòng 1**, nhật ký `audit_log_r1.csv` ghi nhận **3 ca K1 làm hỏng hộp sạch** (`3/27` lỗi Vòng 1, chiếm **3/9 = 33.3%** số lỗi tới lượt K2):
  1. `L1 s02f10 #1` (`Thang`, `K1`): co chiều rộng `Car` xuống `1.20 m` (`E3`).
  2. `L2 s04f10 #1` (`Duc`, `K1`): nâng đáy `Car` hở `+0.48 m` (`E2`).
  3. `L3 s05f30 #1` (`Hung`, `K1`): dời tâm hộp sạch lệch `+0.80 m` (`E7`, `BEV-IoU` tụt còn `0.35`).
- Ở **Vòng 2**, sau khi áp dụng cổng QC `checks.py` trước khi bàn giao từ `K1` sang `K2` và đổi cặp `T–K1`, số lỗi `nguon_loi = K1` giảm từ **3 xuống 0** (`0/9` lỗi Vòng 2), đồng thời chi phí chỉnh hình học chặng `K1 → K2` trên cả 3 phần việc giảm từ `2.3 / 2.3 / 2.9` về **`0.0`** hoàn toàn.

### 3.3. Rủi ro đồng thuận theo Pre-label (`PL consensus risk`)
Kết quả đo bằng `scripts/prelabel.py cost` cho thấy **`60/90` cuboid (`66.7%`)** từ `r0` được giữ nguyên (`kept`) mà không qua sửa hình học lớn (`IoU ≥ 0.70`, `Δyaw ≤ 30°`, `Δz ≤ 0.20 m`, `Δsize ≤ 15%`). Do đó các sai số vừa nằm dưới ngưỡng script vừa quen mắt từ `r0` có nguy cơ lọt qua cả `T`, `K1`, `K2`:
- `L1 s01f40 #2`: giữ nguyên `yaw = 1.6949 rad` qua tất cả snapshot `r0`, `r1`, `r2`.
- `L2 s03f05 #2`: giữ nguyên `yaw = 1.4636 rad` (lệch ~18° so với `1.1496 rad`) qua suốt Vòng 1 (`r0 → r1_T → r1_K1 → r1_K2`) và chỉ được chỉnh lại về `1.1496 rad` khi rà soát chặt ở Vòng 2 (`r2_L2_K2.csv`).
- `L3 s05f30 #5`: giữ nguyên `yaw = 2.3156 rad`, `l = 5.56 m` qua suốt Vòng 1 (`r0 → r1_K2`) trước khi được chỉnh về `yaw = 2.0056 rad`, `l = 5.15 m` ở Vòng 2 (`r2_L3_K2.csv`).
Bài học rút ra là lượt `K1/K2` cần đặt quy tắc kiểm độc lập trên camera và trục cụm điểm cho các hộp `kept` từ `r0`, thay vì chỉ tập trung vào các hộp mới thêm hoặc đã có cờ script.
