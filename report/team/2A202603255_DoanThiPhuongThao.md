# Báo cáo cá nhân · Day 28

- **MSSV:** 2A202603255
- **Họ và tên:** Doãn Thị Phương Thảo
- **Mã nhóm:** NHOMNHONHO
- **Vai trò:** P1 — Trưởng đánh giá

## Việc đã thực hiện

- T2: chạy `python -m evalkit --metrics all --v1` và `python -m evalkit --metrics all` tại gốc repo; kiểm kết quả gộp và từng sequence theo giao thức BEV IoU ≥ 0,3.
- Ghi lại số hộp nhãn, số hộp dự đoán, TP, recall, precision, IDSW và Frag; tổng hợp tại `ket-qua/metrics_repro.md`.

## Kiểm chứng và điều đã học

Tôi đối chiếu trực tiếp hai bản với thẻ công bố: v1 có recall **83,4% (5683/6816)** và IDSW **49**; v2 có recall **79,8% (5438/6816)** và IDSW **94**. Các số gộp khớp công bố. Recall giảm **245 TP**, tương ứng **3,6 điểm phần trăm**, trong khi số lần đổi ID tăng **45**. Cần so cùng giao thức và tính chỉ số gộp bằng tổng tử số, mẫu số của 5 sequence; không lấy trung bình các recall theo sequence.

Phần T3 (cắt lát), phân loại episode và phản biện chéo sẽ được bổ sung sau khi hoàn thành và kiểm chứng kết quả.
