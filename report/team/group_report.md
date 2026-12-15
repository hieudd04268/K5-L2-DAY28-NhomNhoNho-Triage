# Báo cáo gửi đội mô hình — Nhóm NhomNhoNho

Mã nhóm `NHOMNHONHO`. Giao thức: BEV IoU ≥ 0,3, khớp tham lam, không xét class, gộp 5 sequence. Báo cáo chỉ ghi số tổng hợp.

## Kết luận ngắn (2 câu)

Recall v2 giảm 3,6 điểm phần trăm so với v1 trên cùng một bộ nhãn, và class 5 chiếm 210/245 TP bị mất (85,7%), nên nhóm không đồng ý rằng nhãn là nguyên nhân chính. Nhóm đề nghị **Rework v2** ở phần phát hiện class 5 và phần giữ ID, rồi đo lại cả hai bản trên bộ nhãn đã sửa 13 thao tác.

## Suy giảm recall và phân loại nguyên nhân

Recall gộp v1 = 83,4% (5683/6816), v2 = 79,8% (5438/6816). Chênh lệch = −3,6 điểm phần trăm (−245 TP).

| Phần nhãn | Recall v1 | Recall v2 | Thay đổi |
| --- | --- | --- | --- |
| Class 5 | 84,5% (441/522) | 44,3% (231/522) | −40,2 điểm % (−210 TP) |
| Class 1–4 | 83,3% (5242/6294) | 82,7% (5207/6294) | −0,6 điểm % (−35 TP) |

| Nguyên nhân | Số episode trong mẫu v2 | Số đã phân loại dùng làm mẫu số |
| --- | --- | --- |
| MDL | 18 (45,0%) | 40 |
| LBL | 11 (27,5%) | 40 |
| SNS | 6 (15,0%) | 40 |
| PRC | 5 (12,5%) | 40 |

**Giới hạn: chưa đủ chứng cứ để quy phần chênh lệch recall cho từng nguyên nhân.** Mẫu gồm 40/1009 episode và ưu tiên loại lỗi: 24/40 là `id`, `yaw`, `size`, chỉ 14/40 là `miss`. Vì vậy các tỷ lệ trên mô tả mẫu, không đại diện cho toàn bộ lỗi của v2. Một số mã là mã tạm. Muốn quy phần chênh lệch, cần so từng hộp nhãn giữa v1 và v2, rồi phân loại một mẫu ngẫu nhiên trong các hộp v1 khớp mà v2 bỏ sót.

## Căn cứ sửa nhãn

`ket-qua/fixes.csv` có 13/30 thao tác, gắn tag `fixes-d28`, xử lý 6/11 episode LBL trong mẫu.

| Thao tác số | Loại | Lý do và phép đo đã kiểm |
| --- | --- | --- |
| 1 | `set_size` | Nhãn phình tới 6,36 m trong khi đám điểm LiDAR chỉ dài 4,0–4,5 m và rộng 1,4–1,5 m (149–1084 điểm). Đặt lại 4,50 × 1,80 × 1,67 m, bằng kích thước nhãn ở frame trước khi phình. |
| 2 | `set_size` | Diện tích nhãn nhảy 5,7 m² giữa hai frame liền kề dù trung vị có 150 điểm. Đặt lại 4,26 × 1,67 × 1,51 m. |
| 3–7 | `set_yaw` | Nhãn lật 180° ở 5 frame liên tiếp, ngược chiều di chuyển; trung vị 203 điểm. Đảo lại hướng. |
| 8 | `delete_label` | Hộp nhãn có 0 điểm LiDAR ở các frame bị `miss`, cách xe khoảng 14 m. |
| 9 | `delete_label` | Nhãn trùng: hai hộp cùng tâm, 1038 và 1040 điểm; hộp bị xóa chỉ tồn tại 1 frame. |
| 10–12 | `split`, `merge` ×2 | Một track gộp hai vật: vị trí nhảy 8,9 m giữa hai frame. Tách tại điểm nhảy rồi nối từng phần với track nhãn tương ứng. |
| 13 | `delete_label` | Nhãn trùng: hai hộp cùng vị trí, cùng 505 điểm; track bị xóa chỉ dài 2 frame. |

