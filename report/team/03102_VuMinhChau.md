# Báo cáo cá nhân · Vũ Minh Châu · P1

- **MSSV:** `03102` (mã đầy đủ: `2A202603102`)
- **Phần việc:** lập kế hoạch kiểm định; thống nhất mã lỗi, điều kiện kết luận và nguyên nhân gốc; phối hợp chốt `diagnosis.json`.
- **Phân công T4:** vòng 1 đọc báo cáo script cho `lo1`, `lo2`; vòng 2 mở box và sửa `lo6`; vòng 3 xác minh sau sửa `lo5`.

## Nhật ký cá nhân

| Phần | Kết luận của tôi | Dấu hiệu tôi nhìn thấy | Cần xem thêm gì, làm gì tiếp |
|---|---|---|---|
| T1 · Frame đo mốc đối chiếu | Chưa đủ dữ liệu để kết luận T1. | Gói bài hiện có chưa có `ket-qua/prelabel_report.md` hoặc số liệu `prelabel.py cost` của frame Day 24. | Bổ sung frame, CSV và ba kết quả đo công sửa; không suy ra kết quả T1 từ các lô Day 25. |
| Lô của tôi ở vòng 1 · lo1, lo2 | `lo1` có cảnh báo `L-XY`; `lo2` không có cảnh báo lỗi cả lô. | `lo1`: Cyclist lệch tâm điểm LiDAR `[−0,216; +0,362] m`, `n=69`, độ lệch ngang tổng hợp khoảng `0,422 m`. `lo2`: `L-NONE`; tuy vậy Cyclist có lỗi kích thước lẻ `E3=8/30`. | Với `lo1`, xác nhận trên box ở frame khác và xem LiDAR/CVAT trước khi chấp nhận dịch toàn lô. Với `lo2`, ghi lỗi Cyclist vào phiếu, không suy rộng thành lỗi cả lô. |
| Lô của tôi ở vòng 2 · lo6 | Có lỗi cả lô `L-Z`; phép dịch `dz=-0,53 m` đưa độ lệch đáy về gần mặt đất. | Trước sửa: đáy box lệch mặt đất `+0,518 m` ở Car (`n=117`) và `+0,555 m` ở Cyclist (`n=56`); `E2=135/192`. Sau sửa: Car `−0,012 m`, Cyclist `+0,025 m`. Nhật ký ghi mở các box `s01f43:p3`, `s01f43:p5`, `s01f43:p8`, đều có `E2` nặng. | Kiểm tra hai box khác sau sửa, đối chiếu báo cáo sau sửa; hoàn tác nếu độ lệch tăng. Nhóm đã ghi hai box xác minh trong `fix_log.csv`. |
| Lô của tôi ở vòng 3 · lo5 | Không có bằng chứng lỗi cả lô; giữ `L-NONE` và Release. | Báo cáo ghi Car/Cyclist có tỉ lệ trong khoảng kích thước lần lượt `0,69/0,94`; Pedestrian chỉ `n=10`. Mẫu cá nhân có một box E2 nhẹ ở `s01f18:p5`, không đủ để kết luận lỗi lặp. | Xem thêm box Pedestrian nếu còn ngân sách; giữ tách biệt lỗi lẻ với lỗi hàng loạt. |
| Một cảnh báo của script mà tôi cho là nhầm | Dấu hiệu `L-XY` ở Car của `lo2` khi dùng độ lệch tâm LiDAR toàn phần có thể là cảnh báo nhầm. | Ghi chú script nêu `pts_offset_xy_car=[−0,554; −0,070] m`, nhưng Cyclist và Pedestrian gần 0; LiDAR thường phản xạ ở mặt xe hướng về cảm biến. Báo cáo cuối của `lo2` là `L-NONE`. | Không dùng riêng độ lệch dọc của Car làm kết luận dịch cả lô; kiểm tra class khác và xem box/CVAT. |
| Một box tôi định giữ nguyên nhưng xem kỹ lại phải sửa | `lo6`, box `s01f43:p3` là một trường hợp cho thấy vấn đề không chỉ nằm ở một box riêng lẻ. | Box được mở có `E2` nặng; `p5` và `p8` ở cùng frame cũng bị E2 nặng, đồng thời trung vị lệch mặt đất ở Car/Cyclist vượt `0,5 m`. | Xem sau phép dịch trên các box khác, rồi dựa vào chỉ số toàn lô và QC để quyết định giữ sửa hay hoàn tác. |

**Một điều tôi đổi hoặc còn phân vân sau khi tự đối chiếu:** Không nên xem một box E2 là bằng chứng đủ để sửa cả lô. Với `lo6`, quyết định sửa chỉ vững khi nhiều box cùng lệch và số đo theo class nhất quán; với `lo5`, một box E2 nhẹ không đủ để nâng thành cảnh báo lỗi lô.

## Exit ticket

1. **Lỗi cả lô khác lỗi một box thế nào?** Lỗi một box chỉ ảnh hưởng một annotation; lỗi cả lô là cùng kiểu sai lặp lại trên nhiều box của cùng class và có chỉ số theo lô vượt ngưỡng. Ví dụ `lo6` là `L-Z`: trung vị đáy box lệch mặt đất `+0,518 m` ở Car (`n=117`) và `+0,555 m` ở Cyclist (`n=56`), không phải chỉ một box sai.

2. **Sau phép sửa, tôi dựa vào gì để giữ hay hoàn tác?** Với `lo6`, trước sửa độ lệch là `+0,518 m` (Car) và `+0,555 m` (Cyclist); sau `dz=-0,53 m`, còn `−0,012 m` và `+0,025 m`. Tôi giữ sửa vì chỉ số giảm về gần 0 và các box xác minh khác như `s01f43:p3` và `s01f43:p5` được kiểm tra. Nếu chỉ số sau sửa xấu hơn hoặc các box xác minh không khớp, cần hoàn tác.

3. **Nếu sau sửa chỉ còn 7 box đủ điều kiện QC thì làm gì?** Chọn **Hold**, vì lô chưa đạt tối thiểu 8 box đủ điều kiện QC. Ghi nguyên nhân thiếu mẫu trong trường `qc_shortfall` của `ket-qua/diagnosis.json` và nêu tình trạng QC trong `decision.md`.
