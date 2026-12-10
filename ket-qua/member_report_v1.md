# Báo cáo điểm yếu v1 · Nhóm N01

## Phạm vi và giới hạn

Nguồn: `ket-qua/audit_log_r1.csv` (19 dòng) và `ket-qua/audit_log_r2.csv` (4 dòng: 3 lỗi chính hình học `E1/E3/E6`). Quy mô giữ cố định 30 hộp/phần việc (`L1`, `L2`, `L3`) qua cả hai vòng.

## 1. Hoán đổi K1/K2 ở Vòng 2 (`schedule_r2.csv`)

Theo `schedule_r2.csv`, tác giả của từng phần việc và danh sách 6 frame được giữ nguyên; chỉ hoán đổi vai người kiểm so với vòng 1:

| Phần việc | T | K1 vòng 1 | K2 vòng 1 | K1 vòng 2 | K2 vòng 2 | Nội dung hoán đổi |
| --- | --- | --- | --- | --- | --- | --- |
| `L1` | Thang | Duc | Hung | Hung | Duc | Duc ↔ Hung |
| `L2` | Duc | Hung | Thang | Thang | Hung | Hung ↔ Thang |
| `L3` | Hung | Thang | Duc | Duc | Thang | Thang ↔ Duc |

Trong vòng 2, snapshot và nhật ký ghi theo lượt:
- `L1`: `T=Thang`, `K1=Hung` (lượt 2), `K2=Duc` (lượt 3).
- `L2`: `T=Duc`, `K1=Thang` (lượt 2), `K2=Hung` (lượt 3).
- `L3`: `T=Hung`, `K1=Duc` (lượt 2), `K2=Thang` (lượt 3).

## 2. Bảng kết quả Vòng 2 (`audit_log_r2.csv`)

### Bảng 1 · Mã lỗi × tác giả (Vòng 2)

| Tác giả (`nguon_loi=T`) | E1 | E2 | E3 | E4 | E5 | E6 | E7 | E8 | Tổng |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `Thang` (`L1`) | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | **1** |
| `Duc` (`L2`) | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | **1** |
| `Hung` (`L3`) | 1 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | **2** |
| **Tổng cộng (`audit_log_r2.csv`)** | **1** | **0** | **2** | **0** | **0** | **1** | **0** | **0** | **4** |

## Bảng 2 · Lỗi bị bỏ lọt × người kiểm Vòng 2 (K1 bỏ, K2 mới bắt)

| Người kiểm `K1` Vòng 2 | Bỏ lọt hình học (`E1–E7`) | Bỏ lọt `E8` (`nhe`) | Tổng bỏ lọt | Gây thêm (`K1`) |
| --- | ---: | ---: | ---: | ---: |
| `Hung` (`K1` phần `L1`) | 0 | 0 | **0** | **0** |
| `Thang` (`K1` phần `L2`) | 0 | 0 | **0** | **0** |
| `Duc` (`K1` phần `L3`) | 0 | 0 | **0** | **0** |
| **Tổng** | **0** | **0** | **0** | **0** |

*Căn cứ:* `audit_log_r2.csv` có 4 dòng, gồm 3 dòng lượt 2 (`luot=2`) ghi lỗi của tác giả sau tác giả chuyền cho K1 và 1 dòng lượt 3 (`luot=3`) ghi `E6` trên `s05f40/p12`.:
- Dòng `E6` có `nguoi_kiem=Thang`, trong khi `schedule_r2.csv` ghi `L3: K1=Duc`, `K2=Thang`. Vai trong dòng này là vai của K2, nên không tính vào bảng “K1 bỏ lọt”.
- Ba dòng lượt 2 là E3 ở `L1`, E3 ở `L2` và E1 ở `L3`; chúng mô tả lỗi tác giả được K1 bắt, không chứng minh K1 bỏ lọt để K2 bắt.

## 3. So sánh Vòng 1 → Vòng 2 và Điểm cải thiện (Rubric: 7 điểm)

Rubric tính theo cùng định nghĩa, đơn vị và cơ sở so sánh:
`Tỷ lệ đạt = giới hạn [0,1] của (số vòng 2 − số vòng 1) / (mục tiêu − số vòng 1)`.

| Thành viên | Nhóm lỗi mục tiêu | Số vòng 1 | Mục tiêu từ `member_report_v0.md` | Số vòng 2 hiện có | Số liệu replay có thể đối chiếu |
| --- | --- | ---: | --- | ---: | --- |
| `Thang` | `E2` | **2** | Giảm ≥50%; tối đa `0,87 lỗi/100 hộp` | **0** | 1 ca `E3`, không phải ca `E2` mục tiêu |
| `Duc` | `E2`, `E3`, `E4` | **4** lỗi tác giả tổng hợp | Giảm ≥60%; tối đa `1,15 lỗi/100 hộp` | **1** (`E3`) | Replay `E3`; chưa có phép đo review người |
| `Hung` | `E6` | **2** | Giảm ≥50%; tối đa `0,87 lỗi/100 hộp` | **1** (`E6`) | 1 ca `E6`; thêm 1 ca `E1` ngoài chỉ số mục tiêu |

## 4. Ba kết luận có số liệu

1. **Dữ liệu audit hiện có giảm từ 18 dòng ở vòng 1 xuống 4 dòng ở vòng 2:** Theo `audit_log_r1.csv` và `audit_log_r2.csv`, tổng dòng audit giảm **14 dòng** (77,8%). Đây là kết quả của replay/scripted audit.
2. **Luật kích thước khớp cả hai ca `E3` trong vòng 2:** `script_eval_r2.json` ghi `R_SIZE` sinh 2 cờ và khớp đúng 2/2 audit `E3` (recall **100%**, precision tối thiểu **100%**). Hai ca thuộc `L1/s01f05/p4` và `L2/s03f52/p8`.
3. **Luật hướng đầu và lệch tâm chưa thay thế được phán đoán người:** `R_YAW_PCA` sinh 52 cờ nhưng không khớp ca `E1`; `R_CENTER_OFFSET` sinh 396 cờ nhưng không có ca audit tương ứng trong vòng 2; 1 ca `E6` cũng không được script sinh cờ. Tổng vòng 2 khớp 2/4 audit (recall **50%**, 450 cờ, precision tối thiểu **0,4%**).