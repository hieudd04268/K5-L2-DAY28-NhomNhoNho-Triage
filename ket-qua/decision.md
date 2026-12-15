# Quyết định — Nhóm NhomNhoNho

Release = đủ tốt để dùng tiếp; Hold = chưa đủ bằng chứng, nêu phép đo cần làm; Rework = lỗi đã xác nhận, nêu phần phải làm lại và ai làm.

**Tóm tắt:** Rework mô hình v2, Hold bộ nhãn của cả 5 sequence. Chưa thay v1 bằng v2 cho đến khi v2 đạt đủ điều kiện bên dưới.

| Đối tượng (bản mô hình / sequence) | Quyết định | Lý do (kèm số liệu) | Điều kiện / việc cần làm |
| --- | --- | --- | --- |
| Mô hình v2 | **Rework** | Recall gộp giảm từ 83,4% (5683/6816) xuống 79,8% (5438/6816). Class 5 giảm từ 84,5% (441/522) xuống 44,3% (231/522), chiếm 210/245 TP bị mất. IDSW tăng từ 49 lên 94. Hai bản được đo trên cùng bộ nhãn. | Đội mô hình sửa phần phát hiện class 5 và phần giữ ID, rồi đo lại theo điều kiện Release bên dưới. |
| Bộ nhãn sequence_01 | **Hold** | 3 episode LBL trong mẫu, 2 đã sửa (6 thao tác: 1 kích thước, 5 hướng). Recall v1 → v2: 86,1% → 81,2%. | Đội nhãn kiểm 1 episode `miss` còn lại, vật chỉ có trung vị 7 điểm LiDAR nên có thể là SNS. |
| Bộ nhãn sequence_02 | **Hold** | 2 episode LBL trong mẫu, chưa sửa. Recall v1 → v2: 91,5% → 86,3%, giảm nhiều nhất trong 5 sequence. | Đội nhãn kiểm 2 episode `miss`; một track có hướng nhãn nhảy tới 146°. |
| Bộ nhãn sequence_03 | **Hold** | 2 episode LBL trong mẫu, 1 đã sửa (xóa nhãn trùng). Vùng phía trước xe mất điểm LiDAR 13 frame liên tiếp. Recall thấp ở cả hai bản: 75,2% → 71,4%. | Đội nhãn kiểm 1 episode `miss` có hướng nhãn nhảy 62°. Đội cảm biến kiểm đoạn mất điểm; tách đoạn này khi báo cáo recall. |
| Bộ nhãn sequence_04 | **Hold** | 2 episode LBL trong mẫu, cả 2 đã có thao tác sửa. 2 episode PRC là mã tạm, hộp có 0 điểm LiDAR nhưng không sát khoảng đứt. Recall v1 → v2: 78,1% → 75,3%. | Xem lại thao tác số 8 (xóa hộp 0 điểm) để loại trừ khả năng vật có thật nhưng mất điểm LiDAR. Kiểm đồng bộ frame cho 2 episode PRC. |
| Bộ nhãn sequence_05 | **Hold** | 2 episode LBL trong mẫu, 1 đã sửa (4 thao tác: tách, nối track và xóa nhãn trùng). Recall v1 → v2: 85,8% → 84,2%. | Đội nhãn đo chiều dài thật của 1 xe lớn ở xa (khoảng 7 m hay 11 m) trước khi sửa kích thước. |

## Điều kiện Release cho v2

Đo lại v1 và v2 với cùng giao thức (BEV IoU ≥ 0,3, khớp tham lam, không xét class), trên cùng bộ nhãn. Trên bộ nhãn hiện tại, v2 phải đạt đủ các mức của v1:

| Chỉ số | v2 hiện tại | Mức cần đạt |
| --- | --- | --- |
| Recall gộp | 79,8% | ≥ 83,4% |
| Recall class 5 | 44,3% | ≥ 84,5% |
| Recall có trọng số (class 5 = 2, class 1–4 = 1) | 77,3% | ≥ 83,5% |
| IDSW | 94 | ≤ 49 |

Nếu đo trên bộ nhãn đã sửa, dùng kết quả v1 đo lại trên bộ nhãn đó làm mức cần đạt.

## Điều kiện gỡ Hold cho bộ nhãn

1. Có kết quả chất lượng nhãn sau 13 thao tác trong `fixes.csv` và chất lượng không giảm.
2. 5 episode LBL chưa sửa được kiểm lại, có kết luận kèm số đo.
3. v1 và v2 được đo lại trên bộ nhãn đã sửa.

## Giới hạn của quyết định

- Mẫu phân loại gồm 40/1009 episode và ưu tiên loại lỗi, nên chưa đủ chứng cứ để quy phần giảm recall cho từng nguyên nhân.
- Mức giảm của class 5 đã xác nhận bằng số đo, nhưng cơ chế gây ra chưa xác nhận.
- Quyết định về v2 sẽ được xem lại nếu phần giảm ở class 5 không còn khi đo trên bộ nhãn đã sửa.
