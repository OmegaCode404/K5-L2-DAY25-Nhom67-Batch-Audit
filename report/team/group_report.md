# Báo cáo nhóm · Day 25 · Nhóm Nhom67

- **Mã nhóm:** Nhom67
- **Lớp / Level:** L2A
- **Repo nộp bài:** `K5-L2-DAY25-Nhom67-Batch-Audit`
- **Phân công chi tiết:** xem [TEAM.md](../../TEAM.md)

## 1. Kết quả kiểm định 6 lô

| Lô | Lỗi phát hiện | Tham số sửa (`final_file`) | Kết quả sau sửa | Nguyên nhân gốc | Quyết định |
| --- | --- | --- | --- | --- | --- |
| `lo1` | `L-XY` (lệch mặt bằng `[-0.216, +0.362] m` trên Cyclist) | `dx=-0.30, dy=+0.40` (220 box, `lo1_fixed.json`) | `pts_off_cyc=[-0.016, -0.005] m`, `E6` giảm `18 → 5` | `quy trình` | **Release** |
| `lo2` | `L-NONE` (lỗi lẻ Cyclist `E3=8/30`) | Không sửa cả lô | Giữ nguyên, lập phiếu `TK-4` | `model` | **Release** |
| `lo3` | `L-NONE` (`opp_rate=0.412`, xe đạp ngược làn) | Không sửa cả lô | Giữ nguyên | `nhãn` | **Release** |
| `lo4` | `L-SIZE` (`Car` co ~15%, `0.00` trong Bảng 4.3) | `scale_l/w/h=1.176 --keep-base` (135 Car, `lo4_fixed.json`) | `in4.3_car=0.64`, `E3` giảm `49 → 2` | `quy trình` | **Release** |
| `lo5` | `L-NONE` (`Pedestrian` `n=10` dao động lẻ) | Không sửa cả lô | Giữ nguyên | `model` | **Release** |
| `lo6` | `L-Z` (lơ lửng `+0.518..+0.555 m`) | `dz=-0.53` (192 box, `lo6_fixed.json`) | `base-gz_car=-0.012 m`, `E2` giảm `135 → 78` | `cảm biến` | **Release** |

## 2. Ngân sách mở box & QC

- Tổng lượt mở box trong [audit_log.csv](../../ket-qua/audit_log.csv): **36 / 40** lượt (Vòng 2: 24 lượt, Vòng 3 xác minh sau sửa: 12 lượt; dư 4 lượt dự phòng).
- Tổng mẫu QC trong [qc.csv](../../ket-qua/qc.csv) (seed `random.seed("Nhom67")`): **60 box** (`lo1`: 9, `lo2`: 8, `lo3`: 9, `lo4`: 11, `lo5`: 11, `lo6`: 12), không phát hiện lỗi `nang` hoặc `chinh` còn sót ở cấp độ lô.

## 3. Bằng chứng liên kết

- T1 · Mốc đối chiếu: [prelabel_report.md](../../ket-qua/prelabel_report.md)
- T2 · Kế hoạch & ngân sách: [audit_plan.md](../../ket-qua/audit_plan.md)
- T3 · Script & báo cáo trước sửa: [batch_checks.py](../../src/batch_checks.py), [batch_report.json](../../ket-qua/batch_report.json), [script_note.md](../../ket-qua/script_note.md)
- T4 · Mở box, sửa & xác minh: [audit_log.csv](../../ket-qua/audit_log.csv), [fix_log.csv](../../ket-qua/fix_log.csv), [batch_report_sau_sua.json](../../ket-qua/batch_report_sau_sua.json)
- T5 · Báo cáo lỗi model & phiếu lỗi: [model_defect_report.md](../../ket-qua/model_defect_report.md), thư mục [tickets/](../../ket-qua/tickets/) (`TK-1.md` … `TK-4.md`)
- T6 · QC & phán quyết khóa: [qc.csv](../../ket-qua/qc.csv), [decision.md](../../ket-qua/decision.md), [diagnosis.json](../../ket-qua/diagnosis.json)
- T7–T8 · Slide phản biện: [present.pdf](../../ket-qua/present.pdf)

## 4. Kết luận sau tự đối chiếu và điều nhóm lưu ý

- **Điều nhóm bỏ sót / cần lưu ý (T7):** Nhóm không có buổi trình bày phản biện trực tiếp trước Coach và chưa có đáp án công bố. Qua tự rà hồ sơ, các điểm còn lưu ý gồm: `lo5` có `Pedestrian` `n=10` ít mẫu, và `lo3` (`opp_rate=0.412`), `lo6` (`opp_rate=0.370`) chỉ dưới ngưỡng `0.50` của quy tắc `L-YAW`. (T1 đã bổ sung từ dữ liệu Day 24 lát `L2` ở [prelabel_report.md](../../ket-qua/prelabel_report.md).)
- **Quyết định giữ / đổi (T8):** **Giữ nguyên** phán quyết `Release` cho cả 6 lô như trong [diagnosis.json](../../ket-qua/diagnosis.json) (không tạo `ket-qua/verdict_revised.json`). Cả 3 lô đã sửa (`lo1`, `lo4`, `lo6`) đều đạt ngưỡng sau sửa trong [batch_report_sau_sua.json](../../ket-qua/batch_report_sau_sua.json) và mẫu QC 60 box trong [qc.csv](../../ket-qua/qc.csv) không còn lỗi `nang`/`chinh`.
- **Bài học chính:**
  - Script không thay thế việc mở CVAT: `batch_rule_base` starter báo nhầm `lo1`, `lo3`, `lo4` khi không trừ `ground_z`, còn `points_in` hẹp từng bỏ sót `L-XY` của `lo1`.
  - Cần tách rõ lỗi lẻ của model (`lo2` `E3=8/30` Cyclist, `lo5` `E6` ở xa/bị che) với lỗi cả lô trước khi chạy công cụ sửa hàng loạt.
