# BÁO CÁO LAB 21
## Tra cứu giao dịch tương tự trong luồng phê duyệt thẻ

**Họ và tên:** Nguyễn Đức Trọng  
**MSSV:** 2A202603367  

**Máy đo:** 
- Hệ điều hành: Windows 10
- Python: 3.12.10
- Docker: 28.0.4
- CPU: Intel Core i5-1035G4, 4 cores, 8 logical processors
- RAM: 8GB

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

- p50: **22.34 ms**.
- p99: **33.36 ms**.

Ở quy mô dữ liệu PaySim của bài lab, exact search vẫn là đường đối chứng quan trọng vì cho kết quả chính xác và không có sai số xấp xỉ. Chỉ nên chuyển sang ANN khi số lượng vector, tải truy vấn hoặc yêu cầu độ trễ khiến exact search không còn đáp ứng SLO. Không thể suy ra một ngưỡng số lượng giao dịch bắt buộc dùng ANN nếu chưa có benchmark tại nhiều quy mô dữ liệu.

## A3. Ramp test và định luật Little

Ramp test sử dụng pg-hnsw với `ef_search=40`.

| Concurrency | QPS | p50 (ms) | p99 (ms) | Little's L | Errors |
|---:|---:|---:|---:|---:|---:|
| 1 | 281.3 | 3.21 | 8.63 | 1.00 | 0 |
| 2 | 454.6 | 3.70 | 9.87 | 2.00 | 0 |
| 8 | 1,009.1 | 6.94 | 21.42 | 7.65 | 0 |
| 16 | 1,111.1 | 13.25 | 37.99 | 16.01 | 0 |
| 64 | 1,013.7 | 53.59 | 212.89 | 61.41 | 0 |

Ở concurrency 1–8, QPS tăng rõ rệt. Khi tăng lên 16, QPS chỉ tăng nhẹ trong khi p99 tăng lên 37.99 ms. Ở concurrency 64, QPS giảm còn 1,013.7 nhưng p99 tăng đến 212.89 ms.

Điều này cho thấy hệ thống bắt đầu tiến gần điểm bão hòa từ concurrency 16; concurrency 64 đã thể hiện quá tải rõ rệt.

Theo định luật Little:

**L = X × R**

Trong đó L là số request trung bình đang ở trong hệ thống, X là throughput và R là thời gian phản hồi trung bình. Kết quả Little's L trong bảng tăng từ 1 lên 61.41 khi concurrency tăng, phản ánh lượng request tồn đọng tăng theo tải.

Không thể suy ra chính xác số replica cần thiết cho 2,000 TPS chỉ từ một ramp test trên một máy. Cần benchmark nhiều replica và đo thêm chi phí điều phối, mạng, cơ sở dữ liệu cũng như độ trễ p99 tổng thể.

---

# Phần B. Index và đánh đổi

## B1. So sánh cấu hình

Các kết quả trong `results/sweep.csv` cho thấy sự đánh đổi giữa recall, QPS và độ trễ.

| Engine | Cấu hình | Recall | QPS | p99 (ms) | Errors |
|---|---|---:|---:|---:|---:|
| pg-hnsw | ef_search=10 | 0.8233 | 1,781.1 | 16.00 | 0 |
| pg-hnsw | ef_search=20 | 0.9046 | 1,169.8 | 18.21 | 8 |
| pg-hnsw | ef_search=40 | 0.9549 | 535.9 | 29.19 | 8 |
| pg-hnsw | ef_search=80 | 0.9776 | 720.0 | 26.15 | 8 |
| pg-hnsw | ef_search=160 | 0.9901 | 458.6 | 39.95 | 8 |
| pg-vchordrq | probes=10 | 0.9044 | 592.6 | 54.37 | 0 |
| pg-vchordrq | probes=40 | 0.9846 | 443.4 | 56.50 | 0 |
| qd-int8 | ef=32 (lần sweep sau) | 0.8998 | 495.2 | 26.75 | 8 |
| qd-int8 | ef=64 (lần sweep sau) | 0.9467 | 510.8 | 20.09 | 8 |
| qd-int8 | ef=128 (lần sweep sau) | 0.9700 | 344.8 | 67.59 | 8 |
| qd-int8 | ef=256 (lần sweep sau) | 0.9830 | 346.5 | 34.87 | 8 |

