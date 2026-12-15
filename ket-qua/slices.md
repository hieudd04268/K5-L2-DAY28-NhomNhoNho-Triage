# Cắt lát recall v1 → v2 — Nhóm NhomNhoNho

Người phụ trách: Doãn Thị Phương Thảo (P1, 2A202603255). Kết quả gộp 5 sequence. Mỗi lát dùng cùng tập hộp nhãn cho v1 và v2; TP là hộp nhãn khớp dự đoán tại BEV IoU ≥ 0,3.

| Lát | Định nghĩa | Recall v1 (TP/GT) | Recall v2 (TP/GT) | Thay đổi |
| --- | --- | --- | --- | --- |
| 0–10 m | Khoảng cách BEV < 10 m | 92,3% (492/533) | 91,2% (486/533) | −1,1 điểm % |
| 10–30 m | Khoảng cách BEV từ 10 đến dưới 30 m | 86,9% (2121/2441) | 79,9% (1950/2441) | −7,0 điểm % |
| ≥ 30 m | Khoảng cách BEV ≥ 30 m | 79,9% (3070/3842) | 78,1% (3002/3842) | −1,8 điểm % |
| Class 5 | Class của hộp nhãn bằng 5 | 84,5% (441/522) | 44,3% (231/522) | −40,2 điểm % |
| < 8 điểm LiDAR | `n_points < 8`, `src=label` | 8,2% (73/888) | 8,0% (71/888) | −0,2 điểm % |
| Gần khoảng đứt | Cách frame đứt dữ liệu không quá 2 frame | 88,5% (1127/1274) | 84,8% (1080/1274) | −3,7 điểm % |
| Đầu sequence | Frame 0–19 | 88,0% (2427/2758) | 83,8% (2310/2758) | −4,2 điểm % |
| Giữa sequence | Frame 20–39 | 83,2% (1808/2174) | 79,2% (1722/2174) | −4,0 điểm % |
| Cuối sequence | Frame 40–59 | 76,9% (1448/1884) | 74,6% (1406/1884) | −2,2 điểm % |

## Nhận xét

Class 5 suy giảm mạnh nhất: 441/522 → 231/522, ít hơn 210 TP. Trong các dải khoảng cách, 10–30 m giảm mạnh nhất: 2121/2441 → 1950/2441, ít hơn 171 TP. Các lát class và khoảng cách có thể chồng nhau, nên không cộng hai số giảm này để quy nguyên nhân.

Lát dưới 8 điểm LiDAR có recall rất thấp ở cả v1 (73/888) và v2 (71/888), nhưng chỉ giảm 2 TP. Số điểm thấp là dấu hiệu cần kiểm tra tiếp, chưa đủ để kết luận nguyên nhân cảm biến.

Theo vị trí, đầu, giữa và cuối sequence giảm lần lượt 117, 86 và 42 TP. Lát gần khoảng đứt giảm 47 TP; cần xem episode và heatmap trước khi kết luận có lỗi quy trình hoặc nhiều track lỗi cùng frame. Mọi lát trong bảng có mẫu số ít nhất 522, không có lát dưới 30 hộp.
