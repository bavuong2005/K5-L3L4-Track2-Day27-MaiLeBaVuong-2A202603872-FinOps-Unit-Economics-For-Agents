# Bài làm Ngày 27 · FinOps

Họ tên: Mai Lê Bá Vương

Mã sinh viên: 2A202603872

## Bài 1 · Unit economics

Chi phí tính bằng USD trên 100 ticket, với 1,50 USD mỗi lần chuyển cho nhân viên.

| Cấu hình | USD/call | Chi phí model | Tool | Nhân viên | Tổng | Agent giải quyết | USD/resolved |
|---|---:|---:|---:|---:|---:|---:|---:|
| A · Sonnet | 0,0100 | 3,00 | 0,20 | 12,00 | 15,20 | 92 | 0,1652 |
| B · Haiku | 0,0005 | 0,20 | 0,20 | 45,00 | 45,40 | 70 | 0,6486 |

1. B rẻ hơn 20 lần mỗi call nhưng chi phí trên mỗi ticket agent giải quyết cao gấp 3,93 lần A. Riêng 30 lần chuyển cho nhân viên chiếm 45/45,40 ≈ 99,1% chi phí B.
2. Gọi h là giá mỗi lần chuyển. Từ (3,2 + 8h)/92 = (0,4 + 30h)/70 suy ra 2.200h = 187,2. Hai cấu hình hòa vốn khi h ≈ 0,08509 USD. Trên mức này A rẻ hơn.
3. B gọi model 400 lần, A chỉ gọi 300 lần. Đếm request sẽ ghi nhận thêm hoạt động dù B giải quyết ít hơn 22 ticket. Đơn giá token cũng bỏ qua chi phí tool và nhân viên. Cần chia toàn bộ chi phí, kể cả phần phát sinh trên ticket thất bại, cho số ticket agent giải quyết được.

## Bài 2 · Visibility & attribution

1. Trong [báo cáo prod](showback.md), acme đứng đầu với 0,1320 USD (40,8% trong tổng 0,3237 USD). Còn 0,0270 USD (8,3%) chưa xác định tenant. Nếu toàn bộ thuộc lawfirm thì chi phí của họ đạt 0,1430 USD và thứ hạng đổi. Tỷ lệ chi tiêu thiếu tag bắt buộc là 5,8% do req-007 thiếu user_id và req-008 thiếu feature. Tenant nằm ngoài ba tag bắt buộc.
2. Gateway lấy user_id từ danh tính đã xác thực, feature từ route và model từ kết quả định tuyến. Với tác vụ nền, dùng định danh dịch vụ đã đăng ký. Kiểm tra sau bước bổ sung, chỉ từ chối trước khi phát sinh phí nếu vẫn thiếu một trong ba trường. Theo dõi tỷ lệ thiếu tag theo route.
3. Nên bắt đầu bằng showback để các nhóm đối soát phần chưa phân bổ trước khi tính tiền. Rủi ro là nhóm chưa chịu phí trực tiếp sẽ chậm tối ưu. Có thể giao chủ sở hữu và hạn xử lý cho từng khoản chưa rõ nguồn.

## Bài 3 · Routing & cascade theo Pareto

1. Trên 1.000 ticket với yêu cầu giải quyết ít nhất 90%, [bảng quét 11 ngưỡng](pareto.csv) cho kết quả tốt nhất ở 0,6. Agent giải quyết 90,5%, chuyển 17,4% sang Sonnet. Chi phí mỗi ticket giải quyết được giảm từ 0,008186 xuống 0,001994 USD, tiết kiệm 75,64%.
2. Khi tính thêm 1,50 USD cho mỗi ticket thất bại, ngưỡng tốt nhất trong nhóm cascade là 1,0 với 0,034536 USD/resolved. So với ngưỡng 0,6, số ticket cần người xử lý giảm từ 95 xuống 17, tiết kiệm 117 USD tiền nhân viên. Nếu được chọn cả baseline, gọi thẳng Sonnet rẻ hơn với 0,034127 USD/resolved.
3. Khi chưa tính nhân công, chỉ ngưỡng 1,0 đắt hơn baseline (0,008595 so với 0,008186 USD/resolved). Mọi ticket đều trả phí cả Haiku lẫn Sonnet và đạt cùng tỷ lệ 98,3% như Sonnet. Khi tính nhân công 1,50 USD, cả 11 ngưỡng đều đắt hơn baseline tương ứng.
4. Trước khi triển khai, cần kiểm tra độ tin cậy của confidence theo loại ticket trên dữ liệu thực, đo chi phí nhân viên, tỷ lệ mở lại và p95 latency/TTFT. Chạy canary với một phần lưu lượng và quay lại cấu hình cũ nếu vi phạm SLO.

## Bài 4 · Prompt caching

1. Sonnet hòa vốn khi tỷ lệ hit đạt 20,8% với TTL 5 phút và 51,3% với TTL 1 giờ. Chọn 1 giờ nếu nhiều lượt dùng lại rơi vào khoảng 5–60 phút và chi phí kỳ vọng thấp hơn TTL ngắn sau khi tính phí ghi. Với 100.000 request/ngày trong 30 ngày, TTL 5 phút và hit 80% giảm chi phí từ 64.200 xuống 30.120 USD.
2. Đặt 8.000 token ổn định trước cho 9 hit và 1 miss. Đưa mã đơn lên đầu khiến khóa cache thay đổi ngay từ segment đầu, chỉ còn 2 hit do mã lặp lại. Mỗi lần trong 8 miss vẫn phải ghi prefix với hệ số 1,25 ở TTL 5 phút.
3. Output chiếm 0,00500/0,01004 ≈ 49,8% chi phí mỗi request khi hit 80%. Có thể rút gọn mẫu trả lời, đặt giới hạn token theo tác vụ và kiểm tra lại độ đầy đủ trên tập eval.
4. Mô phỏng trên bỏ qua TTL. Chưa chạy thử nghiệm tùy chọn trên llama.cpp do không tìm thấy llama-cli trong PATH.

