# Guideline Gán Nhãn Cuboid 3D v0 · Nhóm N01

- **Phạm vi**: Mọi vật thể thuộc 5 lớp cố định trong bán kính ngang `≤ 50 m` tính từ tâm LiDAR.
- **Hệ tọa độ**: `x` sang trái, `y` ra sau, `z` hướng lên; `l, w, h` theo mét; `yaw` tính từ `+x` ngược chiều kim đồng hồ (rad).
- **5 lớp cố định**: `Car`, `Truck`, `Bus`, `Pedestrian`, `Cyclist`.

## Quy tắc gán nhãn (v0)

1. **`[R-N01-01]` Hướng đầu xe (`yaw`)**: Xác định đầu/đuôi xe bằng ảnh camera (đèn pha/đèn hậu, kính chắn gió) và hướng chuyển động. Sai lệch góc `≤ 30°` so với hướng thật; lệch `> 90°` là lỗi ngược đầu (mức `nang`). Xe đỗ vẫn phải gán đúng hướng đầu xe.
2. **`[R-N01-02]` Đáy hộp chạm mặt đường (`z`)**: Đáy hộp (`z - h/2`) phải chạm hàng điểm mặt đường xung quanh (ngưỡng `ground_z` ở bách phân vị 5% vùng lân cận `±4 m`), khoảng hở hoặc chìm `≤ 0,30 m`. Hạ/nâng cả hộp ở view Side, không kéo riêng cạnh đáy.
3. **`[R-N01-03]` Kích thước & ranh giới Car / Truck**: Kích thước `(l, w, h)` nằm trong khoảng Bảng 4.3 `±15%`. Xe bán tải / van có chiều dài `> 5,6 m` hoặc chiều cao `> 2,4 m` (hoặc thùng hàng rời rõ rệt trên camera) gán `Truck`; ngược lại gán `Car`. `Bus` yêu cầu `l ≥ 9,0 m` và `h ≥ 2,8 m`.
4. **`[R-N01-04]` Vật thưa điểm & hộp ma**: Chỉ giữ hộp khi có `≥ 5` điểm LiDAR bên trong hộp (trừ ca thấy rõ hoàn toàn trên camera trong bán kính `≤ 50 m`). Hộp `< 5` điểm nằm trên mặt đất, tường, cây hoặc vỉa hè phải xóa (mã `E6`). Vật thật đủ điểm trong `≤ 30 m` bị thiếu hộp là lỗi `E5` mức `nang`.
5. **`[R-N01-05]` Che khuất (`occluded`)**: Bật `occluded=1` khi vật bị che khuất `≥ 15–20%` diện tích thân xe trên camera hoặc cụm điểm bị cắt khuyết rõ rệt; ngược lại đặt `occluded=0`.

## Bảng mã lỗi chốt (E1–E8)

| Mã | Lỗi | Tiêu chí nhận ra | Mức mặc định |
| --- | --- | --- | --- |
| `E1` | Sai hướng | Lệch `> 90°` = ngược đầu (`nang`); lệch `30°–90°` = lệch hướng (`chinh`) | `nang` / `chinh` |
| `E2` | Sai đáy z | Đáy hộp lơ lửng hoặc chìm `> 0,30 m` so với mặt đường | `chinh` |
| `E3` | Sai kích thước | Dài, rộng hoặc cao lệch `> 15%` hoặc ngoài khoảng Bảng 4.3 | `chinh` |
| `E4` | Sai lớp | Nhầm `Car/Truck`, `Bus/Truck`, `Pedestrian/Cyclist` | `nang` / `chinh` |
| `E5` | Thiếu vật | Vật đủ điểm / rõ trên camera trong `50 m` thiếu hộp | `nang` (`≤ 30 m`) / `chinh` |
| `E6` | Hộp ma | Hộp không có vật thật (`< 5` điểm, trùng nền, tường, cây) | `chinh` |
| `E7` | Lệch tâm | Tâm hộp lệch `> 0,30 m` (hoặc BEV-IoU trong `[0,5; 0,7)`) | `chinh` |
| `E8` | Sai `occluded` | Bật/tắt `occluded` sai quy tắc `15–20%` | `nhe` |
