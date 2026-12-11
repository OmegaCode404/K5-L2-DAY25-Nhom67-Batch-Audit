# TEAM · Day 25

- Mã nhóm: Nhom67
- Lớp: L2A

Mỗi người có một mã vai `P1` … `P5`; dùng đúng mã này trong mọi nhật ký. T4 có 3 vòng, sau mỗi vòng lô chuyển sang người kế tiếp, nên mỗi lô qua 3 người. `lo1` … `lo6` trong bảng là 6 lô; số lô trong ô là lô bạn phụ trách ở vòng đó.

## Thành viên

Mỗi người một dòng. Giữ nguyên cột MSSV vì `labkit` đối chiếu cột này với tên tệp báo cáo cá nhân.

| MSSV | Họ và tên | Mã vai | Phần việc |
| --- | --- | --- | --- |
| `<MSSV_P1>` | `<Họ và tên P1>` | P1 | Kế hoạch kiểm định, mã lỗi, nguyên nhân gốc; điều phối quyết định cuối |
| `<MSSV_P2>` | `<Họ và tên P2>` | P2 | Script kiểm tra lô (`batch_checks.py`), đo trước/sau sửa (`fix_lot.py` nếu chỉnh) |
| `<MSSV_P3>` | `<Họ và tên P3>` | P3 | Nhật ký mở box và sửa (`audit_log.csv`, `fix_log.csv`), theo dõi ngân sách 40 lượt |
| `<MSSV_P4>` | `<Họ và tên P4>` | P4 | QC (`qc.csv`), quyết định (`decision.md`), báo cáo lỗi model và phối hợp ≥ 3 phiếu lỗi |
| 2A202603068 | Bùi Công Đạt | P5 | Điều phối T4, đổi vòng, rà tên tệp/hồ sơ nộp, tổng hợp `present.pdf` và `group_report.md` |

## Chia vòng

**Nhóm 3 người**

| Vòng | P1 | P2 | P3 |
| --- | --- | --- | --- |
| 1 · Đọc báo cáo script | lo1, lo2 | lo3, lo4 | lo5, lo6 |
| 2 · Mở box và sửa | lo5, lo6 | lo1, lo2 | lo3, lo4 |
| 3 · Xác minh sau sửa | lo3, lo4 | lo5, lo6 | lo1, lo2 |

**Nhóm 4 người**

| Vòng | P1 | P2 | P3 | P4 |
| --- | --- | --- | --- | --- |
| 1 · Đọc báo cáo script | lo1, lo2 | lo3, lo4 | lo5 | lo6 |
| 2 · Mở box và sửa | lo6 | lo1, lo2 | lo3, lo4 | lo5 |
| 3 · Xác minh sau sửa | lo5 | lo6 | lo1, lo2 | lo3, lo4 |

**Nhóm 5 người**

| Vòng | P1 | P2 | P3 | P4 | P5 |
| --- | --- | --- | --- | --- | --- |
| 1 · Đọc báo cáo script | lo1, lo2 | lo3 | lo4 | lo5 | lo6 |
| 2 · Mở box và sửa | lo6 | lo1, lo2 | lo3 | lo4 | lo5 |
| 3 · Xác minh sau sửa | lo5 | lo6 | lo1, lo2 | lo3 | lo4 |

| Vai trò | Thành viên |
| --- | --- |
| P1 · Kế hoạch kiểm định, mã lỗi, nguyên nhân gốc; điều phối quyết định cuối (`audit_plan.md` trước 15:00, `diagnosis.json`) | `<MSSV_P1>` |
| P2 · Script kiểm tra lô và đo trước/sau sửa (`src/batch_checks.py`, `batch_report.json`, `batch_report_sau_sua.json`, `script_note.md`; `src/fix_lot.py` nếu chỉnh) | `<MSSV_P2>` |
| P3 · Nhật ký mở box và sửa; theo dõi ngân sách 40 lượt (`audit_log.csv`, `fix_log.csv`) | `<MSSV_P3>` |
| P4 · QC, quyết định và báo cáo lỗi model (`qc.csv`, `decision.md`, `model_defect_report.md`; phối hợp ≥ 3 phiếu lỗi) | `<MSSV_P4>` |
| P5 · Điều phối T4, tổng hợp bằng chứng và hoàn thiện hồ sơ nộp (đổi vòng, tên tệp, `present.pdf`, `group_report.md`, rà báo cáo cá nhân) | Bùi Công Đạt |

Làm lô nào thì ngồi máy giữ task của lô đó; máy chung giữ đủ 6 lô (xem [RULES](RULES.md)). Mỗi người ghi một quyết định mình đã đổi sau khi mở box, đưa vào slide 4.
