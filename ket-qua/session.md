# Phiên làm việc · Day 24

- **Mã nhóm**: `N01` (`K5-L2-DAY24-N01-CuboidChain`)
- **Lớp**: `K5-L2`
- **Ngày**: 2026-12-10
- **SEED**: `20261210`
- **SHA256 danh sách frame (`local/frames.txt`)**: `c4a9db0d22633cefa2385e257c28418aee9229d2e88c36264d0aeaa224c16889`
- **Cấu hình PointPillars chung**: `d14_152/best_config.json` (`score_thr=0.4`, `range_m=50.0`, `voxel_size=0.16`)

## Thành viên và vai phụ trách

| STT | Thành viên | Bí danh | Mã SV | Email | GitHub | Vai phụ trách cố định |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Đinh Quang Thắng | `Thang` | `2A202603152` | `26ai.thangdq4@vinuni.edu.vn` | `quangthang311` | Guideline owner |
| 2 | Thạch Trung Đức | `Duc` | `2A202603141` | `26ai.ductt3@vinuni.edu.vn` | `ThachDuc123` | Script lead & Điều phối |
| 3 | Nguyễn Văn Hùng | `Hung` | `2A202603097` | `26ai.hungnv9@vinuni.edu.vn` | `hunghocweb` | Audit lead & QA lead |

## Bảng phần việc · Vòng 1 (`schedule.csv`)

| Phần việc | Danh sách 6 frame | Tác giả (T) | K1 | K2 |
| --- | --- | --- | --- | --- |
| `L1` | `s01f05 s01f15 s01f25 s01f40 s02f07 s02f20` | `Thang` | `Duc` | `Hung` |
| `L2` | `s02f35 s02f50 s03f09 s03f22 s03f38 s03f52` | `Duc` | `Hung` | `Thang` |
| `L3` | `s04f10 s04f28 s04f45 s05f08 s05f25 s05f40` | `Hung` | `Thang` | `Duc` |

## Thay đổi vòng 2 (`schedule_r2.csv`)

- Áp dụng Đơn đổi yêu cầu **Đơn A** (từ phút 145): thu hẹp phạm vi kiểm tra còn bán kính ngang **≤ 30 m**, siết dung sai kích thước còn **±5%** cho `Car`, `Truck`, `Bus` và **±10%** cho `Pedestrian`, `Cyclist`.
- Giữ nguyên Tác giả và danh sách frame từng phần việc; đổi chỗ K1 và K2 (`schedule_r2.csv`):
  - `L1`: T=`Thang`, K1=`Hung`, K2=`Duc`
  - `L2`: T=`Duc`, K1=`Thang`, K2=`Hung`
  - `L3`: T=`Hung`, K1=`Duc`, K2=`Thang`
