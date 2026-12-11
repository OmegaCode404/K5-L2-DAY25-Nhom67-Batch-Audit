# Kế hoạch kiểm định · Nhóm 67

## 1. Giả thuyết (≥ 3, mỗi giả thuyết có cách bác bỏ)

Chỉ số dưới đây được tính riêng theo lô và class. Đây là giả thuyết để kiểm tra, không phải kết luận trước khi xem bằng chứng.

- **H1 · L-Z (độ cao):** một hoặc nhiều lô có thể có độ lệch z lặp lại theo class. Bác bỏ H1 cho một class/lô nếu có ít nhất 8 box, trung vị đáy box lệch không quá 0,30 m so với mốc class trong README, trung vị độ lệch so với mặt đất quanh box không quá 0,30 m, và box mở kiểm tra không cho thấy cùng hướng lơ lửng/chìm.
- **H2 · L-SIZE (kích thước):** một hoặc nhiều lô có thể có kích thước sai có hệ thống. Bác bỏ H2 cho một class/lô nếu trung vị dài, rộng, cao đều nằm trong khoảng Bảng 4.3, ít nhất 90% box đủ điều kiện nằm trong khoảng đó, và trung vị từng kích thước không lệch quá 15% so với trung vị cùng class ở các lô còn lại.
- **H3 · L-XY (lệch mặt bằng):** một hoặc nhiều lô có thể có tâm box lệch có hệ thống so với điểm LiDAR nằm trong box. Bác bỏ H3 cho một class/lô nếu trung vị độ lệch ngang tâm box–tâm điểm không quá 0,30 m, không có cùng hướng lệch ở ít nhất 70% box đủ điểm, và box mở kiểm tra không xác nhận dịch chuyển lặp lại.
- **H4 · L-YAW (hướng):** Cyclist có thể bị quay ngược theo lô. Bác bỏ H4 cho một lô nếu tỉ lệ Cyclist lệch yaw trên 135° so với Car gần nhất trong bán kính 8 m dưới 20%, hoặc các trường hợp bị đánh dấu không lặp lại khi xem camera. Đây chỉ là dấu hiệu script; cần xem camera ít nhất 2 trường hợp trước khi kết luận.

## 2. Thống kê sẽ tính (script)

| Chỉ số | Theo class | So với | Ngưỡng cảnh báo |
|---|---|---|---|
| Trung vị đáy box `z − h/2` | Mỗi class trong từng lô | Mốc đáy class trong README | Cảnh báo khi `n ≥ 8` và lệch tuyệt đối `> 0,30 m` |
| Trung vị độ lệch đáy box so với mặt đất | Mỗi class trong từng lô | `ctx.ground_z` quanh box và các lô khác | Cảnh báo khi `n ≥ 8` và trung vị trị tuyệt đối `> 0,30 m` |
| Trung vị dài, rộng, cao; tỉ lệ trong khoảng | Mỗi class trong từng lô | Bảng 4.3 và cùng class ở các lô khác | Cảnh báo khi trung vị có cạnh ngoài khoảng, tỉ lệ trong khoảng `< 90%`, hoặc trung vị lệch `> 15%` so với các lô khác; cần xem bằng chứng trước khi gán L-SIZE |
| Tâm box so với tâm điểm bên trong box | Mỗi class trong từng lô | `ctx.points_in` và cùng class ở các lô khác | Cảnh báo khi `n ≥ 8`, trung vị độ lệch ngang `> 0,30 m`, và ít nhất 70% box lệch cùng hướng |
| Cyclist lệch yaw `> 135°` so với Car gần nhất trong 8 m | Cyclist theo lô | Tỉ lệ ở các lô khác; ảnh camera | Cảnh báo dấu hiệu khi có ít nhất 10 Cyclist và tỉ lệ `≥ 20%`; phải xem camera ít nhất 2 trường hợp |
| Tỉ lệ box theo từng mã E | Mỗi class trong từng lô | Các lô khác; kiểm tra box cụ thể | Dùng để chọn mẫu và ghi lỗi lẻ; tự nó không đủ để kết luận lỗi hàng loạt |

Chỉ đưa ra cảnh báo theo class khi cỡ mẫu đủ; class có `n < 8` chỉ ghi mô tả, không kết luận lỗi cả lô từ thống kê đó. Nếu một chỉ số vượt ngưỡng nhưng không có mẫu xác nhận hoặc so sánh phù hợp, giữ trạng thái chưa đủ bằng chứng.

