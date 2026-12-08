# 4 · Case study 2 — Family Doctor phân luồng sai trong kiểm thử tình huống cấp cứu

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | **Family Doctor**, công cụ kiểm tra triệu chứng trực tuyến trên familydoctor.org (Hoa Kỳ), do American Academy of Family Physicians vận hành [2]. Phiên bản được kiểm thử dùng lưu đồ để đi từ triệu chứng đến chẩn đoán gợi ý và mức chăm sóc [1, Bảng 1]. |
| 2. Thời gian, địa điểm / bối cảnh | Nhóm Semigran tìm các công cụ công khai bằng tiếng Anh từ tháng 6 đến tháng 11/2014, rồi kiểm thử bằng tình huống bệnh nhân chuẩn hóa. Bài kiểm định đăng ngày 08/07/2015. Case này tập trung vào phiên bản Family Doctor của Hoa Kỳ trong nghiên cứu [1]. |
| 3. AI được dùng để làm gì | Công cụ đi theo các nhánh của lưu đồ từ triệu chứng người dùng khai để gợi ý chẩn đoán và mức chăm sóc. Các lựa chọn phân luồng của công cụ gồm đến khoa cấp cứu, đi khám bác sĩ hoặc tự chăm sóc tại nhà [1, Bảng 1]. |
| 4. Vấn đề hoặc sự kiện đáng chú ý | **Đã quan sát trong thử nghiệm:** Family Doctor không khuyến nghị đúng mức cấp cứu trong một số tình huống mà mốc tham chiếu của nghiên cứu xác định cần cấp cứu. **Nguy cơ:** người dùng thật có thể trì hoãn đi khám nếu làm theo khuyến nghị dưới mức cần thiết. Tác giả mô tả nguy cơ bệnh trở nặng khi công cụ bỏ qua nhu cầu cấp cứu [1]. |
| 5. Số liệu có nguồn | **22/41 (54%)** lượt đánh giá có khuyến nghị phân luồng phù hợp, tính trên các tình huống chuẩn hóa được chấm phân luồng cho Family Doctor [1, Bảng 4]. <br> **6/12 (50%)** tình huống cần cấp cứu được công cụ khuyến nghị đúng mức. Từ số liệu đó, lấy **12 − 6** ra **6/12 (50%)** tình huống không nhận khuyến nghị đúng mức cấp cứu [1, Bảng 4]. |
| 6. Nguồn | [1] Hannah L. Semigran, Jeffrey A. Linder, Courtney Gidengil và Ateev Mehrotra, *Evaluation of symptom checkers for self diagnosis and triage: audit study* · *The BMJ* · 08/07/2015 · [Bản xuất bản lưu tại Harvard DASH, xem Bảng 4](https://dash.harvard.edu/server/api/core/bitstreams/7312037d-99f2-6bd4-e053-0100007fdf3b/content). <br> [2] *Copyright & Permissions* · American Academy of Family Physicians · truy cập 08/12/2026 · [Trang xác nhận đơn vị vận hành](https://familydoctor.org/copyright-permissions/). |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận:** Family Doctor đưa ra khuyến nghị đúng mức trong một nửa số tình huống cấp cứu được chấm cho công cụ [1]. <br> **Nhận định của tôi:** khi đầu vào có thể là ca cấp cứu, nên có quy tắc chuyển người dùng đến nhân viên y tế để xác nhận mức khẩn cấp. <br> **Chưa có bằng chứng:** bài báo mô tả lưu đồ nhưng chưa xác nhận công cụ dùng machine learning. Nghiên cứu cũng chưa đo hành vi, thời gian đến viện hay hậu quả trên người dùng thật [1]. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Ngay khi lưu đồ trả về mức chăm sóc sau khi người dùng khai triệu chứng, trước lúc người dùng quyết định có đi cấp cứu hay không [1]. |
| 2. Stakeholder bị ảnh hưởng | Người dùng đang tự kiểm tra triệu chứng, bệnh nhân được người khác tra hộ, người thân ra quyết định chăm sóc, và nhân viên y tế tiếp nhận ca bệnh sau đó. |
| 3. Failure mode | **Lời khuyên gây hại (harmful advice).** Family Doctor đưa ra khuyến nghị đúng mức cấp cứu trong 6/12 tình huống cần cấp cứu được chấm. Khuyến nghị sai mức có thể khiến người dùng đánh giá thấp mức khẩn cấp [1, Bảng 4]. |
| 4. Layer bắt đầu lỗi | **Chưa đủ dữ liệu. Giả thuyết: Model**, cụ thể là quy tắc rẽ nhánh trong lưu đồ phân luồng. Bảng 1 mô tả lưu đồ có đầu ra về mức chăm sóc, còn Bảng 4 cho thấy có phân luồng sai. Bài báo chưa truy được nhánh cụ thể gây lỗi [1]. |
| 5. Harm xảy ra là gì? | **Đã quan sát:** khuyến nghị sai mức trong bài kiểm thử tình huống [1]. <br> **Nguy cơ với người bệnh, kể cả người được tra hộ:** đi cấp cứu muộn nếu dựa vào khuyến nghị sai. <br> **Nguy cơ với người thân:** trì hoãn sắp xếp đưa bệnh nhân đi khám vì hiểu sai mức khẩn cấp. <br> **Nguy cơ với đội y tế:** tiếp nhận bệnh nhân muộn hơn và phải xử lý tình trạng phức tạp hơn nếu bệnh trở nặng. Các hệ quả trên người thật chưa được đo [1]. |
| 6. Harm lens | **Injury (tổn hại thể chất)** nếu bệnh trở nặng vì chậm cấp cứu. **Misinformation (thông tin sai)** ở khuyến nghị về mức khẩn cấp đã quan sát trong kiểm thử. |
| 7. Severity | **Cao đối với nguy cơ.** Phần mở đầu của nghiên cứu nêu rằng nếu người có tình trạng đe dọa tính mạng không được hướng dẫn đi khám, sức khỏe có thể xấu đi và nguy cơ tử vong có thể tăng. Đây là đánh giá hậu quả tiềm tàng [1]. |
| 8. Scale | 41 lượt phân luồng Family Doctor được chấm trong kiểm thử. Trong 12 tình huống cần cấp cứu được chấm, có 6 tình huống không nhận khuyến nghị đúng mức. Đơn vị đo là tình huống chuẩn hóa [1, Bảng 4]. |
| 9. Probability | **50% (6/12)** tình huống cần cấp cứu được chấm cho Family Doctor không nhận khuyến nghị đúng mức trong mẫu kiểm thử. Nghiên cứu chưa đo xác suất người dùng thật bị tổn hại [1, Bảng 4]. |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | **Severity** dựa trên hậu quả tiềm tàng của việc chậm cấp cứu mà nghiên cứu mô tả. **Scale** và **Probability** lấy từ Bảng 4 và chỉ áp dụng cho các tình huống thử nghiệm. Để tính **Frequency**, cần dữ liệu phân luồng sai theo từng khoảng thời gian sử dụng thực tế. Nghiên cứu kiểm thử tình huống chuẩn hóa chưa cung cấp dữ liệu đó [1]. |
