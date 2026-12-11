# Báo cáo cá nhân · P5 · Bùi Công Đạt

- **MSSV:** `2A202603068`
- **Mã vai:** `P5`
- **Nhóm:** Nhom67 · Lớp L2A
- **Phần việc:** Điều phối T4 (đổi vòng, gom tệp `_fixed.json`), rà tên tệp và hồ sơ nộp, đọc `lo6` (vòng 1), mở/sửa `lo5` (vòng 2), xác minh `lo4` (vòng 3), tổng hợp `present.pdf` và `group_report.md`.

## Phiếu theo dõi cá nhân

| Phần | Kết luận của tôi | Dấu hiệu tôi nhìn thấy | Cần xem thêm gì, làm gì tiếp |
| --- | --- | --- | --- |
| T1 · Frame đo mốc đối chiếu | `<điền sau khi nhận số liệu T1>` | | |
| Lô của tôi ở vòng 1 (`lo6`) | Nghi lỗi cả lô `L-Z` (đáy box cao hơn mặt đất) | `batch_report.json`: `median_base_minus_ground_car = +0.518 m` (`n=128`), `median_base_minus_ground_cyclist = +0.555 m` (`n=59`); `flags.csv`: 143 cảnh báo (`E2`: 91 Car, 40 Cyclist, 4 Pedestrian; `E6`: 8 Car) phủ cả 6 frame (nhiều nhất `s01f56` và `s03f57`, mỗi frame 29 cảnh báo). Ngoài ra `script_note.md` ghi Cyclist quay ngược Car `0.370` (`10/27` cặp). | Bàn giao P1 vòng 2: mở 2–3 box Car/Cyclist trên các frame khác nhau để xác nhận độ cao trước khi sửa `dz` (khoảng `−0.52 m` đến `−0.55 m`); đồng thời kiểm tra ≥ 2 ảnh camera cho các cặp Cyclist quay ngược Car. |
| Lô của tôi ở vòng 2 (`lo5`) | Không có lỗi cả lô (`L-NONE`), giữ nguyên | Mở 5 box ở `s01f18`: `p9` (`E6`, 0 điểm ở xa/bị che), `p10` (`E6`, 1 điểm), `p1` (`E2`, lệch mặt đất cục bộ), `p2` (`OK`), `p4` (`OK`, 970 điểm khớp thân xe). | Bàn giao P1 vòng 3 xác minh thêm; ghi lỗi lẻ vào phiếu nếu cần. |
| Lô của tôi ở vòng 3 (`lo4`) | Phép sửa `scale_l/w/h=1.176 --keep-base` đạt yêu cầu, giữ lại | Xác minh 2 box sau sửa ở `s02f06`: `p2` (`OK`, kích thước đạt Bảng 4.3), `p3` (`OK`, giữ nguyên đáy box tốt). Chỉ số toàn lô: `in4.3_car = 0.64`, `E3` giảm `49 → 2`. | Phối hợp QC (`qc.csv`) và chốt quyết định Release. |
| Một cảnh báo của script mà tôi cho là nhầm | `<điền sau T4>` | | |
| Một box tôi định giữ nguyên nhưng xem kỹ lại phải sửa | `<điền sau T4>` | | |

**Một điều tôi đổi hoặc vẫn còn phân vân sau khi tự đối chiếu:** `<điền sau T7>`

## Exit ticket

1. **Lỗi cả lô khác lỗi một box thế nào? Nêu một mã `L-*` và một số đo đủ để người khác xác minh kết luận của bạn.**
   - `<tự viết dựa trên bằng chứng thật sau T4/T6>`

2. **Sau một phép sửa, bằng chứng nào cho bạn giữ hay hoàn tác? Nêu một chỉ số trước và sau sửa, và cách xác minh trên box khác.**
   - `<tự viết dựa trên kết quả sửa lo5 hoặc xác minh lo4>`

3. **Nếu lô sau sửa chỉ còn 7 box đủ điều kiện QC, nhóm chọn quyết định gì và ghi ở đâu?**
   - `<tự viết theo quy định trong README.md / ngay-25/lab-25.md>`
