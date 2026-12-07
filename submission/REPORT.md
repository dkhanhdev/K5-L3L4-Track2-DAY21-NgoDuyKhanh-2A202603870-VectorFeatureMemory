# Tra giao dịch tương tự trong luồng phê duyệt thẻ

Ngô Duy Khánh · MSSV 2A202603870 · Mã chạy `hv2A202603870`

Máy đo dùng Intel Core i7-13620H, 16 CPU logic, RAM khả dụng theo hệ điều hành 15,7 GiB. Docker Desktop chạy `compose.yaml` với bốn CPU logic và 3 GiB cho mỗi engine. Baseline exact dùng client Windows, các lượt đo tải hợp lệ dùng Ubuntu qua WSL2 trên cùng máy. Bảy dòng Windows có QPS bằng 0 và lỗi khởi tạo trong [ramp.csv](../results/ramp.csv) được loại khỏi phân tích. Chênh lệch giữa hai môi trường client là một giới hạn khi so độ trễ.

## Phần A. Ngân sách phê duyệt

**A1.** Phân bổ thiết kế dưới đây dành 25 ms cho tra vector trong ngân sách 100 ms. Các khoản phân bổ là giả định thiết kế. Khi nghiệm thu cần đo p99 toàn luồng vì phân vị của tổng phụ thuộc tương quan giữa các bước.

| Bước | Ngân sách (ms) | Công việc |
|---|---:|---|
| Mạng và gateway | 20 | Nhận yêu cầu, trả quyết định |
| Xác thực và lấy đặc trưng | 15 | Xác minh ngữ cảnh và đọc trạng thái thẻ |
| Tra vector | 25 | Tìm giao dịch tương tự |
| Luật và mô hình | 25 | Tổng hợp điểm, ra quyết định |
| Ghi nhận quyết định và dự phòng | 15 | Ghi sự kiện và hấp thụ dao động ngắn |

**A2.** Exact kNN trên 70.119 hàng có p50 9,822 ms, p99 14,652 ms ở một client. Với mô hình quét tuyến tính rất đơn giản, ngưỡng 25 ms tương ứng khoảng 120 nghìn hàng, và 100 triệu hàng tương ứng khoảng 21 giây. Đây là ngoại suy ở cùng chiều vector và phần cứng. Cache, tải đồng thời và đường đọc đĩa có thể làm ngưỡng thay đổi. p99 cho thấy độ trễ của nhóm yêu cầu chậm mà trung bình che khuất. [Baseline exact](../results/fraud.csv)

**A3.** Từ 8 lên 16 client, QPS tăng từ 2.559 lên 2.688,8. Ở 32 client, QPS là 2.682,5 còn p99 tăng từ 18,29 lên 35,71 ms. Đầu gối nằm quanh 16 client. Theo định luật Little, 2.688,8 × 0,00595 ≈ 16 yêu cầu đang xử lý. Một bản sao đủ cho 2.000 TPS theo phép đo chỉ đọc, chưa tính dự phòng sự cố, ghi đồng thời hoặc tải đến dồn dập. [Các dòng WSL có errors=0](../results/ramp.csv)

## Phần B. Chất lượng và chi phí tìm kiếm

**B1.** Bảng lấy giá trị núm tìm kiếm nhỏ nhất đạt recall ≥ 0,90 tại 8 client. Cả ba engine đều dùng tham số build mặc định. Dung lượng PostgreSQL là dung lượng index, còn Qdrant báo dung lượng collection trên đĩa. [Dữ liệu sweep](../results/sweep.csv) · [Đường Pareto](../results/pareto.png)

| Engine | Build (s) | Dung lượng (MB) | RAM (MB) | Tham số | Recall | QPS |
|---|---:|---:|---:|---|---:|---:|
| pg-hnsw | 72,0 | 371,1 | 838,0 | ef_search=20 | 0,9042 | 4.723,8 |
| pg-vchordrq | 13,8 | 394,4 | 881,3 | probes=10 | 0,9061 | 2.485,1 |
| qd-int8 | 47,7 | 402,0 | 475,1 | ef=32 | 0,9007 | 2.082,5 |

