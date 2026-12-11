# Báo cáo cá nhân · P5 · Bùi Công Đạt

- **MSSV:** `03068` (mã đầy đủ: `2A202603068`)
- **Mã vai:** `P5`
- **Nhóm:** Nhom67 · Lớp L2A
- **Phần việc:** Điều phối T4 (đổi vòng, gom tệp `_fixed.json`), rà tên tệp và hồ sơ nộp, đọc `lo6` (vòng 1), mở/sửa `lo5` (vòng 2), xác minh `lo4` (vòng 3), tổng hợp `present.pdf` và `group_report.md`.

## Phiếu theo dõi cá nhân

| Phần | Kết luận của tôi | Dấu hiệu tôi nhìn thấy | Cần xem thêm gì, làm gì tiếp |
| --- | --- | --- | --- |
| T1 · Frame đo mốc đối chiếu | Pre-label vẫn tiết kiệm công nhưng phải lọc mạnh box thừa và kiểm tra `E1`. | Lát Day 24 `L2` (`s01f06`–`s01f11`, [prelabel_report.md](../../ket-qua/prelabel_report.md)): `pre_L2.csv` (201) → `r2_L2_K2.csv` (85) giữ `48`, sửa `23`, xóa `130`, thêm `14`, công sửa `64.5` (tiết kiệm `20.5` công ≈ `24.1%` so với vẽ mới `85.0`). Box `s01f09:p1` có `pp_score=0.9606` vẫn ngược đầu `179°`. | Dùng ngưỡng lọc `score` hợp lý và luôn mở kiểm tra hướng đầu `E1` kể cả với box `pp_score` cao. |
| Lô của tôi ở vòng 1 (`lo6`) | Nghi lỗi cả lô `L-Z` (đáy box cao hơn mặt đất) | `batch_report.json`: `median_base_minus_ground_car = +0.518 m` (`n=128`), `median_base_minus_ground_cyclist = +0.555 m` (`n=59`); `flags.csv`: 143 cảnh báo (`E2`: 91 Car, 40 Cyclist, 4 Pedestrian; `E6`: 8 Car) phủ cả 6 frame (nhiều nhất `s01f56` và `s03f57`, mỗi frame 29 cảnh báo). Ngoài ra `script_note.md` ghi Cyclist quay ngược Car `0.370` (`10/27` cặp). | Bàn giao P1 vòng 2: mở 2–3 box Car/Cyclist trên các frame khác nhau để xác nhận độ cao trước khi sửa `dz` (khoảng `−0.52 m` đến `−0.55 m`); đồng thời kiểm tra ≥ 2 ảnh camera cho các cặp Cyclist quay ngược Car. |
| Lô của tôi ở vòng 2 (`lo5`) | Không có lỗi cả lô (`L-NONE`), giữ nguyên | Mở 5 box ở `s01f18`: `p9` (`E6`, 0 điểm ở xa/bị che), `p10` (`E6`, 1 điểm), `p1` (`E2`, lệch mặt đất cục bộ), `p2` (`OK`), `p4` (`OK`, 970 điểm khớp thân xe). | Bàn giao P1 vòng 3 xác minh thêm; ghi lỗi lẻ vào phiếu nếu cần. |
| Lô của tôi ở vòng 3 (`lo4`) | Phép sửa `scale_l/w/h=1.176 --keep-base` đạt yêu cầu, giữ lại | Xác minh 2 box sau sửa ở `s02f06`: `p2` (`OK`, kích thước đạt Bảng 4.3), `p3` (`OK`, giữ nguyên đáy box tốt). Chỉ số toàn lô: `in4.3_car = 0.64`, `E3` giảm `49 → 2`. | Phối hợp QC (`qc.csv`) và chốt quyết định Release. |
| Một cảnh báo của script mà tôi cho là nhầm | Cảnh báo `L-Z` của starter trên `lo1`, `lo3`, `lo4` và cờ `E6` lẻ ở `lo5` không phải lỗi `L-Z` hay lỗi cả lô. | Theo [script_note.md](../../ket-qua/script_note.md), bản starter so `base` với `REF_BASE` cố định mà không trừ `ctx.ground_z(box)` nên báo nhầm `lo1`, `lo3`, `lo4`. Ở `lo5`, `s01f18:p9` (0 điểm) và `p10` (1 điểm) bị gắn `E6` do ở xa/bị che, không đại diện cho lỗi cả lô. | Chỉ kết luận lỗi cả lô khi số đo đã trừ `ground_z`, đủ cỡ mẫu theo class và được xác minh trên nhiều box khi mở CVAT. |
| Một box tôi định giữ nguyên nhưng xem kỹ lại phải sửa | Cá nhân P5 không trực tiếp sửa box nào ở `lo5`/`lo4`, nhưng nhóm đã phải sửa toàn lô `lo4` sau khi đo kỹ `s02f06`. | Ở `lo4`, nếu nhìn riêng từng xe có thể nghĩ kích thước bình thường, nhưng đo `s02f06:p1` (`3.09×1.36×1.29 m`), `p12` (`3.35×1.62×1.17 m`) và `p13` (`3.03×1.42×1.20 m`) cho thấy cả 135 Car co ~15% (`in4.3=0.00`). | Khi xác minh `lo4` sau `scale_l/w/h=1.176 --keep-base` trên `s02f06:p2` và `p3`, kiểm tra thêm rằng đáy box vẫn giữ nguyên tốt và `in4.3` đạt `0.64`. |

