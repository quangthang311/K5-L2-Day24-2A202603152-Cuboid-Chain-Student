# Quyết định QC 5 · DAY 24

- **Lô và nhóm:** K5-L2-2A202603152 (Lô Day 24 · 2A202603152 · 3 thành viên: Thang, Duc, Hung)
- **Phạm vi lô:** 18 frame (`L1`, `L2`, `L3`, mỗi phần việc 6 frame; kiểm trong 50 m)
- **Bộ snapshot v1 đã khóa:** `r2_L1_K2.csv`, `r2_L2_K2.csv`, `r2_L3_K2.csv`

- **Guideline áp dụng:** `guideline_v1.md` (đã áp dụng Đơn đổi yêu cầu A + các CR đã duyệt)
- **Nhật ký đã đối chiếu:** `audit_log_r1.csv` (19 dòng), `audit_log_r2.csv` (5 dòng), khớp phạm vi & không trùng khóa

## 1. Kết quả lấy mẫu Cuboid (`qc5.csv`)

- **Seed lấy mẫu phân tầng:** `20261210` (theo `session.md`)
- **Tổng số cuboid duy nhất đã kiểm:** **60** / **300** cuboid trong phạm vi 50 m của snapshot K2 (ngưỡng tối thiểu ≥ 60)
- **Phân bổ theo phần việc:** `L1=20`, `L2=20`, `L3=20` (phần việc ít nhất: **20** ≥ 10)
- **Số cuboid trong 6 frame bẫy (`s01f40`, `s02f30`, `s03f50`, `s04f10`, `s04f35`, `s05f45`):** **7** trong mẫu (`s01f40`: 4; `s04f10`: 3; 4 frame còn lại: 0), theo danh sách hiện có trong file.
- **Độ phủ lớp & dải xa:** `Cyclist` **7/55 (12,7%)**, `Pedestrian` **3/9 (33,3%)**; dải **30–50 m: 16/100 (16,0%)**.
- **Số lỗi phát hiện trong mẫu:** Nặng = **0**, Chính = **0**, Nhẹ = **0**, Chờ phân xử (`ambiguous_pending=yes`) = **0**
- **Tỷ lệ lỗi chính trong mẫu:** **0/60 (0.00%)** — Khoảng tin cậy Wilson 95%: **0.0%–6.0%**.

## 2. Kết quả quét frame tìm E5 (`qc5-frames.csv`)

- **Danh sách frame quét (2 frame/phần việc ≥ 1):** `L1` (`s01f40`, `s02f30`), `L2` (`s03f50`, `s04f10`), `L3` (`s04f35`, `s05f45`)
- **Tiến độ quét:** **6/6** frame đã quét đủ (100% danh sách)
- **Phát hiện E5 đã xác minh:** **0/6** frame có E5 (E5 nặng ≤30 m = **0**, E5 chính 30–50 m = **0**, chờ phân xử = **0**)

## 3. Quyết định chính thức (`docs/qc5.html`)

- **Verdict:** **`Release`**
- **Lý do theo luật quyết định:** Đủ mẫu và độ phủ, không có lỗi nặng hoặc ca chờ, tỷ lệ lỗi chính trong mẫu ≤5%.
- **Diễn giải thống kê Wilson 95%:** Với 0/63 lỗi chính (0.00%), ước lượng tỷ lệ lỗi chính toàn lô nằm trong khoảng **0.0%–5.7%** (cận trên 5.7% chỉ mang tính định hướng với n=63; để siết chặt biên độ cần tăng cỡ mẫu hoặc áp dụng ISO 2859-1).

## 4. Xác nhận và chữ ký

- **Đã ký duyệt:** Thang — Đinh Quang Thang (`2A202603152`)