VectorChord build nhanh gấp 5,22 lần HNSW nhưng tại hai điểm gần recall 0,90, thông lượng đo được bằng khoảng 53% HNSW. Qdrant INT8 dùng ít RAM nhất trong ba phép đo. Lab này chưa đo halfvec.

**B2.** Ba lần lặp HNSW tại ef_search=40 đạt 2.702,5, 2.874,2 và 2.889,8 QPS, đều có recall 0,9544. Biên độ 187,3 QPS, khoảng 6,6% trung bình ba lượt. Chênh lệch trong khoảng này cần thêm phép đo lặp ghép cặp trước khi xếp hạng. Ba lượt chưa đủ để đặt ngưỡng tin cậy thống kê. [Ba dòng lặp](../results/sweep.csv)

**B3.** Một số điểm PaySim tiêu biểu dưới đây lấy lần build đầu của mỗi cấu hình. Quá trình đánh giá chia theo thời gian và dùng cùng tập truy vấn. [Bảng đầy đủ và các lần build lặp](../results/fraud.csv)

| Index | Núm tìm kiếm | Recall | Fill | Catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| Exact | quét hết | 1,0000 | 1,0000 | 0,8915 | 0,9796 | 14,652 |
| HNSW m=16 | ef=5 | 0,4829 | 0,5006 | 0,8853 | 0,9664 | 3,621 |
| HNSW m=16 | ef=40 | 0,9687 | 1,0000 | 0,8891 | 0,9791 | 3,497 |
| HNSW m=4 | ef=5 | 0,3883 | 0,5004 | 0,8062 | 0,9284 | 1,140 |
| IVFFlat lists=265 | probes=1 | 0,8808 | 0,9997 | 0,8924 | 0,9774 | 1,248 |

**B3a.** Với k=10 và ef_search=5, fill gần 0,50 ở cả sáu lượt HNSW. Engine có thể trả một danh sách ngắn hơn k mà truy vấn vẫn thành công. Theo dõi phân bố số hàng trả về chia cho k theo chi nhánh, cùng tỷ lệ truy vấn rỗng.

**B3b.** So với exact, lần build đầu ở m=16 và ef=5 mất 51,71 điểm phần trăm recall nhưng chỉ mất 0,62 điểm catch@1%. Ở m=4 và cùng ef=5, hai mức giảm lần lượt là 61,17 và 8,53 điểm. Mất một hàng xóm vẫn có thể giữ nguyên quyết định nếu những hàng còn lại mang cùng nhãn và đóng góp tương tự vào điểm gian lận. Qua ba lần build, catch dao động 0,93 điểm ở m=16 và 9,68 điểm ở m=4. Cả ba lượt m=16 đều cao hơn ba lượt m=4, nhưng khoảng cách nhỏ nhất giữa hai nhóm chỉ 0,84 điểm. Nên giữ cả SLO recall và catch tại FPR cố định, đồng thời đo lặp trước khi coi một chênh lệch nhỏ là lợi ích ổn định. [Các dòng ef_search=5 và exact](../results/fraud.csv)

**B3c.** Exact đáp ứng ngân sách trên bộ nhớ PaySim hiện tại. ANN giảm thời gian phản hồi để dành tài nguyên cho tải đồng thời. Ở giả định quét tuyến tính trong A2, 100 triệu hàng sẽ vượt xa 25 ms; quyết định dung lượng thực tế còn cần benchmark với dữ liệu và phân bố tải mục tiêu.

**B3d.** Tỷ lệ gian lận trong dữ liệu nguồn tăng từ 0,225% ở tuần 0 lên 2,815% ở tuần 4. Chỉ riêng thay đổi tỷ lệ nền chưa đủ để suy ra catch giảm. Nếu hình thái gian lận mới thiếu hàng xóm đại diện trong bộ nhớ, các ca mới có thể nhận điểm thấp và bị bỏ sót ở cùng FPR. Cam kết insert lag p99 ≤ 2 giây ở Phần D hạn chế độ trễ sau khi ca được xác nhận. Thời gian chờ nhãn trước đó vẫn cần theo dõi riêng, cùng catch theo tuần. [Thống kê PaySim đi kèm bộ dữ liệu](../data/paysim/paysim-stats.json)