**Một điều tôi đổi hoặc vẫn còn phân vân sau khi tự đối chiếu:** Không có buổi phản biện trực tiếp trước Coach (nhóm đã rời lớp). Qua tự đối chiếu số liệu, tôi giữ nguyên kết luận Release cho 6 lô nhưng còn lưu ý hai điểm chưa đủ chắc chắn: `lo5` có cỡ mẫu `Pedestrian` nhỏ (`n=10`) nên khó kết luận hoàn toàn không có lỗi lớp này, và `lo1` vẫn còn `E6=5` sau khi dịch XY.

## Exit ticket

1. **Lỗi cả lô khác lỗi một box thế nào? Nêu một mã `L-*` và một số đo đủ để người khác xác minh kết luận của bạn.**
   - Lỗi một box chỉ xảy ra đơn lẻ trên một đối tượng (ví dụ `lo5` `s01f18:p9` bị `E6` 0 điểm do ở xa/bị che). Lỗi cả lô là cùng một sai lệch lặp lại trên nhiều box của cùng class và vượt ngưỡng theo lô.
   - Ví dụ `lo6` mang lỗi `L-Z`: trung vị `base - ground_z` của Car là `+0.518 m` (`n=117`), của Cyclist là `+0.555 m` (`n=56`), đều vượt ngưỡng `0.35 m` (`E2=135/192`), đủ để người khác chạy lại `batch_checks.py` xác minh.

2. **Sau một phép sửa, bằng chứng nào cho bạn giữ hay hoàn tác? Nêu một chỉ số trước và sau sửa, và cách xác minh trên box khác.**
   - Chỉ giữ phép sửa khi chỉ số toàn lô sau sửa giảm về vùng đạt chuẩn và các box xác minh độc lập (khác box đã mở lúc chẩn đoán) cũng khớp. Nếu chỉ số xấu hơn hoặc box xác minh bị hỏng thêm thì phải hoàn tác.
   - Ví dụ `lo4` (`scale_l/w/h=1.176 --keep-base`, 135 Car): trước sửa `lwh=(3.54, 1.49, 1.27) m`, `in4.3=0.00`, `E3=49`; sau sửa `lwh=(4.16, 1.75, 1.50) m`, `in4.3=0.64`, `E3=2`. P5 xác minh lại trên 2 box khác ở vòng 3 (`s02f06:p2`, `s02f06:p3`): đều `OK`, kích thước đạt Bảng 4.3 và đáy box giữ nguyên tốt.

3. **Nếu lô sau sửa chỉ còn 7 box đủ điều kiện QC, nhóm chọn quyết định gì và ghi ở đâu?**
   - Chọn **Hold**, vì chưa đạt tối thiểu 8 box đủ điều kiện QC mỗi lô.
   - Ghi nguyên nhân thiếu mẫu vào trường `qc_shortfall` trong `ket-qua/diagnosis.json` (và giải thích tình trạng QC trong `ket-qua/decision.md`).
