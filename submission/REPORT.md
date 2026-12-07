# Báo cáo Lab Ngày 21: Tra cứu giao dịch tương tự trong luồng phê duyệt thẻ

**Họ và tên:** Ngô Duy Khánh · **MSSV:** `2A202603870` · **Mã chạy:** `hv2A202603870`

**Môi trường và cấu hình đo:** Máy cá nhân dùng CPU Intel Core i7-13620H (16 luồng xử lý logic), RAM khả dụng 15,7 GiB, chạy Docker Desktop với tệp `compose.yaml` (ghim cứng `cpuset: "0-3"` cho container `d21lab-pg` chạy PostgreSQL 18 + pgvector 0.8.2 + VectorChord 1.1.1 và `cpuset: "4-7"` cho `d21lab-qdrant` chạy Qdrant 1.20.3; mỗi container giới hạn `mem_limit: 3g`). Trước khi đo đã tắt toàn bộ container ngoài bài lab. Lượt đo baseline exact (`fraud --index none`) chạy từ client Windows; toàn bộ các lượt đo tải, sweep, branch, leak, churn và race chạy từ client Ubuntu WSL2 trên cùng máy (7 dòng đầu trong [ramp.csv](../results/ramp.csv) có `errors > 0` và `qps = 0.0` do lỗi kết nối tiến trình con trên Windows được giữ nguyên không sửa tay và chỉ phân tích 7 dòng hợp lệ `errors = 0`). Bộ sinh dữ liệu chi nhánh (`data/bank/tx-branch.parquet`, 200.000 dòng, 70.021 khách hàng, trung bình 2,86 dòng/khách, tỷ trọng chi nhánh từ `0,00175` đến `0,1906`) đạt độ trung thực khớp sát PaySim: tỷ lệ gian lận `0,00297` (PaySim `0,00296`), tỷ trọng `TRANSFER` `0,1900` (PaySim `0,1924`), thống kê KS của `log(1 + amount)` bằng `0,0053` ở giao dịch hợp lệ và `0,0324` ở giao dịch gian lận, tỷ lệ rút cạn tài khoản ở ca gian lận `0,9798` (PaySim `0,9755`).

---

## Phần A. Ngân sách độ trễ và quy mô phục vụ

### A1. Phân rã ngân sách 100 ms và lý do đặt SLO trên p99

Luồng phê duyệt giao dịch thẻ trực tuyến có tổng ngân sách phản hồi **100 ms** tính từ khi cổng chuyển mạch nhận thông điệp cho đến khi trả quyết định chấp nhận/từ chối. Các bước xử lý tuần tự trong luồng được phân bổ như sau:

| Bước trong luồng phê duyệt | Ngân sách p99 (ms) | Nội dung xử lý |
|---|---:|---|
| 1. Mạng, TLS và API Gateway | 20 | Nhận gói tin từ switch thẻ, giải mã thông điệp, định tuyến nội bộ và trả phản hồi |
| 2. Xác thực thẻ và trích xuất đặc trưng | 15 | Kiểm tra trạng thái thẻ/hạn mức, đọc bộ đếm velocity 24h và chuẩn hoá 10 đặc trưng tiền giao dịch |
| 3. Tra cứu vector giao dịch tương tự | **25** | Truy vấn top-$k$ hàng xóm gần nhất trong bộ nhớ giao dịch đã gán nhãn |
| 4. Chấm điểm mô hình và bộ luật (Rule Engine) | 25 | Tổng hợp điểm kNN cùng mô hình ML và tập luật nghiệp vụ để ra quyết định |
| 5. Ghi nhật ký quyết định và biên dự phòng | 15 | Ghi nhận bản ghi audit đồng bộ và hấp thụ dao động mạng/lập lịch ngắn hạn |
| **Tổng cộng** | **100** | **Ngân sách toàn luồng phê duyệt đồng bộ** |

Vì các bước trên nối tiếp nhau trên đường găng (critical path), bước tra cứu vector không thể chiếm quá một phần tư tổng quỹ thời gian nên nhận ràng buộc **p99 ≤ 25 ms** (cần lưu ý phân vị p99 của tổng nhiều bước còn phụ thuộc tương quan giữa các bước, nên khi nghiệm thu vẫn phải đo p99 đầu-cuối).

**Vì sao đặt SLO trên p99 thay vì trung bình (mean)?**
1. **Trung bình che khuất phân phối đuôi dài:** Độ trễ truy vấn cơ sở dữ liệu có phân phối lệch phải mạnh do tranh chấp khoá, thu gom rác, lỗi trang bộ nhớ hoặc nhiễu lập lịch CPU. Một hệ thống có độ trễ trung bình 6 ms vẫn có thể có 1% yêu cầu vọt lên 40–60 ms.
2. **Tác động quy mô lớn ở luồng thanh toán:** Ở mức tải giờ cao điểm 2.000 giao dịch/giây (TPS), 1% yêu cầu ở đuôi p99 tương ứng **20 giao dịch thẻ mỗi giây (72.000 giao dịch mỗi giờ)** bị trễ hạn. Khi vượt ngưỡng 100 ms, giao dịch hoặc bị timeout từ chối nhầm tại POS gây mất trải nghiệm khách hàng, hoặc rơi sang chế độ duyệt bất đồng bộ khiến giao dịch gian lận kịp hoàn tất rút tiền trước khi bị chặn.
3. **Khuếch đại độ trễ đuôi qua chuỗi bước nối tiếp:** Trong đường ống gồm 5 chặng tuần tự, chỉ cần một chặng bị giật ở đuôi phân phối là toàn bộ yêu cầu đó vi phạm SLA 100 ms dù 4 chặng còn lại đạt mức trung bình.

### A2. Baseline Exact kNN trên PaySim và ngưỡng quy mô cần ANN

Theo dòng `index=none, setting=exact` trong [fraud.csv](../results/fraud.csv), bộ nhớ PaySim trước mốc chia thời gian phân vị 70 (`step <= 284`) gồm **70.119 dòng × 10 chiều** (tập truy vấn là các giao dịch sau mốc chia, chạy ở 1 client với `SET enable_indexscan = off`). Kết quả đo trực tiếp đạt **p50 = 9,822 ms** và **p99 = 14,652 ms** (`catch@1% = 0,8915`, `AUC = 0,9796`).

- **Ở quy mô ~70.119 dòng hiện tại:** Chỉ xét độ trễ 1 client, exact search (`p99 = 14,652 ms`) đã nằm dưới ngưỡng 25 ms nhờ toàn bộ bảng 10 chiều nằm gọn trong `shared_buffers = 1GB`, nên chưa bắt buộc dùng ANN nếu tải đồng thời rất thấp (dù biên dư cho tải cao gần như không còn vì mỗi truy vấn chiếm ~10 ms CPU).
- **Ước lượng ngưỡng bắt buộc phải có ANN:** Chi phí quét tuần tự exact kNN tăng tuyến tính $O(N \cdot d)$ theo số dòng $N$. Nhân tỷ lệ trực tiếp từ `p99 = 14,652 ms` tại `70.119` dòng trên cùng phần cứng và số chiều:
  - Chạm trần ngân sách **25 ms** tại khoảng $70.119 \times \frac{25}{14,652} \approx \mathbf{119.641\text{ dòng}}$ (~120 nghìn giao dịch, vẫn ở điều kiện lý tưởng 1 client trong RAM; dưới tải đồng thời nhiều luồng, ngưỡng này còn thấp hơn nữa).
  - Ở quy mô thực tế **100 triệu giao dịch**, một lượt quét tuyến tính sẽ mất xấp xỉ $14,652\text{ ms} \times \frac{100.000.000}{70.119} \approx 20.896\text{ ms} \approx \mathbf{20,9\text{ giây}}$ cho mỗi truy vấn (chưa kể băng thông đọc đĩa khi dữ liệu vượt khỏi RAM). Do đó ở quy mô hàng trăm nghìn đến hàng trăm triệu dòng, chỉ mục xấp xỉ ANN là bắt buộc.