## 3. Ngân sách 40 lần mở box

Số liệu đếm ban đầu từ `python check_setup.py --data data --counts`: mỗi lô có 6 frame; Car có 82–142 box, Cyclist 30–69, Pedestrian 5–14; Bus chỉ có 4 box ở lo2 và Truck 11 box ở lo2. Vì vậy ưu tiên lấy mẫu Car/Cyclist để kiểm tra lỗi lặp; class ít box được xem khi script cảnh báo, không suy rộng từ mẫu quá nhỏ. Tại thời điểm lập kế hoạch, audit log chưa ghi nhận lượt T1 nên cột T1 là 0; nếu phát sinh lượt T1 trước khi push, cập nhật bảng và giảm lượt dự phòng tương ứng.

| Batch | T1 đã mở | Vòng 2 | Vòng 3 | Dự phòng | Tổng |
|---|---:|---:|---:|---:|---:|
| lo1 | 0 | 2 | 2 | 3 | 7 |
| lo2 | 0 | 2 | 2 | 3 | 7 |
| lo3 | 0 | 2 | 2 | 3 | 7 |
| lo4 | 0 | 2 | 2 | 3 | 7 |
| lo5 | 0 | 2 | 2 | 2 | 6 |
| lo6 | 0 | 2 | 2 | 2 | 6 |
| **Cộng** | **0** | **12** | **12** | **16** | **40** |

Ngân sách dự phòng được chia theo lô trong bảng và chỉ dùng khi cần xác nhận cảnh báo hoặc bổ sung xác minh; P3 ghi từng lượt trong `audit_log.csv`. Không mở quá 40 lượt toàn nhóm. Vòng 2 dành 2 lượt/lô ban đầu để kiểm tra cảnh báo; nếu nghi lỗi lô, dùng tối đa 1 lượt dự phòng cho lô đó để có tối đa 3 box xác nhận. Vòng 3 dành 2 lượt/lô để xác minh trên hai box khác sau sửa.

**Cách chọn box:** khi script cảnh báo, chọn tối đa 2 box đại diện bị cảnh báo rõ nhất, ưu tiên frame khác nhau; nếu còn nghi ngờ, dùng 1 lượt dự phòng để xem box thứ ba. Chọn box ngẫu nhiên từ class phổ biến để kiểm tra bỏ sót; lưu seed và lựa chọn mẫu trong nhật ký. Xem góc bên/điểm LiDAR và camera khi cần xác định độ cao, hướng hoặc box ma. Mọi lượt mở, kể cả xác minh sau sửa và lượt T1 thuộc các lô này, phải ghi `opened=Y`.

## 4. Khi nào dừng, khi nào kết luận

- Khi script cảnh báo một lô/class, mở tối đa 3 box để xác nhận; nếu dưới 2 trong 3 box thể hiện cùng kiểu lệch hoặc bằng chứng mâu thuẫn, chưa kết luận lỗi hàng loạt và chuyển sang Hold/kiểm tra thêm theo ngân sách.
- Sau mỗi phép sửa, mở ít nhất 2 box khác với box đã dùng để chọn phép sửa. Đối chiếu chỉ số trước/sau; nếu chỉ số xấu đi, hoàn tác phép sửa và chạy kiểm tra lại.
- Coi một class/lô không có lỗi hàng loạt khi cỡ mẫu đủ, các chỉ số nằm trong ngưỡng kế hoạch và mẫu mở kiểm tra không cho thấy lỗi lặp; vẫn dùng lượt ngẫu nhiên còn lại để rà lỗi script bỏ sót.
- Chỉ kết luận lỗi cả lô khi một kiểu lệch cùng hướng lặp trên nhiều box cùng class, có số đo vượt ngưỡng, khác rõ so với mốc hoặc các lô khác, và được xác nhận bằng box/view phù hợp. Không dùng lỗi lẻ hoặc một cảnh báo script đơn lẻ làm bằng chứng đủ.
- Nếu bằng chứng/mẫu chưa đủ, chọn Hold; nếu sau sửa lỗi hàng loạt vẫn còn, chọn Rework; nếu đã khắc phục hoặc chỉ còn lỗi lẻ, chọn Release theo quy tắc README. Hold/Rework phải có `root_cause`.

## 5. Thay đổi sau khóa (ghi giờ và lý do)

- Chưa có thay đổi. Nếu kế hoạch đổi sau 15:00, giữ nguyên nội dung gốc và ghi thêm giờ, nội dung đổi, lý do tại đây.
