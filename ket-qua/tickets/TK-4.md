# TK-4 · Model ước lượng thiếu chiều cao Cyclist ở lo2 (E3 lẻ)

- **Mã:** TK-4
- **Batch:** lo2
- **Mức:** chinh (đáng kể)
- **Trạng thái:** mở
- **Kiểu:** E3
- **Hiện tượng:** Trong `lo2`, có `8/30` (26,7%) box `Cyclist` bị cờ `E3` do chiều cao chỉ đạt `0,92–1,17 m` hoặc chiều dài ngắn `0,84–1,46 m` (dưới ngưỡng Bảng 4.3 `1,4–2,0 m` cao, `1,6–3,5 m` dài).
- **Bằng chứng:** `ket-qua/flags.csv` (`lo2` Cyclist `E3`), `ket-qua/audit_log.csv` (Vòng 2 bởi P2). Lỗi chỉ xuất hiện rải rác trên 8/30 box chứ không đồng loạt cả lô (`in_table_4_3_cyclist = 0.53`).
- **Ví dụ:** `s01f05:p3` (`Cyclist`, `2,45 × 0,78 × 1,15 m`), `s01f05:p5` (`Cyclist`, `2,19 × 0,76 × 1,17 m`), `s01f44:p6` (`Cyclist`, `1,46 × 0,76 × 0,92 m`).
- **Tác động:** 8 box `Cyclist` trong `lo2` có kích thước không đạt chuẩn; không làm hỏng cả lô nhưng cần gán nhãn viên chỉnh tay hoặc đội model tinh chỉnh thêm mẫu `Cyclist` bị che khuất phần trên.
- **Đề nghị:** Bổ sung dữ liệu huấn luyện `Cyclist` ở cự ly trung bình–xa và kiểm tra ngưỡng cắt chiều cao tối thiểu khi hậu xử lý.
- **Đã làm:** Giữ nguyên `lo2` (không biến đổi cả lô), ghi nhận lỗi lẻ vào phiếu để theo dõi khi tinh chỉnh model.
