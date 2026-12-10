# Báo cáo điểm yếu v0 · Nhóm N01
Nguồn: audit_log_r1.csv (18 dòng, 15 lỗi tác giả + 3 lỗi K1 gây thêm = 18 lỗi tìm thấy sau lượt 3; 6 lỗi K1 bỏ lọt)

## Bảng 1 · Mã lỗi × tác giả
| Tác giả | E1 | E2 | E3 | E4 | E5 | E6 | E7 | E8 | Tổng |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Thang | 1 | 2 | 1 | 0 | 0 | 0 | 0 | 1 | 5 |
| Duc | 0 | 2 | 1 | 1 | 0 | 1 | 0 | 0 | 5 |
| Hung | 1 | 1 | 0 | 0 | 0 | 2 | 1 | 0 | 5 |
| **Tổng (T)** | **2** | **5** | **2** | **1** | **0** | **3** | **1** | **1** | **15** |

## Bảng 2 · Lỗi bị bỏ lọt × người kiểm (K1 bỏ, K2 mới bắt)
| Người kiểm | E1 | E2 | E3 | E4 | E5 | E6 | E7 | E8 | Tổng bỏ lọt | Gây thêm (K1) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Thang (L3) | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 2 | 1 |
| Duc (L1) | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 2 | 1 |
| Hung (L2) | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 2 | 1 |
| **Tổng** | **0** | **2** | **0** | **1** | **0** | **1** | **1** | **1** | **6** | **3** |

## Mỗi người một điểm yếu, một hành động
| Thành viên | Điểm yếu (có số) | Hành động đo được ở vòng 2 | Chỉ số kiểm tra |
| --- | --- | --- | --- |
| `Thang` | E2 (2/3 lỗi T ở L1, 1.74 lỗi/100 hộp) | Kiểm tra `abs(bottom - ground_z) <= 0.30m` trên view bên và chạy `checks_starter.py` trước khi chốt T | Mục tiêu vòng 2 giảm ≥ 50% xuống ≤ 0.87 lỗi/100 hộp |
| `Duc` | E2/E3/E4 (3 lỗi T ở L2, 2.88 lỗi/100 hộp) | Đối chiếu `ground_z`, dải kích thước theo lớp (`Car`/`Truck`), và ngưỡng chiều dài/cao trước khi lưu | Mục tiêu vòng 2 giảm ≥ 60% xuống ≤ 1.15 lỗi/100 hộp |
| `Hung` | E6 (2/4 lỗi T ở L3, 1.74 lỗi/100 hộp) | Lọc mọi hộp `< 5` điểm LiDAR (`R_PTS`) và kiểm tra mật độ điểm thực tế trong BEV trước khi giữ lại | Mục tiêu vòng 2 giảm ≥ 50% xuống ≤ 0.87 lỗi/100 hộp |

## Lỗi lặp lại cả nhóm → đề xuất đổi quy tắc đã gửi
| Mã lỗi | Số lần | Quy tắc gây ra | Mã đề xuất đổi quy tắc |
| --- | ---: | --- | --- |
| E2 | 6 (5 T, 1 K1) | R-N01-02 / R-N01-DAY | ĐX-01 |
| E6 | 3 (3 T) | R-N01-04 / R-N01-PTS | ĐX-02 |
| E1 | 3 (2 T, 1 K1) | R-N01-01 | ĐX-03 |
| E3 | 3 (2 T, 1 K1) | R-N01-03 / R-N01-SIZE | ĐX-04 |

## Lưu ý
Báo cáo này là phản hồi nghề nghiệp, không dùng để xếp hạng.
