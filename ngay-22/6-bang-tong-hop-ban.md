# 6 · Bảng tổng hợp ngắn của cả bàn

> Điền theo [Bài tập 2](../docs/06-table-pattern.md). Cả bàn chốt chung hai phần: **A** tổng hợp theo ngành, **B** kết luận bốn câu hỏi rút ra từ phần A. **Mỗi người** chép cả hai phần vào file này trong repo của mình.

- Bàn số: Bàn không được đánh số, theo bảng tổng hợp của Nguyễn Huy Tấn.
- Thành viên và ngành: Đỗ Thanh Mai — Y tế / symptom checker / health assistant, Nguyễn Huy Tấn — Y tế / symptom checker / health assistant, Vũ Gia Linh — HR / tuyển dụng, Nguyễn Hoàng Huy — Giáo dục / AI tutor.

Tổng hợp từ case 1 của Mai, case 1 của Tấn và nội dung về HR, Giáo dục trong [bảng tổng hợp do Nguyễn Huy Tấn đăng](https://github.com/Besoi2004/K5-Track1-Day22-2A202603925-NguyenHuyTan-AI-Ethics-Safety-Responsible-AI-Law/blob/9fbfc055a8ebbe81602e2506873e8740add5f96b/ngay-22/6-bang-tong-hop-ban.md). Các kết luận dưới đây xét case 1 của từng người.

Phần HR và Giáo dục đã đối chiếu tên vụ việc với [EEOC về iTutorGroup](https://www.eeoc.gov/newsroom/itutorgroup-pay-365000-settle-eeoc-discriminatory-hiring-suit) và [Ofqual về chuẩn hóa điểm](https://www.gov.uk/government/publications/evaluation-of-centre-assessment-grades-and-grading-gaps-in-summer-2020/grading-gaps-in-summer-2020-who-was-affected-by-differences-between-centre-assessment-grades-and-calculated-grades). Bảng trên repo của Tấn liệt kê Tấn, Linh và Huy. Bản ghép có thêm case của Mai đang chờ xác nhận của cả bàn.

## A · Tổng hợp theo ngành

Mỗi ngành trong bàn một dòng; hai người cùng ngành thì gộp chung một dòng. Thêm hoặc xóa dòng cho vừa số ngành.

| Ngành | Mức độ high stakes | Harm hay lặp lại | Layer hay bắt đầu lỗi | Human in the loop hoặc guardrail |
|---|---|---|---|---|
| Y tế / symptom checker / health assistant (Mai, Tấn) | **Cao.** Điểm ưu tiên và cảnh báo AI có thể ảnh hưởng đến thời điểm được chăm sóc và sức khỏe người bệnh. Người bệnh có thể khó yêu cầu xem xét lại nếu không biết AI đã tham gia. | Mất cơ hội nhận hỗ trợ (Optum). Nguy cơ tổn hại thể chất và mệt mỏi vì cảnh báo (Epic Sepsis Model). | Optum: **Model**, có căn cứ về việc chọn chi phí làm mục tiêu dự báo. Epic: **giả thuyết** Model và Safety system, cụ thể là ngưỡng cảnh báo. | Bác sĩ hoặc điều dưỡng đối chiếu với triệu chứng và hồ sơ trước khi hạ mức ưu tiên. Nhân viên y tế có quyền gạt kết quả và cần phản ứng kịp thời với ca nguy cơ cao. |
| HR / tuyển dụng (Linh) | **Cao.** Lọc hồ sơ chi phối cơ hội phỏng vấn. Ứng viên có thể không biết hồ sơ đã được chấm tự động. | Mất cơ hội và tổn hại phẩm giá (iTutorGroup). | **Giả thuyết** Model, cụ thể là logic loại ứng viên theo tuổi. Phần tổng hợp của Tấn chưa xác định được kiến trúc. | HR duyệt hồ sơ bị AI loại trước khi gửi thư từ chối, có quyền sửa quyết định và kiểm tra chênh lệch tỷ lệ qua vòng giữa các nhóm. |
| Giáo dục / AI tutor (Huy) | **Cao** với chấm điểm, xếp loại và phát hiện gian lận vì tác động đến xét tuyển hoặc kỷ luật. **Trung bình** với trợ lý giải bài thường ngày. | Mất cơ hội và tổn hại phẩm giá (Ofqual). | **Model** có căn cứ một phần về cách chuẩn hóa điểm. **Safety system** là giả thuyết về bước chặn hoặc rà soát. | Giáo viên hoặc giám khảo kiểm tra trước khi công bố điểm hoặc áp dụng quyết định có hệ quả. Học sinh có thể yêu cầu người thật xem xét. |

## B · Bốn câu hỏi

| Câu hỏi | Kết luận của bàn | Case dẫn chứng |
|---|---|---|
| Ngành nào high stakes hơn? | Trong các case được so sánh, **Y tế** cần mức thận trọng cao nhất vì mất một cảnh báo có thể làm chậm chăm sóc trong tình huống cấp tính. Các quyết định tuyển dụng và chấm điểm cũng ở mức cao vì ảnh hưởng đến việc làm và xét tuyển. | Epic Sepsis Model (Tấn — Y tế), iTutorGroup (Linh — HR), Ofqual chuẩn hóa điểm A level (Huy — Giáo dục). |
| Harm nào hay lặp lại? | **Mất cơ hội** xuất hiện ở cả ba ngành, qua cơ hội tiếp cận hỗ trợ y tế, phỏng vấn và xét tuyển. Tổn hại phẩm giá cũng được ghi nhận là một dạng rủi ro ở HR và Giáo dục trong bảng tổng hợp đã đối chiếu. | Optum (Mai — Y tế), iTutorGroup (Linh — HR), Ofqual (Huy — Giáo dục). |
| Layer nào hay bắt đầu lỗi? | **Model** xuất hiện trong cả bốn case, với căn cứ rõ ở Optum, căn cứ một phần ở Ofqual và ở mức giả thuyết ở Epic, iTutorGroup. **Safety system** là giả thuyết ở Epic và Ofqual. | Optum (Mai — Y tế), Epic Sepsis Model (Tấn — Y tế), iTutorGroup (Linh — HR), Ofqual (Huy — Giáo dục). |
| Ngành nào cần human-in-the-loop hoặc guardrail chặt hơn? | **Y tế**, nhất là cảnh báo ca cấp tính và quyết định hạ mức ưu tiên. Đội lâm sàng cần có cách phát hiện ca không được AI cảnh báo và rà soát trước khi hạ mức ưu tiên. Trong HR và Giáo dục, mốc duyệt là trước khi gửi quyết định loại hoặc công bố điểm. | Epic Sepsis Model (Tấn — Y tế), Optum (Mai — Y tế), iTutorGroup (Linh — HR), Ofqual (Huy — Giáo dục). |