### A3. Điểm đầu gối trên Cohere 100K, định luật Little và số replica cho 2.000 TPS

Kết quả tăng tải `pg-hnsw` (`ef_search=40`) trên tập Cohere (95.000 vector 768 chiều) từ các dòng hợp lệ (`errors = 0`) trong [ramp.csv](../results/ramp.csv) và biểu đồ [ramp.png](../results/ramp.png):

| `conc` | QPS ($X$) | Mean $R$ (ms) | p50 (ms) | p95 (ms) | p99 (ms) | $X \times R$ (tự tính) | `littles_L` | `server_cores` |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 11,1 | 90,30 | 50,24 | 306,08 | 563,29 | 1,00 | 1,00 | 0,99 |
| 2 | 805,4 | 2,48 | 1,76 | 5,44 | 12,67 | 2,00 | 2,00 | 1,66 |
| 4 | 2.063,0 | 1,94 | 1,68 | 3,69 | 4,83 | 4,00 | 4,00 | 3,13 |
| 8 | 2.559,0 | 3,13 | 2,92 | 5,59 | 7,67 | 8,01 | 8,01 | 3,90 |
| **16** | **2.688,8** | **5,95** | **5,03** | **12,41** | **18,29** | **16,00** | **16,00** | **3,90** |
| 32 | 2.682,5 | 11,95 | 8,72 | 27,41 | 35,71 | 32,06 | 32,06 | 3,94 |
| 64 | 2.611,5 | 24,57 | 16,69 | 53,56 | 68,72 | 64,16 | 64,16 | 3,89 |

*(Ghi chú: lượt `conc = 1` đầu tiên chịu chi phí nạp nóng trang chỉ mục vào cache nên độ trễ cao; từ `conc = 2` trở đi chỉ mục đã ấm hoàn toàn trong RAM).*

- **Vị trí đầu gối (knee):** Đầu gối nằm tại **16 client**. Cơ chế vật lý thể hiện rõ ở cột `server_cores`: container Postgres được ghim đúng 4 lõi CPU (`throttled_pct = 0,0%`), nên từ `conc = 8` sang `conc = 16` mức sử dụng CPU đã chạm trần `3,90 / 4,00` lõi; QPS chỉ tăng thêm 5,1% (`2.559,0` → `2.688,8`) nhưng `p99 = 18,29 ms` vẫn nằm trong ngân sách 25 ms. Khi đẩy lên `conc = 32` và `64`, toàn bộ 4 lõi đã bão hoà (`3,94` lõi) nên QPS không thể tăng thêm (`2.682,5` rồi giảm về `2.611,5` do chi phí chuyển ngữ cảnh), các yêu cầu xếp hàng chờ CPU làm độ trễ trung bình tăng gấp đôi mỗi bậc (`5,95` → `11,95` → `24,57 ms`) và `p99` vọt lên **35,71 ms** rồi **68,72 ms**, phá vỡ SLO 25 ms.
- **Kiểm chứng định luật Little ($L = X \cdot R$):** Trong mô hình tải vòng kín (closed-loop) với thời gian suy nghĩ của client bằng 0, tổng số yêu cầu đang nằm trong hệ thống $L$ luôn xấp xỉ số luồng đồng thời `conc`. Tại đầu gối `conc = 16`, tích $2.688,8 \text{ truy vấn/s} \times 0,00595 \text{ s} = 15,998 \approx 16,00$, khớp chính xác với cột `littles_L = 16,0` ở mọi mức tải.
- **Số bản sao (replica) cho 2.000 TPS giờ cao điểm:** Nếu chỉ xét năng lực đọc thuần tuý theo phép đo closed-loop trên, **1 bản sao** (4 lõi CPU) đã đạt `2.063,0 QPS` ngay từ `conc = 4` (`p99 = 4,83 ms`) và đạt cực đại `2.688,8 QPS` tại `conc = 16` (`p99 = 18,29 ms ≤ 25 ms`). Tuy nhiên, trong vận hành ngân hàng thực tế, lưu lượng thẻ đến theo mô hình **open-loop** có các đợt dồn dập (burst) gây xếp hàng khi hiệu suất sử dụng CPU tiến gần 75% ($2.000 / 2.688,8$), đồng thời phải gánh luồng ghi/xoá liên tục (làm thông lượng `pg-hnsw` tụt xuống `1.433,3 QPS` như đo ở Phần D) và đáp ứng yêu cầu chịu lỗi $N+1$ 24/7. Do đó, cần triển khai tối thiểu **2 replica phục vụ đọc** (hoặc **3 replica** nếu dùng `pg-hnsw` vừa nhận luồng ghi vừa dự phòng 1 node sự cố) để mỗi bản sao vận hành dưới vùng đầu gối (~1.000 TPS/replica), giữ ổn định `p99 ≤ 25 ms`.

---

## Phần B. Đánh đổi chỉ mục và chỉ số nghiệp vụ

### B1. Đường cong Recall–QPS trên Cohere 100K

Bảng dưới tổng hợp 3 cấu hình đã build và sweep tại `conc = 8` trong [sweep.csv](../results/sweep.csv) và [state.json](../results/state.json), chọn giá trị tham số tìm kiếm nhỏ nhất đạt ngưỡng `recall@10 ≥ 0,90` (đường biên Pareto hiển thị trong [pareto.png](../results/pareto.png)):

| Engine | Tham số build | Build (s) | Dung lượng (MB) | RAM container (MB) | Điểm đạt `recall ≥ 0,90` rẻ nhất | Recall@10 | QPS (`c=8`) | p99 `c=8` (ms) |
|---|---|---:|---:|---:|---|---:|---:|---:|
| `pg-hnsw` | mặc định (`m=16, ef_construction=64`) | 72,0 | 371,1 *(index)* | 838,0 | `ef_search=20` | 0,9042 | **4.723,8** | 3,29 |
| `pg-vchordrq` | mặc định (`lists=300, build_threads=4`) | **13,8** | 394,4 *(index)* | 881,3 | `probes=10` | 0,9061 | 2.485,1 | 9,39 |
| `qd-int8` | mặc định (`m=16, ef_construct=64`, INT8) | 47,7 | 402,0 *(collection)* | **475,1** | `ef=32` | 0,9007 | 2.082,5 | 7,03 |

*(Ghi chú: dung lượng của PostgreSQL là kích thước quan hệ chỉ mục `items_ann`, còn `disk_mb` của Qdrant đo toàn bộ thư mục collection gồm cả vector gốc float32 trên đĩa, đồ thị HNSW và bản nén INT8; tại `ef=64`, `qd-int8` đạt `recall = 0,9495` và `2.317,4 QPS` với `p99 = 5,81 ms`).*

- **Đánh đổi giữa VectorChord (`pg-vchordrq`) và HNSW (`pg-hnsw`):** VectorChord build nhanh gấp **$72,0 / 13,8 = 5,22\text{ lần}$** so với `pg-hnsw`. Về cơ chế, `pg-hnsw` phải chèn tuần tự/bán song song từng vector vào đồ thị nhiều tầng, mỗi lần chèn phải duyệt tìm `ef_construction = 64` ứng viên và cắt tỉa cạnh hai chiều ($m = 16$). Ngược lại, `pg-vchordrq` (IVF + RaBitQ) chỉ chạy phân cụm tâm cầu (`lists = 300`, `build_threads = 4`) rồi lượng tử hoá từng vector độc lập sang mã nhị phân mở rộng RaBitQ, hầu như không tốn bước tìm kiếm đồ thị lúc lập chỉ mục. Đổi lại, lúc truy vấn ở vùng `recall ≈ 0,90`, `pg-vchordrq` phải quét tuần tự `probes = 10/300` cụm (~3.167 vector ứng viên), ước lượng khoảng cách từ mã RaBitQ rồi đọc lại vector gốc để tinh chỉnh, nên thông lượng chỉ đạt `2.485,1 QPS` — tức **mất 47,4% QPS** (chỉ bằng 52,6% của `pg-hnsw` tại `ef_search=20`) và `p99` tăng gần gấp ba (`3,29` → `9,39 ms`).
- **Hiệu quả nén của `qd-int8`:** Qdrant nén vô hướng mỗi chiều float32 (4 byte) thành số nguyên INT8 (1 byte, `quantile = 0,99`) và ghim bản nén trong RAM để duyệt đồ thị HNSW, sau đó chỉ đọc vector gốc để chấm lại (`rescore = 1`, `oversampling = 2,0`, tức $2k = 20$ ứng viên). Nhờ vậy RAM toàn container Qdrant chỉ tốn **475,1 MB** (giảm **43,3%** so với `838,0 MB` của `pg-hnsw` và giảm **46,1%** so với `881,3 MB` của `pg-vchordrq`).

