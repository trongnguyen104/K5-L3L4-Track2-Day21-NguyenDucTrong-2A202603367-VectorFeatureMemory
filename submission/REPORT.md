# BÁO CÁO LAB 21
## Tra cứu giao dịch tương tự trong luồng phê duyệt thẻ

**Họ và tên:** Nguyễn Đức Trọng  
**MSSV:** 2A202603367  

**Máy đo:** CPU: [bổ sung từ máy thực nghiệm] · Số lõi: [bổ sung] · RAM: [bổ sung] · Hệ điều hành: Windows [bổ sung phiên bản] · Compose: [xác nhận compose.yaml hoặc compose.small.yaml].

---

# Phần A. Ngân sách SLO

## A1. Phân bổ ngân sách độ trễ

Luồng phê duyệt thẻ cần hoàn thành trong ngân sách độ trễ tổng thể 100 ms. Tôi đề xuất phân bổ ngân sách như sau:

| Bước trong luồng phê duyệt | Ngân sách (ms) | Lý do |
|---|---:|---|
| Tiếp nhận và xác thực yêu cầu | 10 | Kiểm tra cấu trúc, định danh và tính hợp lệ của giao dịch |
| Truy xuất đặc trưng giao dịch | 15 | Lấy dữ liệu khách hàng và đặc trưng phục vụ đánh giá |
| Tra cứu vector tương tự | ≤ 25 | Giới hạn p99 theo yêu cầu của bài lab |
| Đánh giá rủi ro và luật nghiệp vụ | 25 | Kết hợp kết quả tương tự với các luật phát hiện gian lận |
| Tổng hợp quyết định và phản hồi | 15 | Tạo kết quả phê duyệt, từ chối hoặc chuyển kiểm tra thủ công |
| Dự phòng hệ thống và truyền nhận | 10 | Dành cho dao động mạng, lập lịch và xử lý phụ trợ |
| **Tổng** | **100** | |

Đây là ngân sách thiết kế, không phải kết quả đo từng thành phần.

SLO cần đặt trên p99 thay vì chỉ dùng trung bình vì độ trễ trung bình có thể che giấu các yêu cầu bị chậm bất thường. Trong hệ thống thanh toán, một tỷ lệ nhỏ giao dịch có độ trễ cao vẫn có thể làm tăng thời gian chờ của khách hàng, gây timeout hoặc làm ùn tắc hàng đợi. p99 phản ánh tốt hơn trải nghiệm của nhóm yêu cầu chậm nhất.

## A2. Exact search trên PaySim

Kết quả exact search cần lấy từ dòng `index=none` trong `results/fraud.csv`.

- p50: **[điền giá trị từ dòng index=none] ms**.
- p99: **[điền giá trị từ dòng index=none] ms**.

Ở quy mô dữ liệu PaySim của bài lab, exact search vẫn là đường đối chứng quan trọng vì cho kết quả chính xác và không có sai số xấp xỉ. Chỉ nên chuyển sang ANN khi số lượng vector, tải truy vấn hoặc yêu cầu độ trễ khiến exact search không còn đáp ứng SLO. Không thể suy ra một ngưỡng số lượng giao dịch bắt buộc dùng ANN nếu chưa có benchmark tại nhiều quy mô dữ liệu.

## A3. Ramp test và định luật Little

Kết quả đầu gối (knee) cần trích từ `results/ramp.csv` và `results/ramp.png`:

- Cấu hình bắt đầu xuất hiện đầu gối: **[điền engine và tham số]**.
- Mức tải tại đầu gối: **[điền QPS]**.
- p99 tại điểm đó: **[điền ms]**.

Kiểm tra định luật Little:

\[
L = \lambda W
\]

Trong đó:
- \(L\): số yêu cầu trung bình đang được xử lý.
- \(\lambda\): throughput (QPS).
- \(W\): thời gian xử lý trung bình tính bằng giây.

