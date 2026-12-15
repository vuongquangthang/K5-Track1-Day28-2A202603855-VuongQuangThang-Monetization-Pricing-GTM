# Trạm 3 · Chi phí và giá (ô 2, phần số)

Các con số lấy từ tab `cost` và `price` trong [`3-cost-price.xlsx`](3-cost-price.xlsx). Các tình huống thử thêm nằm ở vùng nháp `price` G3:H17.

## Sáu con số

| Con số | Giá trị | Ô trong file |
|---|---|---|
| Chi phí mỗi job (chia cho job hoàn thành) | 1.821đ | cost, B40 |
| Giá sàn (3 ×) | 5.462đ / hội thoại | price, B23 (mỗi job) hoặc B24 (mỗi đơn vị tính tiền) |
| Giá trần (cách bạn chọn) | 6.000đ / hội thoại | price, B29 (một tháng) hoặc B30 (mỗi đơn vị tính tiền) |
| Giá bán đề xuất | 5.500đ / hội thoại | price, B6 |
| Biên lãi gộp | 66,9% | price, B21 |
| Ngưỡng sống còn | 57,9% | price, B34 |
| Eval hiện tại | 70% | price, B33 |

**Vì sao mình đề xuất 5.500đ?** Khoảng giá khả thi chỉ từ 5.462đ đến 6.000đ, nên mình chọn mức tròn gần sàn. Ở mức này, phí tháng là 11.550.000đ; cộng khoảng 5.400.000đ tiền xử lý 900 ca chuyển, trung tâm chi tổng cộng 16.950.000đ, thấp hơn 18 triệu tiền lương hiện tại. Nếu bán ở 6.000đ, tổng chi chạm 18 triệu và trung tâm không tiết kiệm được.

**Chỗ yếu:** khoản tiết kiệm chỉ 1.050.000đ/tháng, nên lời chào không thể chỉ là "rẻ hơn người". Phần hơn là trả lời ngay mọi giờ cho cả 3.000 cuộc, trong khi 18.000.000đ hiện chỉ mua ca tối và cuối tuần (1.350 cuộc).

## Số đi kèm

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí AI một job, không cache (USD) | 0,0500 | cost, B19 |
| Chi phí AI một job, có cache (USD) | 0,0258 | cost, B20 |
| Cache tiết kiệm | 48,4% | cost, B21 |
| Tổng chi phí một tháng | 3.823.392đ | cost, B38 |
| Chi phí mỗi job thử | 1.274đ | cost, B39 |

Chi phí tháng gồm bốn phần: API 2.012.400đ, retry 160.992đ, hạ tầng 1.200.000đ và QA nội bộ (HITL) 450.000đ. Nếu lấy 3.000 cuộc ban đầu làm mẫu số thay vì 2.100 cuộc hoàn tất, chi phí/job sẽ bị tính thấp hơn khoảng 30%.

## Biến thể HITL

- Chọn: A
- Lý do (một câu): Nhân viên trung tâm nhận 900 ca chuyển vì họ có quyền chốt học phí và trao đổi trực tiếp với phụ huynh; phía mình chỉ tính 450.000đ QA nội bộ, còn nếu nhận thêm ca chuyển sẽ phát sinh 5.400.000đ/tháng và biên còn 20,1%.

## Giá trần: chọn cách nào

- Lý do chọn: Mình lấy nhân công làm căn cứ cho giá trần vì khoảng 9–12,6 triệu/tháng có thể đối chiếu ngay với bảng lương; cách định giá theo giá trị cho 32,4–81 triệu nhưng chưa chứng minh được học phí tiềm năng là nhờ trợ lý.

## Ngưỡng sống còn

- Một câu: containment phải từ 57,9% trở lên để biên lãi gộp đạt 60%; eval hiện tại 70%, dư 12,1 điểm, nhưng nếu tụt xuống 50% thì biên chỉ còn 53,7% và phải sửa dữ liệu trả lời trước khi nhận thêm khách.

Phép tính: chi phí một tháng không đổi theo containment, doanh thu = 5.500 × 3.000 × containment. Cần doanh thu ≥ 3.823.392 ÷ 40% = 9.558.480đ, nên containment ≥ 9.558.480 ÷ 16.500.000 = 57,9%.

| Nếu … | Biên lãi gộp |
|---|---|
| Containment 60% · 80% · 90% | 61,4% · 71,0% · 74,3% |
| Hạ tầng gấp đôi | 56,5% |
| Chi phí mô hình gấp đôi (gồm retry) | **48,1%** |
| Chỉ bán ca tối và cuối tuần (45% số cuộc) | 54,2% |

Hai điều rút ra: (1) chi phí mô hình là đầu vào nguy hiểm nhất nếu sai 2 lần, nên phải đo token thật ngay tháng 1; (2) phải bán cho trợ lý nhận tin **cả ngày**, buổi tối chỉ là cửa vào, vì bán riêng ca tối thì biên dưới 60%.
