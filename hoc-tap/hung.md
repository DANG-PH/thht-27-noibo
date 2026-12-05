# Sổ tay học và bảo vệ của Nguyễn Việt Hùng


**Lộ trình:** mục 1–5 hiểu hệ thống → mục 6–8 phần riêng → mục 9–10 tự kiểm tra.

## 1. Bắt đầu từ bài toán của nhóm

### Câu chuyện đời thường

Phạm Hải Đăng đăng ký **TH301 – Nhập môn tích hợp hệ thống**. Phòng đào tạo, tài chính, thông báo và thống kê đều cần biết. **Làm sao các phần mềm độc lập nhận tin và tự làm phần việc của mình?**

Nhóm dùng **RabbitMQ làm trung gian chuyển tin**, thay vì Academic phải gọi lần lượt từng bên. Bên nhận chậm có queue giữ hộ; thêm bên nhận không phải thêm lời gọi trong Academic.

> Câu giới thiệu 30 giây: “Nhóm em mô phỏng đăng ký học phần. Academic phát sự kiện qua RabbitMQ. Chúng em triển khai hai kịch bản độc lập: nhiều Finance Worker chia việc trên một queue; và nhiều ứng dụng nhận bản sao qua queue riêng. Mỗi sự kiện có ID để kiểm chứng. Sau đó nhóm thêm Enrollment Audit mà không sửa publisher.”

### Đề bắt buộc những gì?

| Điều cần chứng minh | Nhìn ở đâu trong dự án? |
|---|---|
| Academic phát `student.enrolled` | Lượt đăng ký, event ID và log Academic |
| Một queue có nhiều Finance Worker | Trang Message Queue: W1, W2, W3 đọc `finance.work` |
| Mỗi tin có một worker xử lý khi thành công | Kết quả theo event ID và số hóa đơn thật |
| Finance, Notification, Analytics có queue riêng | Trang Pub/Sub và tab Cấu hình RabbitMQ |
| Subscriber nhận theo đăng ký | Binding và thử sự kiện hủy |
| Thêm subscriber không sửa publisher | Audit tự tạo queue/binding; commit chỉ thêm subscriber |
| Ít nhất một lỗi/ngoại lệ (yêu cầu chung) | Trang Kiểm thử → chạy bộ 14 ca → đọc T3 và log hộp lỗi |

**Phạm vi:** mô hình tích hợp với tên nhóm và mã demo SV001–SV003. Giao dịch là giả lập; chưa có đăng nhập/thanh toán.


## 2. Một lượt đăng ký thực sự đi qua đâu?

![Luồng toàn hệ thống: trình duyệt đến Academic, RabbitMQ và bên nhận](images/01-toan-canh.svg)

Đọc các số theo thứ tự. Academic phát tin (producer), worker/subscriber nhận tin (consumer), RabbitMQ là trung gian (broker). **Dashboard chỉ phục vụ web và thu bằng chứng.** Trên web: xanh dương = gửi, hổ phách = RabbitMQ, xanh ngọc = nhận, đỏ = lỗi. Vẫn đọc theo chữ và hình, không chỉ màu.

1. Chọn **Phạm Hải Đăng**, bấm đăng ký TH301. Trình duyệt gửi HTTP đến Dashboard; Dashboard chuyển yêu cầu cho Academic.
2. Academic tạo sự kiện, ví dụ `ev-demo-001`, rồi lưu đăng ký và sự kiện chờ gửi trong cùng một transaction. Phần lưu tin chờ này gọi là **outbox**.
3. Academic trả **HTTP 202: đã tiếp nhận**. Lúc này chưa thể kết luận Finance đã xử lý.
4. Relay đọc outbox và publish lên RabbitMQ. Broker xác nhận nhận tin bằng **publisher confirm**. Relay đánh dấu đã gửi.
5. Worker hoặc subscriber nhận, kiểm tra dữ liệu, làm nghiệp vụ rồi **ack**. Ack là lời báo “đã xử lý xong” cho broker.
6. Dashboard đọc nhật ký; riêng kịch bản Message Queue còn đối chiếu CSDL hóa đơn. Trang web thể hiện kết quả của đúng lần gửi đang chọn.