## Phần C. Cô lập chi nhánh

Mỗi ô là **fill / recall / p99 (ms)**. Cả 21 dòng đều có foreign_rows=0. [Số liệu và kế hoạch truy vấn](../results/branch.csv)

| Chế độ | CN 1 · 9,78% | CN 18 · 1,04% | CN 95 · 0,20% |
|---|---|---|---|
| Post-filter | 0,396 / 0,376 / 1,13 | 0,045 / 0,045 / 2,00 | 1 / 1 / 1,75 |
| Iterative strict | 1 / 0,938 / 4,03 | 1 / 0,930 / 19,67 | 1 / 1 / 1,27 |
| Iterative relaxed | 1 / 0,942 / 2,17 | 1 / 0,971 / 7,42 | 1 / 1 / 1,22 |
| Exact btree | 1 / 1 / 20,19 | 1 / 1 / 2,80 | 1 / 1 / 1,31 |
| RLS | 0,396 / 0,376 / 3,77 | 0,045 / 0,045 / 2,60 | 1 / 1 / 2,56 |
| RLS iterative | 1 / 0,938 / 5,59 | 1 / 0,930 / 24,98 | 1 / 1 / 3,07 |
| Qdrant | 1 / 1 / 7,46 | 1 / 1 / 5,54 | 1 / 1 / 3,53 |

**C1–C2.** Với lọc sau HNSW, fill kỳ vọng xấp xỉ min(1, 40 × tỷ lệ / 10), tương ứng 0,391, 0,042 và 0,008. Hai chi nhánh đầu gần giá trị này ở cả post-filter và RLS. Tại CN 18, giao dịch viên chỉ thấy trung bình 0,45 kết quả cho yêu cầu 10 kết quả. Kiểm đếm dòng sai chi nhánh vẫn đạt ngay cả khi màn hình trống. Ở CN 95, planner dùng btree bitmap + sort và xét hết các hàng phù hợp nên fill và recall đều đạt 1. Với chi nhánh nhỏ nên đo exact trên btree trước. Khi tập lọc lớn như CN 1, chi phí exact đã lên 20,19 ms, nên so với iterative ANN dưới tải thực.

**C3.** Strict duy trì thứ tự khoảng cách khi quét. Relaxed cho phép thu thập ứng viên linh hoạt hơn, cần sắp xếp lại tập ứng viên ở truy vấn ngoài để màn hình hiển thị theo đúng khoảng cách. Các p99 là kết quả của 300 truy vấn một client.

**C4.** Bảng trên kiểm tra kết quả người dùng nhìn thấy khi các bộ lọc vận hành bình thường. Trong phép kiểm tra chỉ đọc với role analyst, thiếu ngữ cảnh trả 0 hàng. Khi gắn chi nhánh 18 trong giao dịch, cả bảng và view chạy theo quyền người gọi đều trả 1.864 hàng, trong đó 0 hàng ngoài chi nhánh. Một phép đo bổ sung chạy trong giao dịch chỉ đọc với cùng role và chi nhánh: lấy vector của hàng đầu theo id mà analyst được xem rồi yêu cầu hàm invoker trả top-10. Hàm trả 1 hàng, thuộc CN 18 (fill 0,10, foreign_rows 0). Vector truy vấn này khác vector dùng trong bảng mô phỏng bên dưới. Kiểm tra catalog xác nhận bảng bật và ép buộc RLS, role analyst không có BYPASSRLS, còn role ETL có quyền đó. Đây là các kiểm tra độc lập trên máy lab. Chưa có kết quả đầy đủ của tám phép thử C4. Kiểm soát đề xuất cho CI gồm kiểm tra phạm vi ngữ cảnh theo giao dịch khi tái sử dụng kết nối, xác nhận view và hàm tra cứu chạy theo quyền người gọi, và đối chiếu các role có đặc quyền với danh sách dịch vụ được phê duyệt. Với đường truy cập hợp lệ, kiểm tra đồng thời số dòng đúng chi nhánh, số dòng khác chi nhánh và hành vi khi thiếu ngữ cảnh.

