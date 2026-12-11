# TK-1 · Lô lo1 bị dịch tọa độ mặt bằng (L-XY) toàn lô

- **Mã:** TK-1
- **Batch:** lo1
- **Mức:** nang (nặng)
- **Trạng thái:** mở
- **Kiểu:** L-XY
- **Hiện tượng:** Toàn bộ box ở `lo1` bị lệch mặt bằng `(x, y)` so với cụm điểm LiDAR, khiến tâm điểm LiDAR quanh `Cyclist` (`n=69`) lệch trung vị `[-0.216, +0.362] m` và phát sinh 18 box dính cờ `E6` (< 5 điểm bên trong box).
- **Bằng chứng:** `ket-qua/batch_report.json` (`lo1: L-XY`), `ket-qua/audit_log.csv` (Vòng 2 bởi P2), tâm cụm điểm LiDAR của `Cyclist` và `Pedestrian` nằm lệch về phía `(-0.30, +0.40) m` so với tâm box pre-label.
- **Ví dụ:** `s01f29:p4` (`Car`, `n_pts=0` trước sửa), `s01f29:p5` (`Car`, `n_pts=0` trước sửa), `s01f29:p7` (`Cyclist`).
- **Tác động:** Ảnh hưởng toàn bộ 220 box trong `lo1` (142 Car, 69 Cyclist, 9 Pedestrian). Nếu Release nguyên bản sẽ làm IoU BEV sụt mạnh và tăng giả `E6/E7`.
- **Đề nghị:** Kiểm tra lại bước chuyển đổi hệ tọa độ / đồng bộ timestamp cảm biến khi xuất pre-label cho `lo1`.
- **Đã làm:** Đã dịch toàn bộ 220 box bằng `scripts/fix_lot.py` với `--dx -0.30 --dy 0.40` ra `ket-qua/lo1_fixed.json`; sau sửa `pts_off_cyc` còn `[-0.016, -0.005] m` và `E6` giảm từ 18 xuống 5.
