# Báo cáo cá nhân · Day 28

- **MSSV:** 2A202603327
- **Họ và tên:** Đinh Đức Hiếu
- **Mã nhóm:** NHOMNHONHO
- **Vai trò:** P3 — Trưởng sửa nhãn, kiêm P5 — Điều phối

## Việc đã thực hiện

- **T1 · Điều phối:** lập repo nhóm, điền `TEAM.md` (mã nhóm `NHOMNHONHO`, 4 thành viên, vai P1–P5), chạy `python check_setup.py` xác nhận gói dữ liệu "Sẵn sàng.", giữ giờ theo các mốc phút 30 / 45 / 90 / 110 / 135 và nhắc quy tắc bảo mật dữ liệu (không commit `student_pack/`, không chụp BEV).
- **T2 · Hỗ trợ tái lập số liệu:** chạy `python -m evalkit --metrics all --v1` và `python -m evalkit --metrics all`, xác nhận số đo khớp số công bố: recall v1 83,4% (5683/6816), v2 79,8% (5438/6816); IDSW 49 → 94; Frag 207 → 225. Bàn giao cho P1 điền `ket-qua/metrics_repro.md`.
- **T4 · Phân loại:** gán nguyên nhân gốc cho 10 episode `#11`–`#20` trên `error_triage.html` (7 episode `id`, 2 `size`, 1 `yaw`; 10/10 bằng chứng có số), phản biện chéo `#21`–`#25` của P1 (Doãn Thị Phương Thảo).
- **T5 · Sửa nhãn:** từ 11 episode nhóm gán `LBL`, lập bảng `ket-qua/fixes.csv` gồm 13/30 thao tác: 2 `set_size`, 5 `set_yaw` (5 frame liên tiếp của một track bị lật hướng), 3 `delete_label` (1 đoạn frame hộp nhãn có 0 điểm LiDAR, 2 nhãn trùng cùng tâm với một nhãn khác), 1 `split` và 2 `merge` cho lỗi đổi ID trong nhãn. Căn cứ từng dòng ghi trong `ket-qua/fixes_can_cu.md`. Commit `6175e27`, tag `fixes-d28` đúng mốc phút 110.
- **T6 · Điều phối nộp:** gửi căn cứ sửa nhãn cho P4, kiểm danh sách tệp theo `SUBMISSION.md` trước khi tạo tag `nop-d28`.

## Kiểm chứng và điều đã học

- **Kết quả đã kiểm và cách kiểm:** Bảng sửa nhãn có một dòng `split` đứng thứ 10 và một dòng `merge` phía sau dùng track mới sinh ra từ lần tách. Vì `error_triage.html` cấp ID mới bằng 30000 + số thứ tự dòng, tôi kiểm lại ID ở dòng `merge` là 30010 (= 30000 + 10) trước khi xuất, rồi xem bảng ở thẻ 4 không còn dòng nào báo lỗi (dòng lỗi sẽ không được áp dụng). Với `delete_label`, tôi chỉ xóa đúng khoảng frame hộp có 0 điểm, hoặc track trùng chỉ dài 1–2 frame nằm chồng lên một track nhãn khác; không xóa cả track có vật thật.
- **Giới hạn:** 13/30 thao tác xử lý 6/11 episode `LBL` của mẫu. 5 episode còn lại (4 `miss`, 1 `size`) chưa sửa vì chưa đủ căn cứ LiDAR; ví dụ một xe lớn ở xa chưa đo được chiều dài thật. Thao tác số 8 (xóa hộp 0 điểm) vẫn cần loại trừ khả năng vật có thật nhưng mất điểm LiDAR.
- **Điều đã học:** Sửa nhãn phải dựa trên điểm LiDAR, không dựa trên dự đoán v2. Nếu chép kích thước hay hướng của v2 vào nhãn, recall sẽ tăng giả tạo và che mất phần suy giảm do mô hình (18/40 episode trong mẫu được gán MDL). Thứ tự thao tác cũng quan trọng: thêm hoặc bỏ một dòng phía trên lần `split` sẽ làm đổi ID mới của mọi dòng phía sau.