| Phạm vi kiểm tra | Biện pháp kiểm soát | Điều kiện CI cần xác nhận |
|---|---|---|
| Kết nối dùng chung | Ngữ cảnh chi nhánh chỉ tồn tại trong giao dịch | Khi trả kết nối và mượn lại, yêu cầu thiếu ngữ cảnh thấy 0 hàng; yêu cầu hợp lệ chỉ thấy chi nhánh mới. |
| View tra cứu | View phục vụ analyst thực thi theo quyền người gọi | Kiểm tra thuộc tính view và so tập chi nhánh của kết quả với danh tính thử nghiệm. |
| Hàm tìm hàng xóm | Hàm phục vụ analyst dùng quyền người gọi | Kiểm tra thuộc tính hàm trong catalog. Trên bộ kiểm thử có hàng phù hợp, xác nhận kết quả có hàng và mọi hàng đều đúng chi nhánh. |
| Tài khoản ETL | Tách danh tính ETL khỏi ứng dụng và rà soát quyền định kỳ | So danh sách đặc quyền với danh sách đã duyệt; CI báo lỗi nếu role của ứng dụng có quyền bỏ qua chính sách hàng. |

**C4 mô phỏng — tám tình huống trên dữ liệu của bài.** Người dùng thuộc CN 18. Mô hình nhận phạm vi nhìn thấy làm đầu vào, rồi tính số hàng và số hàng khác CN 18 trên tập giao dịch. Cột cuối nêu điều cần xác nhận khi kiểm thử trên PostgreSQL.

| Tình huống | Phạm vi giả định | Hàng thấy | Hàng khác CN 18 | Ý nghĩa |
|---|---|---:|---:|---|
| Analyst có ngữ cảnh giao dịch | CN 18 | 1.864 | 0 | Có đủ hàng của chi nhánh |
| Analyst thiếu ngữ cảnh | Rỗng | 0 | 0 | Yêu cầu phải đóng quyền mặc định |
| Kết nối dùng lại còn ngữ cảnh cũ | CN 1 | 17.605 | 17.605 | Cần kiểm tra việc đặt lại ngữ cảnh giữa hai yêu cầu |
| View dùng quyền chủ sở hữu có phạm vi toàn bộ | Toàn tập | 180.000 | 178.136 | Cần rà phạm vi thực thi của view |
| View dùng quyền người gọi | CN 18 | 1.864 | 0 | Phạm vi phải đi theo người gọi |
| Hàm top-10 dùng quyền chủ sở hữu có phạm vi toàn bộ | Top-10 toàn tập | 10 | 8 | Đủ 10 kết quả vẫn có thể trả sai chi nhánh |
| Hàm top-10 dùng quyền người gọi | Top-10 trong CN 18 | 10 | 0 | Cần kiểm tra cả số lượng và chi nhánh của kết quả |
| Tài khoản ETL có phạm vi toàn bộ | Toàn tập | 180.000 | 178.136 | Giới hạn tài khoản này cho tác vụ ETL đã phê duyệt |

**Tái lập số liệu.** Dùng 180.000 hàng đầu của `data/bank/tx-branch.parquet` theo thứ tự tệp. Đếm `branch_id` trong từng phạm vi và lấy CN 18 làm mốc đối chiếu, kể cả ở dòng ETL. Với hai dòng top-10, chọn một truy vấn từ phần dữ liệu còn lại bằng `numpy.random.default_rng(0).choice(len(later), 1, replace=False)` (vị trí 17.012 tính từ 0 trong phần này). Dùng `bank.features` và `bank.Scaler` khớp trên tập 180.000 hàng, xếp tăng dần theo bình phương khoảng cách L2 trong từng phạm vi, giữ thứ tự dòng khi bằng nhau và lấy 10 hàng đầu. Đây là top-10 exact trong bộ nhớ. HNSW trên PostgreSQL có thể chọn tập hàng khác. Ba kết quả đếm trực tiếp đã nêu ở đầu C4 trùng với mô hình; các dòng còn lại là kết quả theo giả định phạm vi.

