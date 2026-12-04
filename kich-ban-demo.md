# Kịch bản trình diễn – khoảng 12 phút

**Chuẩn bị:**

- **30 phút trước:** Đăng reset dữ liệu demo để mọi số liệu bắt đầu từ 0 (dễ theo dõi hơn hàng trăm sự kiện cũ):
  `ssh root@<ip VPS>` → `cd /root/thht-27 && bash scripts/reset-demo.sh --pm2`.
- **10 phút trước:** Đức mở <https://thht27.dangpham.id.vn> (hoặc bản Vercel), bấm nút **trình chiếu** ở thanh trên (bố cục và chữ phù hợp máy chiếu), rồi F11. Mở sẵn trang **① Giới thiệu**: mở đầu bằng hai cặp hình ở đó (30 giây) rồi sang trang **② Message Queue**. Ở mỗi trang demo, khung **“Vừa xảy ra”** dưới sơ đồ là chỗ chỉ vào khi giải thích từng lần bấm.
- Đăng mở terminal SSH vào VPS, gõ sẵn `pm2 ls` để kiểm tra 10 tiến trình `thht27-*` đều *online*.
- Hùng mở sẵn `docs/evidence/summary.txt` và trang quản trị RabbitMQ (`ssh -L 15672:127.0.0.1:15672 root@<ip>` → http://localhost:15672).
- Nếu mạng phòng thi yếu: chạy bản trên máy (`scripts/start-all.sh` + `npm run dev` trong repo `thht-27-fe`).

---

## 1. Mở đầu – Hùng (1,5 phút)

> "Đề 07 yêu cầu Academic phát sự kiện `student.enrolled` và làm hai kịch bản độc lập: một queue chia tải cho nhiều Finance Worker, và Pub/Sub phân phối bản sao tới Finance, Notification, Analytics. Nhóm dùng RabbitMQ, backend Go, web Next.js."

Chỉ vào thanh trang ở đầu: **② Message Queue** – "1 hàng đợi, 3 worker chia nhau xử lý" và **③ Publish/Subscribe** – "mỗi hệ thống có hàng đợi riêng, nhận bản sao".

## 2. Kịch bản (i) – Message Queue – Đức thao tác, Đăng giải thích (3 phút)

1. Đức bấm **"Gửi 12 lượt"**.
   > Đăng: "12 hình tròn đặc từ Academic vào queue `finance.work`. Mỗi worker cần 2 giây cho một tin, nên tin tới nhanh hơn 3 worker xử lý kịp: **9 ô đặc** trong `finance.work` là 9 tin đang xếp hàng, **3 ô viền** là 3 tin đang được xử lý. Prefetch = 1 nên mỗi worker giữ tối đa một tin chưa ack – ô viền không bao giờ quá 3. Mỗi hình chỉ chạy tới **một** worker. Khung 'Vừa xảy ra' ghi bao nhiêu tin phải xếp hàng và mỗi worker làm bao nhiêu."
2. Kéo xuống bảng **Hóa đơn phòng tài chính đã lập** ngay dưới sơ đồ: cột "Worker" ghi worker nào lập hóa đơn.
3. Đức bấm **"Gửi 12 lượt"** lần nữa; **ngay lập tức** Đăng chạy `pm2 sendSignal SIGKILL thht27-W1`.
   > Đăng: "W1 chết khi đang giữ một thông điệp chưa ack. Broker trả thông điệp về queue và giao cho worker khác – hình vuông ■, khung 'Vừa xảy ra' ghi thông điệp nào được giao lại cho ai, bảng hóa đơn ghi 'Giao lại'. pm2 tự bật lại W1 sau 3 giây."
4. Bấm trang **④ Bằng chứng** (chọn Message Queue), tab **Kiểm tra yêu cầu**: T1 **ĐẠT** – 12/12 xử lý đúng một lần, ba worker cùng chia việc; T2 **ĐẠT** – tin được giao lại vẫn chỉ một hóa đơn. Bên dưới, ô của W1 bị gạch, cùng số đó hiện ở hàng khác với dấu ↻.

## 3. Kịch bản (ii) – Publish/Subscribe – Đức thao tác, Hùng giải thích (3 phút)

1. Đức chuyển sang trang **③ Publish/Subscribe**, bấm **"Gửi 6 lượt"**.
   > Hùng: "Mỗi sự kiện tới exchange rồi tách thành 4 gói – mỗi queue riêng nhận một bản sao. Hóa đơn, hộp thư, thống kê, nhật ký đăng ký mới cùng cập nhật."
2. Chỉ vào **nhãn binding** trên từng queue: `student.*`, `#`, `student.enrolled`.
3. Đức chọn sinh viên SV001, bấm **"Hủy"** ở học phần TH301.
   > Hùng: "Sự kiện `student.dropped` – hình tròn rỗng ○ – tới Finance, Notification, Analytics nhưng **không tới Enrollment Audit**, vì Enrollment Audit chỉ đăng ký `student.enrolled`. Đây là 'nhận sự kiện theo đăng ký của mình'."
4. Mở trang **④ Bằng chứng** (chọn Publish/Subscribe) → tab **Cấu hình RabbitMQ**: bảng binding đọc thẳng từ broker × loại sự kiện; tab **Kiểm tra yêu cầu**: T10 **ĐẠT** – "Enrollment Audit không nhận 1 tin hủy". Nếu thầy hỏi vì sao Finance ở đây chỉ có 1 bên đọc: ở Pub/Sub, Finance đọc queue riêng `finance.events` bằng một chương trình; 3 worker là ở `finance.work` của Message Queue. Quay lại trang ③.
5. **Tắt một subscriber:** Đăng chạy `pm2 stop thht27-notification`; Đức bấm "Gửi 6 lượt".
   > "Ô Notification chuyển “đang tắt”, `notification.events` có 6 ô đặc – 6 bản sao chờ, queue giữ hộ. Các ứng dụng khác vẫn chạy."

   Đăng chạy `pm2 start thht27-notification` → hộp thư nhận đủ.
6. **Thêm subscriber không sửa Academic:**
   > "Enrollment Audit được thêm ở một commit riêng, chỉ tự tạo queue `audit.events` và bind. Academic không đổi dòng nào." (Mở `cmd/audit-sub/main.go` nếu thầy hỏi.)

## 4. Tình huống lỗi nâng cao – Đăng (2,5 phút)

1. **Thông điệp sai hợp đồng:** Đức bấm **"Gửi tin lỗi"** → dấu ✕ vào `academic.dead-letter` (hộp lỗi); ở trang Publish/Subscribe là 4 dấu ✕ vì mỗi hệ thống từ chối bản sao của mình. Mở trang **④ Bằng chứng → tab Hộp lỗi**: nội dung tin (thiếu `student_id`, `credits = -1`), queue đã từ chối (đọc từ header `x-death`), lý do.
   > Đăng: "Tin sai thì thử lại cũng vô ích, nên bên nhận nack không trả lại queue; RabbitMQ chuyển sang hộp lỗi thay vì xóa, để người vận hành xem rồi xử lý tay."

   Nếu thầy muốn xem tận gốc: Hùng mở trang quản trị RabbitMQ → queue `academic.dead-letter` → *Get messages*, chọn **Nack message requeue true** (xem mà không lấy mất tin) → header `x-death`.
2. **RabbitMQ ngừng hẳn:** Đăng chạy `docker stop nmtht-rabbitmq`. Đức bấm **Đăng ký** 2–3 lần.
   > Đăng: "Broker ngừng nhưng đăng ký vẫn được nhận – Academic ghi lượt đăng ký và thông điệp vào outbox trong cùng một transaction. Ô Academic ghi 'outbox: N chờ gửi bù'."

   Đăng chạy `docker start nmtht-rabbitmq` → sau vài giây outbox về 0, worker tự kết nối lại, hóa đơn xuất hiện.
3. **Xử lý trùng:** mở `docs/evidence/T11a-…txt` và `T11b-…txt`.
   > "Worker chết **sau** khi lập hóa đơn nhưng **trước** khi ack: không idempotent thì CSDL có 2 hóa đơn dù nhật ký báo đúng một lần (T11a); có idempotent thì lần giao lại bị nhận ra theo `event_id` (T11b)."

## 4b. (Nếu còn thời gian) Viết subscriber mới ngay trước mặt thầy – Đăng (2 phút)

Chứng minh trực tiếp yêu cầu "bổ sung một subscriber mà không sửa mã publisher". Cần máy có Go 1.25 và bản clone repo.

```bash
# 1. Đường hầm tới RabbitMQ trên VPS (broker chỉ nghe 127.0.0.1 trên VPS)
ssh -N -L 5673:127.0.0.1:5672 root@<ip VPS> &

# 2. Chép mẫu subscriber, sửa 3 dòng có ghi "ĐỔI"
cp -r cmd/finance-sub cmd/observer-sub
#    Service: "observer"   Queue: "observer.events"   BindingKey: "student.dropped"
#    và dòng log thành: "  [kiểm toán] ghi nhận %s hủy %s"

# 3. Chạy, trỏ vào broker trên VPS (mật khẩu: RABBITMQ_PASS trong /root/thht-27/.env)
AMQP_URL="amqp://thht27:<mật khẩu>@localhost:5673/" LOG_DIR=/tmp/audit-logs go run ./cmd/observer-sub
```

> Đăng: "Một ứng dụng hoàn toàn mới, chạy trên máy em, tự tạo queue `observer.events` và đăng ký nhận sự kiện hủy. `git status` chỉ có thư mục `cmd/observer-sub` – Academic không đổi dòng nào."

Đức mở trang **④ Bằng chứng** (Publish/Subscribe) → tab **Cấu hình RabbitMQ** trên web: có thêm queue `observer.events`, binding `student.dropped`, 1 bên đọc. Đức bấm **Hủy** một học phần → terminal của observer in ra sự kiện; bấm **Đăng ký** → audit không nhận gì.

Dọn sau buổi demo: Ctrl+C, `rm -rf cmd/observer-sub`, và trên VPS `docker exec nmtht-rabbitmq rabbitmqctl delete_queue observer.events` (queue durable vẫn còn sau khi observer tắt).

## 5. Kết – Hùng (1 phút)

Trang **④ Bằng chứng → Kiểm tra yêu cầu** của cả hai cách chuyển tin đều **ĐẠT** từ chính lần trình diễn này. Mở `docs/evidence/summary.txt`: **14/14 ca đạt** với RabbitMQ thật, chạy lại bằng `scripts/e2e.sh`. Nhắc hạn chế: một broker, SQLite một máy, DLQ xử lý thủ công (báo cáo mục 7).

---

## Nếu có sự cố khi trình diễn

| Sự cố | Xử lý |
|---|---|
| Trang báo "Mất kết nối" | Tải lại trang; kiểm tra `pm2 ls`, `pm2 restart thht27-dashboard` |
| Không thấy hình chạy trên sơ đồ | Tab trình duyệt bị ẩn quá lâu – tải lại trang |
| Worker không nhận việc | `pm2 restart thht27-W1 thht27-W2 thht27-W3` |
| Mạng chậm | Chuyển sang Cách 2 (terminal) trong README – chạy `go run ./cmd/verify` |

## Kịch bản chính của bản cập nhật

1. Chọn một lần thử và giữ mã đó khi đổi trang. Trình bày ba mốc: tiếp nhận → RabbitMQ xác nhận → xử lý xong. Nếu đang tạm dừng hiển thị, tiếp tục trước khi gửi lần mới.
2. Message Queue: gửi 12 lượt; xem phân tải trong nhật ký và số hóa đơn thật ở khung đối chiếu CSDL. Không lấy bảng dựng từ log làm bằng chứng duy nhất về hóa đơn.
3. Pub/Sub: ba subscriber gốc phải có đủ bản sao. Chưa có đủ Finance/Notification/Analytics thì không được coi là hoàn thành.
4. Thêm Enrollment Audit là bước BẮT BUỘC, không để phần nếu còn thời gian. Trên môi trường demo riêng bắt đầu bằng `scripts/start-all.sh --core-only`, bảo đảm queue `audit.events` chưa tồn tại. Chạy `bin/audit-sub`, gửi sự kiện mới, chỉ vào queue/binding và dòng nhật ký mới. Academic không cần restart/build lại. Nếu queue đó đã tồn tại, dùng `bin/audit-sub -queue audit.demo.<mã-duy-nhất>` để tạo subscription mới thật; không xóa dữ liệu môi trường dùng chung.
5. Gửi sự kiện hủy: ba subscriber gốc nhận, Audit không nhận vì chỉ lưu lượt đăng ký mới. Không nói đây là danh sách sinh viên đang học hay nhật ký đầy đủ cả đăng ký và hủy.
6. Thử lỗi, khôi phục, tạm dừng để đọc kết quả và tải JSON của lần thử. Các nguồn: manifest/CSDL, log xử lý và số liệu quản trị broker phải được phân biệt rõ.

Trước buổi bảo vệ: chạy lại E2E với RabbitMQ thật; cập nhật ảnh, minh chứng và PDF. Các file log cũ vẫn mang tên Game vì thuộc bản lịch sử; không sửa nội dung log cũ thành Audit. Điền đầy đủ họ tên/MSSV trước khi nộp.