Lưu ý: các dòng có `errors=8` không phải kết quả benchmark sạch. QPS và p99 của những dòng này cần được xem là số liệu quan sát trong lần chạy, không phải năng lực ổn định đã được xác nhận.

Với ngưỡng recall 0.90, pg-hnsw `ef_search=20` là cấu hình đầu tiên trong dãy tham số đạt ngưỡng, với recall 0.9046. pg-vchordrq `probes=10` đạt recall 0.9044 nhưng p99 cao hơn đáng kể.

Thông tin build và tài nguyên:

- pg-hnsw: `build_s=197.1` giây trong `results/state.json`; index khoảng 371.1 MB; RAM ghi nhận khoảng 1,003 MB trong trạng thái churn.
- qd-int8: `results/state.json` ghi disk 402 MB và RAM 551 MB tại thời điểm snapshot.
- pg-vchordrq: `results/sweep.csv` ghi size 394.4 MB, RAM 898.7 MB, build time 36.1 giây.

Các số liệu tài nguyên được ghi nhận ở các thời điểm và trạng thái khác nhau, do đó không nên xem chúng là phép đo đồng thời hoàn toàn tương đương.

Về xu hướng, pg-hnsw có throughput cao ở các mức tìm kiếm thấp nhưng QPS giảm khi tăng độ chính xác. VChordRQ đạt recall cao ở probes lớn nhưng p99 tăng. Qdrant INT8 có ưu điểm về footprint ở snapshot đã ghi nhận, tuy nhiên kết quả sweep có lỗi nên cần thận trọng khi kết luận về hiệu năng.

Biểu đồ Pareto `results/pareto.png` thể hiện quan hệ giữa recall@10 và QPS của ba engine. Đường gạch đứng tại recall 0.90 biểu diễn ngưỡng chất lượng tham chiếu. Các điểm nằm bên phải ngưỡng có recall đạt yêu cầu; trong số đó cần tiếp tục so sánh QPS và p99 để lựa chọn cấu hình.

## B2. Độ ổn định qua các lần chạy

Dữ liệu hiện có ghi nhận nhiều cấu hình sweep và hai lần thử nghiệm Qdrant ở các thời điểm khác nhau. Tuy nhiên, chưa có bộ ba lần chạy lặp độc lập cho cùng một cấu hình với cùng điều kiện tải.

Vì vậy, chưa đủ căn cứ để tính độ lệch chuẩn hoặc khẳng định chênh lệch QPS là ổn định. Các kết quả có `errors>0` cũng làm giảm độ tin cậy của so sánh.

Để đánh giá chính xác hơn, cần chạy lặp ít nhất ba lần cho cùng cấu hình, giữ nguyên concurrency, thời lượng, dữ liệu và trạng thái máy; sau đó so sánh median và độ phân tán QPS/p99.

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

## C1. Ảnh hưởng của post-filter

Trong `results/branch.csv`, các phép thử dùng k=10 và ef=40.

Tỷ lệ dữ liệu của từng chi nhánh:

- Branch 1: 9.78%.
- Branch 18: 1.04%.
- Branch 95: 0.20%.

Số ứng viên kỳ vọng gần đúng theo `ef × branch share`:

| Branch | Share | ef | Số ứng viên kỳ vọng |
|---|---:|---:|---:|
| 1 | 0.0978 | 40 | 3.912 |
| 18 | 0.0104 | 40 | 0.416 |
| 95 | 0.0020 | 40 | 0.080 |

Khi tìm kiếm toàn cục rồi mới lọc theo branch, các chi nhánh có tỷ lệ dữ liệu nhỏ có nguy cơ không còn đủ k ứng viên hợp lệ.

Kết quả thực nghiệm:

| Branch | Post-filter fill | Post-filter recall | Iterative-strict recall | Iterative-relaxed recall |
|---|---:|---:|---:|---:|
| 1 | 0.392 | 0.3840 | 0.9567 | 0.9640 |
| 18 | 0.046 | 0.0463 | 0.9463 | 0.9740 |
| 95 | 1.000 | 1.0000 | 1.0000 | 1.0000* |

