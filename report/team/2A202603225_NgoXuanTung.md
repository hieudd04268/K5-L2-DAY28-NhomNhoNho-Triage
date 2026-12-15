# Báo cáo cá nhân · Day 28

- **MSSV:** 2A202603225
- **Họ và tên:** Ngô Xuân Tùng
- **Mã nhóm:** NHOMNHONHO
- **Vai trò:** P2 — Trưởng phân loại

## Việc đã thực hiện

- T1 & T4: sinh mẫu cố định 40/1009 episode theo mã nhóm `NHOMNHONHO` (`ket-qua/sample40.json`) và chia đều 40 episode cho 4 thành viên (10 episode/người).
- Trực tiếp phân loại 10 episode (`#1`–`#10`) trên `error_triage.html` (10/10 bằng chứng có số liệu) và phản biện chéo 10 episode (`#11`–`#20`) của P3 (Đinh Đức Hiếu).
- Hợp nhất 4 phần `triage.json` của nhóm, kiểm tra không xung đột, đủ 40/40 episode đã gán và 40/40 bằng chứng có số; chốt và push bản cuối tại `ket-qua/triage.json` và `ket-qua/sample40.json`.
- Bàn giao danh sách 11 episode `LBL` cho P3 làm T5 (`ket-qua/fixes.csv`) và phân bố tổng hợp 40 episode (`MDL 18`, `LBL 11`, `SNS 6`, `PRC 5`) cho P4 làm T6 (`report/team/group_report.md`, `ket-qua/decision.md`, `ket-qua/present.pdf`).

## Kiểm chứng và điều đã học

- **Kết quả đã kiểm và cách kiểm:** Trong quá trình phản biện chéo, tôi kiểm tra lại một ca lỗi `size` ở tầm xa ban đầu bị gán `SNS` do trình xem BEV không vẽ điểm ở khoảng cách >65 m. Tôi đối chiếu đồ thị số điểm LiDAR trong hộp (trung vị 97 điểm, dải 83–111 điểm) và chạy `python -m evalkit --episodes sequence_05 --v1`, xác nhận bản `v1` không phát sinh lỗi `size` trên cùng dữ liệu LiDAR đó. Từ bằng chứng này, nhóm thống nhất đổi mã ca đó từ `SNS` sang `MDL` (giữ `LBL` làm giả thuyết phụ). Ngoài ra, tôi kiểm tự động bản gộp cuối xác nhận khớp 40/40 mã episode với `ket-qua/sample40.json` và 40/40 bằng chứng có số liệu.
- **Điều đã học:** Không thể gán nguyên nhân gốc hàng loạt theo loại lỗi hay chỉ nhìn một góc trực quan trên BEV; cần kết hợp đối chiếu số điểm LiDAR trong hộp, bản đồ nhiệt và hành vi trên `v1` để phân tách rõ lỗi mô hình (`18/40`), lỗi nhãn (`11/40`), lỗi cảm biến (`6/40`) và lỗi quy trình (`5/40`).
