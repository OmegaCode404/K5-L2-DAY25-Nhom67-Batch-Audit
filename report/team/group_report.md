# Báo cáo nhóm · Day 25

- **Mã nhóm:** Nhom67
- **Lớp / Level:** L2
- **Repo nộp bài:** `K5-L2-DAY25-Nhom67-Batch-Audit`
- **Phân công chi tiết:** xem [TEAM.md](../../TEAM.md)

## 1. Tóm tắt ngân sách và quy trình

- Tổng lượt mở box (`opened=Y` trong [audit_log.csv](../../ket-qua/audit_log.csv)): `<X> / 40`
- Seed rút mẫu QC: `random.seed("Nhom67")`
- Tổng số box QC hợp lệ ([qc.csv](../../ket-qua/qc.csv)): `<Y> / ≥ 60`

## 2. Kết quả kiểm định 6 lô

| Lô | Chẩn đoán ban đầu (`type`) | Tham số sửa giữ lại (`final_file`) | Kết quả QC (đạt / lỗi) | Quyết định ban đầu (`lock-d25`) | Nguyên nhân gốc | Quyết định cuối (`submit-d25`) |
| --- | --- | --- | --- | --- | --- | --- |
| `lo1` | | | | | | |
| `lo2` | | | | | | |
| `lo3` | | | | | | |
| `lo4` | | | | | | |
| `lo5` | | | | | | |
| `lo6` | | | | | | |

## 3. Dẫn chứng trong [ket-qua/](../../ket-qua/)

- T1 · Mốc đối chiếu: [prelabel_report.md](../../ket-qua/prelabel_report.md)
- T2 · Kế hoạch và ngân sách: [audit_plan.md](../../ket-qua/audit_plan.md)
- T3 · Script và báo cáo trước sửa: [batch_checks.py](../../src/batch_checks.py), [batch_report.json](../../ket-qua/batch_report.json), [script_note.md](../../ket-qua/script_note.md)
- T4 · Mở box, sửa và xác minh: [audit_log.csv](../../ket-qua/audit_log.csv), [fix_log.csv](../../ket-qua/fix_log.csv), [batch_report_sau_sua.json](../../ket-qua/batch_report_sau_sua.json)
- T5 · Báo cáo lỗi model và phiếu lỗi: [model_defect_report.md](../../ket-qua/model_defect_report.md), thư mục [tickets/](../../ket-qua/tickets/)
- T6 · QC và quyết định khóa: [qc.csv](../../ket-qua/qc.csv), [decision.md](../../ket-qua/decision.md), [diagnosis.json](../../ket-qua/diagnosis.json)
- T7–T8 · Slide phản biện (và bản đổi quyết định nếu có): [present.pdf](../../ket-qua/present.pdf)

## 4. Kết luận sau phản biện và điều nhóm bỏ sót

- **Điều nhóm bỏ sót (T7):** `<điền sau khi Coach công bố đáp án>`
- **Quyết định giữ / đổi sau phản biện (T8):** `<dẫn số liệu cụ thể; nếu có đổi thì dẫn tới ket-qua/verdict_revised.json>`
- **Bài học chính:** `<1–2 ý ngắn về độ tin cậy của pre-label / script>`
