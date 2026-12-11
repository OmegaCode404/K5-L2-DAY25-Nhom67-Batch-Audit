# Ghi chú script · Nhóm Nhom67

1. Quy tắc đo cả batch bắt được gì, với ngưỡng nào:
   - `batch_rule_base` (`L-Z`): đo trung vị `base(box) - ctx.ground_z(box)` theo từng class (yêu cầu `n >= 15` với lô thật, `>= 5` với lô nhỏ < 30 box), ngưỡng `|median_diff| > 0.30 m`. Bắt được **lo6 (`L-Z`)**: Car lệch `+0.518 m` (`n=117`), Cyclist lệch `+0.555 m` (`n=56`), E2 toàn lô 70%.
   - `batch_rule_size` (`L-SIZE`): đo trung vị `(l, w, h)` và tỉ lệ box nằm trong Bảng 4.3 theo từng class (`n >= 15`), ngưỡng `in_table_4_3 < 0.20`. Bắt được **lo4 (`L-SIZE`)**: Car có `0.00` (0/135) nằm trong Bảng 4.3, trung vị `3.54 × 1.486 × 1.274 m` (nhỏ hơn ~15% so với các lô bình thường ~`4.02 × 1.73 × 1.50 m`).
   - `batch_rule_points_offset` (`L-XY`): đo độ lệch trung vị giữa tâm điểm LiDAR trong box (`ctx.points_in`) và tâm box (`pts_offset_xy`, `pts_offset_vz`), ngưỡng `|dv| > 0.35 m` hoặc lệch mặt bằng `> 0.35 m` trên Cyclist/Pedestrian (`n >= 15`).
   - `batch_rule_cyclist_yaw` (`L-YAW`): tính tỉ lệ Cyclist quay ngược (`> 135°`) so với Car gần nhất trong 8 m (`ctx.neighbors`), ngưỡng `opp_rate > 0.50` khi có `>= 10` cặp. Các lô dao động `0.00` (`lo2`) đến `0.412` (`lo3`, 7/17 cặp) và `0.370` (`lo6`, 10/27 cặp).
   - `batch_rule_error_rates` (`L-OTHER`): tổng hợp tỉ lệ `E2, E3, E6` trên từng lô, ngưỡng `e6_rate > 0.30`. Các lô đều có `e6_rate <= 0.08`.

2. Cảnh báo nhầm đã thấy (batch nào, vì sao):
   - Bản starter `batch_rule_base` so `base` với `REF_BASE` cố định đã báo nhầm **`lo1`, `lo3`, `lo4`** là `L-Z` do không trừ `ctx.ground_z(box)` (mặt đường dốc/cao thấp khác nhau) và gộp cả class ít mẫu (`Pedestrian` `n=5..10`).
   - Khi thử ngưỡng `hypot(med_dx, med_dy) > 0.40 m` cho `Car` ở `batch_rule_points_offset`, script báo nhầm **`lo2` là `L-XY`** (`pts_offset_xy_car = [-0.554, -0.070]`), trong khi `Cyclist` (`[-0.09, 0.021]`) và `Pedestrian` (`[0.006, 0.014]`) gần như bằng 0. Nguyên nhân là LiDAR chỉ phản xạ ở mặt xe hướng về cảm biến chứ không phải lỗi dịch tọa độ cả lô.

3. Thứ script không bắt được và cách nhóm bù bằng cách mở box:
   - Script không phân biệt được **box ma (E6)** với vật ở xa/bị che ít điểm, **thiếu box (E5)**, **sai class (E4)**, **đánh dấu occluded sai (E8)** và **ngược đầu 180° (E1)** trên xe đứng riêng lẻ hoặc khi Cyclist đi làn ngược chiều thật (như `lo3` 7/17, `lo6` 10/27).
   - Cách bù: trong T4 mở box có mục tiêu trên CVAT kết hợp ảnh camera (đặc biệt kiểm tra >= 2 ảnh camera cho cặp Cyclist ngược Car ở `lo3, lo6` và kiểm tra ngẫu nhiên các lô `L-NONE` như `lo1, lo2, lo3, lo5` để không bỏ sót lỗi `L-YAW` hoặc `L-OTHER`).

