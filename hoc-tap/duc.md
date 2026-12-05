# Sổ tay học và bảo vệ của Phạm Minh Đức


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


## 6. Vai trò của Đức trong hệ thống

**Phần Đức phụ trách:** biến diễn biến phân tán thành giao diện người xem hiểu được và có thể kiểm chứng. Giao diện là cửa sổ quan sát và gửi yêu cầu; nó không thay RabbitMQ hay tự xử lý nghiệp vụ của Finance.

| Khối trên trang | Dữ liệu từ đâu? | Đức cần giải thích gì? |
|---|---|---|
| Chọn sinh viên/học phần | API catalog của Academic qua Dashboard | Ba tên nhóm; mã SV là mã demo |
| Nút Đăng ký / Gửi lô | HTTP POST đến Dashboard rồi Academic | Tạo lần gửi mới, giữ run ID trả về |
| Gói tin chạy trên sơ đồ | Nhật ký thực tế gửi qua SSE | Đây là diễn họa log, không phải ảnh chụp gói mạng |
| Ready / Unacked / Consumers | RabbitMQ Management API | Số liệu toàn hệ thống, có độ trễ lấy mẫu |
| Kết quả xử lý | Manifest + log đầy đủ từ API runs | Không dùng riêng cửa sổ SSE hữu hạn để kết luận |
| Hóa đơn Message Queue | Đối chiếu CSDL Finance | Chỉ đủ log thì chưa chắc đủ hóa đơn |

### Ví dụ Đức phải đọc được

Bấm **Gửi 12 lượt**, trang nhận run ID A. Người khác gửi run B ở trình duyệt khác. Trang của Đức vẫn xem A. Nếu đang 11/12 đã publish thì chưa báo hoàn tất. Khi đủ xử lý, CSDL phải có đúng một hóa đơn cho từng event mới kết luận đạt.

Ở Pub/Sub, thử **chỉ hủy** một học phần. Finance phải hiện hoạt động hủy, dù lần gửi này không có đăng ký trước đó. Analytics có biến động −1 là hợp lý; không gọi đó là “−1 sinh viên đang học”.

**Cách nói phần việc:** “Em phụ trách giao diện và trình diễn. Em hiển thị từng giai đoạn, giữ bằng chứng theo run ID, cho xem event ID/log gốc và tránh báo đạt khi nguồn dữ liệu chưa đủ.” Chỉ nhận phần việc thực sự hiểu và có thể chỉ vào mã.

## 7. Dòng dữ liệu đi qua frontend thế nào?

### Nhánh gửi yêu cầu

`RegistrationPortal` → `POST /api/send` → Dashboard → Academic → trả run ID và event ID → `useRunSession` giữ lần gửi mới.

Đừng hiển thị “đã xử lý thành công” ngay khi POST thành công. Chỉ nói “Academic đã tiếp nhận”. Một timeout cũng chưa chắc yêu cầu thất bại: kiểm tra danh sách lần gửi trước khi bấm gửi lại.

### Nhánh đọc bằng chứng

SSE cập nhật diễn biến gần thời gian thực. API `/api/runs` trả tập sự kiện kỳ vọng, nhật ký đầy đủ và số hóa đơn. `useRunSession` kết hợp nguồn, lọc đúng lần gửi. `RunOutcome` và các bảng render dữ liệu đó.

| Đọc theo thứ tự | File trong repo FE | Câu hỏi tự trả lời |
|---|---|---|
| 1 | `components/RegistrationPortal.tsx` | Body gửi gồm mode, sinh viên, học phần gì? |
| 2 | `lib/useRunSession.ts` | Run nào đang được chọn, lưu ở đâu? |
| 3 | `lib/useEventStream.ts` | SSE nhận record và trạng thái broker ra sao? |
| 4 | `components/RunOutcome.tsx`, `CheckList.tsx` | Hoàn tất một lô khác đạt yêu cầu thế nào? |
| 5 | `lib/checks.ts`, `lib/topic.ts` | Subscriber nào phải nhận sự kiện? |
| 6 | `components/FlowDiagram.tsx` | Log nào tạo đường đi và ký hiệu gì? |
| 7 | `components/apps.tsx`, `lib/activity.ts` | Finance/Analytics biểu diễn hoạt động thế nào? |
| 8 | `components/EventFeed.tsx` | Lọc event ID, tiến trình, trạng thái ra sao? |
| 9 | `components/TestSuite.tsx`, `app/api/tests/route.ts` | Lấy tiến độ từ máy chủ; không tự giả lập kết quả ra sao? |

