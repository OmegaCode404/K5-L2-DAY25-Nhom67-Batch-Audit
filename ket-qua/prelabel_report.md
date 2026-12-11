# Pre-label có tiết kiệm công không · Nhóm Nhom67

Frame Day 24 đã đo: lát `L2` (`s01f06`–`s01f11`, 6 frame) · pre-label: `local/pre_L2.csv` (201 box từ `local/pp_L2.json`) · bản bạn sửa: `ket-qua/snapshots/r0_L2.csv` (86 box) · bản Day 24 v1: `ket-qua/snapshots/r2_L2_K2.csv` (85 box) · lệnh chuẩn: `python scripts/prelabel.py cost <pre> <final>` (tính cùng ngưỡng `MATCH_IOU=0.5`, `EDIT_CENTER_M=0.3`, `EDIT_YAW=10°`, `EDIT_EDGE_M=0.2`).

| So sánh | Giữ nguyên | Sửa | Xóa | Thêm | Công sửa (0,3·xóa + 1·thêm + 0,5·sửa) |
|---|---:|---:|---:|---:|---:|
| pre-label → bản bạn sửa (`r0_L2.csv`) | 76 | 3 | 122 | 7 | 45.1 |
| pre-label → Day 24 v1 (`r2_L2_K2.csv`) | 48 | 23 | 130 | 14 | 64.5 |
| bản bạn sửa → Day 24 v1 (`r2_L2_K2.csv`) | 55 | 21 | 10 | 9 | 22.5 |

Vẽ mới toàn bộ tốn 1 × số box (`85.0` cho bản Day 24 v1, `86.0` cho bản `r0_L2.csv`). Sửa pre-label tiết kiệm được: **20.5 công (24.1%)** so với vẽ mới bản Day 24 v1 (`64.5` vs `85.0`), và **40.9 công (47.6%)** ở bước lọc sơ bộ `r0_L2.csv` (`45.1` vs `86.0`).

Một lỗi `checks.py` bắt được: lệch đáy `E2` qua luật `R_DAY` (23 cờ trong `local/flags_r1_L2_T.csv`, ví dụ `s01f07:27810` lệch đáy `0.46 m`) và box ít điểm `E6` (`s01f10:27929`). · Một lỗi nó bỏ sót: ngược đầu `E1` gần `180°` (ví dụ `s01f09:27868`, `s01f09:27874`, `s01f09:27881`, `s01f10:27901`, `s01f07:27807`) và box thiếu `E5`.

## 3 box tôi tin

| Frame | box_id | Class | pp_score | Vì sao tin |
|---|---|---|---|---|
| s01f10 | p1 (`27899`) | Car | 0.9611 | `1839` điểm LiDAR ở gần, giữ nguyên hoàn toàn qua `pre_L2.csv` → `r0_L2.csv` → `r2_L2_K2.csv` |
| s01f11 | p1 (`27934`) | Car | 0.9565 | `221` điểm LiDAR rõ, giữ nguyên tọa độ/kích thước/hướng ở cả 3 bản snapshot |
| s01f06 | p1 (`27966`) | Car | 0.9520 | `469` điểm LiDAR dày, khớp thân xe, không bị sửa ở K1/K2 |

## 3 box tôi không tin

| Frame | box_id | Class | pp_score | Vì sao không tin |
|---|---|---|---|---|
| s01f09 | p1 (`27868`) | Car | 0.9606 | Dù `pp_score` rất cao nhưng bị K1 bắt lỗi `E1` nặng (ngược đầu `179°`) trong `audit_log_r1.csv` |
| s01f06 | p37 | Car | 0.2113 | Điểm tin cậy sát ngưỡng, chỉ có `7` điểm LiDAR, bị xóa ngay khi lọc sang `r0_L2.csv` |
| s01f09 | p31 | Pedestrian | 0.2015 | Điểm tin cậy thấp nhất lát `L2`, bị loại khỏi `r0_L2.csv` và `r2_L2_K2.csv` |

Tôi tin model ở **`Car` ở gần có nhiều điểm LiDAR (`pp_score > 0.95`, `npts > 200`)** nhưng **vẫn phải kiểm tra hướng đầu `E1`**, vì ngay cả box điểm cao (`s01f09:p1`, `0.9606`) vẫn có thể ngược đầu `179°`, còn các box `score ~0.20` (đặc biệt `Pedestrian`/`Cyclist` xa hoặc ít điểm) tạo ra phần lớn trong `130` box bị xóa.