### Có gì trong một sự kiện?

- **ID:** `ev-demo-001`, dùng theo dấu và chống xử lý trùng.
- **Loại:** `student.enrolled`, cho biết việc xảy ra; cũng là routing key.
- **Ai, học gì:** SV001, Phạm Hải Đăng, TH301, 3 tín chỉ.
- **Khi nào:** `occurred_at`, thời điểm tạo sự kiện.

**Nhớ ba mốc:** tiếp nhận ≠ broker nhận ≠ bên nhận xử lý. Chỉ khẳng định mốc nào đã có bằng chứng của mốc đó.

## 3. Kịch bản (i): chia cùng một loại việc

![Một queue chung phân việc cho ba Finance Worker](images/02-message-queue.svg)

**Mục đích:** xử lý nhiều yêu cầu học phí nhanh hơn. W1, W2, W3 là ba tiến trình làm **cùng một nghiệp vụ**, không phải ba phòng ban khác nhau.

Academic gửi sự kiện vào `finance.work` thông qua default exchange. Worker nào rảnh thì lấy tin tiếp theo. Prefetch = 1 nghĩa là mỗi worker chỉ giữ tối đa một tin chưa ack. Các worker dùng chung CSDL Finance để lập hóa đơn và chống xử lý trùng.

### Ví dụ nhìn thấy được trên demo

Bấm **Gửi 12 lượt**. Khi ba worker đang xử lý, những tin còn lại có thể xếp hàng. Cuối lần gửi, phải có 12 sự kiện được xử lý và mỗi sự kiện đúng một hóa đơn. Có thể thấy W1/W2/W3 mỗi bên 4, nhưng **chia đều tuyệt đối không phải điều kiện bắt buộc**.

Một lượt TH301 có 3 tín chỉ × 450.000 đ = **1.350.000 đ**. Hóa đơn này là dữ liệu thật trong CSDL demo, không phải thanh toán thật.

**Nếu W1 chết trước khi ack:** RabbitMQ giao lại tin. Vì có thể giao lại khi chưa ack, hệ thống phải chống trùng theo `event_id`. Lưu bền trên một broker không bảo vệ được trường hợp mất toàn bộ máy/ổ đĩa. Việc “chỉ một hóa đơn” được bảo vệ bởi transaction và khóa chính `processed_events.event_id`, không phải nhờ tin chắc RabbitMQ chỉ giao một lần.

> Tự kiểm tra: “Thêm W4 có làm một sự kiện tạo bốn hóa đơn không?” — Không. W4 cùng chia lượng việc của một queue; tổng số việc không tăng.

## 4. Kịch bản (ii): mỗi ứng dụng nhận bản sao

![Topic exchange định tuyến vào queue riêng của từng ứng dụng](images/03-pubsub.svg)

**Mục đích:** cùng một việc đã xảy ra nhưng nhiều ứng dụng cần phản ứng theo cách riêng. Exchange là nơi phân phối; **queue mới là nơi giữ bản sao chờ ứng dụng nhận**.

| Ứng dụng | Binding (mẫu đăng ký) | Làm gì trong bản demo? |
|---|---|---|
| Finance | `student.*` | Ghi nhận nghĩa vụ học phí qua log |
| Notification | `student.*` | Ghi thông báo đăng ký/hủy qua log |
| Analytics | `#` | Thống kê các lượt trong lần gửi |
| Enrollment Audit | `student.enrolled` | Nhật ký đăng ký mới, thêm sau |

`*` thay đúng một từ, `#` thay không hoặc nhiều từ. `student.enrolled` khớp cả bốn hàng trên. `student.dropped` chỉ khớp ba hàng đầu. Vì vậy nút **Hủy** giúp nhìn rõ “nhận theo đăng ký”.

**Thêm Audit:** Audit tự tạo queue và binding. Academic vẫn gửi lên cùng exchange, không cần biết danh sách người nhận. Subscriber mới không tự có lịch sử; chỉ những queue đã tồn tại và có binding phù hợp lúc publish mới nhận bản sao.

