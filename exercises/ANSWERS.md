# Báo cáo Lab 27 · FinOps cho AI agent

**Nguyễn Lâm Hoàng** · MSSV **2A202603448**

**Khuyến nghị từ dữ liệu mẫu** — Chỉ cascade ở ngưỡng 0,6 vượt qua cả năm kiểm tra của bài 7. Trước khi triển khai, cần đo chi phí chuyển cho nhân viên. Với giả định 1,50 USD/lần ở bài 3, gọi thẳng Sonnet có chi phí thấp nhất.

## Bài 1 · Chi phí trên mỗi ticket giải quyết được

[Đầu ra chương trình](cost_ledger.txt) · Chi phí tính bằng USD cho 100 ticket mỗi cấu hình.

| Cấu hình | Phí model | Phí công cụ | Phí nhân viên | Tổng | Agent giải quyết | USD/ticket giải quyết được |
|---|---:|---:|---:|---:|---:|---:|
| A · Sonnet | 3,00 | 0,20 | 12,00 | 15,20 | 92 | 0,1652 |
| B · Haiku | 0,20 | 0,20 | 45,00 | 45,40 | 70 | 0,6486 |

1. **B rẻ hơn 20 lần mỗi lượt gọi** (0,0005 so với 0,0100 USD) nhưng đắt gấp **3,93 lần** mỗi ticket giải quyết được. B chuyển 30 ticket cho nhân viên, chiếm 45/45,40 ≈ 99,1% tổng phí.
2. Gọi h là phí mỗi lần chuyển. Hai cấu hình hòa vốn khi `(3,20 + 8h)/92 = (0,40 + 30h)/70`, tức **h ≈ 0,08509 USD**. Trên mức này A rẻ hơn.
3. B gọi 400 lần để xử lý thành công 70 ticket, A gọi 300 lần và xử lý thành công 92 ticket. Đếm lượt gọi có thể coi retry là sản lượng. Giá token cũng bỏ qua phí công cụ, nhân viên và số ticket thất bại.

## Bài 2 · Phân bổ chi phí

1. Trong [10 request prod ngày 01/12/2026](showback.md), **acme** đứng đầu với 0,1320 USD (40,8%). Chưa thể kết luận cho cả tháng. Nếu 0,0270 USD chưa rõ tenant của `req-012` thuộc lawfirm, tenant này sẽ đạt 0,1430 USD và vượt acme.
2. Gateway lấy `user_id` từ danh tính đã xác thực (kể cả tài khoản dịch vụ), `feature` từ route và `model` từ quyết định của router. Kiểm tra sau khi bổ sung, trước khi gọi nhà cung cấp. Chỉ từ chối khi vẫn thiếu trường. Hai request 007 và 008 thiếu tag bắt buộc chiếm 5,8% chi phí prod, khác với 8,3% chưa rõ tenant.
3. Bắt đầu bằng **showback** để tenant đối soát trước khi thu phí. Rủi ro là các nhóm ít động lực giảm chi tiêu. Giao người phụ trách từng nhóm và cảnh báo khi vượt ngân sách.

## Bài 3 · Chọn ngưỡng cascade

![Đường Pareto từ dữ liệu mô phỏng](pareto.svg)

1. Với [11 ngưỡng đã quét](pareto.csv), ngưỡng **0,6** chuyển 17,4% ticket sang Sonnet, giải quyết 905/1.000 và đạt yêu cầu 90%. Chi phí mỗi ticket thành công giảm từ 0,008186 xuống 0,001994 USD, tiết kiệm **75,64%** theo số chưa làm tròn.
2. Khi truyền `human_cost_usd=1.5` cho cả `sweep` và `large_only` trên cùng dữ liệu (seed 42), ngưỡng tốt nhất trong cascade tăng lên **1,0**. Số ca chuyển cho nhân viên giảm từ 95 xuống 17, tiết kiệm 117 USD tiền công. Chi phí mỗi ticket thành công giảm từ 0,15945 xuống 0,03454 USD. Gọi thẳng Sonnet còn rẻ hơn, ở mức 0,03413 USD.
3. Khi chỉ tính phí model, **1,0** là ngưỡng duy nhất đắt hơn Sonnet trực tiếp. Cả 1.000 ticket đều trả phí hai model nhưng vẫn chỉ giải quyết được 983 ticket. Phí Haiku làm tổng tăng 5%. Với phí nhân viên 1,50 USD, mọi ngưỡng đã thử đều đắt hơn Sonnet trực tiếp.
4. Kiểm tra lại trên ticket thật có nhãn, tách theo tenant, độ khó và thời gian. Đo độ tin cậy của confidence, tỷ lệ mở lại, phí nhân viên và p95 của độ trễ lẫn thời gian đến token đầu tiên (TTFT). Thử trên một phần nhỏ lưu lượng và đặt điều kiện quay về cấu hình cũ.

## Bài 4 · Prompt caching

1. Với Sonnet, tỷ lệ hòa vốn là **20,83%** cho TTL 5 phút và **51,28%** cho 1 giờ. Chọn 1 giờ khi nhiều lượt dùng lại rơi vào khoảng 5–60 phút và tiền đọc tiết kiệm được bù phí ghi cao hơn. Nếu TTL 5 phút đạt 80% hit thì TTL 1 giờ phải vượt 87,69% để rẻ hơn.
2. Đặt phần ổn định trước giúp dùng chung 8.000 token và đạt **9/10 hit**. Đưa mã đơn lên đầu chỉ còn **2/10 hit** do A1 và B2 lặp lại. Mỗi mã mới đổi khóa ngay từ đầu và phát sinh phí ghi 1,25 lần ở TTL 5 phút.
3. Với 80% hit, chi phí giảm từ 0,02140 xuống 0,01004 USD/request, tương ứng 64.200 xuống 30.120 USD/tháng ở 100.000 request/ngày trong 30 ngày. Output chiếm 0,005/0,01004 ≈ **49,8%**. Có thể rút gọn mẫu trả lời và giới hạn độ dài theo tác vụ, sau đó kiểm tra lại chất lượng.
4. Thí nghiệm tùy chọn trên llama.cpp chưa chạy do chưa có CLI và model GGUF trong môi trường kiểm tra. Kết quả trên là mô phỏng bỏ qua TTL. Để đo TTFT, dùng cùng model và chuỗi mã đơn, xóa cache giữa hai lượt thử, giữ nguyên cấu hình và so sánh p50/p95 riêng cho từng cách sắp xếp.