Trong kết quả benchmark, trường `littles_L` được tính bằng `qps × mean_ms / 1000` và cần được so sánh với `conc`. Ví dụ, lần churn PostgreSQL có `littles_L = 15.99`, gần với concurrency 16, cho thấy quan hệ tải và thời gian chờ phù hợp với định luật Little.

Số replica để phục vụ 2.000 TPS giờ cao điểm:

\[
N = \left\lceil \frac{2000}{QPS_{\text{an toàn mỗi replica}}} \right\rceil
\]

Cần sử dụng QPS tại điểm còn đáp ứng p99, recall và các SLO khác, không dùng throughput cực đại khi hệ thống đã qua đầu gối. **Chưa đủ dữ liệu ramp để đưa ra số replica đáng tin cậy.**

---

# Phần B. Index và đánh đổi

## B1. So sánh cấu hình index

Các số liệu dưới đây lấy từ kết quả Part A và trạng thái build đã quan sát. Những trường không có số liệu xác nhận được để trống, không nội suy.

| Engine | `--opt` | Build (s) | Dung lượng (MB) | RAM (MB) | `--set` đạt recall ≥ 0,90 | Recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| pg-hnsw | mặc định | 204,1 | 371,1 | 883,0 | `ef_search=20` | 0,9046 | 1.169,8 |
| pg-vchordrq | mặc định | [bổ sung] | [bổ sung] | [bổ sung] | `probes=10` | 0,9044 | 592,6 |
| qd-int8 | mặc định | [bổ sung] | 402,0 | 551,0* | `ef=64` | 0,9467 | 510,8 |

\* RAM 551 MB là số liệu trạng thái Qdrant tại thời điểm kiểm tra build, không phải RAM đo đồng thời với lượt sweep.

Nguồn số liệu:
- PostgreSQL HNSW: `results/state.json`, `results/sweep.csv`, cấu hình `ef_search=20`.
- VectorChordRQ: `results/sweep.csv`, cấu hình `probes=10`.
- Qdrant INT8: `results/state.json`, `results/sweep.csv`, cấu hình `ef=64`.

`results/pareto.png` cần được đặt kèm báo cáo sau khi xác nhận file thực tế.

**VectorChord so với HNSW:** VectorChordRQ sử dụng cơ chế residual quantization và tham số `probes` để điều khiển mức tìm kiếm. Trong sweep, `probes=10` đạt recall 0,9044 với QPS 592,6, thấp hơn HNSW tại `ef_search=20` (QPS 1.169,8). Vì vậy, không thể kết luận VectorChord nhanh hơn HNSW chỉ dựa trên dung lượng hoặc loại index; cần so sánh đồng thời thời gian build, dung lượng, RAM, recall và p99.

**Halfvec:** Chưa có số liệu build và dung lượng `pg-halfvec` được cung cấp trong kết quả hiện tại nên không đưa ra tỷ lệ giảm dung lượng. Về nguyên lý, halfvec dùng biểu diễn 16-bit thay cho float32 32-bit, làm giảm kích thước phần vector lưu trữ. QPS có thể tăng do giảm lưu lượng đọc và áp lực bộ nhớ, nhưng hiệu quả thực tế phụ thuộc CPU, cache, index và chi phí chuyển đổi kiểu dữ liệu.

## B2. Độ ổn định qua các lần chạy

Yêu cầu ba lần chạy lại cùng một điểm:

- Cấu hình: **[điền cấu hình đã chạy lặp]**.
- QPS từng lần: **[điền từ results]**.
- Recall từng lần: **[điền từ results]**.

Chưa có đủ dữ liệu ba lần chạy lặp trong thông tin kết quả hiện tại để tính độ dao động hoặc xác định khác biệt tối thiểu đáng tin giữa hai cấu hình. Khi so sánh, cần chạy cùng engine, cùng dữ liệu, cùng concurrency và cùng điều kiện máy; chênh lệch nhỏ hơn độ dao động giữa các lần chạy không nên xem là cải thiện có ý nghĩa.

## B3. Đánh giá PaySim

Một số kết quả đã ghi nhận trong `results/fraud.csv`:

| Index | Tham số | Recall@k | Fill | Catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| HNSW m=16, ef_construction=64 | `ef_search=5` | 0,4910 | [bổ sung] | 0,8964 | 0,9682 | 5,172 |
| HNSW m=16, ef_construction=64 | `ef_search=10` | 0,9749 | [bổ sung] | 0,8895 | 0,9787 | 5,650 |
| HNSW m=16, ef_construction=64 | `ef_search=20` | 0,9777 | [bổ sung] | 0,8900 | 0,9789 | 5,837 |
| HNSW m=16, ef_construction=64 | `ef_search=40` | 0,9801 | [bổ sung] | 0,8904 | 0,9791 | 6,523 |
| HNSW m=16, ef_construction=64 | `ef_search=100` | 0,9829 | [bổ sung] | 0,8909 | 0,9794 | 9,930 |
| HNSW m=4, ef_construction=16 | `ef_search=5` | 0,4334 | [bổ sung] | 0,8586 | 0,9619 | 5,237 |
| IVFFlat, lists=265 | `probes=1` | 0,8759 | [bổ sung] | 0,8937 | 0,9770 | 4,124 |
| IVFFlat, lists=265 | `probes=2` | 0,9792 | [bổ sung] | 0,8911 | 0,9795 | 6,253 |
| IVFFlat, lists=265 | `probes=4` | 1,0000 | [bổ sung] | 0,9980 | 0,9796 | 6,580 |
| IVFFlat, lists=265 | `probes=8` | 1,0000 | [bổ sung] | 0,9999 | 0,9796 | 5,339 |
| IVFFlat, lists=265 | `probes=32` | 1,0000 | [bổ sung] | 1,0000 | 0,9796 | 18,642 |

### B3a. Fill nhỏ hơn 1

Fill nhỏ hơn 1 cho thấy số kết quả trả về sau bước lọc không đủ so với số lượng kết quả mong muốn. Với ANN kết hợp filter, một phần ứng viên gần nhất có thể không thuộc tập dữ liệu thỏa điều kiện lọc. Trường hợp này không nhất thiết phát sinh exception; truy vấn vẫn có thể chạy thành công nhưng trả thiếu kết quả.

Trong production cần theo dõi fill rate, số kết quả trả về trên số kết quả yêu cầu, recall sau filter, tỷ lệ truy vấn thiếu kết quả và p99. Chỉ kiểm tra exception là chưa đủ để phát hiện suy giảm chất lượng.

### B3b. Recall và catch@1%

Ở HNSW m=16, ef_search=5 có recall 0,491 và catch@1% 0,8964. Khi tăng ef_search lên 10, recall tăng lên 0,9749 nhưng catch@1% giảm nhẹ xuống 0,8895. Điều này cho thấy recall của hàng xóm gần nhất không đồng nghĩa trực tiếp với khả năng bắt gian lận.

Ở HNSW m=4, ef_search=5, recall là 0,4334 và catch@1% là 0,8586. So với HNSW m=16 tại ef_search=5, cả recall và catch@1% đều thấp hơn. Mạng đồ thị nhỏ hơn làm giảm khả năng duy trì tập ứng viên gần nhất, ảnh hưởng đến chất lượng tìm kiếm.

### B3c. Exact và ANN ở quy mô 100 triệu giao dịch

Exact search là đối chứng chính xác nhưng chi phí tính toán tăng theo số vector cần so sánh. Ở quy mô 100 triệu giao dịch, việc quét và tính khoảng cách với toàn bộ vector có thể không còn phù hợp với ngân sách p99 và throughput của luồng phê duyệt thời gian thực. ANN giảm số ứng viên phải xét, đổi lại có sai số recall và cần giám sát chất lượng.

Quyết định triển khai ANN phải dựa trên benchmark ở đúng quy mô dữ liệu và tải mục tiêu, không chỉ ngoại suy từ PaySim.

### B3d. Độ trôi theo tuần và luật độ tươi