### B2. Dao động giữa các lần chạy và ngưỡng khác biệt đáng tin

Ba lượt chạy lặp liên tiếp cấu hình `pg-hnsw` tại cùng điểm `ef_search=40` (`conc = 8`, các dòng lúc `10:32:11`, `10:32:25`, `10:32:39` trong [sweep.csv](../results/sweep.csv)) cho kết quả:
- **QPS:** lần lượt đạt **2.702,5**, **2.874,2** và **2.889,8 QPS** (trung bình `2.822,2 QPS`), biên độ chênh lệch cực đại – cực tiểu là **187,3 QPS** (tương đương **6,6%** giá trị trung bình); `p99` ở 8 client dao động từ `5,73 ms` đến `8,84 ms`. Nếu tính cả điểm `ef_search=40` trong lượt sweep tổng thể ngay trước đó (`2.450,4 QPS`, `p99 = 8,19 ms` lúc `10:31:09`), biên độ dao động lên tới `439,4 QPS` (~15,9%).
- **Recall@10:** giữ nguyên tuyệt đối **0,9544** qua tất cả các lượt chạy, vì trên một đồ thị HNSW tĩnh không có ghi đồng thời, đường duyệt tham lam với cùng tập vector truy vấn là hoàn toàn tất định.
- **Ngưỡng khác biệt đáng tin:** Do nhiễu lập lịch tiến trình giữa host WSL2 và Docker, trạng thái cache CPU và gợn sóng I/O tạo ra biên dao động tự nhiên ~7% (và tới ~15% giữa các pha tải khác nhau), hai cấu hình chỉ nên được kết luận là khác biệt có ý nghĩa về hiệu năng khi chênh lệch QPS vượt **10–15%** và được xác nhận nhất quán qua ít nhất 3 lần đo lặp xen kẽ.

### B3. Recall kỹ thuật so với tỷ lệ bắt gian lận nghiệp vụ trên PaySim

Bảng tổng hợp các điểm đo tiêu biểu từ [fraud.csv](../results/fraud.csv) (bộ nhớ `70.119` dòng trước phân vị giờ 70, kiểm tra trên các giao dịch tương lai với ngân sách báo động giả cố định `FPR = 1%`; mỗi cấu hình HNSW được build lại độc lập **3 lần** để đo phương sai xây dựng đồ thị):

| Chỉ mục & cấu hình build | Tham số tìm kiếm | Fill | Recall@10 (lần 1 / 2 / 3) | Catch@1% (lần 1 / 2 / 3) | AUC (lần 1) | p99 1c (ms, lần 1) |
|---|---|---:|---|---|---:|---:|
| Exact (`index=none`) | quét toàn bảng | 1,0000 | 1,0000 | **0,8915** | 0,9796 | 14,652 |
| HNSW `m=16, ef_construction=64` | `ef_search=5` | **0,5006** | 0,4829 / 0,4894 / 0,4855 | 0,8853 / 0,8776 / 0,8869 | 0,9664 | 3,621 |
| HNSW `m=16, ef_construction=64` | `ef_search=40` | 1,0000 | 0,9687 / 0,9781 / 0,9688 | 0,8891 / 0,8873 / 0,8882 | 0,9791 | 3,497 |
| HNSW `m=16, ef_construction=64` | `ef_search=100` | 1,0000 | 0,9731 / 0,9812 / 0,9735 | 0,8895 / 0,8915 / 0,8917 | 0,9792 | 3,749 |
| HNSW `m=4, ef_construction=16` | `ef_search=5` | **0,5004** *(~0,50)* | 0,3883 / 0,4372 / 0,3655 | **0,8062 / 0,8692 / 0,7724** | 0,9284 | 1,140 |
| HNSW `m=4, ef_construction=16` | `ef_search=40` | 1,0000 | 0,7156 / 0,8348 / 0,7043 | 0,8551 / 0,8734 / 0,8420 | 0,9641 | 0,992 |
| IVFFlat `lists=265` | `probes=1` | **0,9997** | 0,8808 | 0,8924 | 0,9774 | 1,248 |
| IVFFlat `lists=265` | `probes=4` | 1,0000 | 0,9987 | 0,8911 | 0,9796 | 2,318 |

- **B3a. Hiện tượng `fill < 1`:** Ở cả 6 lượt HNSW đặt `hnsw.ef_search = 5` trong khi yêu cầu `LIMIT k = 10`, tỷ lệ điền đầy chỉ đạt **`fill ≈ 0,50`** (`0,5006` ở `m=16`; `0,5004`, `0,5003`, `0,5000` ở `m=4`); ngoài ra IVFFlat `lists=265, probes=1` cũng có `fill = 0,9997 < 1` ở một vài truy vấn rơi vào tâm cụm có ít hơn 10 điểm. **Cơ chế:** Khi duyệt tầng 0 của HNSW, pgvector chỉ cấp phát hàng đợi ứng viên động có kích thước tối đa bằng `ef_search`; khi `ef_search = 5 < k = 10`, bộ quét chỉ giữ tối đa ~5 nút ứng viên nên chỉ trả về 5 dòng cho mệnh đề `LIMIT 10`. Truy vấn hoàn tất hợp lệ với mã thành công và **không phát sinh bất kỳ exception nào**. Trong production, lỗi suy giảm âm thầm này phải được bắt bằng metric giám sát tỷ lệ số hàng trả về `fill_rate = returned_rows / k` (cảnh báo khi trung bình hoặc phân vị p01 của `fill_rate < 1,0`), tỷ lệ truy vấn rỗng `empty_result_rate`, kết hợp kiểm tra cấu hình cưỡng bức `ef_search >= k` khi khởi động dịch vụ.
- **B3b. Vì sao giảm recall theo hai cách khác nhau lại tác động rất khác lên `catch@1%`?**
  - Với **HNSW `m=16, ef_search=5`**, so với Exact (`recall = 1,0`, `catch@1% = 0,8915`), `recall` sụt tới ~51,4 điểm phần trăm (còn `0,4829–0,4894`) nhưng `catch@1%` chỉ giảm **0,46 đến 1,39 điểm phần trăm** (`0,8776–0,8869`, biên dao động giữa 3 lần build chỉ `0,93` điểm phần trăm).
  - Ngược lại, với **HNSW `m=4, ef_construction=16, ef_search=5`**, `recall` giảm xuống `0,3655–0,4372` (~56–63 điểm phần trăm) kéo `catch@1%` lao dốc mạnh xuống `0,7724–0,8692` (mất tới **11,91 điểm phần trăm** ở lần build thứ 3, và biên dao động giữa 3 lần build vọt lên **9,68 điểm phần trăm**; ngay cả ở `ef_search=40`, `catch@1%` vẫn kẹt ở `0,8420–0,8734`).
  - **Cơ chế:** Điểm gian lận của lab tính theo trung bình nhãn có trọng số nghịch đảo khoảng cách $w_i = \frac{1}{d_i + 0,001}$ ([bank.py](../vlab/bank.py)). Trong không gian 10 đặc trưng tiền giao dịch của PaySim, các giao dịch gian lận (đặc biệt hành vi rút cạn số dư `drains_account = 1` ở `TRANSFER`/`CASH_OUT`) tụ thành các cụm rất đặc: một hàng xóm gian lận nằm cực gần ($d \approx 0$) có trọng số nặng gấp hàng trăm đến hàng nghìn lần các hàng xóm thứ 6..10 ở xa. Khi đồ thị đủ dày (`m = 16`), dù `ef_search = 5` cắt mất 5 hàng xóm thứ 6..10 (làm `recall@10` mất một nửa), phép duyệt vẫn định vị trúng cụm đúng và lấy được 5 hàng xóm gần nhất quyết định điểm số. Trái lại, khi `m = 4, ef_construction = 16`, bậc kết nối quá thấp cộng với việc HNSW gán tầng nút ngẫu nhiên khi build khiến đồ thị bị phân mảnh cầu nối: đường đi tham lam bị mắc kẹt ở cực tiểu địa phương thuộc vùng giao dịch hợp lệ, bỏ sót hoàn toàn cụm gian lận — và xác suất nối được "cầu" qua tầng trên thay đổi mạnh theo hạt giống ngẫu nhiên của từng lần build.
  - **Khuyến nghị SLO cho hội đồng:** Phải đặt SLO trên **cả `recall@k` lẫn `catch@1% FPR`**. `catch@1%` đo trực tiếp hiệu quả ngăn chặn thất thoát tài chính, nhưng trong thực tế nhãn gian lận xác nhận (khiếu nại/điều tra) luôn có độ trễ nhiều ngày đến nhiều tuần; trong khi đó `recall@k` (đo tức thời bằng cách chạy exact kNN đối chiếu trên một tỷ lệ nhỏ lưu lượng shadow mỗi giờ) đóng vai trò chỉ báo kỹ thuật sớm để phát hiện ngay lập tức sự cố suy biến chỉ mục hoặc cấu hình sai trước khi thiệt hại nghiệp vụ tích luỹ.