*Các dòng branch 95 trong CSV có lỗi định dạng ở một số trường; giá trị recall 1.0 được ghi nhận ở các dòng đọc được.*

Kết quả cho thấy post-filter đặc biệt kém hiệu quả đối với chi nhánh nhỏ. Iterative scan cải thiện recall đáng kể vì tiếp tục tìm kiếm cho đến khi đủ số lượng ứng viên thuộc phạm vi dữ liệu hợp lệ.

## C2. Planner và exact B-tree

Với các tập dữ liệu chi nhánh nhỏ, PostgreSQL có thể chọn kế hoạch B-tree bitmap kết hợp sort thay vì HNSW.

Trong kết quả branch:

- Branch 1: exact-btree dùng `btree bitmap + sort`, recall 1.0, p99 29.734 ms.
- Branch 18: exact-btree dùng `btree bitmap + sort`, recall 1.0, p99 17.034 ms.
- Branch 95: các dòng đọc được ghi nhận kế hoạch `btree bitmap + sort`.

Điều này cho thấy exact search trên tập con nhỏ có thể hợp lý hơn ANN, đặc biệt khi số vector sau lọc đủ nhỏ để xử lý trực tiếp.

Không nên mặc định ANN luôn nhanh hơn exact search; cần để planner lựa chọn dựa trên kích thước tập con và chi phí thực tế.

## C3. Iterative strict và iterative relaxed

Iterative-strict duy trì thứ tự tìm kiếm nghiêm ngặt hơn, trong khi iterative-relaxed có thể cải thiện hiệu năng bằng cách nới lỏng thứ tự xử lý ứng viên.

Kết quả:

- Branch 1: strict recall 0.9567, p99 19.404 ms; relaxed recall 0.9640, p99 8.520 ms.
- Branch 18: strict recall 0.9463, p99 16.863 ms; relaxed recall 0.9740, p99 15.433 ms.

Trong dữ liệu này, iterative-relaxed cho recall cao hơn và p99 thấp hơn ở branch 1; tại branch 18, recall cao hơn nhưng độ trễ chỉ cải thiện nhẹ.

Nếu ứng dụng yêu cầu kết quả top-k được sắp xếp chính xác theo khoảng cách, cần thực hiện bước sắp xếp/xếp hạng lại cuối cùng trước khi trả kết quả.

## C4. Kiểm thử rò rỉ dữ liệu và RLS

Kết quả `results/leak-20261207-212552.json`:

| Kịch bản | Visible rows | Foreign rows | Đánh giá |
|---|---:|---:|---|
| Analyst + SET LOCAL branch | 1,864 | 0 | An toàn |
| Analyst quên đặt branch | 0 | 0 | Fail-closed |
| Connection pool giữ SET SESSION từ request trước | 17,605 | 17,605 | Rò rỉ |
| View security_invoker=false | 180,000 | 178,136 | Rò rỉ |
| View security_invoker=true | 1,864 | 0 | An toàn |
| Hàm SECURITY DEFINER top-k | 10 | 8 | Rò rỉ |
| Hàm SECURITY INVOKER top-k | 2 | 0 | An toàn |
| Role BYPASSRLS etl_job | 180,000 | 178,136 | Quyền vượt RLS, cần audit |

Các phép thử có `pass=true` không có nghĩa tất cả kịch bản đều an toàn. Trong các trường hợp cố ý tạo lỗi, `pass=true` thể hiện bài kiểm tra phát hiện đúng hành vi rò rỉ dự kiến.

Các biện pháp cần áp dụng:

1. Sử dụng `SET LOCAL` trong transaction để tránh ngữ cảnh chi nhánh tồn tại qua request.
2. Không trả dữ liệu khi thiếu branch context (fail-closed).
3. Sử dụng view `security_invoker=true` khi cần RLS theo quyền người gọi.
4. Ưu tiên `SECURITY INVOKER` cho hàm truy vấn top-k.
5. Hạn chế role `BYPASSRLS`, chỉ cấp cho tác vụ ETL được phê duyệt và có audit.
6. Kiểm thử connection pool để đảm bảo request trước không ảnh hưởng request sau.

