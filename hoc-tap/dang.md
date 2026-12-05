# Sổ tay học và bảo vệ của Phạm Hải Đăng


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


## 6. Vai trò của Đăng trong hệ thống

**Phần Đăng phụ trách:** làm cho sự kiện đi đúng đường, phục hồi được các lỗi đã thiết kế và có công cụ chứng minh kết quả. Trước khi đọc code, hãy tự kể lại mục 2–4 bằng hình.

| Thành phần | Trách nhiệm | Khi nào coi là xong? |
|---|---|---|
| Academic | Tạo sự kiện, lưu đăng ký + outbox | HTTP nhận yêu cầu và lưu được, kể cả broker đang tắt |
| Relay | Chuyển sự kiện đã lưu lên RabbitMQ | Có confirm rồi mới đánh dấu đã gửi |
| Consumer chung | Nhận, kiểm tra, gọi handler, ack/nack | Xử lý lỗi và tự nối lại đúng nhánh |
| Finance Worker | Lập hóa đơn, chống trùng | Cùng event ID không thêm hóa đơn thứ hai |
| Dashboard / verify | Thu và đối chiếu bằng chứng | Phát hiện thiếu, lặp, sai binding; thiếu dữ liệu không báo đạt |
| Triển khai | Chạy các tiến trình và web | Chỉ thao tác dịch vụ dự án, kiểm tra sống sau deploy |

### Hai khe hở phải hiểu trước khi học tên pattern

**Khe hở 1:** lưu đăng ký xong nhưng chưa gửi tin thì Academic chết. Nếu chỉ “lưu rồi gửi” rời rạc, sự kiện có thể mất. Outbox giải quyết bằng cách lưu đăng ký và sự kiện trong cùng transaction; relay gửi sau.

**Khe hở 2:** worker ghi hóa đơn xong rồi chết trước ack. Broker chưa biết đã xong nên giao lại. Worker cần kiểm tra event ID trong cùng transaction với việc lập hóa đơn. Đây là **idempotent consumer**: giao lại vẫn không gây thêm tác động nghiệp vụ.

Hai cơ chế giải quyết hai đầu khác nhau; không thay thế cho nhau. Không tuyên bố hệ thống có “exactly-once delivery”.

**Cách nói phần việc:** “Em phụ trách backend và vận hành. Em tách lưu yêu cầu khỏi gửi broker bằng outbox, chống lập trùng ở Finance, và viết đối chiếu để kiểm chứng theo event ID.” Chỉ nhận phần việc mình thực sự đọc, làm và có thể giải thích.

## 7. Đọc code từ ngoài vào trong

Không đọc cả thư mục một lúc. Với mỗi hàng sau, trả lời câu hỏi rồi mới chuyển tiếp.

| Thứ tự | File trong backend | Câu hỏi cần trả lời |
|---|---|---|
| 1 | `internal/event/event.go` | Sự kiện chứa gì? Trường nào bắt buộc? |
| 2 | `cmd/academic/main.go` | Chương trình nối store, relay, sender ra sao? |
| 3 | `internal/academic/academic.go` | Một yêu cầu thành event ID và outbox thế nào? |
| 4 | `internal/academic/relay.go` | Confirm lỗi thì có đánh dấu đã gửi không? |
| 5 | `internal/transport/consumer/consumer.go` | Lúc nào ack, requeue, vào DLQ? |
| 6 | `internal/finance/sqlite/repository.go` | Hóa đơn và dấu đã xử lý có chung transaction không? |
| 7 | `cmd/verify/main.go` | So kết quả thực tế với tập sự kiện kỳ vọng ra sao? |
| 8 | `cmd/dashboard/runs.go` | Vì sao CSDL mở chỉ đọc, và cần manifest đầy đủ? |
| 9 | `cmd/dashboard/testlab.go`, `scripts/testlab.py` | Vì sao thử broker lỗi không ảnh hưởng demo? |

### Nhánh quyết định của consumer

1. Dữ liệu sai hợp đồng → từ chối, không requeue → DLQ.
2. Handler thành công → ack.
3. Handler báo đã xử lý (`ErrDuplicate`) → ack, ghi chặn trùng.
4. Lỗi xử lý lần đầu → trả lại queue.
5. Giao lại vẫn lỗi → DLQ, tránh vòng lặp vô hạn.