- **B3c. Giá trị của ANN khi Exact đã vừa ngân sách trên tập nhỏ & bài toán 100 triệu dòng:** Trên 70.119 dòng × 10 chiều ở 1 client, exact search (`p99 = 14,652 ms`) đạt ngân sách đơn lẻ nhưng tiêu tốn `p50 = 9,822 ms` CPU mỗi lượt, tức một lõi CPU chỉ xử lý được ~100 QPS. Chuyển sang ANN (`HNSW m=16, ef_search=40`) kéo `p50` xuống `0,585–1,093 ms` và `p99` xuống `0,959–3,497 ms`, giải phóng ~10 lần tài nguyên CPU để phục vụ hàng nghìn giao dịch đồng thời dưới ngân sách 25 ms. Khi mở rộng lên **100 triệu giao dịch**, như đã tính ở A2, exact search mất ~20,9 giây mỗi truy vấn (và nếu mở rộng lên vector nhúng nhiều chiều còn vượt xa dung lượng RAM), nên ANN là lựa chọn duy nhất khả thi.
- **B3d. Độ trôi gian lận theo thời gian và mối liên hệ với độ tươi Phần D:** Theo thống kê gốc trong [paysim-stats.json](../data/paysim/paysim-stats.json), tỷ lệ gian lận trôi mạnh hơn 12 lần từ tuần 0 (`0,225%`) và tuần 1 (`0,149%`) lên tuần 3 (`1,881%`) và tuần 4 (`2,815%`). Nếu bộ nhớ vector không được cập nhật kịp thời ("già" đi), khi xuất hiện đợt tấn công hoặc phương thức chiếm đoạt tài khoản mới, truy vấn sẽ không có hàng xóm gian lận tương ứng trong chỉ mục, làm điểm kNN bị pha loãng bởi các giao dịch hợp lệ cũ và khiến `catch@1%` sụt giảm đúng vào cao điểm tấn công. Cam kết độ tươi `insert_lag_p99_s ≤ 2 s` ở Phần D đảm bảo ngay khi một giao dịch được xác nhận là gian lận, nó lập tức khả dụng cho tra cứu trong vòng 2 giây để chặn các giao dịch rút tiền kế tiếp trong cùng đợt tấn công; song song đó, ngân hàng vẫn cần giám sát riêng độ trễ nghiệp vụ từ lúc phát sinh giao dịch đến lúc có nhãn xác nhận (label delay).

---

## Phần C. Lọc theo chi nhánh và cô lập dữ liệu (RLS)

Bảng kết quả đo 7 chế độ lọc trên 180.000 giao dịch (`k = 10`, `ef_search = 40`, 300 truy vấn ở 1 client) cho 3 chi nhánh đại diện từ [branch.csv](../results/branch.csv) — **CN 1** (`share = 9,78%`, 17.605 dòng), **CN 18** (`share = 1,04%`, 1.864 dòng) và **CN 95** (`share = 0,20%`, 358 dòng). Mọi ô ghi **`fill / recall / p99 (ms)`** kèm kế hoạch thực thi (`plan`); cả 21 tổ hợp đều có **`foreign_rows = 0`**:

| Chế độ | CN 1 (`9,78%`) | CN 18 (`1,04%`) | CN 95 (`0,20%`) | Kế hoạch thực thi (`CN 1` / `CN 18` / `CN 95`) |
|---|---|---|---|---|
| `post-filter` | `0,396 / 0,3760 / 1,131` | `0,045 / 0,0447 / 1,995` | `1,000 / 1,0000 / 1,753` | HNSW / HNSW / btree bitmap + sort |
| `iterative-strict` | `1,000 / 0,9377 / 4,033` | `1,000 / 0,9300 / 19,666` | `1,000 / 1,0000 / 1,270` | HNSW / HNSW / btree bitmap + sort |
| `iterative-relaxed` | `1,000 / 0,9420 / 2,172` | `1,000 / 0,9713 / 7,415` | `1,000 / 1,0000 / 1,224` | HNSW / HNSW / btree bitmap + sort |
| `exact-btree` | `1,000 / 1,0000 / 20,186` | `1,000 / 1,0000 / 2,799` | `1,000 / 1,0000 / 1,309` | btree bitmap + sort (cả 3 chi nhánh) |
| `rls` | `0,396 / 0,3760 / 3,773` | `0,045 / 0,0447 / 2,605` | `1,000 / 1,0000 / 2,562` | HNSW / HNSW / btree bitmap + sort |
| `rls-iterative` | `1,000 / 0,9377 / 5,587` | `1,000 / 0,9300 / 24,982` | `1,000 / 1,0000 / 3,066` | HNSW / HNSW / btree bitmap + sort |
| `qdrant` | `1,000 / 1,0000 / 7,465` | `1,000 / 1,0000 / 5,535` | `1,000 / 1,0000 / 3,533` | filtered HNSW / payload exact / payload exact |

### C1. Fill kỳ vọng khi lọc sau HNSW và bẫy kiểm thử "0 dòng lạ"