## Bài 5 · Semantic-cache trap

1. Với ngưỡng 0,85, có 8 hit trên 16 cặp, trong đó 7 hit sai (87,5%). Ví dụ, hai câu hỏi về đơn #48213 và #48291 đạt độ tương đồng 0,892. Dùng lại câu trả lời có thể tiết lộ vị trí đơn của khách khác. Entity guard giữ 1 hit đúng và loại cả 7 hit sai.
2. Ngưỡng 0,95 cho 0 hit, mất cả cặp hỏi về giao hàng chủ nhật có điểm 0,924. Tỷ lệ sai được quy ước bằng 0 khi mẫu số bằng 0, đồng thời cache không tiết kiệm được lượt gọi nào.
3. Guard so sánh tập token chứa số nên bỏ sót phủ định, ngày viết bằng chữ và địa danh như Hà Nội hay Huế. Cần tách cache theo phạm vi truy cập và tra cứu trực tiếp cho thông tin riêng của từng đơn.
4. Với embedding Gemini, điểm cao hơn có thể giúp nhận ra câu diễn đạt lại nhưng cũng có thể kéo cặp khác mã đơn qua ngưỡng. Cần đo cả hit đúng lẫn hit sai trên cùng tập nhãn. Đây là dự đoán, các số liệu trên dùng embedding offline.

## Bài 6 · Log sampling

1. Giữ 8.538/50.000 log, giảm 5,86 lần và giữ đủ 98/98 ERROR. Mức giảm thấp hơn 10–100 lần vì bất kỳ trace nào chậm, đắt hoặc chứa WARN/ERROR đều được giữ nguyên, kể cả INFO và DEBUG. Với 1 triệu log/ngày, 4 KB/log, chi phí ước tính giảm từ 2,10 xuống 0,36 USD/ngày.
2. Dùng chung bucket theo trace_id giữ quyết định nhất quán trong từng mức log. Trace được chọn ở mức DEBUG (1%) cũng có đủ INFO (10%) để dựng lại diễn biến. Lấy mẫu riêng từng log dễ làm mất các bước liên quan.
3. Head sampling quyết định ngay khi request bắt đầu nên có thể bỏ qua trace sau đó mới vượt 10 giây hoặc 1 USD do retry. Tail sampling đợi kết thúc để xét tổng thời gian, chi phí và lỗi.
4. Tăng tạm tỷ lệ giữ INFO cho route cần điều tra, đặt thời hạn tự khôi phục và hạn mức log/ngày. Bù bằng cách giảm DEBUG ở các route bình thường khác, tiếp tục giữ trọn trace thuộc diện bắt buộc.

## Bài 7 · Cut-validation gate

Baseline có eval 0,920 và chi phí 0,00819 USD/resolved. Gate yêu cầu eval ≥ 0,90, mức giảm ≤ 0,02, p95 latency ≤ 4.000 ms, p95 TTFT ≤ 800 ms và chi phí phải giảm.

| Ứng viên | USD/resolved | Eval | p95 latency / TTFT (ms) | Kết quả | Exit code | Lý do loại |
|---|---:|---:|---:|---|---:|---|
| cut_cascade_th06.json | 0,00199 | 0,905 | 3.900 / 700 | PASS | 0 | — |
| cut_haiku_only.json | 0,00049 | 0,818 | 1.900 / 300 | FAIL | 1 | eval_below_min, eval_regression |
| cut_prefix_order_id_first.json | 0,00910 | 0,920 | 3.350 / 560 | FAIL | 1 | no_savings |
| cut_scale_to_zero.json | 0,00680 | 0,920 | 9.400 / 8.900 | FAIL | 1 | latency_p95, ttft_p95 |

1. Haiku-only rẻ nhất, giảm khoảng 94% chi phí. Eval chỉ đạt 0,818 và giảm 0,102 so với baseline, vi phạm cả hai điều kiện chất lượng.
2. Scale-to-zero tiết kiệm 17% nhưng khởi động nguội làm TTFT vượt xa 800 ms. Có thể tắt máy khi ít tải, chuyển các request đầu sang API dự phòng trong lúc khởi động rồi đo lại cả hai p95 và chi phí gồm phí API.
3. Đưa mã đơn lên đầu làm tăng chi phí khoảng 11% dù chất lượng vẫn đạt. Điều kiện giảm phí ngăn triển khai thay đổi làm tăng độ phức tạp vận hành mà không đạt mục tiêu tiết kiệm.
4. Chạy gate trong CI cho mỗi thay đổi router, cache hoặc cấu hình hạ tầng trước khi triển khai. Exit 1 chặn phát hành. Chỉ cho phép ngoại lệ có thời hạn khi chủ dịch vụ và SRE trực cùng phê duyệt, ghi rõ lý do, người theo dõi và kế hoạch rollback.