**C5.** Theo cột plan, Qdrant quét exact với 358 và 1.864 điểm phù hợp, thấp hơn ngưỡng khoảng 2.560. CN 1 có 17.605 điểm phù hợp nên dùng filtered HNSW, dù recall đo được bằng 1. Với Qdrant, dịch vụ truy vấn cần lấy chi nhánh từ danh tính đã xác thực và bắt buộc gắn filter cho mọi yêu cầu. Phải giới hạn quyền truy cập trực tiếp và kiểm thử mọi đường vào dịch vụ.

## Phần D. Phục vụ dưới tải ghi và xoá

Chọn **Qdrant INT8, build mặc định, ef=64**. Lượt chính thức duy nhất đạt cả sáu điều kiện. Trong 60 giây ở 16 client, thông lượng đạt **2.416,7 QPS**, p99 **13,27 ms**, recall trên tập sống **0,9516**, lỗi và ghost hit đều bằng 0. Engine ghi 2.995/3.000 hàng và xử lý 239/240 khách yêu cầu xoá, tương ứng 656 hàng. Write ratio là **0,996**, insert lag p99 **0,168 s**, erasure lag p99 **0,281 s**. [Leaderboard](../results/leaderboard.csv) · [Biên bản lượt đua](../results/race-hv2A202603870-qd-int8-20261207-105138.json)

1. HNSW float32 đạt 2.688,8 QPS ở 16 client khi chỉ đọc, nhưng p99 vượt 25 ms ở mức 32 client. [Ramp](../results/ramp.csv)
2. Khi thêm ghi và xoá, HNSW ef_search=40 có p99 36,77 ms và insert lag p99 43,04 s, nên lựa chọn ban đầu trượt hai ngưỡng này ngay ở lượt dượt. [Churn](../results/churn-pg-hnsw-20261207-104954.json)
3. Qdrant ef=32 có recall 0,9007, sát ngưỡng 0,90, trong khi ef=64 đạt 0,9495 và 2.317,4 QPS ở 8 client. [Sweep](../results/sweep.csv)
4. Ở chi nhánh khoảng 1%, Qdrant có fill và recall bằng 1 với p99 5,535 ms, phù hợp với nhu cầu trả đủ hàng cho giao dịch viên. [Branch](../results/branch.csv)
5. Catch của exact trên PaySim là 0,8915 tại FPR 1%, vì vậy quyết định triển khai còn cần phép đo catch riêng cho Qdrant trên cùng tập nghiệp vụ. [Fraud](../results/fraud.csv)

## Phần E. Memo gửi hội đồng rủi ro

**Đề xuất.** Thử nghiệm Qdrant làm chỉ mục tìm kiếm, giữ PostgreSQL làm nguồn giao dịch và bảng ánh xạ khách hàng–vector. Lượt đua cho biên độ p99 11,73 ms so với ngân sách và đạt 2.416,7 QPS tại recall 0,9516. Fill ở chi nhánh 1% đạt 1. Trước khi chuyển lưu lượng thẻ, chạy song song trên cùng truy vấn, đối chiếu catch@1% với baseline PaySim 0,8915 và đo độ trễ toàn luồng. PaySim là mô phỏng, Cohere là proxy độ khó, bộ 100K nằm trong RAM và client closed loop có thể che thời gian chờ khi yêu cầu đến dồn dập. [Race](../results/leaderboard.csv) · [Branch](../results/branch.csv) · [Fraud](../results/fraud.csv)

