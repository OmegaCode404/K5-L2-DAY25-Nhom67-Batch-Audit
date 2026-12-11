# TEAM · Day 25

- Mã nhóm: Nhom67
- Lớp: L2A

Mỗi người có một mã vai `P1` … `P5`; dùng đúng mã này trong mọi nhật ký. T4 có 3 vòng, sau mỗi vòng lô chuyển sang người kế tiếp, nên mỗi lô qua 3 người. `lo1` … `lo6` trong bảng là 6 lô; số lô trong ô là lô bạn phụ trách ở vòng đó.

## Thành viên

Mỗi người một dòng. Giữ nguyên cột MSSV vì `labkit` đối chiếu cột này với tên tệp báo cáo cá nhân.

| MSSV | Họ và tên | Mã vai | Phần việc |
| --- | --- | --- | --- |
<<<<<<< HEAD
| `<MSSV_P1>` | `<Họ và tên P1>` | P1 | Kế hoạch kiểm định, mã lỗi, nguyên nhân gốc; điều phối quyết định cuối |
| `<MSSV_P2>` | `<Họ và tên P2>` | P2 | Script kiểm tra lô (`batch_checks.py`), đo trước/sau sửa (`fix_lot.py` nếu chỉnh) |
| `<MSSV_P3>` | `<Họ và tên P3>` | P3 | Nhật ký mở box và sửa (`audit_log.csv`, `fix_log.csv`), theo dõi ngân sách 40 lượt |
| `<MSSV_P4>` | `<Họ và tên P4>` | P4 | QC (`qc.csv`), quyết định (`decision.md`), báo cáo lỗi model và phối hợp ≥ 3 phiếu lỗi |
| 2A202603068 | Bùi Công Đạt | P5 | Điều phối T4, đổi vòng, rà tên tệp/hồ sơ nộp, tổng hợp `present.pdf` và `group_report.md` |
=======
| 2A202603102 | Vũ Minh Châu | P1 | Kế hoạch kiểm định, mã lỗi, nguyên nhân gốc; phối hợp chốt quyết định |
>>>>>>> c7841a4d01232d85883a0bd888b99652525d4897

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

| Phụ trách hướng dẫn: kế hoạch, mã lỗi, luật quyết định, nguyên nhân gốc | Vũ Minh Châu (P1) |
| Phụ trách script: `batch_checks.py`, `fix_lot.py` | |
| Phụ trách nhật ký: nhật ký mở box và sửa, ngân sách, báo cáo lỗi model, phiếu lỗi | |
| Phụ trách QC: QC ≥ 60 box, `qc.csv`, `decision.md` | |
| Tổng hợp: theo dõi đổi vòng, rà tên tệp, tổng hợp bằng chứng và phối hợp làm slide/báo cáo | Bùi Công Đạt(P5) |

Làm lô nào thì ngồi máy giữ task của lô đó; máy chung giữ đủ 6 lô (xem [RULES](RULES.md)). Mỗi người ghi một quyết định mình đã đổi sau khi mở box, đưa vào slide 4.
