# Trạm 1 · Ai trả tiền (ô 1)

Mình chọn bài A: trợ lý tư vấn tin nhắn cho trung tâm tiếng Anh. Các con số dưới đây là tình huống của đề, chưa phải dữ liệu từ khách hàng thật.

## Hai câu định vị

| Kiểu | Câu định vị | Túi tiền (phần mềm / nhân sự / vận hành) | Ai duyệt chi | Khách đem bạn ra so với |
|---|---|---|---|---|
| Câu A · công cụ, nền tảng | Nền tảng chatbot AI cho trung tâm tiếng Anh trên Zalo OA và fanpage | Phần mềm | Quản lý vận hành đề xuất, chủ trung tâm ký | Các phần mềm chatbot thuê theo tháng; câu hỏi đầu tiên sẽ là "sao đắt hơn gói chatbot kia?" |
| Câu B · nhận một phần việc đang có người làm | Tư vấn viên trực tin nhắn buổi tối và cuối tuần: trả lời học phí, lịch khai giảng, đặt lịch học thử; ca khó thì chuyển cho người của trung tâm | Nhân sự | Chủ trung tâm (giám đốc), người đang duyệt lương tư vấn viên | Lương 2 tư vấn viên ca tối: 18.000.000đ/tháng |

## Câu được chọn

- Chọn: B
- Lý do theo túi tiền: Mình chọn B vì khoản chi nằm trong ngân sách nhân sự đã duyệt (18 triệu đồng/tháng). Nếu gọi đây là phần mềm chatbot, trung tâm phải mở ngân sách mới và so giá với các chatbot thuê tháng. Mức dự kiến 11,55 triệu/tháng hợp lý hơn khi so trực tiếp với tiền lương ca trực.

## Lần ngược 4 bước

| Bước | Câu trả lời |
|---|---|
| 1. Việc nào | Trả lời tin nhắn tư vấn (học phí, lịch khai giảng, kiểm tra trình độ, đặt lịch học thử) trên Zalo OA và fanpage |
| 2. Hôm nay ai làm | 2 tư vấn viên trực ca tối và cuối tuần; ban ngày là tư vấn viên giờ hành chính |
| 3. Đang tốn bao nhiêu (tiền, giờ công, khách mất) | Hai tư vấn viên × 9 triệu = 18 triệu đồng/tháng cho ca tối và cuối tuần; 45% của 3.000 cuộc (1.350 cuộc) rơi vào khung giờ này. Đề chưa cho biết có bao nhiêu khách mất vì trả lời chậm; cần đo trong tháng đầu |
| 4. Ai duyệt khoản đó | Chủ trung tâm (giám đốc), người ký bảng lương |

## Phạm vi: nói thật

| Việc người đang làm | Sản phẩm nhận / Vẫn để người | Ghi chú |
|---|---|---|
| Trả lời học phí, lịch khai giảng, ca học | Sản phẩm nhận | Chỉ trả lời theo bảng học phí và lịch học trung tâm đã duyệt |
| Hỏi trình độ ban đầu, gợi ý lớp, đặt lịch học thử | Sản phẩm nhận | Gợi ý để xếp lịch, không thay bài kiểm tra trình độ |
| Ca khó, phụ huynh muốn gặp người | Vẫn để người | 30% số cuộc, 900 cuộc/tháng, khoảng 90 giờ công của tư vấn viên trung tâm |
| Khiếu nại, hoàn phí, xin giảm giá | Vẫn để người | Trợ lý không có quyền hứa về tiền |
| Gọi lại chốt đăng ký sau học thử | Vẫn để người | Vì vậy mình không nhận công cho doanh thu khóa học |

Hệ quả phải nói với khách: trung tâm **không** bỏ được hết người. Trợ lý trực mọi giờ, ca chuyển lúc khuya được hẹn tư vấn viên gọi lại sáng hôm sau.

## Định nghĩa một job

- Một job là: hội thoại trợ lý đã trả lời, phụ huynh không hỏi thêm trong 24 giờ và không cần chuyển tư vấn viên.

Không tính tiền: chỉ chào hỏi; trợ lý hỏi lại rồi phụ huynh im lặng (chưa ai được trả lời). Phụ huynh quay lại hỏi tiếp cùng việc trong 24 giờ thì vẫn là một cuộc. Cuộc mà QA xác nhận trả lời sai thì trừ khỏi hoá đơn.

| Phép kiểm | Trả lời |
|---|---|
| Khách có coi đó là giá trị không (không phải "một lần gọi API")? | Có. Mỗi cuộc xong là một phụ huynh đã có câu trả lời mà không ai phải trực: đúng việc trung tâm đang trả lương |
| Đếm tự động được không? Đếm bằng gì? | Được. Log hội thoại có giờ tin nhắn cuối, cờ "đã chuyển người" và loại tin cuối (trả lời hay hỏi lại) |
| Viết thành câu chặt được không? | Được, gồm 3 điều kiện có/không: trợ lý đã trả lời, 24 giờ không hỏi thêm, không chuyển người |
