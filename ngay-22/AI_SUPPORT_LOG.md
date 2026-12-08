# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm và bạn đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-submission.md#ai-log).

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Đọc đề và chuẩn bị | Codex tóm tắt quy định trong docs, RUBRIC và SUBMISSION, chạy `check_setup.py`. | Tôi tự chọn ngành Y tế / symptom checker / health assistant và điền mục 1 trong README. | `py check_setup.py` báo `Sẵn sàng`. Tôi đối chiếu tên ngành với danh sách ngành của đề. |
| Snapshot và case 1 (Optum) | Codex soạn nháp Snapshot, tìm bài nghiên cứu gốc của Obermeyer và cộng sự, soạn nháp Brief Case và Harm Map. | Tôi tự chọn case Optum, đọc lại bản nháp và tự sửa câu chữ ở các mục. | Tôi tự mở bài Obermeyer (bản lưu tại FTC) và đối chiếu: cỡ mẫu 6.079 và 43.539 ở Bảng 1; 4,8 so với 3,8 bệnh và mức chênh 26,3% ở phân vị 97 (phần kết quả, Hình 1A); 17,7% và 46,5% ở Hình 1B. Tôi sửa lại cách viết để ghi rõ 46,5% là kết quả mô phỏng, không phải số thực tế. |
| Case 2 (Family Doctor) | Codex tìm bài kiểm định của Semigran và cộng sự trên *The BMJ*, soạn nháp Brief Case và Harm Map. | Tôi tự chọn case Family Doctor để khác sự kiện với case 1, đọc lại và sửa câu chữ. | Tôi tự mở bài Semigran (bản lưu tại Harvard DASH) và đối chiếu 22/41 và 6/12 của Family Doctor ở Bảng 4. Tôi ghi rõ 6/12 tình huống không đúng mức cấp cứu là phép tính 12 − 6 từ bảng, và các số chỉ áp dụng cho tình huống kiểm thử chuẩn hóa. |
| Bảng tổng hợp theo bàn | Codex đọc bảng tổng hợp trên repo của Tấn, ghép thêm case của tôi và kiểm tra vụ iTutorGroup (EEOC), Ofqual qua trang chính thức. | Tôi thảo luận với Tấn, Linh, Huy về case và kết luận của bàn, rồi gửi link repo của Tấn cho Codex. | Phần HR và Giáo dục dựa trên bảng của Tấn. Tôi ghi rõ trong file rằng bản có thêm case của tôi đang chờ cả bàn xác nhận. |
| Rà soát trước khi nộp | Claude Code chạy `kiem_nop_bai.py`, đọc lại bài theo RUBRIC và chỉ ra các chỗ còn thiếu (số bàn, xác nhận của bàn, AI log). | Tôi dùng Claude để rà lại và tự quyết định sửa những chỗ nào. | Script báo `Sẵn sàng nộp`. Tôi sửa AI log cho khớp với việc mình đã làm. |
