# Báo cáo cá nhân · Chu Việt Hùng · P3

- **MSSV:** `03203` (mã đầy đủ: `2A202603203`)
- **Mã vai:** `P3`
- **Nhóm:** Nhom67 · Lớp L2A
- **Phần việc:** đọc kết quả kiểm định và ghi nhận dấu hiệu lỗi theo lô; mở box xác minh `lo3`; xác minh kết quả sau sửa ở `lo1`, `lo2`.
- **Phân công T4:** vòng 1 đọc báo cáo script cho `lo4`; vòng 2 mở box `lo3`; vòng 3 xác minh sau sửa `lo1`, `lo2`.

## Nhật ký cá nhân

| Phần | Kết luận của tôi | Dấu hiệu tôi nhìn thấy | Cần xem thêm gì, làm gì tiếp |
|---|---|---|---|
| T1 · Frame đo mốc đối chiếu | Chưa đủ dữ liệu để kết luận T1. | Repo hiện có không kèm số liệu frame Day 24 hoặc báo cáo `prelabel.py cost` để so sánh thời gian sửa. | Bổ sung frame, CSV và ba kết quả đo công sửa; không suy ra T1 từ các lô Day 25. |
| Lô của tôi ở vòng 1 · `lo4` | Có dấu hiệu lỗi kích thước cả lô `L-SIZE` ở Car. | `batch_report.json`: trung vị Car `3.54 × 1.486 × 1.274 m`, tỷ lệ nằm trong Bảng 4.3 là `0.00` (`n=135`); Cyclist `0.967`, Pedestrian `0.60` nhưng Pedestrian chỉ `n=5`. | Mở box Car ở các frame khác nhau trước khi sửa; không suy rộng kết luận sang Cyclist/Pedestrian. Đối chiếu sau sửa và QC trước khi Release. |
| Lô của tôi ở vòng 2 · `lo3` | `L-NONE`; không có bằng chứng lỗi cả lô. Các Cyclist ngược hướng so với Car là đi làn ngược chiều thật. | `script_note.md`: `opp_rate=0.412` (`7/17` cặp), dưới ngưỡng lỗi cả lô `0.50`; `batch_report.json` không gắn cờ `lo3`. `audit_log.csv`: `s01f33:p6` và `s03f14:p17` được xác nhận đi ngược chiều thật; `s01f33:p3` có `E2` nhẹ cục bộ. | Giữ `lo3` nguyên lô; giữ riêng lỗi nhẹ của `s01f33:p3` để sửa/ghi nhận ở cấp box nếu quy trình cho phép. Không kết luận L-YAW chỉ từ hướng tương đối với Car. |
| Lô của tôi ở vòng 3 · `lo1`, `lo2` | Xác minh `lo1` sau sửa đã hết lệch XY; `lo2` không có lỗi cả lô. | `audit_log.csv`: `lo1` — `s01f29:p1` và `s01f59:p3` đạt `OK` sau dịch `dx=-0.30, dy=+0.40`; `lo2` — `s01f05:p6` Car `OK`, `s01f44:p8` Cyclist chỉ lệch cao cục bộ (`E2` nhẹ). `fix_log.csv`: độ lệch Cyclist ở `lo1` giảm `[-0.216, +0.362] m` xuống `[-0.016, -0.005] m`, `E6` giảm `18 → 5`. | Giữ phép sửa `lo1`; tiếp tục lấy QC để xác nhận. Với `lo2`, giữ `L-NONE`, ghi lỗi kích thước Cyclist lẻ vào phiếu thay vì sửa cả lô. |
| Một cảnh báo của script mà tôi cho là nhầm | Cảnh báo `L-Z` của bản starter đối với `lo3` là dương tính giả. | `script_note.md` giải thích starter so đáy box với `REF_BASE` cố định, không trừ `ctx.ground_z`; ở `lo3`, độ lệch đáy Car so với mặt đất chỉ `+0.049 m` và kết luận cuối là `L-NONE`. | Dùng độ lệch theo mặt đất quanh box và xác nhận mẫu thực tế; không dùng riêng mốc Z cố định để kết luận lỗi cả lô. |
| Một box tôi định giữ nguyên nhưng xem kỹ lại phải sửa | `lo3`, box `s01f33:p3` cần được xử lý như lỗi nhẹ ở cấp box. | `audit_log.csv` ghi `E2` nhẹ: đáy box cao hơn mặt đất cục bộ; các box khác trong mẫu không tạo bằng chứng lỗi Z lặp cả lô. | Ghi nhận/sửa riêng box này theo quy trình; không dịch Z cho toàn bộ `lo3`. |

**Một điều tôi đổi hoặc còn phân vân sau khi tự đối chiếu:** Dấu hiệu Cyclist quay ngược so với Car không tự chứng minh lỗi hướng. Sau khi xem box và ngữ cảnh làn đường ở `lo3`, tôi giữ `L-NONE`; phần cần xử lý riêng là box `s01f33:p3` lệch mặt đất cục bộ.

## Exit ticket

1. **Lỗi cả lô khác lỗi một box thế nào?** Lỗi một box chỉ tác động một annotation; lỗi cả lô lặp lại cùng kiểu trên nhiều box cùng class và có số đo theo lô vượt ngưỡng. Ví dụ `lo6` có `L-Z`: trung vị đáy box cao hơn mặt đất `+0.518 m` ở Car và `+0.555 m` ở Cyclist, được xác nhận trên nhiều box; còn `lo3` chỉ có một box `s01f33:p3` bị `E2` nhẹ cục bộ.

2. **Sau một phép sửa, bằng chứng nào cho bạn giữ hay hoàn tác?** Với `lo1`, độ lệch Cyclist trước sửa là `[-0.216, +0.362] m`, sau `dx=-0.30, dy=+0.40` còn `[-0.016, -0.005] m`; `E6` giảm `18 → 5`. Tôi giữ sửa vì các box xác minh khác `s01f29:p1` và `s01f59:p3` đều đạt `OK`. Nếu các box kiểm tra khác xấu đi hoặc chỉ số toàn lô tăng, cần hoàn tác và kiểm tra lại.

3. **Nếu sau sửa chỉ còn 7 box đủ điều kiện QC thì làm gì?** Chọn **Hold**, vì chưa đạt tối thiểu 8 box đủ điều kiện. Ghi thiếu mẫu vào trường `qc_shortfall` trong `ket-qua/diagnosis.json` và nêu tình trạng đó trong `ket-qua/decision.md`.