## Bài 5 · Khi semantic cache trả sai

1. Ở 0,85 có 8 hit trên 16 cặp, trong đó **7/8 sai (87,5%)**. Ví dụ, khách hỏi đơn #48291 có thể nhận vị trí của đơn #48213, vừa sai thông tin vừa có nguy cơ lộ dữ liệu khách khác.
2. Ở 0,95 không cặp nào đạt ngưỡng, kể cả câu hỏi đúng về giao hàng chủ nhật (0,924). Tỷ lệ sai bằng 0 theo quy ước nhưng cache không tiết kiệm lượt gọi nào. Ở 0,85, kiểm tra entity giữ được 1 hit đúng và loại cả 7 hit sai.
3. So sánh tập từ chứa số bỏ sót phủ định, thời điểm viết bằng chữ và vai trò của từng mã khi câu chứa nhiều mã. Ví dụ “đã hoàn tiền” và “chưa hoàn tiền” có thể cùng mã đơn. Cần kiểm tra ý định, quyền truy cập và độ mới của dữ liệu.
4. Nếu chỉ điểm của các câu cùng ý tăng, số hit đúng có thể tăng và kéo tỷ lệ sai xuống. Nếu điểm của các cặp khác mã cũng tăng, số lần trả sai có thể tăng. Cần so sánh cả số hit sai lẫn tỷ lệ trên cùng tập nhãn. Kết quả ở đây dùng trigram ngoại tuyến vì chưa có khóa Gemini.

## Bài 6 · Lấy mẫu log

1. Từ 50.000 log còn **8.538**, giảm **5,86 lần** và giữ đủ **98/98 ERROR**. Có 567/5.000 trace bắt buộc giữ trọn, tương ứng 5.670 log. Riêng phần này đã vượt 10% tổng volume. Với 1 triệu log/ngày, 4 KB/log, phí ước tính giảm từ 2,10 xuống 0,36 USD/ngày.
2. Cùng một bucket giúp giữ nhất quán các bước cùng cấp độ. Trace thường dưới 1% giữ cả INFO và DEBUG, từ 1% đến dưới 10% giữ toàn bộ INFO. Lấy mẫu riêng từng dòng dễ làm mất bước trước và sau một lần gọi công cụ.
3. Khi bắt đầu request, chưa biết tổng độ trễ và chi phí cuối cùng. Head sampling có thể bỏ mất cả chuỗi retry vượt 10 giây hoặc vòng lặp gọi model vượt 1 USD dù không có ERROR. Tail sampling quyết định sau khi có đủ dữ liệu.
4. Tăng tạm tỷ lệ giữ cả trace cho route cần điều tra, giảm tương ứng trên nhóm bình thường khác. Đặt hạn mức theo số event và dung lượng mỗi giờ, tự khôi phục tỷ lệ cũ khi hết thời gian. Luôn ưu tiên nhóm bắt buộc giữ.

## Bài 7 · Kiểm tra trước khi cắt chi phí

[Kết quả CLI và mã thoát](gate_results.txt) · Baseline của bài 7 có eval 0,920 và giá 0,00819 USD/ticket. Đây là điểm eval trong JSON, tách biệt với tỷ lệ giải quyết 98,3% mô phỏng ở bài 3.

| Ứng viên | USD/ticket | Eval | p95 latency (ms) | p95 TTFT (ms) | Kết quả |
|---|---:|---:|---:|---:|---|
| Cascade 0,6 | 0,00199 | 0,905 | 3.900 | 700 | **PASS** |
| Chỉ Haiku | 0,00049 | 0,818 | 1.900 | 300 | FAIL · chất lượng |
| Scale-to-zero | 0,00680 | 0,920 | 9.400 | 8.900 | FAIL · cả hai SLO |
| Mã đơn đứng đầu | 0,00910 | 0,920 | 3.350 | 560 | FAIL · tăng phí |

1. **Chỉ Haiku** rẻ nhất, giảm khoảng 94%. Eval thấp hơn mức sàn 0,90 và giảm 0,102 so với baseline, vượt mức giảm tối đa 0,02.
2. Vẫn tắt máy khi ít lưu lượng, khởi động trước giờ cao điểm và chuyển request đến dịch vụ dự phòng trong lúc model nạp. Tính cả phí dự phòng và đo lại p95 latency ≤ 4.000 ms, TTFT ≤ 800 ms với lưu lượng ban đêm.
3. Đặt mã đơn lên đầu khiến chi phí tăng **11,1%** trong khi chất lượng và độ trễ giữ nguyên. Gate yêu cầu phí giảm thực sự để tránh triển khai thay đổi không đạt mục tiêu tiết kiệm.
4. Chạy gate trong CI trên cùng bộ đánh giá trước khi đổi router, rồi kiểm tra lại trên lưu lượng thử nghiệm trước khi mở rộng. Mã thoát 1 chặn triển khai. Chỉ cho phép ngoại lệ có thời hạn khi người phụ trách dịch vụ và SRE cùng duyệt, ghi lý do và kế hoạch khôi phục.