- **So sánh fill kỳ vọng và số đo:** Khi `hnsw.iterative_scan = off`, pgvector duyệt HNSW lấy tối đa `ef_search = 40` ứng viên gần nhất toàn ngân hàng rồi mới áp mệnh đề `WHERE branch_id = ...` (ở `post-filter`) hoặc biểu thức policy RLS (ở `rls`). Với chi nhánh chiếm tỷ trọng $s$, số dòng sống sót qua bộ lọc kỳ vọng là $40 \times s$, tương ứng $\mathbb{E}[\text{fill}] \approx \min\!\left(1,\; \frac{40 \times s}{10}\right) = \min(1,\; 4s)$:
  - **CN 1 ($s = 0,0978$):** Kỳ vọng $40 \times 0,0978 / 10 = \mathbf{0,3912}$ — số đo thực tế ở cả `post-filter` và `rls` đều bằng **0,396** (`recall = 0,3760`), trùng khớp chặt chẽ.
  - **CN 18 ($s = 0,0104$):** Kỳ vọng $40 \times 0,0104 / 10 = \mathbf{0,0416}$ — số đo thực tế ở cả `post-filter` và `rls` đều bằng **0,045** (`recall = 0,0447`), trùng khớp chặt chẽ.
  - **CN 95 ($s = 0,0020$):** Nếu vẫn đi qua HNSW post-filter thì kỳ vọng chỉ đạt `0,008`, nhưng thực tế đạt **1,000** ở cả hai chế độ vì trình tối ưu hoá truy vấn của Postgres nhận thấy chi nhánh quá nhỏ nên bỏ qua HNSW để quét B-tree (xem C2).
- **Trải nghiệm của giao dịch viên ở chi nhánh 1% (CN 18):** Với `fill = 0,045` cho yêu cầu 10 giao dịch tương tự, trung bình mỗi lượt tra cứu giao dịch viên chỉ nhận được **0,45 dòng** — tức phần lớn các ca thẩm định màn hình hiển thị **danh sách trống rỗng (0 kết quả)**, các ca còn lại chỉ hiện 1–2 dòng rời rạc, làm tê liệt hoàn toàn chức năng tham chiếu gian lận dù chi nhánh đó có tới 1.864 giao dịch lịch sử trong bảng.
- **Vì sao kiểm thử chỉ đếm `foreign_rows == 0` có thể báo đạt dù hệ thống đang hỏng?** Vì một truy vấn trả về tập rỗng (0 dòng) hoặc thiếu hụt nghiêm trọng (`fill = 0,045`) hiển nhiên có 0 dòng thuộc chi nhánh khác (`foreign_rows = 0`). Nếu bộ kiểm thử chỉ kiểm tra tính cô lập bảo mật mà không kiểm tra tính đầy đủ (`fill == 1,0` khi chi nhánh có $\ge k$ dòng và `recall` đạt chuẩn), lỗi suy kiệt kết quả do post-filtering sẽ lọt qua toàn bộ cổng kiểm thử tự động.

### C2. Kế hoạch truy vấn theo quy mô chi nhánh và luật chọn đường

- Tại **CN 95 (`0,20%`, 358 dòng)**, cột `plan` của cả 6 chế độ trên Postgres đều là **`btree bitmap + sort`**: trình lập kế hoạch ước lượng việc đọc chỉ mục B-tree `tx_branch_branch` để lấy đúng 358 bản ghi rồi tính khoảng cách L2 chính xác và sắp xếp rẻ hơn nhiều so với duyệt đồ thị HNSW toàn bảng. Nhờ tính khoảng cách chính xác trên 100% dữ liệu của chi nhánh, chế độ này luôn đạt **`fill = 1,0`** và **`recall = 1,0000`** với `p99` chỉ `1,224–3,066 ms`.
- Tại **CN 1 (`9,78%`, 17.605 dòng)**, ép dùng `exact-btree` buộc Postgres đọc và tính khoảng cách trên cả 17.605 bản ghi rồi sort, làm `p50` lên `9,917 ms` và **`p99 = 20,186 ms`** ở 1 client (sát trần 25 ms, không chịu nổi tải đồng thời). Trong khi ở **CN 18 (`1,04%`, 1.864 dòng)**, `exact-btree` chỉ mất **`p99 = 2,799 ms`** với `recall = 1,0000` — nhanh hơn gấp 7 lần `iterative-strict` (`19,666 ms`) và gần 3 lần `iterative-relaxed` (`7,415 ms`).
- **Đề xuất luật chọn đường theo kích thước chi nhánh:**
  1. **Chi nhánh nhỏ ($N_{\text{branch}} \lesssim 2.500\text{–}3.000$ dòng, tức tỷ trọng $\lesssim 1,5\%$ trên tập 180K):** Chọn đường **quét exact qua B-tree `(branch_id)` + Sort** để đạt `recall = 1,0`, `fill = 1,0` và `p99 ~1–3 ms`.
  2. **Chi nhánh vừa và lớn ($N_{\text{branch}} > 3.000$ dòng, tỷ trọng $\gtrsim 2\%$):** Dùng **HNSW với `iterative_scan = relaxed_order` kèm bước re-sort ngoài** (ở CN 1 giảm `p99` gần 10 lần từ `20,186 ms` xuống `2,172 ms` mà vẫn giữ `fill = 1,0`, `recall = 0,9420`).

### C3. So sánh `iterative-strict` và `iterative-relaxed`

- **Đánh đổi đo được:** Ở CN 1, chuyển từ `strict` sang `relaxed` giảm `p99` từ `4,033 ms` xuống `2,172 ms` (`recall` tăng nhẹ `0,9377` → `0,9420`). Ở chi nhánh hẹp CN 18 (`1,04%`), lợi ích càng rõ rệt: `p99` giảm **62,3%** (từ `19,666 ms` xuống `7,415 ms`; trong khi `rls-iterative` dùng `strict` đã chạm `24,982 ms`, sát mép đứt SLO 25 ms ngay ở 1 client!) và `recall` tăng từ `0,9300` lên `0,9713`.
- **Cơ chế và lý do bắt buộc sắp xếp lại bên ngoài:** Khi tiếp tục mở rộng đồ thị HNSW từng chặng để gom đủ $k$ dòng khớp điều kiện lọc, `strict_order` buộc mỗi nút xuất ra phải tuân thủ nghiêm ngặt thứ tự khoảng cách không giảm, làm tăng chi phí điều phối biên tìm kiếm. `relaxed_order` cho phép xuất ứng viên linh hoạt hơn khi duyệt các vùng lân cận trên đồ thị nên tốc độ quét nhanh hơn và phủ được nhiều ứng viên tốt hơn, đổi lại **dòng trả ra từ nút quét chỉ mục không còn đảm bảo thứ tự khoảng cách tăng dần**. Vì bộ lập kế hoạch PostgreSQL 17/18 mặc định coi đầu ra của HNSW Index Scan đã có thứ tự và bỏ qua phép Sort, truy vấn bắt buộc phải bọc kết quả trong `WITH c AS MATERIALIZED (...) SELECT ... ORDER BY d + 0`. **Nếu quên bước sắp xếp lại bên ngoài:** danh sách giao dịch tương tự hiển thị trên màn hình thẩm định sẽ bị đảo lộn thứ tự xa – gần, và mọi logic nghiệp vụ cắt lấy top-$m$ hàng đầu ($m < k$) hoặc ưu tiên kiểm tra hàng đầu tiên sẽ lấy nhầm hàng xóm ở xa thay vì hàng xóm gần nhất.

### C4. Kết quả 8 phép thử rò rỉ RLS, cách khắc phục và kiểm thử CI tự động

Kết quả thực thi trực tiếp từ [leak-20261207-152651.json](../results/leak-20261207-152651.json) (người gọi thuộc **CN 18** có `1.864` dòng hợp lệ; chi nhánh khác dùng trong phép thử tái sử dụng kết nối là **CN 1** có `17.605` dòng; toàn bảng `tx_branch` có `180.000` dòng, tức `178.136` dòng ngoài CN 18):