## C5. Qdrant payload filter

Qdrant sử dụng payload filter để giới hạn tìm kiếm theo branch.

Kết quả:

- Branch 1: recall 0.9967, p99 12.643 ms.
- Branch 18: recall 1.0000, p99 25.955 ms.
- Branch 95: recall 1.0000, p99 11.127 ms.

Branch 18 có 1,864 vector, nhỏ hơn `full_scan_threshold` khoảng 2,560 vector, vì vậy Qdrant sử dụng payload-index scan chính xác thay vì filtered HNSW.

Điều này cho thấy Qdrant có thể tự chọn cách tìm kiếm phù hợp theo kích thước tập con sau filter. Tuy nhiên, payload filter phải được áp dụng trong mọi truy vấn; nếu bỏ filter, hệ thống có nguy cơ trả về giao dịch thuộc chi nhánh khác.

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

## D2. So sánh churn giữa pg-hnsw và qd-int8

| Chỉ số | pg-hnsw ef_search=20 | qd-int8 ef=32 |
|---|---:|---:|
| QPS | 1,336.1 | 882.0 |
| p50 (ms) | 10.47 | 15.99 |
| p99 (ms) | 39.95 | 49.98 |
| Errors | 0 | 16 |
| Recall sau churn | 0.9061 | 0.9048 |
| Recall sau maintenance | 0.9056 | 0.9007 |
| Inserted | 1,934/3,000 | 2,995/3,000 |
| Insert lag p99 | 46.742 s | 1.292 s |
| Erasure lag p99 | 46.804 s | 1.080 s |
| Ghost hits | 0 | 0 |

pg-hnsw có QPS cao hơn và không có lỗi truy vấn trong lần churn được ghi nhận. Tuy nhiên, khả năng bắt kịp lượng ghi/xóa còn hạn chế: chỉ ghi nhận 1,934/3,000 insert và insert lag p99 lên đến 46.742 giây.

Qdrant ghi nhận 2,995/3,000 insert, insert lag p99 1.292 giây và erasure lag p99 1.080 giây. Đây là ưu điểm rõ rệt về độ tươi dữ liệu trong lần thử nghiệm này. Đổi lại, Qdrant có 16 lỗi truy vấn và p99 tải đọc 49.98 ms.

Sau maintenance, recall của cả hai engine vẫn trên 0.90. Tuy nhiên, cả hai đều chưa đạt p99 mục tiêu 25 ms trong thử nghiệm churn.

## D3. Năm nhận xét từ thực nghiệm

**1. Tăng recall làm giảm throughput.** Với pg-hnsw, tăng ef_search từ 10 lên 40 làm recall tăng từ 0.8233 lên 0.9549, nhưng QPS giảm từ 1,781.1 xuống 535.9 trong sweep. Cần chọn tham số dựa trên ngưỡng chất lượng thực tế.

**2. QPS cao không đồng nghĩa p99 tốt.** Ramp test cho thấy ở concurrency 64, QPS giảm nhưng p99 tăng đến 212.89 ms. Đây là dấu hiệu hệ thống đã quá tải.

**3. Post-filter không phù hợp với chi nhánh nhỏ.** Branch 18 có tỷ lệ dữ liệu 1.04%, nhưng post-filter recall chỉ 0.0463. Iterative scan cải thiện recall lên 0.9463–0.9740.

**4. RLS phải được kiểm tra trên toàn bộ đường truy cập.** Chỉ bật RLS chưa đủ. Connection pool, view, hàm SECURITY DEFINER và role BYPASSRLS đều có thể tạo đường rò rỉ dữ liệu.

**5. Hiệu năng ghi/xóa cần được đánh giá độc lập với hiệu năng đọc.** Qdrant có insert/erasure lag tốt hơn trong churn, trong khi pg-hnsw có throughput đọc cao hơn. Một engine có kết quả đọc tốt không tự động đáp ứng yêu cầu cập nhật dữ liệu.

---

# Phần E. Memo kiến trúc cho hội đồng rủi ro

## Đề xuất: kiến trúc kết hợp có kiểm soát, chưa triển khai production