Dữ liệu giao dịch thay đổi theo thời gian: hành vi khách hàng, mô hình gian lận và phân bố vector có thể trôi theo tuần. Vì vậy, cần đo recall và catch@1% trên các cửa sổ dữ liệu theo thời gian, theo dõi tuổi của vector và đặt ngưỡng độ tươi.

**Chưa có số đo độ trôi theo tuần trong dữ liệu đã cung cấp**, do đó không kết luận tốc độ suy giảm hoặc đặt ra một thời hạn cập nhật cụ thể.

---

# Phần C. Lọc theo chi nhánh và RLS

## Kết quả branch benchmark

| Chi nhánh (tỉ lệ) | Chế độ | Fill | Recall | p99 (ms) | foreign_rows | Plan |
|---|---|---:|---:|---:|---:|---|
| Branch 1 (9,78%) | post-filter | 0,392 | 0,384 | [bổ sung] | 0 | [bổ sung] |
| Branch 1 (9,78%) | iterative-strict | [bổ sung] | 0,9567 | [bổ sung] | 0 | [bổ sung] |
| Branch 1 (9,78%) | iterative-relaxed | [bổ sung] | 0,9640 | [bổ sung] | 0 | [bổ sung] |
| Branch 1 (9,78%) | exact-btree | [bổ sung] | 1,0000 | [bổ sung] | 0 | B-tree |
| Branch 18 (1,04%) | post-filter | 0,046 | 0,0463 | [bổ sung] | 0 | [bổ sung] |
| Branch 18 (1,04%) | iterative-strict | [bổ sung] | 0,9463 | [bổ sung] | 0 | [bổ sung] |
| Branch 18 (1,04%) | iterative-relaxed | [bổ sung] | 0,9740 | [bổ sung] | 0 | [bổ sung] |
| Branch 18 (1,04%) | exact-btree | [bổ sung] | 1,0000 | [bổ sung] | 0 | B-tree |
| Branch 95 (0,20%) | exact-btree | [bổ sung] | 1,0000 | [bổ sung] | 0 | B-tree |
| Branch 95 (0,20%) | Qdrant | [bổ sung] | 1,0000 | [bổ sung] | 0 | Payload index |

Nguồn: `results/branch.csv`. File có một dòng bị nối lỗi ở khu vực iterative-strict của branch95; cần đối chiếu dữ liệu gốc trước khi trích dẫn chi tiết dòng đó.

## C1. Fill kỳ vọng và kiểm thử dòng lạ

Với post-filter, số ứng viên ANN được lấy trước rồi mới lọc theo branch_id. Có thể ước lượng fill kỳ vọng bằng:

\[
fill \approx ef\_search \times share_{\text{branch}}
\]

Khi tỷ lệ chi nhánh nhỏ, số ứng viên thuộc chi nhánh đó giảm mạnh. Kết quả branch18 có tỷ lệ 1,04%, fill post-filter chỉ 0,046 và recall 0,0463. Điều này cho thấy post-filter không bảo đảm đủ kết quả.

`foreign_rows = 0` chỉ chứng minh không quan sát thấy dòng khác chi nhánh trong lần kiểm thử đó. Nó không chứng minh mọi đường truy cập đều an toàn, đặc biệt khi có connection pooling, view, SECURITY DEFINER hoặc quyền BYPASSRLS.

## C2. Planner và exact-btree

Ở chi nhánh rất nhỏ, exact-btree có thể hiệu quả hơn ANN vì tập dữ liệu sau lọc nhỏ, có thể lấy đúng các dòng thuộc chi nhánh rồi sắp xếp theo khoảng cách. Với branch18, Qdrant có 1.864 điểm, thấp hơn ngưỡng full-scan threshold khoảng 2.560 điểm nên payload-index có thể thực hiện tìm kiếm chính xác.

Quy tắc lựa chọn đường truy vấn nên dựa trên kích thước tập dữ liệu sau filter:
- Chi nhánh lớn: ANN kết hợp iterative scan.
- Chi nhánh nhỏ: cân nhắc B-tree filter trước rồi exact sort.
- Luôn xác minh execution plan thực tế bằng EXPLAIN, không chỉ dựa vào cấu hình index.