### Ba quyết định UX cần giải thích

**Ưu tiên việc chính:** trang 2/3 chỉ gửi nghiệp vụ, xem sơ đồ và kết quả. Thử lỗi tập trung ở Bộ kiểm thử trang 4, không rải nút ở demo. **Ghi rõ nguồn:** số queue toàn hệ thống khác kết quả theo run. **Đọc được khi đứng thuyết trình:** có nút Chữ lớn, bật/tắt Hiệu ứng, nhãn chữ và hình thay vì chỉ dựa vào màu.

## 8. Đức tự thực hành theo ba buổi

### Buổi 1 — dùng được demo và kể lại luồng

Mở trang Giới thiệu, tự nói bài toán trong 30 giây. Sang Message Queue, gửi 12 lượt. Chỉ vào Academic, queue chung, ba worker và khung kết quả. Sang Pub/Sub, gửi đăng ký rồi hủy; đọc binding để giải thích Audit không nhận hủy.

Sau mỗi lần gửi, dùng link xem bằng chứng để mở **Kiểm thử → Kết quả lần gửi** đúng run. Không đọc kết quả lab thay kết quả demo. Mở Nhật ký, nhập một event ID và chọn trạng thái `processed`; giải thích vì sao `received` chưa đủ.

### Buổi 2 — chạy frontend trên máy

Cần Node.js ≥ 20.9. Trong repo `thht-27-fe`:

```bash
npm ci
DASHBOARD_URL=https://thht27.dangpham.id.vn npm run dev
```

Mở `http://localhost:3000`. Backend vẫn ở VPS; mọi API, gồm `/api/tests`, đi qua proxy FE tới DASHBOARD_URL. Không cần tài khoản RabbitMQ trong trình duyệt. Nếu backend chạy local, dùng DASHBOARD_URL của Dashboard local và cùng dữ liệu/broker.

Kiểm tra trước khi push: `npm test`, `npm run typecheck`, `npm run build`. Biến `NEXT_PUBLIC_*` được gắn lúc build; sửa biến ở nơi deploy phải build lại.

### Buổi 3 — nghiệm thu như người chấm

1. Desktop: gửi lô → đợi xử lý → đối chiếu hóa đơn → mở Kết quả lần gửi.
2. Pub/Sub: gửi đăng ký → cả bốn; gửi hủy → chỉ ba ứng dụng gốc.
3. Kiểm thử: chạy cả bộ, rời trang rồi quay lại/reload; giữ đúng trạng thái job trên máy chủ.
4. Dùng bàn phím chuyển tab bằng mũi tên/Home/End; lọc log.
5. Điện thoại: thao tác được; sơ đồ cuộn bên trong; trang không tràn ngang.

**Hai luồng dữ liệu:** demo dùng `/api/runs` theo run; bộ lab dùng `/api/tests` theo job. Hai ID không thay nhau. Lỗi tải dữ liệu phải báo chờ/lỗi, không tự đổi thành đạt. Trang chính chạy VPS; deploy web tách khỏi broker/worker.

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

1. **Trình duyệt có kết nối AMQP không?** Không. Nó dùng HTTP/SSE với Dashboard; ứng dụng Go mới nói chuyện với RabbitMQ.
2. **Vì sao dùng SSE?** Chủ yếu cần server đẩy cập nhật một chiều; lệnh gửi dùng POST riêng.
3. **Tại sao không tự đổi sang run mới nhất?** Người khác có thể gửi tin; đổi tự động làm mất bằng chứng lần đang trình bày.
4. **Thiếu API đối chiếu CSDL có được báo đạt không?** Work phải chờ xác minh, không lấy log thay kết luận về hóa đơn.
5. **Tắt Hiệu ứng có dừng worker không?** Không; chỉ tắt chuyển động, số liệu vẫn cập nhật.
6. **Bấm hủy thấy biến động −1 có sai không?** Không, nếu nhãn là biến động của lần gửi. Sẽ sai nếu gọi là tổng sinh viên đang học.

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