Tôi đề xuất giữ PostgreSQL làm nguồn dữ liệu giao dịch và quyền truy cập chuẩn; Qdrant chỉ làm lớp truy vấn vector khi có cơ chế đồng bộ, xóa và lọc branch được kiểm soát. Không để vector store trở thành nguồn dữ liệu nghiệp vụ chính.

**1. Số đo:** Qdrant INT8 `ef=32` đạt recall 0,9076 trong race, nhưng p99 là 240,02 ms. PostgreSQL HNSW `ef_search=20` đạt recall sau churn 0,9061, p99 39,95 ms. Catch@1% tốt nhất trong các cấu hình được ghi nhận là IVFFlat `probes=8`, đạt 0,9999; fill branch 1,04% ở post-filter chỉ 0,046. Các số liệu này cho thấy cần đánh giá riêng chất lượng phát hiện gian lận, độ đầy kết quả và độ trễ.

**2. Cô lập chi nhánh:** PostgreSQL cần RLS, `SET LOCAL`, view `security_invoker=true`, SECURITY INVOKER và hạn chế BYPASSRLS. Các thử nghiệm đã phát hiện rò rỉ qua session state, view, SECURITY DEFINER và BYPASSRLS. Với Qdrant, mọi truy vấn phải có filter `branch_id`, kiểm thử bằng tài khoản và dữ liệu của nhiều branch.

**3. Dữ liệu nhạy cảm và quyền xóa:** vector có thể chứa thông tin suy ra từ giao dịch, do đó cần quản lý như dữ liệu nhạy cảm. Xóa theo `customer_id` phải được thực hiện ở nguồn PostgreSQL và lan truyền đến vector store theo cơ chế có xác nhận, retry và audit. Không coi `DELETE` là bằng chứng dữ liệu đã được loại khỏi index vật lý; cần theo dõi `erasure_lag_p99_s`, chạy maintenance phù hợp và xác minh truy vấn không còn trả về vector đã xóa. Với cấp độ 3 trở lên, Điều 22 Thông tư 09/2020/TT-NHNN quy định sao lưu tự động phù hợp và dữ liệu phát sinh phải được sao lưu trong vòng 24 giờ; Điều 26 quy định thời hạn lưu log. Việc giữ hồ sơ giao dịch phải theo nghĩa vụ lưu trữ chuyên ngành và chính sách pháp lý; quyền xóa dữ liệu cá nhân không đồng nghĩa xóa bỏ hồ sơ mà pháp luật yêu cầu lưu giữ.

**4. Vận hành theo TT 09/2020/TT-NHNN:** cần phân loại hệ thống theo cấp độ và phân loại thông tin. Điều 24 yêu cầu bảo vệ thông tin khi trao đổi; thông tin bí mật phải được mã hóa hoặc có biện pháp bảo mật trước khi trao đổi. Điều 22 quy định sao lưu; Điều 26 quy định giám sát và ghi nhật ký; Điều 28 quy định quản lý truy cập và tài khoản dịch vụ. Nếu bổ sung Qdrant thành hệ thống riêng, phải cập nhật hồ sơ phân loại, phương án bảo đảm an toàn, kiểm soát truy cập, sao lưu/khôi phục, giám sát, log, quản lý nhà cung cấp và kiểm thử khôi phục.

**5. Rollback:** giữ PostgreSQL là nguồn dữ liệu chuẩn; triển khai Qdrant theo mô hình shadow/canary. Khi Qdrant lỗi hoặc không đạt SLO, chuyển truy vấn về đường PostgreSQL đã kiểm chứng, hoặc tạm tắt tra cứu vector và dùng luật rủi ro dự phòng. Thời gian rollback phải được đo bằng diễn tập; chưa có số liệu RTO thực nghiệm nên không cam kết một con số.

---

# Ghi chú sử dụng AI

AI được sử dụng để hỗ trợ diễn giải kết quả benchmark, phân tích trade-off giữa các engine, tổ chức số liệu và biên soạn báo cáo. Các số liệu thực nghiệm được lấy từ các file kết quả do người thực hiện chạy trong Lab 21; không sử dụng số liệu giả lập để thay thế kết quả đo.