| # | Phép thử (`probe`) | Dòng thấy (`visible`) | Dòng chi nhánh khác (`foreign`) | Ý nghĩa kỹ thuật |
|---:|---|---:|---:|---|
| 1 | `analyst + SET LOCAL branch` | 1.864 | 0 | Đường chuẩn an toàn: `SET LOCAL ROLE analyst` + `set_config(..., true)` chỉ thấy đúng 1.864 dòng của CN 18. |
| 2 | `analyst, quên đặt branch` | 0 | 0 | **Fail-closed:** `nullif(current_setting('app.branch_id', true), '')::int` trả `NULL`, chặn toàn bộ bảng (0 dòng). |
| 3 | `pool: request trước SET (session), request sau quên` | 17.605 | **17.605** | **Đường lách 1 (rò ngữ cảnh connection pool):** `set_config(..., false)` ở mức session của request CN 1 còn lưu lại trên kết nối, làm request kế tiếp thấy toàn bộ 17.605 dòng của CN 1. |
| 4 | `view của superuser (security_invoker=false)` | 180.000 | **178.136** | **Đường lách 2 (view mặc định):** View chạy theo quyền chủ sở hữu (`postgres` là superuser nên vượt cả `FORCE RLS`), lộ toàn bộ 180.000 dòng. |
| 5 | `view security_invoker=true` | 1.864 | 0 | Bản sửa đường lách 2: `WITH (security_invoker = true)` buộc áp RLS theo người gọi (`analyst`), chặn 100% dòng lạ. |
| 6 | `hàm SECURITY DEFINER (top-k)` | 10 | **8** | **Đường lách 3 (hàm quyền chủ sở hữu):** Hàm chạy dưới quyền `postgres`, quét HNSW toàn ngân hàng và làm lộ 8/10 hàng xóm thuộc chi nhánh khác. |
| 7 | `hàm SECURITY INVOKER (top-k)` | 2 | 0 | Bản sửa đường lách 3: chạy theo quyền người gọi nên `foreign_rows = 0`; chỉ trả **2/10 dòng** vì HNSW (`ef_search=40`) bị RLS lọc hậu kỳ mà chưa bật `iterative_scan`. |
| 8 | `role BYPASSRLS (etl_job)` | 180.000 | **178.136** | **Đường lách 4 (role đặc quyền):** `etl_job` có `BYPASSRLS` nên thấy toàn bảng theo thiết kế nạp batch; nếu dùng nhầm cho API sẽ vô hiệu hoá RLS. |

**Cách sửa và kiểm thử tự động trong CI cho 4 đường lách RLS:**

| Đường lách | Biện pháp khắc phục triệt để | Kiểm thử tự động trong pipeline CI trước khi lên production |
|---|---|---|
| **1. Rò phiên trên Connection Pool** | Bắt buộc tầng truy cập DB luôn bọc truy vấn trong transaction và chỉ dùng `SET LOCAL ROLE ...` cùng `SELECT set_config('app.branch_id', $1, true)` (`is_local = true`); cấu hình PgBouncer ở chế độ transaction pooling kèm `DISCARD ALL`/`RESET ALL`. | Mở 1 kết nối từ pool của ứng dụng, gọi API với danh tính CN 1, sau đó mượn lại chính kết nối đó gọi truy vấn dưới role `analyst` không gắn `branch_id` (hoặc gắn CN 18): CI assert kết quả thiếu ngữ cảnh phải trả `0` dòng và kết quả CN 18 có `count(*) FILTER (WHERE branch_id <> 18) = 0`. |
| **2. View mặc định chạy quyền Owner** | Khai báo `WITH (security_invoker = true)` cho mọi view phục vụ tra cứu và chuyển quyền sở hữu bảng/view khỏi tài khoản `superuser` sang role quản trị schema có `NOBYPASSRLS` + `FORCE ROW LEVEL SECURITY`. | Chạy truy vấn kiểm tra catalog: `SELECT relname FROM pg_class c JOIN pg_namespace n ON n.oid=c.relnamespace WHERE c.relkind='v' AND n.nspname='public' AND has_table_privilege('analyst', c.oid, 'SELECT') AND NOT COALESCE('security_invoker=true' = ANY(c.reloptions), false)` — CI fail ngay nếu tập kết quả khác rỗng. |
| **3. Hàm `SECURITY DEFINER`** | Viết mọi hàm tra cứu cho ứng dụng ở chế độ `SECURITY INVOKER` (kèm `SET LOCAL hnsw.iterative_scan = relaxed_order` và re-sort để vừa đảm bảo `foreign_rows = 0` vừa đạt `fill = 1,0`); thu hồi quyền `EXECUTE` (`REVOKE ALL ... FROM PUBLIC, analyst`) trên mọi hàm `SECURITY DEFINER`. | Kiểm tra catalog trong CI: `SELECT proname FROM pg_proc p JOIN pg_namespace n ON n.oid=p.pronamespace WHERE n.nspname='public' AND p.prosecdef = true AND has_function_privilege('analyst', p.oid, 'EXECUTE')` phải trả `0` dòng; đồng thời gọi hàm top-10 với `branch_id = 18` và assert `count(*) = 10 AND count(*) FILTER (WHERE branch_id <> 18) = 0`. |
| **4. Role `BYPASSRLS` / Superuser** | Tách riêng tài khoản dịch vụ ứng dụng (`NOBYPASSRLS`, `NOSUPERUSER`) khỏi tài khoản batch `etl_job`; khoá cứng danh sách đặc quyền trong mã kiểm toán hạ tầng. | Kiểm tra catalog trong CI: assert tài khoản cấu hình trong DSN của API có `rolsuper = false AND rolbypassrls = false`, đồng thời `SELECT rolname FROM pg_roles WHERE (rolsuper OR rolbypassrls) AND rolname NOT IN ('postgres', 'etl_job')` phải trả `0` dòng. |

### C5. Chiến lược lập kế hoạch của Qdrant và cơ chế cưỡng bức filter

- **Đường đi của Qdrant theo cột `plan`:** Trong [txstore.py](../vlab/txstore.py), Qdrant đặt `full_scan_threshold = 100 KB`, tương ứng $\lfloor 100 \times 1.024 / (10 \times 4) \rfloor = \mathbf{2.560\text{ vector}}$ 10 chiều.
  - Ở **CN 95 (358 điểm khớp < 2.560)** và **CN 18 (1.864 điểm khớp < 2.560)**: Qdrant chọn **`payload-index scan (exact)`** — tra chỉ mục payload `branch_id` lấy danh sách điểm của chi nhánh rồi tính khoảng cách Euclid chính xác, cho `fill = 1,0`, `recall = 1,0000` (`p99` lần lượt `3,533 ms` và `5,535 ms`).
  - Ở **CN 1 (17.605 điểm khớp ≥ 2.560)**: Qdrant tự chuyển sang **`filtered HNSW`** (duyệt xấp xỉ trên đồ thị HNSW đã được chèn thêm các cạnh nối nội bộ theo payload `branch_id` nhờ tạo payload index trước khi nạp dữ liệu), đạt `fill = 1,0` và `recall = 1,0000` (xấp xỉ trên đồ thị nhưng trùng khít top-10 thật ở không gian 10 chiều với `ef = 40`) tại `p99 = 7,465 ms`.
  - Quy tắc rẽ nhánh quanh ngưỡng `~2.560` điểm của Qdrant **tương đồng trực tiếp với luật chọn đường hai chế độ đã đề xuất ở C2** (tập con nhỏ thì quét exact theo chỉ mục thuộc tính, tập con lớn thì duyệt đồ thị ANN), với ưu thế là đồ thị HNSW của Qdrant nhận biết bộ lọc ngay trong bước nhảy cạnh thay vì lọc hậu kỳ.
- **Cơ chế bắt buộc filter khi Qdrant không có RLS và cái giá đánh đổi:** Không cho phép bất kỳ client hay dịch vụ nghiệp vụ nào kết nối trực tiếp tới cổng REST/gRPC của Qdrant (cô lập bằng network policy + API key nội bộ). Mọi yêu cầu tra cứu phải đi qua một **Search Gateway trung gian**: Gateway xác thực chữ ký JWT của người gọi, trích xuất claim `branch_id` từ token đã xác thực (tuyệt đối không nhận `branch_id` từ payload truy vấn của client; nếu token thiếu claim thì từ chối ngay với mã 403 fail-closed) và tự động gắn `Filter(must=[FieldCondition(key="branch_id", match=MatchValue(value=branch_id))])` vào mọi lời gọi `query_points`. **Cái giá phải trả:** ranh giới bảo mật chuyển từ nhân cơ sở dữ liệu (Postgres RLS) lên tầng mã nguồn Gateway — tăng thêm một chặng mạng nội bộ (~0,5–1 ms), buộc mọi endpoint mới trên Gateway phải có kiểm thử tích hợp chống bỏ sót filter, và phải bảo vệ nghiêm ngặt khoá truy cập trực tiếp cũng như snapshot đĩa của Qdrant.