## C3. Iterative-strict và iterative-relaxed

`iterative-strict` tiếp tục quét theo điều kiện lọc nghiêm ngặt để tìm đủ ứng viên hợp lệ, nhờ đó tránh trả kết quả sai thứ tự do các ứng viên không thỏa filter.

`iterative-relaxed` có thể cải thiện recall và hiệu quả tìm kiếm, nhưng kết quả có thể không còn được sắp xếp toàn cục chính xác theo khoảng cách. Vì vậy, cần sắp xếp lại ở lớp truy vấn bên ngoài sau khi đã áp dụng điều kiện lọc.

Trong benchmark, branch18 có recall 0,9463 ở iterative-strict và 0,9740 ở iterative-relaxed.

## C4. Kiểm thử leak và RLS

Các phép thử trong kết quả leak cần được hiểu theo mục đích kiểm thử: một số phép thử cố ý tạo ra đường truy cập không an toàn để xác nhận hệ thống phát hiện được lỗ hổng.

| Phép thử | Số dòng thấy | Dòng chi nhánh khác | Ý nghĩa |
|---|---:|---:|---|
| Analyst có `SET LOCAL branch` | 1.864 | 0 | Cô lập đúng trong transaction |
| Analyst quên branch | 0 | 0 | Fail-closed |
| Pooled connection giữ `SET` cấp session | 17.605 | 17.605 | Phát hiện rò rỉ session state |
| View `security_invoker=false` | 180.000 | 178.136 | View có thể bỏ qua ngữ cảnh quyền của người gọi |
| View `security_invoker=true` | 1.864 | 0 | Quyền được áp dụng theo caller |
| SECURITY DEFINER top-k | 10 | 8 | Hàm chạy với quyền chủ sở hữu gây lộ dữ liệu |
| SECURITY INVOKER top-k | 2 | 0 | Hàm chạy theo quyền người gọi |
| Role `BYPASSRLS` | 180.000 | 178.136 | Vai trò có thể vượt RLS |

Nguồn: các file `results/leak-*.json`.

Các biện pháp khắc phục và kiểm thử CI:
1. **Session state:** dùng `SET LOCAL` trong transaction thay vì `SET` cấp session; kiểm thử tái sử dụng cùng connection với hai branch khác nhau.
2. **View:** bật `security_invoker=true`; kiểm thử view bằng tài khoản analyst và xác nhận không thấy dòng ngoài branch.
3. **SECURITY DEFINER:** tránh dùng nếu không cần thiết; ưu tiên SECURITY INVOKER và kiểm thử top-k bằng tài khoản ít quyền.
4. **BYPASSRLS:** không cấp quyền cho tài khoản ứng dụng thông thường; tách tài khoản ETL, kiểm toán và kiểm thử quyền vượt RLS.

Các kết quả `pass=true` trong leak test có nghĩa phép thử xác nhận đúng hành vi mong đợi, không có nghĩa mọi đường thử đều không có lỗ hổng.

## C5. Qdrant và branch filter

Qdrant không sử dụng RLS như PostgreSQL. Ứng dụng phải truyền điều kiện filter `branch_id` trong từng truy vấn, đồng thời giới hạn quyền truy cập API và kiểm soát dữ liệu đầu vào.

Cái giá của cách tiếp cận này là trách nhiệm cô lập dữ liệu chuyển nhiều hơn sang tầng ứng dụng. Nếu một đường code quên filter, dữ liệu có thể bị truy cập chéo. Cần kiểm thử tập trung, kiểm tra mọi truy vấn top-k và giám sát số kết quả ngoài branch.

---

# Phần D. Cuộc đua giờ cao điểm

## D1. Kết quả race

Lượt race đã thực hiện:

- Team: `2A202603367`.
- Engine: `qd-int8`.
- Build option: mặc định.
- Tham số: `ef=32`.

Kết quả trong `results/race-*.json` và leaderboard:

| Chỉ tiêu | Kết quả |
|---|---:|
| QPS | 232,5 |
| P99 | 240,02 ms |
| Recall | 0,9076 |
| Ghost hits | 0 |
| Write ratio | 0,996 |
| Insert lag P99 | 32,807 giây |
| Erasure lag P99 | 32,752 giây |
| Score | 0 |

Kết quả leaderboard ghi nhận các điều kiện thất bại: `p99`, `no_errors`, `fresh`.

Cấu hình race được lưu trong `submission/race-config.json`:

- `team`: `2A202603367`
- `engine`: `qd-int8`
- `opt`: `""`
- `set`: `ef=32`

Không thay đổi cấu hình này thành một cấu hình chưa từng chạy race vì giảng viên sẽ build và chạy lại theo cấu hình đã nộp.

## D2. Phân tích năm lựa chọn

1. **Chọn Qdrant INT8:** cấu hình nén giúp giảm áp lực bộ nhớ; trạng thái build ghi nhận dung lượng 402 MB và RAM 551 MB. Đây là lợi thế vận hành so với việc chỉ xét recall.
2. **Chọn `ef=32`:** kết quả sweep Qdrant cho thấy recall khoảng 0,8998; kết quả race thực tế đạt 0,9076. Tuy nhiên, recall đạt không đồng nghĩa toàn bộ SLO được đáp ứng.
3. **Chấp nhận trade-off về recall có kiểm soát:** recall race 0,9076 vượt ngưỡng 0,90 nhưng chỉ có biên nhỏ. Cần theo dõi recall trên dữ liệu mới và không coi một lần chạy là bằng chứng ổn định.
4. **Ưu tiên độ tươi dữ liệu:** insert lag P99 32,807 giây và erasure lag P99 32,752 giây vượt xa giới hạn 2 giây. Đây là rủi ro lớn đối với hệ thống phê duyệt vì vector cũ hoặc dữ liệu đã bị xóa có thể tiếp tục ảnh hưởng đến kết quả.
5. **Không tuyên bố đạt SLO:** P99 240,02 ms vượt giới hạn 25 ms. Score bằng 0. Kết quả này cho thấy cấu hình hiện tại chưa đủ điều kiện triển khai production dù recall, ghost hits và write ratio đạt ngưỡng tương ứng.

Thử nghiệm churn PostgreSQL `pg-hnsw ef_search=20` cũng không đạt yêu cầu: QPS 1.336,1, p99 39,95 ms, recall sau churn 0,9061, insert lag P99 46,742 giây, erasure lag P99 46,804 giây và chỉ hoàn thành 1.934/3.000 insert mục tiêu. Sau maintenance, recall là 0,9056. Kết quả này cho thấy PostgreSQL HNSW trong cấu hình thử nghiệm cũng chưa đáp ứng SLO ghi/xóa và độ trễ.

---

# Phần E. Memo kiến trúc cho hội đồng rủi ro

## Đề xuất: kiến trúc kết hợp có kiểm soát, chưa triển khai production

Tôi đề xuất giữ PostgreSQL làm nguồn dữ liệu giao dịch và quyền truy cập chuẩn; Qdrant chỉ làm lớp truy vấn vector khi có cơ chế đồng bộ, xóa và lọc branch được kiểm soát. Không để vector store trở thành nguồn dữ liệu nghiệp vụ chính.

**1. Số đo:** Qdrant INT8 `ef=32` đạt recall 0,9076 trong race, nhưng p99 là 240,02 ms. PostgreSQL HNSW `ef_search=20` đạt recall sau churn 0,9061, p99 39,95 ms. Catch@1% tốt nhất trong các cấu hình được ghi nhận là IVFFlat `probes=8`, đạt 0,9999; fill branch 1,04% ở post-filter chỉ 0,046. Các số liệu này cho thấy cần đánh giá riêng chất lượng phát hiện gian lận, độ đầy kết quả và độ trễ.

