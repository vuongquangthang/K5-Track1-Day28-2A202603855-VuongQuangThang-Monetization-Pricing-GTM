# Trạm 2 · Đếm cái gì (ô 2)

## Chấm hai trục

Theo thực tế hôm nay, không theo kế hoạch.

| Trục | Mức (Thấp / Trung bình / Cao) | Bằng chứng (eval Day 21, log, …) |
|---|---|---|
| Attribution: đo được việc xong là nhờ AI không? | Cao | Với job "hội thoại hoàn thành": log ghi cuộc nào chỉ có trợ lý trả lời và không chuyển người, nên không phải chia công với ai. Với "đăng ký khóa" thì Thấp: tư vấn viên gọi chốt, giáo viên dạy thử, bạn bè giới thiệu đều góp phần |
| Autonomy: AI tự làm từ đầu tới cuối, hay cần người? | Trung bình | Đề bài A: eval và chạy thử cho containment 70% (2.100/3.000 cuộc); 900 cuộc còn lại cần tư vấn viên |

## Hai sản phẩm thật để so

Mình đã xem các trang giá ngày 15/12/2026; giá có thể thay đổi theo thời gian.

| Sản phẩm | Làm việc gì giống bạn | Đơn vị đếm | Giá | Link trang giá | Ngày tra |
|---|---|---|---|---|---|
| Fin (Intercom) | AI trả lời khách qua chat, email; không xong thì chuyển người | Outcome: khách xác nhận xong hoặc không hỏi thêm sau câu trả lời; tối đa 1 lần mỗi hội thoại. Outcome của Fin còn gồm cả một số quy trình kết thúc bằng chuyển người | 0,99 USD / outcome (khoảng 25.740đ) | https://fin.ai/pricing | 15/12/2026 |
| Zendesk AI agents | AI tự giải quyết yêu cầu hỗ trợ trên nền helpdesk | Automated resolution: yêu cầu AI giải quyết xong, không chuyển người; cộng phí ghế nền | 1,50 USD (cam kết trước) hoặc 2,00 USD (trả theo mức dùng) / resolution | https://www.zendesk.com/pricing/ | 15/12/2026 |

Điểm mình rút ra: hai sản phẩm đều gắn phí với một kết quả hoàn tất, nên cách tính này đã được thị trường dùng. Theo [tài liệu Fin](https://www.intercom.com/help/en/articles/8205718-fin-ai-agent-outcomes) mình xem ngày 15/12/2026, không tính cuộc mà AI chỉ hỏi lại rồi khách im lặng. Mình cũng loại trường hợp đó khỏi job tính phí. Giá 5.500đ thấp hơn nhiều so với Fin vì mình lấy lương tư vấn viên trong đề làm mốc, không lấy giá quốc tế làm chuẩn.

## Decision Note (3 câu)

1. Đơn vị chọn: Mình chọn outcome, tính 5.500đ cho hội thoại trợ lý trả lời xong, không chuyển người và không bị hỏi tiếp trong 24 giờ.
2. Attribution và autonomy: Log chỉ ra cuộc nào không có người tham gia nên attribution ở cấp hội thoại là Cao; autonomy ở mức Trung bình vì đề bài cho tỷ lệ tự xử lý 70%.
3. Lý do chọn: Hybrid hoặc usage có thể giảm rủi ro autonomy Trung bình, nhưng outcome không tính ca chưa hoàn tất và chủ trung tâm dễ so với lương ca trực; Fin và Zendesk cũng đã bán theo kết quả.

Vì sao không chọn đơn vị khác:

- **Lịch học thử hoặc đăng ký khóa:** chưa chứng minh được là nhờ trợ lý; phụ huynh nói "bạn tôi giới thiệu" là cãi nhau về hoá đơn. Xem lại sau 6 tháng có log gắn nguồn lịch hẹn.
- **Ghế:** trợ lý làm thay ca trực, không có ai ngồi ghế để đếm.
- **Mỗi cuộc thử:** khách phải trả cả cuộc AI bó tay.

Cái giá của lựa chọn này: mình gánh rủi ro containment. Chi phí một tháng gần như không đổi khi containment tụt, còn doanh thu tụt theo (Trạm 3).

## Nếu chọn hybrid

- Phần nền cố định mua được: Không chọn hybrid. Thay vào đó lọc khách: chỉ nhận trung tâm từ khoảng 1.800 cuộc/tháng, vì dưới mức đó hạ tầng 1.200.000đ kéo biên xuống dưới 60% (`price` H12).