---

## Phần D. Phục vụ dưới tải đọc, ghi và xoá đồng thời ("Giờ cao điểm")

**Cấu hình lựa chọn nộp trong [race-config.json](../submission/race-config.json):**
```json
{"team": "hv2A202603870", "engine": "qd-int8", "opt": "", "set": "ef=64"}
```

Kết quả lượt đua chính thức duy nhất (1/3 lượt cho phép) trong [leaderboard.csv](../results/leaderboard.csv) và biên bản chi tiết [race-hv2A202603870-qd-int8-20261207-105138.json](../results/race-hv2A202603870-qd-int8-20261207-105138.json) dưới tải 16 client đọc liên tục trong 60 giây đồng thời chèn `+50` hồ sơ/s và xoá `4` khách hàng/s:

| Chỉ số | Kết quả đo (`qd-int8`, `ef=64`) | Ngưỡng SLO | Đánh giá |
|---|---:|---:|---|
| Thông lượng đọc (`qps` / `score`) | **2.416,7 QPS** *(145.003 truy vấn)* | Tối đa hoá khi đạt SLO | **Đạt (`slo_met = True`)** |
| Độ trễ đuôi (`p99_ms`) | **13,27 ms** *(p50: 6,11 ms; p95: 10,10 ms)* | ≤ 25,0 ms | Đạt (dư biên 11,73 ms) |
| Chất lượng trên tập sống (`recall`) | **0,9516** | ≥ 0,90 | Đạt (dư biên 0,0516) |
| Độ trễ chèn mới (`insert_lag_p99_s`) | **0,168 s** *(p50: 0,052 s; max: 0,288 s)* | ≤ 2,0 s | Đạt (nhanh hơn ngưỡng 11,9×) |
| Độ trễ xoá khách hàng (`erasure_lag_p99_s`) | **0,281 s** *(p50: 0,064 s; max: 0,338 s)* | Báo cáo thực nghiệm | 239/240 khách (656 dòng xoá) |
| Tỷ lệ nuốt kịp luồng ghi (`write_ratio`) | **0,996** *(2.995/3.000 insert; 239/240 khách xoá)* | ≥ 0,95 | Đạt |
| Dòng ma sau khi xoá (`ghosts`) & Lỗi (`errors`) | **0 ghost · 0 lỗi** | = 0 | Đạt |

**5 câu giải thích lựa chọn cấu hình dựa trên số đo Phần A–C:**
1. Ở Phần A3 ([ramp.csv](../results/ramp.csv)), `pg-hnsw` (`ef_search=40`) khi mới chỉ đọc đã chạm đầu gối bão hoà CPU (`server_cores = 3,90/4`) ngay tại **16 client** (`2.688,8 QPS`, `p99 = 18,29 ms`) và vượt ngưỡng lên `35,71 ms` ở 32 client, báo hiệu không còn biên CPU cho luồng ghi/xoá đồng thời.
2. Lượt dượt tải hỗn hợp [churn-pg-hnsw-20261207-104954.json](../results/churn-pg-hnsw-20261207-104954.json) chứng minh trực tiếp điểm nghẽn đó: khi thêm `+50` insert/s và xoá `4` khách/s ở 16 client, tranh chấp cập nhật trang đồ thị HNSW và MVCC đẩy `pg-hnsw` (`ef_search=40`) lên `server_cores = 3,97`, kéo QPS xuống `1.433,3`, làm `p99` vọt lên **36,77 ms** (> 25 ms), `write_ratio` tụt còn **0,638** (`1.914/3.000` insert, `153/240` khách xoá) và `insert_lag_p99` lên tới **43,04 s** (> 2 s), trượt 3/6 điều kiện SLO.
3. Ở Phần B1–B2 ([sweep.csv](../results/sweep.csv)), `qd-int8` nén INT8 trong RAM chỉ tiêu thụ `475,1 MB` RAM và `2,52–2,59` lõi CPU ở 8 client; vì `ef=32` có `recall = 0,9007` nằm sát mép `0,90` dễ trượt khi tập sống biến động hoặc chạy lại trên máy giảng viên (xét thêm biên dao động hiệu năng ~6,6% ở B2), nâng lên **`ef=64`** vừa đẩy `recall` lên **0,9495** (`0,9516` sau churn) vừa đạt `2.317,4 QPS` ở 8 client và `2.416,7 QPS` ở 16 client (`server_cores = 3,45/4`, còn dư CPU cho writer).
4. Ở Phần C1 & C5 ([branch.csv](../results/branch.csv)), Qdrant kết hợp payload index với filterable HNSW giữ vững `fill = 1,0` và `recall = 1,0000` ở mọi quy mô chi nhánh với `p99 = 3,533–7,465 ms`, tránh được điểm nghẽn `p99 = 24,982 ms` của `rls-iterative` trên Postgres tại chi nhánh 1%.
5. Ở Phần B3b ([fraud.csv](../results/fraud.csv)), vùng `recall ≈ 0,95–0,97` giữ tỷ lệ bắt gian lận `catch@1%` ở mức `0,8873–0,8895` (chỉ lệch ~0,2–0,4 điểm phần trăm so với Exact `0,8915`), đảm bảo điểm vận hành `qd-int8, ef=64` (`recall = 0,9516`) không đánh đổi chất lượng ngăn chặn gian lận lấy QPS.

---

## Phần E. Memo kiến trúc gửi Hội đồng Rủi ro

**Kính gửi:** Hội đồng Quản trị Rủi ro & Kiến trúc Công nghệ · **Đề xuất:** Kiến trúc kết hợp **PostgreSQL (nguồn giao dịch & lineage) + Qdrant INT8 tách riêng (`qd-int8, ef=64`)** cho bước tra cứu giao dịch tương tự trong luồng phê duyệt thẻ.

**1. Cơ sở số đo thực nghiệm.** Dưới tải giờ cao điểm 16 client đọc đồng thời kèm ghi `+50` ca/s và xoá `4` khách/s ([leaderboard.csv](../results/leaderboard.csv)), `qd-int8` (`ef=64`) đạt **`p99 = 13,27 ms`** (thấp hơn ngân sách 25 ms tới 11,73 ms), thông lượng **`2.416,7 QPS`** tại **`recall@10 = 0,9516`** (≥ 0,90; ở sweep chỉ đọc 8 client, điểm ≥ 0,90 rẻ nhất `ef=32` đạt `2.082,5 QPS` còn `ef=64` đạt `2.317,4 QPS`) và độ tươi **`insert_lag_p99 = 0,168 s`** (≤ 2 s), trong khi `pg-hnsw` trượt SLO dưới tải ghi (`p99 = 36,77 ms`, `insert_lag_p99 = 43,04 s`). Ở lọc chi nhánh 1% ([branch.csv](../results/branch.csv)), Qdrant đạt **`fill = 1,000`** (`recall = 1,0000`, `p99 = 5,535 ms`). Trên dữ liệu nghiệp vụ PaySim ([fraud.csv](../results/fraud.csv)), vùng `recall ~0,96–0,97` tương đương mức recall của cấu hình chọn đạt **`catch@1% ≈ 0,889`** (sát baseline Exact **`0,8915`**); trước khi cắt lưu lượng thật sẽ chạy shadow mode để đo trực tiếp `catch@1%` của `qd-int8` trên cùng tập giao dịch.

