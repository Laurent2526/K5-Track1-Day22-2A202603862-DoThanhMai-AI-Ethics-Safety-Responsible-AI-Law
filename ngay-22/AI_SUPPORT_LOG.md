# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm và bạn đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-submission.md#ai-log).

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Đọc đề và chuẩn bị | Codex tóm tắt quy định, đối chiếu thông tin đầu bài và chạy kiểm tra môi trường. | Đã chọn ngành Y tế trong README và yêu cầu thực hiện đến hết bước 3b. | Codex đối chiếu hướng dẫn với đề gốc và rubric. `py check_setup.py` báo `Sẵn sàng`. |
| Snapshot và case 1 | Codex soạn Snapshot, tìm nghiên cứu gốc, viết Brief Case và Harm Map. | Giao Codex soạn bài và yêu cầu mở lại nguồn để đối chiếu từng số liệu. | Codex kiểm lại giai đoạn 2013–2015 ở phần phương pháp, cỡ mẫu 6.079 và 43.539 ở Bảng 1, so sánh 4,8 với 3,8 và mức chênh 26,3% ở phân vị 97 trong phần kết quả và Hình 1A. Đối chiếu Hình 1B và sửa mô tả 17,7% theo điểm gốc, 46,5% theo mô phỏng. |
| Bảng tổng hợp theo bàn | Codex đọc bảng của Tấn, tổng hợp các case và kiểm lại tình trạng xác nhận của bản ghép. | Cung cấp link repo của Tấn và yêu cầu kiểm tra bản của bàn. | Codex xác nhận repo của Tấn vẫn dùng bản đã đối chiếu nhưng danh sách trong đó chưa có Mai. Kiểm tra EEOC và Ofqual để xác thực hai vụ việc. Phần của Linh và Huy vẫn dựa vào bảng của Tấn, chưa có xác nhận chung cho bản ghép. |
| Case 2 | Codex tìm bài kiểm định gốc trên *The BMJ* và soạn Brief Case, Harm Map về Family Doctor. | Yêu cầu soạn case và đối chiếu lại từng số liệu với bài gốc. | Codex kiểm lại thời gian tìm công cụ trong phần phương pháp, thông tin phân luồng ở Bảng 1, 22/41 và 6/12 ở Bảng 4. Ghi rõ 6/12 không đúng mức cấp cứu là phép tính từ số liệu bảng. Các kết quả này thuộc kiểm thử tình huống chuẩn hóa. |
