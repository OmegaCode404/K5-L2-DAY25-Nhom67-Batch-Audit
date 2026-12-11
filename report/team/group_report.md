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

## 4. Kết luận sau phản biện và điều nhóm bỏ sót

- **Điều nhóm bỏ sót (T7):** `<điền sau khi Coach công bố đáp án>`
- **Quyết định giữ / đổi sau phản biện (T8):** `<dẫn số liệu cụ thể; nếu đổi thì dẫn tới ket-qua/verdict_revised.json>`
- **Bài học chính:** `<1–2 ý ngắn về độ tin cậy của pre-label / script>`
