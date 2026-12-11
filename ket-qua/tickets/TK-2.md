# TK-2 · Class Car ở lo4 bị co kích thước ~15% (L-SIZE)

- **Mã:** TK-2
- **Batch:** lo4
- **Mức:** nang (nặng)
- **Trạng thái:** mở
- **Kiểu:** L-SIZE
- **Hiện tượng:** Toàn bộ 135 box `Car` của `lo4` có kích thước trung vị `3,54 × 1,49 × 1,27 m` với `0,00` (0/135) nằm trong Bảng 4.3, nhỏ hơn ~15% so với mức chuẩn các lô khác (`4,02 × 1,74 × 1,50 m`).
- **Bằng chứng:** `ket-qua/batch_report.json` (`lo4: L-SIZE`, `in_table_4_3_car = 0.0`, `E3 = 49`), `ket-qua/audit_log.csv` (Vòng 2 bởi P4). Trong khi đó `Cyclist` (`1,90 × 0,68 × 1,77 m`) và `Pedestrian` (`0,84 × 0,76 × 1,74 m`) vẫn bình thường.
- **Ví dụ:** `s02f06:p1` (`Car`, `3,09 × 1,36 × 1,29 m`), `s02f06:p12` (`Car`, `3,35 × 1,62 × 1,17 m`), `s02f06:p13` (`Car`, `3,03 × 1,42 × 1,20 m`).
- **Tác động:** Toàn bộ 135 box `Car` ở `lo4` bị sai kích thước (`49/135` vượt cả ngưỡng nới ±15% của `E3`), không thể dùng trực tiếp để huấn luyện hoặc nghiệm thu.
- **Đề nghị:** Rà lại cấu hình anchor/scale đầu ra riêng cho class `Car` trong pipeline hậu xử lý pre-label.
- **Đã làm:** Đã nhân hệ số `--class Car --scale-l 1.176 --scale-w 1.176 --scale-h 1.176 --keep-base` vào `ket-qua/lo4_fixed.json`; sau sửa trung vị `Car` đạt `4,16 × 1,75 × 1,50 m`, `in4.3 = 0,64`, `E3` giảm từ 49 xuống 2.