**Phân biệt hai kịch bản:** Message Queue lập hóa đơn trong CSDL; các ứng dụng Pub/Sub hiện hoạt động từ log. Finance Pub/Sub chưa phải sổ kế toán; thông báo hủy chưa chứng minh đã hoàn tiền.

## 5. Đọc màn hình và hiểu tình huống lỗi

### Đọc theo thứ tự: gửi → đường đi → kết quả → bằng chứng

- **Phòng đào tạo:** nơi chủ động tạo lần gửi. Nút gửi lô giúp thấy rõ chia tải/bản sao; chọn một sinh viên khi cần theo dõi một event.
- **Sơ đồ:** đường đi và số tin. Bộ đếm gửi/xử lý cộng dồn từ toàn bộ nhật ký; số chờ/đang xử lý là hiện tại. Khung kết quả và bảng bên dưới chỉ tính lần gửi đang chọn.
- **Kết quả xử lý:** xem riêng tiếp nhận, publisher confirm và xử lý. Kịch bản work cần đối chiếu số hóa đơn thật.
- **Kiểm thử:** mở từng ca để bấm **Chạy lại ca này**, hoặc Chạy toàn bộ 14 ca; đọc cách thử, kết quả mong đợi và nhật ký. Tab Kết quả lần gửi/Cấu hình RabbitMQ/Hộp lỗi/Nhật ký dùng truy sâu dữ liệu demo.

| Từ trên màn hình | Hiểu đơn giản |
|---|---|
| Ready / chờ | Tin còn trong queue, chưa giao |
| Unacked / đang xử lý | Đã giao, consumer chưa báo xong |
| Consumers / kết nối | Số tiến trình đang đọc queue |
| `received` | Tiến trình đã nhận tin, chưa chắc xử lý xong |
| `processed` | Handler ghi nhận xử lý thành công |
| `duplicate` | Đã xử lý trước đó; chặn thao tác nghiệp vụ lặp |

### Mỗi lỗi trả lời một câu hỏi

| Thử điều gì? | Kết quả cần giải thích |
|---|---|
| Worker chết trước ack | Tin được giao lại; CSDL không thêm hóa đơn trùng khi bật chống trùng |
| Tắt Notification | Queue riêng giữ tin; Finance và Analytics vẫn chạy; bật lại nhận bù |
| Tin thiếu trường bắt buộc | Bị từ chối và vào hộp lỗi (DLQ), không thử lại vô hạn |
| Broker ngừng | Academic vẫn lưu outbox; broker sống lại thì relay gửi bù |

**Hai việc ở trang 4:** mở **Bộ kiểm thử** để chạy cả bộ hoặc chạy riêng một ca. Mỗi ca giữ kết quả gần nhất và nhật ký theo đúng lần chạy. Mở **Kết quả lần gửi** để chọn lịch sử demo theo loại tin/giờ, truy Event ID rồi đọc Nhật ký. “Hoàn tất” nói về lô; “Đạt” cần bằng chứng theo yêu cầu.

**Hai môi trường:** lab có broker, DB, log và hộp lỗi riêng. Tin lỗi T3 của lab xem ở **nhật ký T3**, không tìm trong tab Hộp lỗi của demo. Số tổng trên sơ đồ demo không tăng do bộ lab chạy. Nút **Hiệu ứng** chỉ tắt chuyển động, số liệu vẫn cập nhật.


## 6. Vai trò của Hùng trong hệ thống

**Phần Hùng phụ trách:** biến yêu cầu của đề thành phép thử, đọc được kết quả và giải thích vì sao nó chứng minh yêu cầu. Không chỉ đọc chữ “ĐẠT”; phải biết đầu vào, điều mong đợi và dữ liệu thực tế.

### Nhìn một test theo bốn câu

