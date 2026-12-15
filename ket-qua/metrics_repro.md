# Tái lập số liệu — Nhóm NhomNhoNho

Người phụ trách: Doãn Thị Phương Thảo (P1, MSSV 2A202603255).

Lệnh chạy tại thư mục gốc repo:

```powershell
python -m evalkit --metrics all --v1
python -m evalkit --metrics all
```

## Gộp 5 sequence

| Chỉ số | Bản | Đội mô hình công bố | Nhóm đo | Chênh lệch | Tử số / mẫu số | Giải thích |
| --- | --- | ---: | ---: | ---: | --- | --- |
| Recall | v1 | 83,4% | 83,4% | 0,0 điểm % | 5683/6816 hộp nhãn | Khớp công bố |
| Recall | v2 | 79,8% | 79,8% | 0,0 điểm % | 5438/6816 hộp nhãn | Khớp công bố |
| Precision | v1 | 96,8% | 96,8% | 0,0 điểm % | 5683/5869 hộp dự đoán | Khớp công bố |
| Precision | v2 | 95,9% | 95,9% | 0,0 điểm % | 5438/5673 hộp dự đoán | Khớp công bố |
| IDSW | v1 | 49 | 49 | 0 | 49 lần đổi ID (số đếm) | Khớp công bố |
| IDSW | v2 | 94 | 94 | 0 | 94 lần đổi ID (số đếm) | Khớp công bố |
| Frag | v1 | 207 | 207 | 0 | 207 lần phân mảnh (số đếm) | Khớp công bố |
| Frag | v2 | 225 | 225 | 0 | 225 lần phân mảnh (số đếm) | Khớp công bố |

Recall = TP / số hộp nhãn. Precision = TP / số hộp dự đoán. IDSW và Frag là số đếm sự kiện trên track nhãn, cộng qua 5 sequence.

## Theo sequence (v1)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | ---: | ---: | ---: | --- | --- | ---: | ---: |
| sequence_01 | 1662 | 1450 | 1431 | 86,1% (1431/1662) | 98,7% (1431/1450) | 18 | 57 |
| sequence_02 | 1079 | 987 | 987 | 91,5% (987/1079) | 100,0% (987/987) | 0 | 26 |
| sequence_03 | 1155 | 1006 | 869 | 75,2% (869/1155) | 86,4% (869/1006) | 12 | 33 |
| sequence_04 | 1422 | 1125 | 1110 | 78,1% (1110/1422) | 98,7% (1110/1125) | 10 | 50 |
| sequence_05 | 1498 | 1301 | 1286 | 85,8% (1286/1498) | 98,8% (1286/1301) | 9 | 41 |

## Theo sequence (v2)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | ---: | ---: | ---: | --- | --- | ---: | ---: |
| sequence_01 | 1662 | 1378 | 1350 | 81,2% (1350/1662) | 98,0% (1350/1378) | 25 | 62 |
| sequence_02 | 1079 | 941 | 931 | 86,3% (931/1079) | 98,9% (931/941) | 11 | 32 |
| sequence_03 | 1155 | 969 | 825 | 71,4% (825/1155) | 85,1% (825/969) | 22 | 34 |
| sequence_04 | 1422 | 1099 | 1071 | 75,3% (1071/1422) | 97,5% (1071/1099) | 20 | 54 |
| sequence_05 | 1498 | 1286 | 1261 | 84,2% (1261/1498) | 98,1% (1261/1286) | 16 | 43 |

## Nhận xét v1 → v2

| Sequence | TP v1 → v2 | TP giảm | Recall giảm (điểm %) | IDSW v1 → v2 |
| --- | --- | ---: | ---: | --- |
| sequence_01 | 1431 → 1350 | 81 | 4,9 | 18 → 25 |
| sequence_02 | 987 → 931 | 56 | 5,2 | 0 → 11 |
| sequence_03 | 869 → 825 | 44 | 3,8 | 12 → 22 |
| sequence_04 | 1110 → 1071 | 39 | 2,7 | 10 → 20 |
| sequence_05 | 1286 → 1261 | 25 | 1,7 | 9 → 16 |
| Gộp | 5683 → 5438 | 245 | 3,6 | 49 → 94 |

Chênh lệch điểm phần trăm tính từ TP/GT trước khi làm tròn. Recall gộp giảm 245 TP, tương ứng 3,6 điểm phần trăm. Precision gộp giảm từ 96,8% xuống 95,9%; IDSW tăng 45 lần, Frag tăng 18 lần. Sequence 02 giảm recall nhiều nhất theo điểm phần trăm; sequence 01 giảm nhiều TP nhất. Các số trên mô tả suy giảm, chưa đủ để quy toàn bộ chênh lệch cho một nguyên nhân gốc.

## Giao thức đã kiểm

- BEV IoU ≥ 0,3 theo mặc định của `evalkit`.
- Khớp tham lam theo IoU cao nhất; không xét class ở bước khớp.
- Gộp bằng cách cộng TP, số hộp nhãn và số hộp dự đoán của 5 sequence trước khi chia; cộng số sự kiện IDSW và Frag.
- IDSW: số lần pred ID của một track nhãn đổi so với lần khớp gần nhất trước đó (mặc định không bắt buộc hai frame kề nhau). Frag: số đoạn khớp liên tục trừ một trên mỗi track nhãn.
- Tất cả số gộp khớp số công bố ở độ chính xác một chữ số thập phân. Không cần đổi `--iou` hay `--consecutive-idsw` để giải thích chênh lệch.
