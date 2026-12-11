# Báo cáo cá nhân · P2 · Phạm Công Bằng

- **MSSV:** `03134` (mã đầy đủ: `2A202603134`)
- **Mã vai:** `P2`
- **Nhóm:** Nhom67 · Lớp L2A
- **Phần việc:** Viết/tinh chỉnh `src/batch_checks.py`, xuất `batch_report.json`, `flags.csv`, `script_note.md`, `batch_report_sau_sua.json`; đọc `lo3` (vòng 1), mở/sửa `lo1, lo2` (vòng 2), xác minh `lo6` (vòng 3).

## Phiếu theo dõi cá nhân

| Phần | Kết luận của tôi | Dấu hiệu tôi nhìn thấy | Cần xem thêm gì, làm gì tiếp |
| --- | --- | --- | --- |
| T1 · Frame đo mốc đối chiếu | Pre-label giúp tiết kiệm công nhưng cần lọc box `score` thấp và kiểm tra `E1`. | Lát Day 24 `L2` (`s01f06`–`s01f11`, [prelabel_report.md](../../ket-qua/prelabel_report.md)): `pre_L2.csv` (201) → `r2_L2_K2.csv` (85) giữ `48`, sửa `23`, xóa `130`, thêm `14`, công sửa `64.5` (tiết kiệm `20.5` công ≈ `24.1%` so với vẽ mới `85.0`). Box `s01f09:p1` (`pp_score=0.9606`) vẫn ngược đầu `179°`. | Không tin tuyệt đối theo `pp_score`; luôn kết hợp kiểm tra hướng đầu `E1` và lọc nhiễu ở cự ly xa. |
| Lô của tôi ở vòng 1 (`lo3`) | Chưa kết luận lỗi cả lô (`L-NONE`), cần kiểm tra camera các cặp `Cyclist` ngược hướng `Car`. | `batch_report.json`: `lo3` không vượt ngưỡng (`base-gz_car = +0.049 m`, `in4.3_car = 0.61`); riêng `batch_rule_cyclist_yaw` ghi `opp_rate = 0.412` (`7/17` cặp lệch `> 135°`, dưới ngưỡng `0.50`). | Bàn giao P3 vòng 2 mở kiểm tra các cặp `Cyclist` ngược `Car` (`s01f33:p6`, `s03f14:p17`) trên camera để xác nhận có phải đi làn ngược chiều thật. |
| Lô của tôi ở vòng 2 (`lo1`, `lo2`) | `lo1` mắc lỗi cả lô `L-XY` (đã sửa); `lo2` không có lỗi cả lô (`L-NONE`), chỉ có lỗi lẻ `Cyclist E3`. | Ở `lo1`: `batch_rule_points_offset` (mở rộng `0.5 m`) bắt được `Cyclist` (`n=69`) lệch `[-0.216, +0.362] m`, `s01f29:p4` và `p5` có `0` điểm trong box (`E6=18`). Ở `lo2`: `Car`/`Truck` đạt chuẩn (`base-gz_car=+0.079 m`), nhưng `8/30` `Cyclist` bị `E3` (`s01f05:p3`, `p5`, `s01f44:p6` cao `0.92–1.17 m`). | Sửa toàn lô `lo1` với `--dx -0.30 --dy 0.40` ra `lo1_fixed.json` (`pts_off_cyc` về `[-0.016, -0.005] m`, `E6` giảm `18 → 5`); giữ nguyên `lo2` và lập phiếu `TK-4`. |
| Lô của tôi ở vòng 3 (`lo6`) | Phép sửa `dz=-0.53` đạt yêu cầu, giữ lại. | Xác minh 2 box khác ở `s01f43`: `p2` (`Car`, `OK`) và `p4` (`Cyclist`, `OK`), đáy box đã chạm mặt đất. Toàn lô: `base-gz_car` từ `+0.518 m` về `-0.012 m`, `base-gz_cyc` từ `+0.555 m` về `+0.025 m`, `E2` giảm `135 → 78`. | Chạy `batch_checks.py --fixed ket-qua` xuất `batch_report_sau_sua.json` xác nhận 0 cảnh báo lô. |
| Một cảnh báo của script mà tôi cho là nhầm | Dùng `hypot(dx, dy) > 0.40 m` cho `Car` ở `batch_rule_points_offset` báo nhầm `lo2` là `L-XY`; ngưỡng `L-Z` `0.30 m` báo nhầm `lo1` sau khi dịch XY. | Trên `lo2`, `Car` có `pts_offset_xy = [-0.554, -0.070] m` vì LiDAR chỉ phản xạ mặt xe hướng về cảm biến, trong khi `Cyclist` (`[-0.09, 0.021]`) và `Pedestrian` (`[0.006, 0.014]`) gần 0. Trên `lo1` sau sửa XY, `Cyclist` có `base-gz = 0.314 m` (nhưng `Car` chỉ `0.092 m`). | Chỉ xét `hypot(dx, dy) > 0.35 m` trên `Cyclist`/`Pedestrian` (`n >= 15`) và `|dv| > 0.35 m` với `Car`; đặt ngưỡng `L-Z` là `0.35 m` để tách bạch khỏi `lo6` (`> 0.50 m`). |
| Một box tôi định giữ nguyên nhưng xem kỹ lại phải sửa | `lo1` ban đầu tưởng `L-NONE` khi chạy `points_in(box)` không mở rộng, nhưng kiểm tra kỹ phải sửa toàn lô `L-XY`. | Do `points_in(box)` cắt điểm tại biên box đang lệch nên `pts_off_cyc` chỉ đo được `[-0.212, +0.239] m` (`0.319 m < 0.35 m`). Khi mở rộng vùng tìm điểm `0.5 m`, độ lệch thực lộ rõ là `[-0.216, +0.362] m` (`0.422 m`) và `s01f29:p4, p5` rỗng điểm hoàn toàn. | Sửa toàn lô `lo1` (`dx=-0.30, dy=+0.40`) giúp `pts_car` tăng `+40.6%`, `pts_cyc` tăng `+71.4%` và `E6` giảm `18 → 5`. |