**2. Cô lập chi nhánh và rủi ro còn lại.** Vì Qdrant không có RLS nội tại, mọi truy vấn bắt buộc đi qua **Search Gateway** nội bộ: Gateway xác thực JWT, tự trích `branch_id` từ định danh đã ký để cưỡng bức gắn payload filter `branch_id` (từ chối fail-closed nếu thiếu ngữ cảnh) và khoá mọi kết nối mạng trực tiếp tới Qdrant. Trên PostgreSQL nguồn, toàn bộ 8 tình huống trong [leak-20261207-152651.json](../results/leak-20261207-152651.json) đã được kiểm thử (bao gồm 4 đường lách: rò session trên pool lộ 17.605 dòng, view thiếu `security_invoker` lộ 178.136 dòng, hàm `SECURITY DEFINER` lộ 8/10 dòng và role `BYPASSRLS`), được chặn bằng `SET LOCAL` trong transaction, `security_invoker = true`, `SECURITY INVOKER` và kiểm thử catalog tự động trong CI. Rủi ro còn lại là lỗi bỏ sót filter ở mã nguồn Gateway hoặc lộ khoá dịch vụ/snapshot đĩa của Qdrant.

**3. Dữ liệu nhạy cảm và quyền xoá (Luật 91/2025/QH15 & NĐ 356/2025/NĐ-CP; NĐ 13/2023/NĐ-CP đã hết hiệu lực từ 01/01/2026).** Lịch sử giao dịch thẻ/tài khoản là **dữ liệu cá nhân nhạy cảm** theo **Điều 4 khoản 1 điểm k NĐ 356/2025/NĐ-CP**, đòi hỏi phân quyền hạn chế truy cập, bảo mật, ghi log toàn bộ hoạt động xử lý, đánh giá tuân thủ định kỳ và thông báo vi phạm trong 72 giờ (**Điều 4 khoản 2, Điều 8, Điều 9 NĐ 356**; **Điều 23 khoản 1, Điều 27 khoản 1, Điều 30 Luật 91/2025/QH15**). Chừng nào vector đặc trưng còn nối được về khách hàng qua bảng lineage `customer_id ↔ point_id` thì vẫn giúp xác định chủ thể nên chưa phải dữ liệu đã khử nhận dạng (**Điều 2 khoản 1, Điều 12 khoản 1 Luật 91**). Khi khách yêu cầu xoá hợp lệ (**Điều 4 khoản 1 điểm d, Điều 14 khoản 1 Luật 91**), hệ thống tra bảng lineage theo `customer_id` để xoá đồng bộ toàn bộ `point_id` trên Qdrant và bảng nguồn. Thực nghiệm đạt **`erasure_lag_p99_s = 0,281 s`** và **`0` ghost hit**; so với hạn luật định phản hồi trong **02 ngày làm việc** và thực hiện trong **20 ngày** (**Điều 5 khoản 4 NĐ 356**), nút thắt nằm ở **quy trình xác minh và thẩm định pháp lý** chứ không ở kỹ thuật engine. Tuy nhiên, lệnh xoá mới ẩn bản ghi bằng bitmask/dead tuple còn dữ liệu vật lý chỉ biến mất khỏi đĩa sau khi Postgres `VACUUM` hoặc optimizer của Qdrant merge lại segment và hết vòng đời backup; để đáp ứng yêu cầu xoá an toàn, chống khôi phục trái phép (**Điều 14 khoản 3 Luật 91**), phải đặt lịch compaction định kỳ, giới hạn tuổi thọ snapshot, mã hoá ổ lưu trữ và bắt buộc phát lại nhật ký xoá (tombstone log) trước khi mở hệ thống vừa restore. Trường hợp thuộc ngoại lệ lưu giữ không cần đồng ý để phòng, chống tội phạm/vi phạm pháp luật hoặc theo luật chuyên ngành ngân hàng (**Điều 14 khoản 2 dẫn chiếu Điều 19 khoản 1 điểm b Luật 91**), ngân hàng thông báo lý do chính đáng cho chủ thể (**Điều 14 khoản 5**), **rút vector của khách khỏi chỉ mục Qdrant trực tuyến** và chuyển hồ sơ gốc sang kho lưu trữ pháp lý cách ly chỉ phục vụ điều tra/kiểm toán.

**4. Vận hành theo Thông tư 09/2020/TT-NHNN** *(cần rà soát thêm các thông tư sửa đổi, bổ sung sau năm 2020 khi thẩm định pháp chế)*. Luồng phê duyệt thẻ chạy 24/7 không chấp nhận ngừng ngoài kế hoạch nên tối thiểu thuộc **Cấp độ 3** (**Điều 5 khoản 4 điểm c**, hoặc **Cấp độ 4** nếu ≥ 10 triệu khách hàng theo **khoản 5 điểm b**; thành phần tra vector lấy theo cấp độ cao nhất của hệ thống theo **khoản 7**). Vector gắn với khách được xếp vào **Thông tin cá nhân** (**Điều 4 khoản 3**) kết hợp quản trị nội bộ như **Thông tin bí mật** (**Điều 4 khoản 4**), bắt buộc **mã hoá khi lưu trữ và truyền tải** cùng chống thất thoát dữ liệu (**Điều 8 khoản 3, 4**). Đổi lấy hiệu năng, việc vận hành thêm cụm Qdrant tách rời buộc ngân hàng phải áp đầy đủ chuẩn Cấp độ 3+ cho hệ thống thứ hai: tách môi trường prod/dev-test và kiểm soát hai người (**Điều 20**); **sao lưu tự động trong 24 giờ**, lưu offsite vào ngày làm việc kế tiếp, diễn tập khôi phục hằng năm và DR thay thế trong ≤ 4 giờ (**Điều 22, Điều 49–52**); đồng bộ NTP, lưu log truy cập/cấu hình/lỗi/hiệu năng tập trung tối thiểu 3 tháng trực tuyến và 1 năm sao lưu (**Điều 26**); gán người chịu trách nhiệm cho tài khoản dịch vụ, phân quyền tối thiểu, quản trị qua máy trung gian (**Điều 28, 30**) và phê duyệt kiểm thử an toàn kèm phương án khôi phục trước mọi thay đổi (**Điều 37, 41, 42**).

**5. Phương án Rollback.** Trong giai đoạn chuyển đổi, duy trì song song chỉ mục phiên bản cũ (blue/green collection hoặc nhánh Postgres dự phòng) nhận cùng luồng sự kiện ghi và xoá. Nếu giám sát phát hiện `catch@1%` hoặc shadow `recall@10` / `fill_rate` giảm vượt biên dao động nền, chuyển cờ định tuyến trên Search Gateway về phiên bản ổn định trước đó trong **< 1 phút** mà không mất tính nhất quán xoá dữ liệu.

**6. Giới hạn của bằng chứng.** (i) PaySim là dữ liệu mobile money mô phỏng và tập chi nhánh là dữ liệu sinh hiệu chỉnh; (ii) Cohere 100K là vector văn bản Wikipedia 768 chiều, chỉ đóng vai trò proxy độ khó ANN; (iii) phép đo tải dùng **closed-loop** (client tự giảm nhịp gửi khi server chậm – *coordinated omission*) và chạy chung máy host với Docker nên đánh giá thấp đuôi p99 so với lưu lượng thẻ **open-loop** có burst thật; (iv) tập 95K–180K vector nằm trọn trong RAM 3 GiB, chưa phản ánh áp lực I/O đĩa và phân mảnh ở quy mô hàng trăm triệu giao dịch.

---

## Ghi chú dùng AI

Không sử dụng công cụ AI. Toàn bộ quá trình thiết lập môi trường, chạy các lệnh thực nghiệm `lab.py`, thu thập tệp kết quả trong `results/`, đối chiếu số liệu, phân tích cơ chế kỹ thuật và biên soạn báo cáo đều do tôi trực tiếp thực hiện và tự kiểm chứng.
