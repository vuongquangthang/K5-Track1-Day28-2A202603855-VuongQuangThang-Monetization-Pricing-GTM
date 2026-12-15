# Trạm 5 · Vì sao họ tin (ô 4)

Người duyệt mua: chủ trung tâm, có thể kèm người phụ trách máy tính hoặc kế toán. Các cam kết dưới đây là bản nháp sẽ đưa vào hợp đồng; phần nào chưa có thật đều ghi rõ.

## Ba câu người duyệt mua luôn hỏi

### 1. AI có bịa không, nói sai với khách thì sao?

Có thể sai. Theo số của đề bài, 70% số cuộc trợ lý tự trả lời xong; con số này **không** có nghĩa là 70% câu trả lời đúng, và tỷ lệ trả lời sai thì chúng tôi chưa đo riêng (xem bảng dưới).

Đề xuất cách chặn: trợ lý chỉ báo học phí, lịch khai giảng theo bảng trung tâm duyệt; nếu thiếu thông tin thì nói chưa rõ và chuyển tư vấn viên. Trợ lý không hứa giảm giá, hoàn phí hay cam kết đầu ra. Mục tiêu kiểm tra 5% số cuộc mỗi tháng (150 cuộc), nhưng quy trình này chưa được chạy thử.

Nếu phát hiện trả lời sai: đề xuất báo trung tâm trong 1 ngày làm việc, gửi nội dung liên quan để trung tâm đính chính với phụ huynh và không thu phí cuộc đó. Nút tắt cần hoạt động ngay từ phía trung tâm. Mức bồi thường nếu báo sai học phí chưa thống nhất; phải chốt bằng hợp đồng trước khi nhận khách.

### 2. Dữ liệu có bị dùng để huấn luyện mô hình không?

Điều khoản đề xuất: không dùng tin nhắn, tên, số điện thoại phụ huynh hoặc thông tin học sinh để huấn luyện mô hình. Chỉ xử lý dữ liệu cần thiết để trả lời, kiểm tra chất lượng và lập báo cáo cho đúng trung tâm; điều khoản này phải được xác nhận với nhà cung cấp trước khi ký hợp đồng.

Tin nhắn có thể đi qua nhà cung cấp mô hình bên ngoài. Hiện **chưa chốt nhà cung cấp**, nên chưa thể xác nhận nơi lưu trữ hay chính sách huấn luyện của họ; phải hoàn thành việc rà soát và công khai trước khi thử với dữ liệu thật. Dự kiến che số điện thoại trước khi gửi. Đề xuất lưu log có nội dung tối đa 90 ngày để kiểm tra chất lượng, rồi xoá hoặc khử định danh; yêu cầu xoá dữ liệu cá nhân được xử lý trong 7 ngày. Đây là chính sách dự kiến, chưa phải quy trình đã vận hành.

### 3. Công ty bạn ngừng hoạt động thì dữ liệu ở đâu, lấy lại thế nào?

Zalo OA và fanpage vẫn do trung tâm sở hữu. Nếu ngừng dịch vụ, trung tâm có thể gỡ quyền kết nối và để tư vấn viên tiếp tục trả lời trên các kênh đó.

Đề xuất cho phần dữ liệu nằm ở dịch vụ (log, lịch học thử, bộ câu trả lời đã duyệt): cho trung tâm tải CSV theo yêu cầu; khi chấm dứt, báo trước 60 ngày, bàn giao trong 7 ngày, xoá dữ liệu trong 30 ngày và gửi xác nhận xoá. Chỉ đưa các mốc này vào hợp đồng sau khi đã thử quy trình và xác nhận khả năng thực hiện.

## Bộ bằng chứng

Các bài Day 21–27 của tôi làm cho sản phẩm khác (đặt vé nhà xe, tuyển dụng, nhập hoá đơn, ghi biên bản họp). Phương pháp dùng lại được, kết quả thì không, nên chỉ ghi `Đã có` khi tài liệu nói về đúng sản phẩm này.

| Tài sản | Trả lời câu gì | Nguồn trong khóa | Trạng thái | Nội dung cụ thể, hoặc người làm + deadline |
|---|---|---|---|---|
| Báo cáo eval | Tỷ lệ trả lời đúng là bao nhiêu, trường hợp nào phải chuyển người | Day 21 | Chưa có | Hiện chỉ có containment 70% trong đề, chưa có tỷ lệ sai. Dự kiến tạo bộ 100 cuộc hội thoại giả lập, gồm câu hỏi ngoài bảng giá và yêu cầu giảm giá. Người dự kiến phụ trách: Vương Quang Thắng · hạn đề xuất: 05/01/2027 |
| Rủi ro và trách nhiệm | Ai xử lý khi trợ lý sai, ai có quyền dừng | Day 22 | Chưa có | Bản nháp đề xuất nút tắt ở phía trung tâm; còn thiếu bảng phân định trách nhiệm và mức bồi thường. Người dự kiến phụ trách: Vương Quang Thắng · hạn đề xuất: 08/01/2027 |
| Chuỗi cổng, luật dừng | Khi có lỗi thì quay về xử lý thủ công ra sao | Day 23 | Chưa có | Luật dự kiến: nếu containment dưới 58% trong 2 tuần, hoặc có một lần báo sai học phí chưa rõ nguyên nhân, thì chuyển toàn bộ cuộc sang người. Cần thử thao tác tắt trước. Người dự kiến phụ trách: Vương Quang Thắng · hạn đề xuất: 12/01/2027 |
| Kinh tế đơn vị | Bạn có sống đủ lâu để phục vụ tôi không | Day 24, Trạm 3 hôm nay | Đã có | `3-cost-price.xlsx`: chi phí 1.821đ, giá 5.500đ, biên lãi gộp 66,9%, ngưỡng containment 57,9%. Chưa gồm lương đội ngũ và chi phí cố định công ty |
| Operating dashboard | Có chỉ số nào báo sớm khi dịch vụ xuống chất lượng | Day 27 | Chưa có | Dự kiến dựng theo khuôn Day 27 với 4 số: containment, token mỗi cuộc, thời gian chờ và số cuộc trả lời sai. Người dự kiến phụ trách: Vương Quang Thắng · hạn đề xuất: 15/01/2027 |
| Báo cáo cho người giữ tiền | Họ thấy giá trị bằng ngôn ngữ của họ | Hôm nay | Đã có | Mẫu 4 con số ở mục dưới, điền bằng số của đề; bản số thật đầu tiên sau tháng chạy thứ nhất |

## Báo cáo tháng gửi người giữ tiền

| Con số | Giá trị mẫu một tháng | Vì sao người giữ tiền quan tâm |
|---|---|---|
| Phụ huynh được trả lời xong mà không cần người trực | 2.100 cuộc, khoảng 945 cuộc buổi tối và cuối tuần (giả định tỷ lệ xong như nhau mọi giờ) | Biết phần việc nào đã rời khỏi ca trực |
| Lịch học thử đặt qua trợ lý | 180 lịch; nếu 30% đăng ký là 54 học viên, học phí 324 triệu | Nhìn thấy đầu vào doanh thu. Đây là số ước tính, không phải doanh thu do trợ lý tạo ra |
| Tổng chi cho việc trả lời tin nhắn | 11.550.000đ phí + khoảng 5.400.000đ công xử lý ca chuyển = 16.950.000đ, so với 18.000.000đ lương ca tối | So thẳng với bảng lương |
| Cuộc chuyển tư vấn viên | 900 cuộc, khoảng 90 giờ công | Biết còn cần giữ bao nhiêu người, và có ai bị bỏ quên không |