**Một điều tôi đổi hoặc vẫn còn phân vân sau khi tự đối chiếu:** Sau khi sửa `lo1` (`dx=-0.30, dy=+0.40`), toàn bộ chỉ số `L-XY` về gần 0 và `E6` giảm mạnh (`18 → 5`), nên giữ quyết định `Release`. Tuy nhiên vẫn lưu ý `lo1` còn `5` box `E6` ở xa và `lo2` có `26.7%` `Cyclist` dính `E3` (cần đội model cải thiện ở bản sau).

## Exit ticket

1. **Lỗi cả lô khác lỗi một box thế nào? Nêu một mã `L-*` và một số đo đủ để người khác xác minh kết luận của bạn.**
   - Lỗi một box xảy ra đơn lẻ trên từng đối tượng (ví dụ `lo2` `s01f05:p3` là lỗi `E3` đơn lẻ trên `Cyclist`), không lặp theo hệ thống trên cả tập. Lỗi cả lô là sai lệch cùng kiểu lặp lại trên phần lớn box của một hoặc nhiều class, làm trung vị cả lô lệch rõ rệt so với chuẩn và các lô khác.
   - Ví dụ `lo1` mang lỗi `L-XY`: trung vị độ lệch tâm điểm LiDAR quanh `Cyclist` (`n=69`, mở rộng `0.5 m`) là `[-0.216, +0.362] m` (`0.422 m > 0.35 m`), trong khi các lô sạch như `lo3`, `lo5` chỉ lệch `< 0.07 m`. Người khác chạy lại `src/batch_checks.py` sẽ ra đúng chỉ số này.

2. **Sau một phép sửa, bằng chứng nào cho bạn giữ hay hoàn tác? Nêu một chỉ số trước và sau sửa, và cách xác minh trên box khác.**
   - Giữ phép sửa khi chỉ số lỗi cả lô sau sửa về ngưỡng bình thường trong `batch_report_sau_sua.json`, không làm phát sinh lỗi thứ cấp sang trục/lớp khác, và các box xác minh độc lập ở vòng 3 đều khớp. Nếu chỉ số xấu đi thì hoàn tác.
   - Ví dụ `lo1` (`--dx -0.30 --dy 0.40`, 220 box): trước sửa `pts_off_cyc = [-0.216, +0.362] m`, `E6 = 18`; sau sửa `pts_off_cyc = [-0.016, -0.005] m`, `E6 = 5`. Vòng 3 đã xác minh độc lập trên 2 box khác (`s01f29:p1`, `s01f59:p3`), tâm điểm LiDAR khớp tâm box.

3. **Nếu lô sau sửa chỉ còn 7 box đủ điều kiện QC, nhóm chọn quyết định gì và ghi ở đâu?**
   - Chọn **Hold**, vì chưa đạt tối thiểu 8 box đủ điều kiện QC cho mỗi lô.
   - Ghi nguyên nhân thiếu mẫu vào trường `qc_shortfall` trong `ket-qua/diagnosis.json` (và giải thích rõ trong `ket-qua/decision.md`).
