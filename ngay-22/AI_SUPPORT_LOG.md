# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm và bạn đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-submission.md#ai-log).

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Đọc đề và chuẩn bị | Codex tóm tắt quy định, đối chiếu thông tin đầu bài và chạy kiểm tra môi trường. | Đã chọn ngành Y tế trong README và yêu cầu thực hiện đến hết bước 3b. | Codex đối chiếu hướng dẫn với đề gốc và rubric. `py check_setup.py` báo `Sẵn sàng`. |
| Snapshot và case 1 | Codex soạn Snapshot, tìm nghiên cứu gốc, viết Brief Case và Harm Map. | Đã giao Codex hỗ trợ các phần này. Học viên cần tự đọc lại nguồn và rà soát nhận định trước khi nộp. | Codex đối chiếu Bảng 1 và Hình 1 của bài *Science*, phân biệt tỷ trọng quan sát với kết quả mô phỏng, rồi chạy script kiểm tra hình thức. |
| Bảng tổng hợp theo bàn | Codex đọc bảng tổng hợp do Tấn đăng, gộp hai case ngành Y tế vào cùng dòng và cập nhật bốn kết luận theo case 1. | Cung cấp link repo của thành viên cùng bàn. | Codex đối chiếu README, Snapshot, case 1 của Tấn và bảng tổng hợp tại cùng một commit. Các ghi nhận về Linh và Huy dựa trên bảng của Tấn. |
| Case 2 | Codex tìm bài kiểm định gốc trên *The BMJ* và soạn Brief Case, Harm Map về Family Doctor. | Yêu cầu làm tiếp các phần sau bước 3b. Học viên cần tự đọc lại nguồn và rà soát nhận định trước khi nộp. | Codex kiểm công cụ và các nhóm phân luồng ở Bảng 1, đối chiếu 22/41 và 6/12 ở Bảng 4, rồi ghi rõ đâu là kết quả kiểm thử và đâu là nguy cơ trong sử dụng thực tế. |