1. **Cần chứng minh gì?** Ví dụ cùng một thông điệp chỉ được một worker xử lý thành công.
2. **Làm gì để kiểm tra?** Gửi 12 sự kiện vào một queue với ba worker.
3. **Quan sát ở đâu?** Cùng event ID trong log từng worker và số hóa đơn trong CSDL.
4. **Điều kiện đạt?** Mọi event đều được xử lý; mỗi event có một hóa đơn; không có xử lý thành công lặp.

| Nhóm yêu cầu | Ca chính | Hùng cần chỉ được |
|---|---|---|
| Chia tải trên một queue | T1, T9 | Phân bố worker, tổng số sự kiện, thời gian |
| Đủ ba ứng dụng Pub/Sub | T4 | Cùng event ID có ở Finance/Notification/Analytics |
| Theo đăng ký | T10 | Hủy không có ở Audit; binding giải thích được |
| Thêm subscriber | T6 | Queue mới, không nhận tin cũ, publisher không đổi |
| Độ tin cậy | T2, T3, T5, T7, T8 | Giao lại, hộp lỗi, nhận bù, lưu bền |
| Hóa đơn không trùng, khôi phục | T11a/b, T12, T13 | CSDL, reconnect, outbox |

Bộ lab ngày **05/12/2026 đạt 14/14 ca**, job `f6e1eb220b3f1b6a`, khoảng 230 giây. Khi chạy lại, đọc thời điểm/job mới trên web; không lấy kết quả cũ làm kết quả vừa chạy. Có 14 vì T11 tách T11a và T11b. Không gọi 14 ca này là “14 yêu cầu bắt buộc”; một số là bổ sung để giải thích độ tin cậy.

**Cách nói phần việc:** “Em phụ trách kiểm thử và minh chứng. Em nối từng yêu cầu với ca thử, theo dấu event ID, đối chiếu log/CSDL và giải thích các tình huống lỗi.” Chỉ nhận nội dung đã thực hành và hiểu.

## 7. Đọc minh chứng mà không học thuộc số ngẫu nhiên

