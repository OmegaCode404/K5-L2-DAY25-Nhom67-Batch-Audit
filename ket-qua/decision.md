# Quyết định cho 6 batch · Nhóm Nhom67

Seed QC: `random.seed("Nhom67")` · lệnh: `python scripts/qc_sample.py draw data --group Nhom67 --fixed ket-qua --out ket-qua/qc.csv` · số box: 60

| Batch | Quyết định | Lỗi hàng loạt | Số lỗi `chinh` trong mẫu | Số lỗi `nang` | Nguyên nhân gốc | Số liệu |
|---|---|---|---:|---:|---|---|
| lo1 | Release | L-XY (đã sửa) | 0 | 0 | quy trình | Trước sửa: `pts_off_cyc=[-0.216, +0.362] m`, `E6=18`; sau sửa `dx=-0.30, dy=+0.40`: `pts_off_cyc=[-0.016, -0.005] m`, `E6=5`; QC 9/9 không lỗi nặng/chính |
| lo2 | Release | L-NONE | 0 | 0 | model | Không chỉ số nào vượt ngưỡng; lỗi lẻ `Cyclist` `E3=8/30` (26,7%, chiều cao `1.13–1.17 m`) ghi phiếu `TK-4`; QC 8/8 không lỗi nặng/chính |
| lo3 | Release | L-NONE | 0 | 0 | nhãn | `opp_rate=0.412` (7/17 cặp) dưới ngưỡng `0.50`, là Cyclist đi làn ngược chiều thật; `base-gz_car=+0.049 m`; QC 9/9 không lỗi nặng/chính |
| lo4 | Release | L-SIZE (đã sửa) | 0 | 0 | quy trình | Trước sửa: `Car` `lwh=(3.54, 1.49, 1.27)`, `in4.3=0.00`, `E3=49`; sau sửa `scale=1.176 (--keep-base)`: `lwh=(4.16, 1.75, 1.50)`, `in4.3=0.64`, `E3=2`; QC 11/11 không lỗi nặng/chính |
| lo5 | Release | L-NONE | 0 | 0 | model | `Car` và `Cyclist` bình thường (`in4.3=0.69/0.94`, `base-gz=+0.143/+0.026 m`); `Pedestrian` chỉ có `n=10` dao động lẻ; QC 11/11 không lỗi nặng/chính |
| lo6 | Release | L-Z (đã sửa) | 0 | 0 | cảm biến | Trước sửa: `base-gz_car=+0.518 m`, `base-gz_cyc=+0.555 m`, `E2=135/192`; sau sửa `dz=-0.53`: `base-gz_car=-0.012 m`, `base-gz_cyc=+0.025 m`; QC 12/12 không lỗi nặng/chính |

Luật quyết định nhóm dùng: Giữ nguyên luật trong `README.md` (xét trên tệp cuối sau khi sửa; `lo1, lo4, lo6` đã gỡ sạch lỗi cả lô ở `batch_report_sau_sua.json` và đạt chuẩn QC nên chọn **Release**; các lỗi lẻ của model ghi vào phiếu lỗi).
