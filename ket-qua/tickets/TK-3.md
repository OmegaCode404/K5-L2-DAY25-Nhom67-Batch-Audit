# TK-3 · Toàn bộ box ở lo6 bị lơ lửng +0,53 m (L-Z)

- **Mã:** TK-3
- **Batch:** lo6
- **Mức:** nang (nặng)
- **Trạng thái:** mở
- **Kiểu:** L-Z
- **Hiện tượng:** Toàn bộ 192 box trong `lo6` có đáy box cao hơn mặt đất quanh box trung vị `+0,518 m` ở `Car` (`n=117`) và `+0,555 m` ở `Cyclist` (`n=56`), khiến `135/192` box (70,3%) dính cờ `E2`.
- **Bằng chứng:** `ket-qua/batch_report.json` (`lo6: L-Z`, `median_base_car = -1.23`, `median_base_cyclist = -0.89`), `ket-qua/audit_log.csv` (Vòng 2 bởi P1).
- **Ví dụ:** `s01f43:p3` (`Car`, `base=-1.43`, `gz=-1.82`), `s01f43:p5` (`Cyclist`, `base=-1.06`, `gz=-1.42`), `s01f43:p8` (`Cyclist`, `base=-0.69`, `gz=-1.92`).
- **Tác động:** Ảnh hưởng toàn bộ 192 box của `lo6` (128 Car, 59 Cyclist, 5 Pedestrian), sai lệch độ cao 3D nghiêm trọng.
- **Đề nghị:** Kiểm tra lại extrinsic Z của LiDAR/calib mặt đất cho tập `lo6`.
- **Đã làm:** Đã dịch toàn bộ 192 box với `--dz -0.53` ra `ket-qua/lo6_fixed.json`; sau sửa `base-gz_car = -0.012 m`, `base-gz_cyc = +0.025 m`, `E2` giảm từ 135 xuống 78.
