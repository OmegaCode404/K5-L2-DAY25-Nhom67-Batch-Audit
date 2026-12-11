# Báo cáo lỗi model · Nhóm Nhom67

## 1. Tóm tắt

Qua kiểm định 6 lô pre-label (`lo1`–`lo6`, tổng 1.060 box trong bán kính 50 m), script `batch_checks.py` phát hiện **3 lô mắc lỗi cả lô**: `lo1` (`L-XY`: lệch mặt bằng `[-0.216, +0.362] m` trên `Cyclist`), `lo4` (`L-SIZE`: `Car` bị co ~15%, `0.00` nằm trong Bảng 4.3) và `lo6` (`L-Z`: toàn bộ box lơ lửng `+0.518..+0.555 m` so với mặt đất). Ba lô còn lại (`lo2`, `lo3`, `lo5`) không có lỗi cả lô (`L-NONE`), nhưng ghi nhận lỗi lẻ của model như `Cyclist` chiều cao nhỏ (`E3 = 8/30`) ở `lo2`, `Pedestrian` thiếu ổn định ở `lo5` và điểm LiDAR thưa ở khoảng cách `30–50 m`. Nhóm đã sửa toàn lô `lo1` (`dx=-0.30, dy=+0.40`), `lo4` (`scale=1.176 --keep-base`) và `lo6` (`dz=-0.53`), đưa `batch_report_sau_sua.json` về 0 cảnh báo lô.

## 2. Lỗi theo class × khoảng cách × batch

Số liệu đếm số box bị gắn cờ (`E2/E3/E6`) trên tổng số box theo từng khoảng cách trước khi sửa (nguồn: `data/lo<n>/prelabel.json` + `src/batch_checks.py`):

| Batch | Class | < 15 m | 15–30 m | 30–50 m | Nguồn số |
|---|---|---:|---:|---:|---|
| lo1 | Car | 10/29 | 22/55 | 24/57 | `flags.csv`, `batch_report.json` |
| lo1 | Cyclist | 7/9 | 23/35 | 8/25 | `flags.csv`, `batch_report.json` |
| lo1 | Pedestrian | 0/1 | 2/3 | 4/5 | `flags.csv`, `batch_report.json` |
| lo2 | Car | 1/17 | 3/17 | 4/27 | `flags.csv` |
| lo2 | Cyclist | 0/3 | 5/16 | 4/11 | `flags.csv` |
| lo2 | Pedestrian | 1/3 | 0/5 | 1/5 | `flags.csv` |
| lo2 | Truck / Bus | 0/3 | 1/3 | 1/4 | `flags.csv` |
| lo3 | Car | 4/31 | 6/43 | 23/64 | `flags.csv` |
| lo3 | Cyclist | 4/9 | 5/15 | 6/14 | `flags.csv` |
| lo3 | Pedestrian | 0/0 | 1/3 | 2/4 | `flags.csv` |
| lo4 | Car | 17/28 | 24/51 | 24/56 | `flags.csv`, `batch_report.json` |
| lo4 | Cyclist | 3/4 | 10/16 | 1/10 | `flags.csv` |
| lo4 | Pedestrian | 0/0 | 0/2 | 2/3 | `flags.csv` |
| lo5 | Car | 8/29 | 17/36 | 16/58 | `flags.csv` |
| lo5 | Cyclist | 3/4 | 9/24 | 6/21 | `flags.csv` |
| lo5 | Pedestrian | 2/2 | 3/6 | 2/2 | `flags.csv` |
| lo6 | Car | 29/32 | 32/51 | 32/45 | `flags.csv`, `batch_report.json` |
| lo6 | Cyclist | 9/9 | 25/31 | 6/19 | `flags.csv`, `batch_report.json` |
| lo6 | Pedestrian | 0/0 | 2/3 | 2/2 | `flags.csv` |

## 3. Nguyên nhân gốc

| Batch | Nguyên nhân (nhãn / model / cảm biến / quy trình) | Bằng chứng |
|---|---|---|
| lo1 | quy trình | Toàn bộ 220 box dịch tọa độ `(-0.30, +0.40) m` so với point cloud LiDAR; sau khi dịch lại, `pts_off_cyc` về `[-0.016, -0.005] m` và `E6` giảm từ 18 xuống 5. |
| lo2 | model | Model dự đoán tốt phần lớn `Car`/`Truck` (`E2=11%`), nhưng hay ước lượng thiếu chiều cao `Cyclist` (`1.13–1.17 m`, `E3=8/30`). |
| lo3 | nhãn | 7/17 cặp `Cyclist` ngược hướng `Car` lân cận là xe đạp đi làn ngược chiều thật; xe ở xa `30–50 m` tăng lỗi `E2` (23/64) do nền đường dốc/ít điểm. |
| lo4 | quy trình | Chỉ riêng class `Car` (`n=135`) bị nhân hệ số kích thước `~0.85` (`3.54 × 1.49 × 1.27 m`), trong khi `Cyclist`/`Pedestrian` giữ nguyên kích thước chuẩn. |
| lo5 | model | `Pedestrian` (`n=10`) bị lệch độ cao và kích thước ở các đối tượng nhỏ/xa (`7/10` bị cờ), nhưng không phải lỗi đồng loạt toàn lô. |
| lo6 | cảm biến | Sai lệch cao độ mặt đất/calib `z` khoảng `+0.53 m` trên mọi class (`base-gz_car=+0.518 m`, `base-gz_cyc=+0.555 m`, `E2=135/192`). |

## 4. So với Day 24

- **Điểm khác:** Ở Day 24, lỗi chủ yếu là sai sót cục bộ của người gán từng box (lệch yaw ở góc cua, gán nhầm class hoặc quên chỉnh đáy box trên vỉa hè). Ở Day 25, các lô hỏng nặng (`lo1, lo4, lo6`) lại đến từ **lỗi hệ thống cả lô** (dịch khung tọa độ, co hệ số kích thước một class, lệch calib trục Z), chỉ cần 1 phép biến đổi toàn lô là khắc phục được.
- **Điểm giống:** Cả hai ngày đều gặp nhóm lỗi cố hữu của model PointPillars ở cự ly xa (`30–50 m`) và đối tượng nhỏ (`Cyclist`/`Pedestrian`), đặc biệt là box ít điểm LiDAR (`E6`) và ước lượng kích thước chiều cao `Cyclist` (`E3`).

## 5. Chưa xem

- Các box ngoài bán kính `50 m` (chủ yếu ở `lo2`, 31 box ngoài `50 m`) bị script bỏ qua theo quy tắc `MAX_RANGE = 50.0` và không nằm trong mẫu QC.
- Chưa đo hết toàn bộ lỗi `E5` (thiếu box cho vật có thật) và `E8` (đánh dấu occluded sai) trên toàn bộ 36 frame do giới hạn ngân sách 40 lượt mở box.