**Cô lập và quyền xoá.** Gateway xác thực người gọi, tự gắn bộ lọc chi nhánh và từ chối truy vấn thiếu ngữ cảnh. Phần C ghi nhận 0 dòng sai chi nhánh trên 21 tổ hợp, nhưng kiểm thử đủ tám tình huống quyền vẫn là điều kiện trước triển khai. Với yêu cầu xoá hợp lệ, dùng customer_id tra toàn bộ ID, xoá trên các bản sao phục vụ và kiểm tra truy vấn sau commit. Erasure lag p99 0,281 giây chỉ đo phần xử lý trên engine. Phần tiếp nhận, xác minh, phối hợp và xử lý bản sao lưu nằm ngoài phép đo. NĐ 356 Điều 5 khoản 4 quy định phản hồi trong 2 ngày làm việc, thực hiện trong 20 ngày ở trường hợp thông thường. Điều 4 khoản 1 điểm k và khoản 2 là căn cứ hạn chế truy cập dữ liệu giao dịch nhạy cảm. [NĐ 356/2025/NĐ-CP](https://vanban.chinhphu.vn/?classid=1&docid=216387&orggroupid=2&pageid=27160)

**Lưu giữ và khôi phục.** Embedding còn liên kết được với khách qua bảng ánh xạ cần được bảo vệ như dữ liệu cá nhân. Theo Điều 4 khoản 1 điểm d và Điều 14 khoản 1–3, 5 của Luật 91, cần xét quyền yêu cầu xoá, căn cứ ngoại lệ tại Điều 19, nghĩa vụ thông báo và biện pháp ngăn khôi phục trái phép. Khi có căn cứ giữ lại, giới hạn dữ liệu theo mục đích và thời hạn đã phê duyệt, cách ly bản lưu khỏi chỉ mục phục vụ. VACUUM hoặc tối ưu segment thu hồi không gian theo lịch riêng. Không thấy ghost hit mới chỉ chứng minh kết quả truy vấn. Cần quản lý vòng đời snapshot, khoá mã hoá và áp lại nhật ký xoá trước khi mở hệ thống vừa khôi phục. [Luật 91/2025/QH15](https://vanban.chinhphu.vn/?docid=214590&pageid=27160)

**Vận hành.** Với giả định luồng phê duyệt phục vụ 24/7 và không chấp nhận dừng ngoài kế hoạch, lập phương án tối thiểu theo cấp độ 3, rồi xác định lại theo số khách hàng và thành phần có cấp cao nhất (Điều 5). Đề xuất xếp vector gắn với khách vào thông tin cá nhân, hạn chế tiếp cận và mã hoá khi lưu (Điều 4, 8). Hai kho cần quy trình backup, diễn tập restore và kiểm tra nhất quán sau khôi phục (Điều 22), đồng bộ thời gian và tập trung log truy cập, cấu hình, hiệu năng (Điều 26), cùng tài khoản dịch vụ có người chịu trách nhiệm và quyền quản trị được giám sát (Điều 28). TT 09/2020 hiện hết hiệu lực một phần, Điều 25 đã bị bãi bỏ. [TT 09/2020/TT-NHNN](https://vbpl.moj.gov.vn/nganhangnhanuoc/Pages/vbpq-van-ban-goc.aspx?ItemID=144532) · [TT 50/2024/TT-NHNN, Điều 22](https://vbpl.moj.gov.vn/laichau/Pages/vbpq-toanvan.aspx?ItemID=171687)

**Rollback.** Giữ phiên bản chỉ mục cũ nhận cùng luồng ghi và xoá trong giai đoạn canary. Nếu catch giảm vượt biên dao động đã xác lập, chuyển định tuyến về phiên bản cũ, đối chiếu vị trí nhật ký và kiểm tra truy vấn mẫu. Mục tiêu thiết kế là chuyển trong một phút với chỉ mục cũ đang nóng. Thời gian thực tế cần diễn tập.

## Ghi chú dùng AI

Codex đã cài môi trường, chạy benchmark trên máy học viên, chọn cấu hình, tổng hợp các bảng và soạn bản báo cáo. Số đo được đối chiếu với CSV/JSON do lab sinh, cấu hình được đối chiếu với leaderboard. Các ước lượng ngân sách, ngoại suy quy mô, kiến trúc và mục tiêu rollback là đề xuất phân tích. Học viên cần tự rà soát trước khi nộp.