Mở [minh chứng 05/12](https://github.com/DANG-PH/thht-27/tree/main/docs/evidence/2026-12-05-testlab), đọc `README.md` rồi `status.json`. Mỗi ca có run ID riêng; dùng run ID/event ID trong file đó. Không trộn số của hai lần chạy.

### Ví dụ 1 — T4: bản sao tới đủ ứng dụng

Với mỗi event đã publish, tìm ba dòng xử lý ở Finance, Notification, Analytics. Đây là ba nghiệp vụ của ba ứng dụng nên ba lần xử lý là đúng. Audit chỉ có nghĩa vụ nhận nếu queue/binding của nó đã tồn tại lúc publish và loại sự kiện khớp.

### Ví dụ 2 — T11a và T11b: test đạt dù verify báo lỗi?

T11a cố ý tắt chống trùng, làm worker chết sau khi ghi hóa đơn nhưng trước ack. Tin được giao lại và hóa đơn bị lập lần nữa. **Verify báo KHÔNG ĐẠT là kết quả được mong đợi của ca gây lỗi này.** Test T11a đạt vì chứng minh được nguy cơ thực sự tồn tại. T11b bật chống trùng, cùng tình huống giao lại chỉ còn một hóa đơn/event.

### Ví dụ 3 — T6: thêm mới khác bật lại

Một queue đã tồn tại có thể giữ tin lúc subscriber tắt. Bật lại queue đó chỉ chứng minh nhận bù (T5). Muốn chứng minh thêm subscription, cần queue chưa từng tồn tại. Có thể chạy `bin/audit-sub -queue audit.demo.<ma-duy-nhat>` trong môi trường demo riêng.

### Phân biệt nguồn

Log giải thích tiến trình đã ghi nhận bước gì. CSDL Finance chứng minh có bao nhiêu hóa đơn. Management API cho biết queue/binding/kết nối hiện tại. Ảnh màn hình giúp trình bày, nhưng không thay ba nguồn dữ liệu đó. Giao diện thiếu nguồn cần thiết phải hiển thị đang chờ xác minh.

File ngay trong `docs/evidence/` từ 30/11 còn tên Game là minh chứng lịch sử. Không sửa log cũ thành Audit. Khi bảo vệ, ưu tiên **2026-12-05-testlab**. Thư mục 04/12 là lần chạy Audit trước đó, vẫn dùng để so sánh nhưng phải nói đúng ngày.

## 8. Hùng tự thực hành theo ba buổi

### Buổi 1 — hiểu hai mô hình bằng thao tác

Mở demo, chọn Phạm Hải Đăng và TH301. Gửi một đăng ký ở Message Queue: chỉ một worker xử lý. Sang Pub/Sub, gửi một đăng ký khác: mỗi ứng dụng có bản sao cùng event ID. Sau đó hủy: Audit không nhận.

Tự nói được: “Ba worker là chia cùng một việc; ba subscriber là ba ứng dụng làm ba việc riêng.” Đây là phần cần nắm trước mọi thuật ngữ.

### Buổi 2 — kiểm tra broker và nhật ký

Trên trang Kiểm thử, mở Cấu hình RabbitMQ của demo. Tìm `finance.work`, `finance.events`, `notification.events`, `analytics.events`, `audit.events`; đọc số consumer và binding. Ở Nhật ký, lọc đúng event ID, so `published` → `received` → `processed`.

Chạy bộ test rồi mở **T3 → Đọc nhật ký kiểm chứng**. Tìm rejected và x-death ghi queue từ chối; hộp lỗi lab tách khỏi demo. Trong Pub/Sub, mỗi queue có thể có một bản lỗi; không nhầm nhiều bản sao với một worker lập trùng hóa đơn.

### Buổi 3 — giải thích bộ test và tập vấn đáp

Mở T1, T4, T6, T10 ở Bộ kiểm thử hoặc thư mục mới. Với mỗi ca, trả lời bốn câu ở mục 6. Sau đó học T2, T5, T11a/b, T13 để giải thích độ tin cậy. Không cần học thuộc run ID hay thời gian từng dòng.

`make test` chạy test Go, không phải bộ tích hợp RabbitMQ. `scripts/e2e.sh` là bộ tích hợp, **xóa dữ liệu demo**; chỉ chạy trên môi trường riêng. Nếu nhờ Đăng chạy thì cùng đọc output, tự tìm event ID và giải thích kết quả.

T9 ngày 05/12: một worker **6,3 giây**, ba worker **2,4 giây**. Khi chạy lại phải đọc số đo của job mới. Đây là số đo minh họa của môi trường thử, không phải cam kết mọi lần đều nhanh gấp ba.

## 9. Cả ba người phải trả lời được

**1. Nhóm giải bài toán gì?** Truyền sự kiện đăng ký học phần từ Academic tới các phần mềm khác; so sánh chia việc và phát bản sao.

**2. Khác biệt quan trọng nhất giữa hai kịch bản?** MQ: nhiều worker dùng chung queue, chia một tập việc. Pub/Sub: mỗi ứng dụng có queue riêng, nhận bản sao khớp đăng ký.

**3. Producer/consumer là ai? Message Channel là gì?** Academic là producer; worker/subscriber là consumer. Message Channel là kênh logic truyền thông điệp, thể hiện bằng queue/exchange và binding trong demo.

**4. Vì sao có event ID?** Theo dấu cùng một sự kiện qua nhiều tiến trình và nhận ra lần giao lại để chống tác động trùng. Run ID gom nhiều sự kiện của một lần bấm gửi lô.

**5. Vì sao hủy không tới Audit?** Routing key `student.dropped` không khớp binding chính xác `student.enrolled`. Audit chỉ ghi lượt đăng ký mới, không quản lý danh sách đang học.

**6. Thêm subscriber có cần sửa Academic không?** Không nếu dùng hợp đồng sự kiện có sẵn; subscriber tự tạo queue/binding. Mã minh chứng chỉ thêm `cmd/audit-sub/main.go` ở commit `90720a8`.

**7. RabbitMQ có tự bảo đảm nghiệp vụ chỉ chạy một lần không?** Không. Tin có thể giao lại khi chưa ack. Finance dùng idempotency để một event không tạo thêm hóa đơn.

**8. Điều gì là bắt buộc, điều gì mở rộng?** Chủ đề 07 yêu cầu hai kịch bản, ID/log, nhận theo đăng ký và thêm subscriber. Hướng dẫn chung còn bắt buộc ít nhất một lỗi/ngoại lệ. Outbox, reconnect và thêm nhiều ca lỗi giúp giải thích độ tin cậy.

**9. Vì sao chọn RabbitMQ?** Một broker minh họa trực tiếp cả queue chia việc và subscription nhận bản sao; có ack, routing, DLQ để quan sát. Không kết luận các công cụ khác không làm được. Khi cần replay lịch sử, xem lại lựa chọn; Redis Streams khác Redis Pub/Sub, JetStream khác NATS Core. So sánh chi tiết ở Chương 3 báo cáo.

### Tập nói bằng một ví dụ, không đọc định nghĩa

Đăng ký TH301 → event ID A. MQ: A vào queue chung, W2 lập một hóa đơn. Pub/Sub: một event khác B vào exchange, ba ứng dụng gốc và Audit nhận bản sao. Hủy tạo event C: chỉ ba ứng dụng gốc nhận. Chỉ vào event ID và binding khi nói.

## 10. Tự kiểm tra phần của mình

1. **Vì sao RabbitMQ thay vì Redis Pub/Sub?** Bài cần queue giữ tin khi bên nhận tắt, ack/giao lại và chia tải; RabbitMQ phù hợp trực tiếp. Redis Pub/Sub thông thường không giữ bản sao chờ subscriber offline.
2. **Có cần Kafka không?** Không cho phạm vi này. Kafka phù hợp khi cần log dài và đọc lại; đây là lựa chọn theo bài toán, không phải xếp hạng công cụ.
3. **Thấy ba dòng processed có phải xử lý trùng?** Nếu là ba subscriber khác nhau ở Pub/Sub thì đúng; nếu cùng một event bị một ứng dụng làm nghiệp vụ lặp thì có vấn đề.
4. **Queue mới có nhận sự kiện hôm qua không?** Không tự có; exchange không lưu lịch sử để phát lại.
5. **Có bắt buộc 12 tin chia 4–4–4 không?** Không. Phải đủ và không lặp; phân bố có thể khác do tốc độ/lịch chạy.
6. **Tại sao không chỉ chụp chữ ĐẠT?** Cần trace event ID, dữ liệu nguồn và cách tạo tình huống để người khác kiểm chứng.

### Checklist trước khi lên trình bày

- [ ] Kể bài toán trong 30 giây và tự vẽ lại hai sơ đồ.
- [ ] Theo dấu được một event ID từ bên gửi tới bên nhận.
- [ ] Phân biệt tiếp nhận, confirm và xử lý/ack.
- [ ] Chỉ được phần mình phụ trách và giải thích vì sao cần nó.
- [ ] Demo đăng ký, hủy, mở bằng chứng; biết quay lại luồng chính khi có lỗi.
- [ ] Mở đúng minh chứng 05/12, kiểm tra sức khỏe demo và thông tin nhóm trước bảo vệ.

### Khi quên thì mở đâu?

Demo: <https://thht27.dangpham.id.vn>. Backend: <https://github.com/DANG-PH/thht-27>. Frontend: <https://github.com/DANG-PH/thht-27-fe>. Lệnh cụ thể và cấu hình hiện hành xem README của từng repo; không học thuộc đường dẫn máy cá nhân.

Đọc thêm sau khi hiểu demo: [RabbitMQ Work Queues](https://www.rabbitmq.com/tutorials/tutorial-two-go), [Topics](https://www.rabbitmq.com/tutorials/tutorial-five-go), [Confirms và acknowledgements](https://www.rabbitmq.com/docs/confirms). Cách tổ chức giao diện tham khảo [Progressive disclosure](https://www.nngroup.com/articles/progressive-disclosure/) và [W3C consistent identification](https://www.w3.org/WAI/WCAG22/Understanding/consistent-identification.html).
