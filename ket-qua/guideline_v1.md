# Guideline Gán Nhãn Cuboid 3D v1 · Nhóm N01

- **Phạm vi**: Mọi vật thể thuộc 5 lớp cố định trong bán kính ngang `≤ 30 m` tính từ tâm LiDAR *(cập nhật theo Đơn A, ĐX-04)*.
- **Hệ tọa độ**: `x` sang trái, `y` ra sau, `z` hướng lên; `l, w, h` theo mét; `yaw` tính từ `+x` ngược chiều kim đồng hồ (rad).
- **5 lớp cố định**: `Car`, `Truck`, `Bus`, `Pedestrian`, `Cyclist`.

## Quy tắc gán nhãn (v1)

1. **`[R-N01-01]` Hướng đầu xe (`yaw`)**: Xác định đầu/đuôi xe bằng ảnh camera (đèn pha/đèn hậu, kính chắn gió) và hướng chuyển động. Sai lệch góc `≤ 30°` so với hướng thật; lệch `> 90°` là lỗi ngược đầu (mức `nang`). Xe đỗ vẫn phải gán đúng hướng đầu xe.
2. **`[R-N01-02]` Đáy hộp chạm mặt đường (`z`)** *(ĐX-01)*: Đáy hộp (`z - h/2`) phải chạm hàng điểm mặt đường xung quanh (ngưỡng `ground_z` ở bách phân vị 5% vùng lân cận `±4 m`), khoảng hở hoặc chìm `≤ 0,30 m`. **Bắt buộc rà soát ở view Side trước khi lưu và bàn giao**; hạ/nâng cả hộp ở view Side, không kéo riêng cạnh đáy.
3. **`[R-N01-03]` Kích thước & ranh giới Car / Truck** *(ĐX-03, ĐX-04)*:
   - Dung sai kích thước `(l, w, h)` so với khoảng Bảng 4.3: **`±5%` đối với `Car`, `Truck`, `Bus`** và **`±10%` đối với `Pedestrian`, `Cyclist`** (Đơn A).
   - Ranh giới `Car / Truck`: chỉ gán `Truck` khi `l > 5,6 m` hoặc `h > 2,4 m` (hoặc có thùng hàng rời rõ rệt trên camera); nếu `l ≤ 5,6 m` và `h ≤ 2,4 m` phải gán `Car`. `Bus` yêu cầu `l ≥ 9,0 m` và `h ≥ 2,8 m`.
4. **`[R-N01-04]` Vật thưa điểm & hộp ma** *(ĐX-02)*: Chỉ giữ hộp khi có `≥ 5` điểm LiDAR bên trong hộp (trừ ca thấy rõ hoàn toàn trên camera trong phạm vi `≤ 30 m`). **Bắt buộc chạy `checks.py` kiểm tra điều kiện `< 5` điểm LiDAR trước khi bàn giao** giữa T/K1/K2. Hộp `< 5` điểm nằm trên mặt đất, tường, cây hoặc vỉa hè phải xóa (mã `E6`). Vật thật đủ điểm trong `≤ 30 m` bị thiếu hộp là lỗi `E5` mức `nang`.
5. **`[R-N01-05]` Che khuất (`occluded`)**: Bật `occluded=1` khi vật bị che khuất `≥ 15–20%` diện tích thân xe trên camera hoặc cụm điểm bị cắt khuyết rõ rệt; ngược lại đặt `occluded=0`.

## Bảng mã lỗi chốt (E1–E8)

| Mã | Lỗi | Tiêu chí nhận ra | Mức mặc định |
| --- | --- | --- | --- |
| `E1` | Sai hướng | Lệch `> 90°` = ngược đầu (`nang`); lệch `30°–90°` = lệch hướng (`chinh`) | `nang` / `chinh` |
| `E2` | Sai đáy z | Đáy hộp lơ lửng hoặc chìm `> 0,30 m` so với mặt đường | `chinh` |
| `E3` | Sai kích thước | Dài, rộng hoặc cao vượt dung sai `±5%` (`Car`/`Truck`/`Bus`) hoặc `±10%` (`Pedestrian`/`Cyclist`) | `chinh` |
| `E4` | Sai lớp | Nhầm `Car/Truck` (`l > 5,6` hoặc `h > 2,4`), `Bus/Truck`, `Pedestrian/Cyclist` | `nang` / `chinh` |
| `E5` | Thiếu vật | Vật đủ điểm / rõ trên camera trong `≤ 30 m` thiếu hộp | `nang` (`≤ 30 m`) |
| `E6` | Hộp ma | Hộp không có vật thật (`< 5` điểm, trùng nền, tường, cây) | `chinh` |
| `E7` | Lệch tâm | Tâm hộp lệch `> 0,30 m` (hoặc BEV-IoU trong `[0,5; 0,7)`) | `chinh` |
| `E8` | Sai `occluded` | Bật/tắt `occluded` sai quy tắc `15–20%` | `nhe` |

## Changelog (v0 → v1)

| Đề xuất | Rule ID | Clip / Frame | Thay đổi từ v0 → v1 | Phê duyệt |
| --- | --- | --- | --- | --- |
| `ĐX-01` | `R-N01-02` | `s01f15 #p12` | Bắt buộc kiểm tra `ground_z` (`≤ 0,30 m`) ở view Side trước khi lưu | Coach (`da_duyet`) |
| `ĐX-02` | `R-N01-04` | `s05f08 #p25` | Bắt buộc chạy `checks.py` lọc hộp `< 5` điểm LiDAR trước bàn giao | Coach (`da_duyet`) |
| `ĐX-03` | `R-N01-03` | `s03f22 #p10` | Làm rõ ranh giới `Car / Truck` (`l > 5,6 m` hoặc `h > 2,4 m`) | Coach (`da_duyet`) |
| `ĐX-04` | `R-N01-03` | `s02f07 #p20` | Đơn A (phút 145): phạm vi `≤ 30 m`; dung sai `±5%` (`Car`/`Truck`/`Bus`), `±10%` (`Pedestrian`/`Cyclist`) | Coach (`da_duyet`) |