**2. Cô lập chi nhánh:** PostgreSQL cần RLS, `SET LOCAL`, view `security_invoker=true`, SECURITY INVOKER và hạn chế BYPASSRLS. Các thử nghiệm đã phát hiện rò rỉ qua session state, view, SECURITY DEFINER và BYPASSRLS. Với Qdrant, mọi truy vấn phải có filter `branch_id`, kiểm thử bằng tài khoản và dữ liệu của nhiều branch.

**3. Dữ liệu nhạy cảm và quyền xóa:** vector có thể chứa thông tin suy ra từ giao dịch, do đó cần quản lý như dữ liệu nhạy cảm. Xóa theo `customer_id` phải được thực hiện ở nguồn PostgreSQL và lan truyền đến vector store theo cơ chế có xác nhận, retry và audit. Không coi `DELETE` là bằng chứng dữ liệu đã được loại khỏi index vật lý; cần theo dõi `erasure_lag_p99_s`, chạy maintenance phù hợp và xác minh truy vấn không còn trả về vector đã xóa. Với cấp độ 3 trở lên, Điều 22 Thông tư 09/2020/TT-NHNN quy định sao lưu tự động phù hợp và dữ liệu phát sinh phải được sao lưu trong vòng 24 giờ; Điều 26 quy định thời hạn lưu log. Việc giữ hồ sơ giao dịch phải theo nghĩa vụ lưu trữ chuyên ngành và chính sách pháp lý; quyền xóa dữ liệu cá nhân không đồng nghĩa xóa bỏ hồ sơ mà pháp luật yêu cầu lưu giữ.

**4. Vận hành theo TT 09/2020/TT-NHNN:** cần phân loại hệ thống theo cấp độ và phân loại thông tin. Điều 24 yêu cầu bảo vệ thông tin khi trao đổi; thông tin bí mật phải được mã hóa hoặc có biện pháp bảo mật trước khi trao đổi. Điều 22 quy định sao lưu; Điều 26 quy định giám sát và ghi nhật ký; Điều 28 quy định quản lý truy cập và tài khoản dịch vụ. Nếu bổ sung Qdrant thành hệ thống riêng, phải cập nhật hồ sơ phân loại, phương án bảo đảm an toàn, kiểm soát truy cập, sao lưu/khôi phục, giám sát, log, quản lý nhà cung cấp và kiểm thử khôi phục.

**5. Rollback:** giữ PostgreSQL là nguồn dữ liệu chuẩn; triển khai Qdrant theo mô hình shadow/canary. Khi Qdrant lỗi hoặc không đạt SLO, chuyển truy vấn về đường PostgreSQL đã kiểm chứng, hoặc tạm tắt tra cứu vector và dùng luật rủi ro dự phòng. Thời gian rollback phải được đo bằng diễn tập; chưa có số liệu RTO thực nghiệm nên không cam kết một con số.

**6. Giới hạn bằng chứng:** dữ liệu benchmark là dữ liệu lab, chưa đại diện đầy đủ tải production 100 triệu giao dịch. Race chỉ có một lượt và score bằng 0; churn PostgreSQL cũng không đạt p99 và freshness. Chưa có đủ ba lần chạy lặp, số liệu ramp hoàn chỉnh, exact search p50/p99 và độ trôi theo tuần. Do đó, đây là đề xuất kiến trúc thử nghiệm, chưa phải kết luận sẵn sàng triển khai production.

---

# Ghi chú sử dụng AI

Công cụ AI được sử dụng để hỗ trợ đọc cấu trúc yêu cầu, phân tích kết quả benchmark, đối chiếu các chỉ số recall, QPS, p99, write ratio và insert/erasure lag, đồng thời hỗ trợ diễn đạt báo cáo.

Người thực hiện tự chạy các lệnh build, sweep, churn, race và truy vấn PostgreSQL/Qdrant; tự kiểm tra `results/state.json`, `results/race-attempts.csv`, leaderboard, index thực tế và các kết quả thử nghiệm. Các kết luận về việc không đạt SLO được đối chiếu với số đo thực nghiệm. Các mục còn thiếu được đánh dấu để tránh tạo số liệu không có trong kết quả gốc.