Cờ `Redelivered` cũng bật sau khi worker chết; nó không phải bộ đếm retry chính xác. Demo dùng cờ này để tránh lặp vô hạn. Hệ thống thật cần chính sách retry/độ trễ và số lần rõ ràng.

Mất kết nối là lỗi của đường truyền: consumer phải nối lại. Đừng suy luận “tiến trình còn sống thì chắc đã nối RabbitMQ”; cần kiểm tra số consumer ở broker.

### CSDL nào chứa gì?

Academic có đăng ký và outbox. Finance có hóa đơn và dấu event ID đã xử lý. Hai CSDL phục vụ hai trách nhiệm riêng. Dashboard chỉ đọc chúng để đối chiếu; không được tạo CSDL rỗng khi đường dẫn sai rồi kết luận hệ thống không có dữ liệu.

## 8. Đăng tự thực hành theo ba buổi

### Buổi 1 — luồng bình thường

Trên máy có Docker và Go, từ repo backend chạy `scripts/start-all.sh`. Khởi động FE ở repo riêng bằng `npm ci` rồi `npm run dev`. Gửi một sự kiện, ghi lại run ID, tìm cùng event ID trong log Academic, worker và bảng kết quả.

Chạy `go run ./cmd/verify -scenario work -run <run-id>` sau khi worker xử lý xong. Phải giải thích được vì sao có một hóa đơn, worker nào xử lý và publisher đã được confirm chưa.

### Buổi 2 — lỗi và tính đúng đắn

Trên web mở **Kiểm thử → Bộ kiểm thử → Chạy toàn bộ 14 ca**. Đọc T2 và T11a/T11b để tìm tin giao lại và số hóa đơn. Nếu tự gây lỗi bằng lệnh, chỉ làm trong môi trường local riêng; không dừng worker/broker của demo công khai.

Đọc cặp minh chứng T11a/T11b: T11a cố ý bỏ chống trùng, verify phát hiện hóa đơn lặp; ca thử đạt vì lỗi xuất hiện đúng như dự đoán. T11b bật chống trùng nên một event vẫn đúng một hóa đơn.

### Buổi 3 — thêm subscriber và vận hành

Trong **môi trường demo riêng**, chạy ba subscriber gốc trước. Sau đó chạy `bin/audit-sub -queue audit.demo.<ma-duy-nhat>` để tạo queue mới. Gửi đăng ký: Audit nhận; gửi hủy: không nhận. Đối chiếu commit `90720a8`: chỉ thêm subscriber, không sửa Academic.

Vận hành: phân biệt web/Dashboard với broker và worker. Đọc `scripts/testlab.py` và `cmd/dashboard/testlab.go`: lab chỉ chạy một job, không nhận lệnh tùy ý, không kế thừa DB/AMQP production. Một job mới lỗi khởi động phải báo lỗi, không lấy kết quả xanh của job cũ. Đổi web không cần dừng broker.

**Script E2E gốc có reset dữ liệu.** Lab tự cô lập trước khi gọi nó. [Minh chứng mới 05/12](https://github.com/DANG-PH/thht-27/tree/main/docs/evidence/2026-12-05-testlab) có trạng thái, log từng ca và SHA256 Academic trước/sau T6.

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

1. **Vì sao HTTP 202 chưa có nghĩa Finance đã xong?** Academic mới lưu yêu cầu và outbox; relay/consumer chạy bất đồng bộ sau đó.
2. **Confirm và ack khác nhau ở đâu?** Confirm: broker xác nhận cho publisher. Ack: consumer báo xử lý xong cho broker.
3. **Worker chết sau COMMIT, trước ack thì sao?** Broker giao lại; kiểm tra event ID trong CSDL chặn hóa đơn mới.
4. **Relay gửi xong nhưng chưa đánh dấu outbox thì chết?** Có thể gửi lại; bên nhận phải idempotent.
5. **Thêm Audit sửa file nào của Academic?** Không file nào; subscriber tự tạo queue và binding vào exchange có sẵn.
6. **Vì sao cần cả log và CSDL?** Log giải thích đường đi; CSDL xác minh tác động nghiệp vụ. Log đơn lẻ không chứng minh số hóa đơn thật.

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