Còn 5 episode LBL (4 `miss`, 1 `size`) chưa sửa vì chưa đủ căn cứ. Mọi chỉ số trong báo cáo đo trên nhãn gốc, trước khi sửa. Phần chất lượng nhãn khôi phục: chờ coach trả kết quả.

## Phát hiện

| # | Nguyên nhân gốc | Bằng chứng (số) | Khuyến nghị | Ưu tiên |
| --- | --- | --- | --- | --- |
| 1 | MDL (cơ chế chưa xác nhận) | Class 5: 441/522 → 231/522, trên cùng hộp nhãn. Dải 10–30 m cũng giảm 171 TP; hai lát chồng nhau nên không cộng. | So dữ liệu huấn luyện, ngưỡng điểm tin cậy và cấu hình class 5 giữa v1 và v2; huấn luyện hoặc chỉnh lại | Cao |
| 2 | MDL (tracker) | IDSW 49 → 94. Trong mẫu, 13/18 episode `id` là MDL; 4 episode đã đối chiếu thì v1 đều giữ nguyên ID. | Kiểm bước liên kết khi hai vật đi song song và khi v2 mất khớp 2–3 frame | Cao |
| 3 | LBL | 11/40 episode: 5 `miss`, 3 `size`, 2 `id`, 1 `yaw`; 6 episode đã có thao tác sửa. | Áp 13 thao tác đã nộp, kiểm 5 episode còn lại, rồi đo lại v1 và v2 trên cùng bộ nhãn mới | Trung bình |
| 4 | SNS | Một vùng phía trước xe ở sequence_03 mất điểm LiDAR 13 frame liên tiếp. Hộp dưới 8 điểm có recall 8,2% (73/888) → 8,0% (71/888), chỉ giảm 2 TP. | Kiểm cảm biến ở đoạn này; báo cáo riêng recall của hộp dưới 8 điểm | Trung bình |
| 5 | PRC (mã tạm) | 5/40 episode, trong đó 2 sát khoảng đứt. Recall gần khoảng đứt giảm 3,7 điểm % (1127 → 1080/1274), phần còn lại giảm 3,6 điểm % (4556 → 4358/5542). | Kiểm đồng bộ frame giữa nhãn và LiDAR ở các hộp không có điểm | Thấp |

Phát hiện 4 và 5 ảnh hưởng đến cả hai bản ở mức gần nhau, nên chưa giải thích được phần giảm từ v1 sang v2.

## Recall có trọng số theo class

Trọng số: class 5 = 2, class 1–4 = 1. Theo ghi nhận ở T4, class 5 là người đi bộ, nhóm dễ bị tổn thương nhất nên bỏ sót có hậu quả nặng hơn. Hai bản dùng cùng bộ trọng số và cùng cách khớp.

| Phiên bản | Tổng trọng số hộp nhãn đã khớp | Tổng trọng số mọi hộp nhãn | Recall có trọng số |
| --- | --- | --- | --- |
| v1 | 5242 × 1 + 441 × 2 = 6124 | 6294 × 1 + 522 × 2 = 7338 | 83,5% |
| v2 | 5207 × 1 + 231 × 2 = 5669 | 6294 × 1 + 522 × 2 = 7338 | 77,3% |

Mức giảm tăng từ 3,6 điểm phần trăm (recall thường) lên 6,2 điểm phần trăm. Nếu đặt trọng số class 5 = 3, mức giảm là 8,5 điểm phần trăm (6565 → 5900 trên 7860), nên kết luận không đổi. IDSW báo riêng: v1 = 49, v2 = 94, tăng 45 lần.

## Quyết định: Rework — điều kiện: class 5 và IDSW trở lại ít nhất bằng v1

| Đối tượng | Quyết định | Điều kiện |
| --- | --- | --- |
| Mô hình v2 | **Rework** | Đội mô hình sửa, rồi đo lại cùng giao thức: recall class 5 ≥ 84,5%, recall gộp ≥ 83,4%, IDSW ≤ 49 |
| Bộ nhãn 5 sequence | **Hold** | Đội nhãn áp 13 thao tác, kiểm 5 episode LBL còn lại và các mã tạm; sau đó đo lại cả v1 và v2 |

Chi tiết trong `ket-qua/decision.md`.
