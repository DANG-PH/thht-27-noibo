# Tài liệu học – Đức
## Giao diện Next.js, deploy Vercel, trình diễn

Đức phụ trách phần thầy **nhìn thấy**: trang web demo. Khi bảo vệ, Đức cầm chuột và phải trả lời được: *trang lấy dữ liệu ở đâu*, *mỗi thứ trên màn hình nghĩa là gì*, *vì sao chấm này chạy tới đây mà không tới kia*. **Không cần đọc code Go.**

> Tài liệu này nằm ở repo nội bộ `thht-27-noibo`. Đường dẫn `app/`, `components/`, `lib/` là trong repo giao diện **`thht-27-fe`**; `docs/`, `scripts/`, `cmd/` là trong repo backend **`thht-27`**.

---

## 0. Cách dùng tài liệu này

**Lộ trình 3 buổi, mỗi buổi khoảng 1,5–2 giờ:**

| Buổi | Đọc | Làm |
|---|---|---|
| 1 | Mục 1 và 2 | Mở <https://thht27.dangpham.id.vn>, bấm thử từng nút, đối chiếu với mục 3 |
| 2 | Mục 3 và 4 | Chạy web trên máy (mục 5), mở từng file theo bảng mục 4 |
| 3 | Mục 6, 7, 8 | Deploy Vercel, làm tính năng lọc nhật ký, tập trình diễn theo mục 7 |

**Trước buổi bảo vệ phải làm được:**

- [ ] Kể lại câu chuyện ở mục 1 trong 1 phút, không nhìn tài liệu.
- [ ] Chỉ vào từng phần trên màn hình và nói nó lấy dữ liệu từ đâu (mục 3).
- [ ] Giải thích vì sao bấm "Hủy" thì không có hình nào chạy tới Enrollment Audit.
- [ ] Giải thích khung “Vừa xảy ra” lấy nội dung ở đâu (mục 3.6).
- [ ] Có link Vercel của chính mình chạy được.
- [ ] Đã commit tính năng lọc nhật ký bằng tài khoản GitHub của mình.
- [ ] Trả lời 14 câu ở mục 9 (đáp án ở mục 10).

---

## 1. Hệ thống làm gì

### 1.1. Câu chuyện

Sinh viên đăng ký học phần ở hệ thống **Academic** (phòng đào tạo). Bốn hệ thống khác cần biết chuyện này:

- **Finance** lập hóa đơn học phí;
- **Notification** gửi thư báo cho sinh viên;
- **Analytics** làm thống kê;
- **Enrollment Audit** ghi một dòng cho mỗi lượt đăng ký mới, gồm event ID, sinh viên, học phần và thời điểm.

Cách ngây thơ: Academic gọi API của từng hệ thống. Khi đó Academic phải biết địa chỉ cả bốn; một hệ thống sập thì đăng ký bị lỗi; thêm hệ thống thứ năm phải sửa Academic.

Cách của nhóm: Academic chỉ gửi một **sự kiện** ("SV001 đã đăng ký TH301") lên **RabbitMQ** – giống bưu điện trung gian. Ai cần thì tự đăng ký nhận. Academic không biết, cũng không cần biết, có bao nhiêu bên nhận.

### 1.2. Từ ngữ

| Thuật ngữ | Nói dễ hiểu | Ví dụ trong demo |
|---|---|---|
| Sự kiện / thông điệp | Một lá thư kể "điều đã xảy ra", có mã riêng | `student.enrolled`, mã `ev-dfdf-006` |
| Producer | Người gửi thư | Academic |
| Consumer / Subscriber | Người nhận thư | Finance Worker; Finance, Notification, Analytics, Enrollment Audit |
| Queue (hàng đợi) | Hộp thư: giữ thư tới khi có người lấy | `finance.work`, `audit.events` |
| Exchange | Phòng phân loại: nhìn nhãn thư rồi bỏ vào các hộp thư phù hợp | `academic.events` |
| Routing key | Nhãn dán trên thư | `student.enrolled` (đăng ký), `student.dropped` (hủy) |
| Binding | Lời đăng ký của một hộp thư: "nhận thư có nhãn khớp mẫu …". `*` khớp đúng một từ, `#` khớp mọi thứ | `student.*`, `#`, `student.enrolled` |
| Ack | Người nhận báo "xử lý xong, xóa thư đi". Chết trước khi ack → thư được giao lại | |
| Ready / Unacked | Số thư đang **chờ** trong hộp / đang được ai đó **xử lý dở** | |
| Dead-letter queue | Hộp chứa thư hỏng (sai định dạng) để người kiểm tra | `academic.dead-letter` |
| Outbox | Academic ghi thư vào sổ của mình trước; RabbitMQ ngừng thì gửi bù sau | |

### 1.3. Hai kịch bản

```
                       ┌─ (i) 1 hàng đợi finance.work ─┬─► Worker W1
 Academic ─► RabbitMQ ─┤   mỗi thư → đúng 1 worker      ├─► Worker W2      (chia việc)
                       │                                └─► Worker W3
                       └─ (ii) exchange academic.events ┬─► hộp riêng Finance        student.*
                           mỗi hộp khớp nhãn → 1 bản sao ├─► hộp riêng Notification   student.*
                                                         ├─► hộp riêng Analytics      #
                                                         └─► hộp riêng Enrollment Audit           student.enrolled
```

**Kịch bản (i) – Message Queue (chia việc).** Bấm "Gửi 12 lượt": 12 thư vào **một** hộp `finance.work`; ba worker cùng lấy thư từ hộp đó, mỗi thư chỉ một worker lấy được. Kết quả: mỗi worker lập khoảng 4 hóa đơn. Dùng khi có nhiều việc giống nhau cần làm nhanh.

**Kịch bản (ii) – Publish/Subscribe (phát bản sao).** Bấm "Đăng ký" một lần: thư tới phòng phân loại `academic.events`, được **chép** vào cả 4 hộp riêng → 4 bản sao, mỗi ứng dụng làm việc của mình. Bấm "Hủy": thư nhãn `student.dropped` chỉ được chép vào 3 hộp có mẫu khớp (`student.*`, `#`), **không** vào hộp của Enrollment Audit vì Enrollment Audit chỉ đăng ký `student.enrolled`.

### 1.4. Khi có sự cố – và trên màn hình thấy gì

| Sự cố | Hệ thống làm gì | Trên màn hình |
|---|---|---|
| Một worker chết khi đang xử lý | Thư nó đang giữ chưa ack → RabbitMQ giao cho worker khác | Hình vuông **■** chạy tới worker khác; ô worker hiện "dừng giữa chừng"; khung "Vừa xảy ra" ghi thư nào được giao lại cho ai; bảng hóa đơn ghi "Giao lại" |
| Notification tắt | Hộp `notification.events` giữ thư hộ | Ô Notification "đang tắt" (viền nét đứt); hàng đợi `notification.events` thêm ô đặc (thư chờ), "kết nối 0"; "Vừa xảy ra": "đang tắt, N bản sao đang chờ trong notification.events" |
| Thư sai định dạng | Bên nhận từ chối, thư vào dead-letter | Dấu **✕** chạy xuống ô `academic.dead-letter` (hộp lỗi); trang Bằng chứng → tab **Hộp lỗi** cho xem nội dung thư, ai từ chối, vì sao |
| RabbitMQ ngừng hẳn | Academic vẫn nhận đăng ký, ghi vào outbox, gửi bù khi broker sống lại | Khung viền đen có dấu ⚠ ở đầu trang; ô Academic "outbox: N chờ gửi bù", về 0 khi RabbitMQ chạy lại |

---

## 2. Trang web lấy dữ liệu ở đâu

```
                     (1) SSE – luồng dữ liệu một chiều, mở suốt
Trình duyệt ◄───────────────────────────────────────── Dashboard API (Go, CHỈ ĐỌC)
                                                         ├─ đọc file nhật ký logs/*.jsonl của mọi ứng dụng
                                                         ├─ hỏi RabbitMQ mỗi giây: Ready/Unacked/Consumers, binding
                                                         └─ hỏi Academic: outbox còn bao nhiêu thư chưa gửi
Trình duyệt ──(2) POST /api/send──► Dashboard ──► Academic   (khi bấm Đăng ký / Hủy / Gửi 12 lượt…)
Trình duyệt ──(3) GET /api/catalog─► Dashboard ──► Academic   (danh sách sinh viên, học phần, học phí)
Trình duyệt ──(4) GET /api/dead-letters─► Dashboard ──► RabbitMQ   (tab Hộp lỗi: đọc tin trong hộp lỗi rồi trả lại)
```

Ba điều phải nói được:

1. **Trình duyệt không kết nối RabbitMQ.** RabbitMQ dùng giao thức AMQP, không dành cho trình duyệt, và không được để lộ tài khoản broker. Tắt trang web thì hệ thống vẫn chạy bình thường.
2. **Mọi thứ trên trang đều dựng lại từ dữ liệu thật.** Mỗi hình chạy là một dòng nhật ký thật; số "chờ" / "đang xử lý" lấy từ RabbitMQ; khung "Vừa xảy ra" cũng chỉ diễn giải nhật ký. Không có dòng code nào "giả vờ" sự kiện hủy không tới Enrollment Audit – Enrollment Audit đơn giản là không ghi dòng nhật ký nào cho sự kiện hủy.
3. **Phân biệt nguồn đối chiếu:** nhật ký cho biết bước xử lý; API `/api/runs` đọc manifest Academic và số hóa đơn thật trong Finance. Chỉ khi đủ cả nguồn cần thiết mới kết luận hoàn thành. `cmd/verify` là công cụ kiểm tra trên terminal.

### 2.1. SSE là gì

**Server-Sent Events:** trình duyệt mở một kết nối HTTP và giữ nguyên; server đẩy dữ liệu xuống mỗi khi có gì mới. Dashboard gửi 4 loại sự kiện:

| Tên | Khi nào | Nội dung |
|---|---|---|
| `snapshot` | Ngay khi kết nối | Toàn bộ nhật ký hiện có |
| `record` | Mỗi khi có dòng nhật ký mới | Một dòng |
| `queues` | Mỗi giây | Số liệu từng queue, binding, số outbox chờ gửi |
| `reset` | Khi thư mục nhật ký bị xóa (reset demo) | – |

**Vì sao không dùng WebSocket?** Dữ liệu chỉ đi một chiều (server → trình duyệt); lệnh gửi đã có `POST` riêng. SSE là HTTP thường nên qua nginx dễ, và trình duyệt **tự kết nối lại** khi rớt mạng.

### 2.2. Một dòng nhật ký

```json
{"ts":"2026-11-30T12:20:48.42+07:00","service":"finance-worker","instance":"W3","scenario":"work",
 "queue":"finance.work","event_id":"ev-dfdf-006","event_type":"student.enrolled",
 "status":"received","redelivered":true,"student_id":"SV006","course_id":"TH301"}
```

Đọc: lúc 12:20:48, worker W3 **nhận** sự kiện `ev-dfdf-006` (SV006 đăng ký TH301) **lần thứ hai** (`redelivered: true` – worker trước đã chết).

| `status` | Ai ghi | Nghĩa | Trên web |
|---|---|---|---|
| `queued` | Academic | Đã ghi vào outbox | Không vẽ |
| `published` | Academic | Đã gửi lên RabbitMQ, broker xác nhận | Hình chạy từ Academic vào queue/exchange |
| `received` | Bên nhận | Đã nhận thư | Hình chạy từ queue tới ứng dụng (■ nếu `redelivered`) |
| `processed` | Bên nhận | Xử lý xong, đã ack | Số "đã xử lý" tăng |
| `duplicate` | Finance | Nhận trùng, nhận ra theo `event_id`, không lập thêm | Số "trùng bị chặn" tăng |
| `rejected` / `dead-lettered` | Bên nhận | Sai định dạng / lỗi lặp lại → dead-letter | Dấu ✕ chạy xuống hộp lỗi |
| `requeued` | Bên nhận | Lỗi lần đầu, trả lại hàng đợi | – |
| `subscribed` | Bên nhận | Vừa bật, kèm binding | Ô ứng dụng hết "đang tắt"; tab Cấu hình RabbitMQ |

### 2.3. Địa chỉ API

Trong code, mọi lời gọi dùng `API = process.env.NEXT_PUBLIC_API_URL ?? ""`:

| Web chạy ở | `NEXT_PUBLIC_API_URL` | Gọi tới |
|---|---|---|
| VPS (cùng domain) | để trống | `/api/...` cùng domain → nginx chuyển sang Dashboard |
| Vercel | `https://thht27.dangpham.id.vn` | Domain khác → Dashboard phải bật **CORS** (đã bật) |
| Máy Đức, dùng backend VPS | `https://thht27.dangpham.id.vn` | như Vercel |

**CORS:** trình duyệt chặn trang ở domain A đọc dữ liệu từ domain B, trừ khi B trả header cho phép. Bản Vercel (`*.vercel.app`) gọi sang `thht27.dangpham.id.vn` nên Dashboard phải trả `Access-Control-Allow-Origin`.

---

## 3. Đi một vòng 4 trang

Trang web có **4 trang**, đọc theo thứ tự, và **cố định đen trắng** (không đổi theo chế độ tối của máy). Không có màu nào mang nghĩa: trạng thái thể hiện bằng **hình** và **chữ**, nên đọc được cả khi in đen trắng hay máy chiếu kém. Không có khung hướng dẫn riêng: bước 1, 2 đánh số ngay tại chỗ bấm, và một dòng gợi ý "← Bấm **Đăng ký** để gửi tin" trên sơ đồ tự ẩn sau lần bấm đầu tiên. Rê chuột vào ô hàng đợi sẽ thấy tên kỹ thuật (Ready, Unacked, Consumer…).

### 3.1. Thanh đầu trang (có ở mọi trang)

| Thành phần | Nghĩa |
|---|---|
| "Đăng ký học phần qua RabbitMQ" · "Nhập môn Tích hợp hệ thống · Chủ đề 07" | Tên trang |
| **① Giới thiệu · ② Message Queue · ③ Publish/Subscribe · ④ Bằng chứng** | 4 trang. Trang đang xem có số tô đen và gạch chân. Mỗi cách chuyển tin là một trang riêng |
| Chấm "đã kết nối máy chủ" (đặc) / "đang kết nối máy chủ" / "mất kết nối máy chủ, đang thử lại" (rỗng) | Trạng thái kết nối SSE |
| Nút **trình chiếu** | Bố cục riêng, chữ lớn và ít phần phụ cho máy chiếu; trình duyệt nhớ lựa chọn |
| **mã nguồn**, **báo cáo** | Link GitHub |
| Khung viền đen có dấu ⚠ (chỉ khi lỗi) | Không đọc được Dashboard, hoặc RabbitMQ không trả lời |

Link cũ `/demo`, `/ung-dung` (còn trong tài liệu cũ) tự chuyển về `/message-queue`; có `#ii` thì sang `/pub-sub`.

### 3.2. Trang ① Giới thiệu (`/`)

Dành cho người chưa biết gì: tiêu đề, một đoạn nói trang mô phỏng gì, nút **Thử demo** (sang trang ②) và **Đọc giải thích**, rồi hai cặp hình:

- **Vì sao cần RabbitMQ:** hình "gọi thẳng từng hệ thống" (một hệ thống tắt là lỗi) đặt cạnh hình "gửi qua RabbitMQ" (hệ thống tắt thì nhận khi bật lại).
- **Hai cách chuyển thông điệp:** (i) hàng đợi chung, 3 worker chia nhau; (ii) RabbitMQ sao thông điệp cho các hệ thống đã đăng ký, Enrollment Audit chỉ nhận thư "đăng ký". Link dưới mỗi hình dẫn thẳng vào trang ② hoặc ③.

Mục các hệ thống giải thích từng phần mềm; Enrollment Audit ghi rõ "hệ thống nhóm thêm sau", không phải phần mềm có thật của trường, chỉ để kiểm tra hai yêu cầu của đề (thêm bên nhận mà không sửa Phòng đào tạo; chỉ nhận loại tin mình đăng ký). Cuối trang là danh sách 3 trang còn lại. Code: `components/Home.tsx`, hình vẽ ở `components/Figures.tsx` (SVG tĩnh).

### 3.3. Trang ② Message Queue (`/message-queue`) và ③ Publish/Subscribe (`/pub-sub`)

Hai trang dùng chung một bố cục (`components/ScenarioView.tsx`), đọc từ trên xuống đúng thứ tự xảy ra:

1. Đầu trang: "Cách (i) · chia việc" / "Cách (ii) · gửi bản sao", tên trang, một câu nói cách chuyển tin này làm gì.
2. Bên trái: khung **Phòng đào tạo** (Academic, bên gửi). Bên phải: **sơ đồ luồng**, chú thích, khung **"Vừa xảy ra"**.
3. Dưới: dữ liệu bên nhận – trang ② chỉ có Phòng tài chính (bảng hóa đơn); trang ③ có cả 4 hệ thống.
4. **Thử tình huống lỗi**: các mục bấm mở, mỗi mục ghi cách gây lỗi, điều sẽ thấy trên hình và **lệnh** chạy trên VPS / trên máy (ví dụ `pm2 sendSignal SIGKILL thht27-W1`).
5. Nút sang trang kế.

### 3.4. Khung Phòng đào tạo (bên trái)

| Nút | Gửi gì (`POST /api/send`) | Trang |
|---|---|---|
| Bước 1 **Chọn sinh viên**, bước 2 **Đăng ký** (nền đen) ở một học phần | `{"mode":"…","student_id":"SV001","course_id":"TH301"}` → 1 sự kiện `student.enrolled` | ② ③ |
| **Hủy** (viền) | thêm `"type":"dropped"` → 1 sự kiện `student.dropped` | chỉ ③ |
| **Gửi 12 lượt** (②) / **Gửi 6 lượt** (③) | `{"mode":"…","n":12}` → 12 / 6 sự kiện đăng ký liên tiếp | ② ③ |
| **Gửi tin lỗi** (viền nét đứt) | `{"mode":"…","bad_only":true}` → 1 thư sai định dạng | ② ③ |

Gửi xong, dưới khung hiện "Đã gửi 1 tin (mã ev-…)." – HTTP `202 Accepted` nghĩa là Academic đã **lưu** đăng ký; việc gửi lên RabbitMQ diễn ra ngay sau, không bắt trình duyệt chờ. Trang công khai giới hạn 30 lần gửi mỗi phút và tối đa 50 sự kiện mỗi lần.

### 3.5. Sơ đồ luồng (bên phải)

| Thành phần | Nghĩa |
|---|---|
| Ba nhãn cột **1 · Bên gửi**, **2 · RabbitMQ (trung gian)**, **3 · Bên nhận**; khung **nét đứt** bao cột giữa | Phần trong khung nét đứt nằm **bên trong RabbitMQ** (hàng đợi, exchange, hộp lỗi); hai bên là các ứng dụng |
| Ô **Academic** ("bên gửi") | Số sự kiện đã gửi; khi RabbitMQ ngừng: "outbox: N chờ gửi bù" và viền đậm |
| Ô **finance.work** "hàng đợi" (②) / lục giác **academic.events** "bộ phân phối" (③) | Hàng đợi chung / phòng phân loại (exchange) |
| Dãy ô nhỏ trong hàng đợi | Ô **đen đặc** = tin đang chờ trong hàng đợi, chưa ai lấy (Ready); ô **viền** = tin đã giao cho bên nhận, chưa báo xong (Unacked). Dòng dưới: "chờ · đang xử lý · kết nối" đọc từ RabbitMQ |
| Nhãn nhỏ trên hàng đợi (③) | Đăng ký (binding) đọc từ RabbitMQ: `student.*`, `#`, `student.enrolled` |
| Ô **Worker W1–W3** / **Finance, Notification, Analytics, Enrollment Audit** ("bên nhận") | Số đã xử lý. "đang làm" (viền đậm) = đang giữ thư; "dừng giữa chừng" = thư nó giữ đã được worker khác xử lý, tức nó chết trước khi ack; "đang tắt" (viền nét đứt) = không có kết nối |
| Ô **academic.dead-letter** | Hộp lỗi · đang giữ: N – số tin bị từ chối đang nằm trong hộp. Nội dung xem ở trang ④ → tab Hộp lỗi |
| **Hình chạy** | Một dòng nhật ký thật: **●** đăng ký, **○** hủy, **■** được giao lại, **✕** bị từ chối. Chú thích ngay dưới sơ đồ, kèm ô "tin xếp hàng chờ" / "tin đang được xử lý" |

**Hình chạy theo đường nào** (hàm `pathFor` trong `FlowDiagram.tsx`, hình vẽ ở `PacketShape`):

| Dòng nhật ký | Đường | Hình |
|---|---|---|
| Academic `published` | Academic → queue (②) / exchange (③) | ● hoặc ○; ✕ nếu là thư lỗi |
| `received` của một worker / subscriber | queue/exchange → ứng dụng đó (③: đi qua queue riêng) | như trên; **■** nếu `redelivered` |
| `rejected` / `dead-lettered` | queue → hộp lỗi | ✕ |

Vì vậy khi bấm **Hủy** ở ③: 1 hình ○ từ Academic tới exchange; chỉ Finance, Notification, Analytics ghi `received` → chỉ 3 hình ○ chạy ra. Enrollment Audit không ghi gì → không có hình nào tới Enrollment Audit.

**Vì sao ô hàng đợi hiện chậm hơn hình chạy 1–2 giây?** Hình chạy theo nhật ký (đẩy tức thì qua SSE). Số trong hàng đợi lấy từ trang quản trị RabbitMQ (Management API): RabbitMQ lấy mẫu mỗi 1 giây (đã chỉnh trong `rabbitmq/demo.conf`; mặc định 5 giây thì hàng đợi rút hết trước khi trang kịp hiện) và Dashboard hỏi mỗi giây một lần.

**Vì sao trên VPS mỗi worker mất 2 giây một tin?** Worker chạy `-delay 2s` (giả lập thời gian lập hóa đơn): 3 worker xử lý khoảng 1,5 tin/giây, nên "Gửi 12 lượt" thấy 9 tin xếp hàng. Bấm từng tin một thì luôn có worker rảnh nên tin không phải chờ – đúng như thực tế: hàng đợi chỉ dài ra khi tin tới nhanh hơn bên nhận xử lý kịp.

### 3.6. Khung "Vừa xảy ra" – các bước của lần gửi gần nhất

Ngay dưới sơ đồ. Kể lại **lần gửi gần nhất** của trang đang xem thành các bước, mỗi bước một câu:

1. Academic lưu sự kiện vào CSDL của nó (bảng outbox) và trả lời ngay.
2. Academic gửi lên RabbitMQ, RabbitMQ xác nhận đã nhận – hoặc, nếu RabbitMQ ngừng: "RabbitMQ không trả lời: N thông điệp còn trong outbox của Academic, sẽ được gửi khi RabbitMQ chạy lại".
3. (②) Có tin phải xếp hàng không: "9 tin phải xếp hàng trong finance.work (lâu nhất X giây) vì lúc đó cả 3 worker đều bận…" hoặc "tin không phải xếp hàng" kèm lý do. Rồi: "RabbitMQ chia thông điệp cho các worker, mỗi thông điệp một worker: W1 xử lý 4, W2 xử lý 4, W3 xử lý 4"; nếu có: "Thông điệp #006 được giao lại: W1 dừng khi chưa ack, RabbitMQ chuyển cho W3", "nhận lại nhưng thấy hóa đơn đã lập → không lập trùng".
   (③) Danh sách từng hệ thống: "đã xử lý bản sao (binding …)" / "không nhận, vì chỉ đăng ký student.enrolled" / "đang tắt, N bản sao đang chờ trong …" / "bật sau lần gửi này nên không có bản sao".
4. Thông điệp lỗi (nếu có): bị ai từ chối, vào hộp lỗi.
5. Dòng **Kết quả** in đậm khi mọi bước xong, ghi số cụ thể, ví dụ "Kết quả: 12/12 sự kiện đã xử lý, không sự kiện nào bị xử lý hai lần".

Dấu đầu mỗi bước: **✓** tròn đen = xong; **…** viền nét đứt = đang diễn ra; **!** ô vuông = cần chú ý; **–** xám = không áp dụng.

Code: `components/Narration.tsx`. Mọi câu đều **suy ra từ nhật ký** (tìm lần gửi gần nhất, gom các dòng của lần gửi đó, dùng `subscribers()` / `expects()` trong `lib/derive.ts` – cùng quy tắc với `cmd/verify` – để biết hệ thống nào lẽ ra phải nhận). Không có câu nào viết sẵn kết quả: tắt Notification thì câu tự đổi thành "đang tắt".

### 3.7. Dữ liệu bên nhận (dưới sơ đồ)

Mỗi ứng dụng dựng lại dữ liệu từ nhật ký **của chính nó** – giống thực tế, mỗi hệ thống có CSDL riêng, không đọc của nhau.

| Ứng dụng | Hiển thị |
|---|---|
| **Phòng tài chính** (Finance) | Số hóa đơn, tổng phải thu, trùng bị chặn (②) / đã hủy (③); bảng hóa đơn: số hóa đơn, sinh viên · học phần, số tiền (450.000 đ/tín chỉ), **Worker** (worker nào lập, trang ②), trạng thái **Chờ thanh toán** / **Giao lại** / **Đã hủy** |
| **Thông báo** (Notification, ③) | Hộp thư: mỗi thư báo đăng ký / hủy thành công; khi tắt hiện băng "Đang tắt – N thông báo chờ trong notification.events" |
| **Thống kê** (Analytics, ③) | Số đang đăng ký, lượt hủy, tổng học phí; thanh ngang số lượt theo từng học phần. Analytics đăng ký `#` nên nhận mọi loại sự kiện |
| **Enrollment Audit** (③) | Hệ thống nhóm thêm sau, chỉ nhận `student.enrolled`: mỗi tin Enrollment Audit nhận tạo một dòng nhật ký đăng ký mới; bấm Hủy không tạo dòng mới vì không thuộc binding |

### 3.8. Trang ④ Bằng chứng (`/bang-chung`)

Dùng **sau khi** đã gửi tin ở trang ② hoặc ③. Chọn **Cách chuyển tin** (Message Queue / Publish/Subscribe – phải khớp trang vừa gửi; địa chỉ có `#i` / `#ii`), rồi chọn một trong 4 tab:

| Tab | Nội dung |
|---|---|
| **Kiểm tra yêu cầu** | Mỗi yêu cầu của đề một dòng; mã T1, T2… trùng bảng kiểm thử trong báo cáo (mục 5.2). Kết luận: ✓ nền đen **ĐẠT**; ✗ viền dày **CHƯA ĐẠT**; … nét đứt **đang chạy**; ○ xám **chưa thử** (dòng ghi luôn cách thử). Message Queue: T1 mỗi tin một worker; T1 các worker cùng chia việc; T2 worker chết → tin giao lại, không xử lý hai lần; T3 tin lỗi vào hộp lỗi. Publish/Subscribe: T4 mỗi hệ thống một bản sao; T10 chỉ nhận loại mình đăng ký; T3. T1, T4 xét **lần gửi gần nhất**; T2, T3, T10 xét **mọi tin còn trong nhật ký** (thử lỗi xong gửi thêm vẫn còn bằng chứng). Bên dưới là **chi tiết từng tin**: ② mỗi worker một hàng – ô nền xám = xong, viền đậm = đang xử lý, gạch ngang = worker chết trước khi ack (cùng số hiện ở hàng khác với ↻), viền nét đứt = trùng bị chặn, nền đen = sai hợp đồng; ③ lưới tin × hệ thống – `✓` đã xử lý, `…` đang xử lý, `✗` chưa nhận (hệ thống đang tắt), `–` không đăng ký loại này, `·` bật sau lần gửi, `!` nhận tin không đăng ký (lỗi định tuyến – không bao giờ được xuất hiện) |
| **Cấu hình RabbitMQ** | Đọc thẳng từ broker. ②: `finance.work` – gửi thẳng theo tên queue, **3 bên đọc** (W1–W3, prefetch 1), tin lỗi chuyển sang `academic.dlx`; `academic.dead-letter` – 0 bên đọc. ③: các queue `*.events` với binding × loại tin, **1 bên đọc** mỗi queue. Hay bị hỏi: "sao Finance ở đây 1 mà trang ② là 3?" – hai queue khác nhau: `finance.work` (3 worker cùng đọc) và `finance.events` (một chương trình `finance-sub`) |
| **Hộp lỗi** | Các tin đang nằm trong `academic.dead-letter`: lúc vào hộp, mã tin, **queue đã từ chối** (header `x-death`), **lý do** (bên nhận ghi vào nhật ký, vd "thiếu student_id; credits phải lớn hơn 0"), nội dung tin giữ nguyên. Dashboard đọc qua Management API với `ack_requeue_true` – đọc rồi trả lại, tin vẫn còn trong hộp. Hộp lỗi dùng chung cho cả hai cách chuyển tin; số trên tab là số tin đang giữ |
| **Nhật ký** | 80 dòng mới nhất của cách chuyển tin đang chọn, mới nhất ở trên; cột trạng thái có tên gốc (`processed`…) và nghĩa tiếng Việt bên dưới (Đức sẽ thêm ô lọc – mục 8) |

---

## 4. Đọc code web

### 4.1. Vài khái niệm React dùng trong dự án

| Khái niệm | Dùng để | Ví dụ |
|---|---|---|
| `"use client"` | File chạy ở trình duyệt (có state, sự kiện bấm) | đầu `components/ScenarioView.tsx` |
| `Link`, `usePathname` | Chuyển trang không tải lại; biết đang ở trang nào để tô đậm | `components/SiteHeader.tsx` |
| `useState` | Giữ một giá trị thay đổi theo thao tác | tab đang chọn ở trang Bằng chứng; gợi ý "Bấm Đăng ký" đã ẩn chưa |
| `useEffect` | Chạy việc phụ sau khi vẽ: mở kết nối, đọc `localStorage` | mở `EventSource` |
| `useReducer` | Gom nhiều kiểu cập nhật state về một hàm | `useEventStream` xử lý `snapshot`/`records`/`queues`/`reset` |
| `useMemo` | Tính lại chỉ khi đầu vào đổi | `queueMap` – tra số liệu hàng đợi theo tên |
| Props | Dữ liệu cha truyền cho con | `<EventFeed records={records} />` |

### 4.2. Thứ tự đọc

| # | File | Làm gì | Mức |
|---|---|---|---|
| 1 | `lib/types.ts` | Kiểu dữ liệu: `EvRecord` (một dòng nhật ký), `QueueInfo`, `BindingInfo` | đọc hết |
| 2 | `lib/useEventStream.ts` | Mở SSE, nhận 4 loại sự kiện, gom bản ghi mới **80 ms một lần** rồi mới cập nhật giao diện (đỡ giật khi 12 sự kiện tới dồn dập), tự mở lại kết nối sau 3 giây nếu server đóng | đọc kỹ |
| 3 | `app/*/page.tsx` → `components/Home.tsx`, `ScenarioView.tsx`, `EvidenceView.tsx` | Mỗi trang một file `page.tsx` rất ngắn, gọi một "View": trang ② và ③ cùng gọi `ScenarioView` với `scenario="work"` / `"pubsub"`. Mỗi View mở SSE (`useEventStream`) và ghép các khối của trang đó | đọc kỹ `ScenarioView.tsx` |
| 3b | `components/SiteHeader.tsx`, `StatusBanner.tsx`; `lib/scenarios.ts`, `lib/useScenario.ts` | Thanh đầu trang và 4 trang; khung ⚠; chữ của từng trang và "Thử tình huống lỗi"; cách chuyển tin đang chọn ở trang Bằng chứng | hiểu ý |
| 4 | `components/RegistrationPortal.tsx` | Khung Academic: hàm `send` gọi `fetch(API + "/api/send", {method: "POST", body: ...})` | đọc kỹ |
| 5 | `components/FlowDiagram.tsx` | Sơ đồ SVG; `pathFor` quyết định hình chạy đường nào, `PacketShape` vẽ hình ●○■✕; `QueueBox` vẽ ô chờ / đang xử lý | đọc phần `pathFor`, `PacketShape` |
| 5b | `components/Narration.tsx` | Khung “Vừa xảy ra”: tìm lần gửi gần nhất, gom nhật ký của lần đó, tạo từng câu | đọc kỹ (hay bị hỏi) |
| 6 | `lib/derive.ts`, `lib/topic.ts`, `lib/checks.ts` | Tính toán từ nhật ký: `latestRun` (lần gửi gần nhất), `expects` (subscriber có **phải** nhận sự kiện không – dùng quy tắc `*`/`#` trong `topic.ts`); `checks.ts` tạo các dòng tab Kiểm tra yêu cầu | hiểu ý |
| 7 | `components/apps.tsx`, `EnrollmentAudit.tsx` | Finance, Notification, Analytics, Enrollment Audit | lướt |
| 8 | `components/CheckList.tsx`, `WorkBoard.tsx`, `PubSubBoard.tsx`, `Topology.tsx`, `DeadLetterBox.tsx`, `EventFeed.tsx` | Bốn tab trang Bằng chứng | lướt; `EventFeed` đọc kỹ vì sẽ sửa |
| 9 | `components/Panel.tsx`, `app/globals.css` | Khung chung; toàn bộ giao diện: bảng màu đen trắng ở đầu file, phần “hình thay màu” và các khối mới ở cuối file | lướt |
| 10 | `app/api/*/route.ts` | Chỉ dùng khi web chạy cùng máy Dashboard: chuyển tiếp `/api/*` | lướt |

### 4.3. Một dòng nhật ký đi qua code thế nào

```
Dashboard gửi SSE "record" ──► useEventStream: pending.push(r); sau 80 ms dispatch({type:"records"})
   ──► records (mảng tất cả dòng) đổi ──► vẽ lại:
   (trang ② ③ – ScenarioView)
         ├─ FlowDiagram: pathFor(r) → thêm một hình chạy theo đường đó
         ├─ Narration: liệt kê các bước của lần gửi gần nhất
         └─ FinanceApp / NotificationApp… lọc dòng của chính ứng dụng đó
   (trang ④ – EvidenceView)
         └─ CheckList (lib/checks.ts) / WorkBoard / PubSubBoard / EventFeed
```

---

## 5. Chạy giao diện trên máy, dùng backend VPS

Không cần Docker hay Go. Cần Node.js ≥ 20.9.

```bash
git clone https://github.com/DANG-PH/thht-27-fe
cd thht-27-fe
npm install
NEXT_PUBLIC_API_URL=https://thht27.dangpham.id.vn npm run dev    # mở http://localhost:3000
```

Nếu chạy cả backend trên máy (`scripts/start-all.sh` trong repo `thht-27`) thì bỏ biến `NEXT_PUBLIC_API_URL`: giao diện tự nối Dashboard ở `127.0.0.1:8080`.

Windows PowerShell: `$env:NEXT_PUBLIC_API_URL="https://thht27.dangpham.id.vn"; npm run dev`.

Kiểm tra trước khi commit: `npm run typecheck` và `npm run build` không lỗi.

---

## 6. Repo FE riêng và deploy lên Vercel

Nhóm có **hai repo**: backend `thht-27` (Đăng) và giao diện **<https://github.com/DANG-PH/thht-27-fe>** (Đức). Mã giao diện **chỉ** nằm ở `thht-27-fe`. Backend chạy trên VPS của Đăng; giao diện chạy ở hai nơi:

- **Vercel** (tài khoản Đức): tự deploy mỗi lần Đức push lên `main`.
- **VPS** (`thht27.dangpham.id.vn`): khi Đăng chạy `make deploy`, lệnh này tự tải nhánh `main` của `thht-27-fe` về build cùng backend.

Vercel chỉ cho **chủ repo** import repo thuộc tài khoản cá nhân, nên repo phải thuộc tài khoản GitHub của Đức. **Nên nhận chuyển quyền**, không fork: chuyển quyền thì vẫn chỉ có một repo giao diện, link cũ GitHub tự chuyển hướng nên lệnh build của Đăng vẫn chạy. Nếu buộc phải fork, báo Đăng đổi `FE_REPO` trong `Makefile` sang repo của Đức, nếu không bản trên VPS sẽ không có thay đổi của Đức.

1. Nhận repo `thht-27-fe` về tài khoản của Đức (chấp nhận lời mời chuyển quyền trong email / thông báo GitHub).
2. <https://vercel.com> → đăng nhập bằng GitHub → **Add New… → Project** → chọn `thht-27-fe`. Framework: Next.js (tự nhận). Root Directory: `./`.
3. **Environment Variables:** `NEXT_PUBLIC_API_URL` = `https://thht27.dangpham.id.vn` (không có `/` ở cuối).
4. **Deploy.** Mở link `*.vercel.app`: chấm "trực tiếp" tô đen (đặc) là đã nhận dữ liệu. Bấm Đăng ký thử, thấy hình chạy và khung “Vừa xảy ra” cập nhật.
5. Từ đó mỗi lần push lên `main`, Vercel tự deploy lại; GitHub Actions của repo chạy typecheck + build.
6. Sửa giao diện xong và push lên `main`: Vercel tự cập nhật; báo Đăng chạy `make deploy` để bản trên VPS (dùng khi bảo vệ) cũng cập nhật.

| Hiện tượng | Nguyên nhân thường gặp |
|---|---|
| "mất kết nối, đang thử lại" mãi | Sai `NEXT_PUBLIC_API_URL`. Biến `NEXT_PUBLIC_*` được gắn vào code **lúc build** → sửa xong phải **Redeploy** |
| Danh sách học phần không hiện | Academic trên VPS không chạy → báo Đăng (`pm2 ls`) |
| Bấm gửi báo "gửi quá nhiều lần" | Giới hạn 30 lần/phút cho trang công khai – chờ một chút |
| Build lỗi trên Vercel nhưng máy chạy được | Chạy `npm run build` ở máy để thấy lỗi giống Vercel |

---

## 7. Phần của Đức trong buổi trình diễn

Theo [kich-ban-demo.md](../kich-ban-demo.md). Đức cầm chuột; Đăng và Hùng giải thích.

**10 phút trước:** mở trang, bấm **trình chiếu**, rồi F11 (toàn màn hình).

| Bước | Đức làm | Chỉ vào đâu |
|---|---|---|
| 0 | Trang **① Giới thiệu**: chỉ hai cặp hình | Vì sao cần RabbitMQ; hai cách chuyển thông điệp. Bấm **Thử demo** (sang trang ②) |
| 1 | Trang **② Message Queue**, bấm **Gửi 12 lượt** | Hình ● vào `finance.work`; **9 ô đặc** (tin xếp hàng) + **3 ô viền** (đang xử lý – không quá 3 vì prefetch 1); mỗi hình chỉ tới một worker; “Vừa xảy ra”: bao nhiêu tin phải xếp hàng, mỗi worker làm bao nhiêu |
| 2 | Kéo xuống bảng hóa đơn | Cột "Worker" |
| 3 | Bấm **Gửi 12 lượt** lần nữa; Đăng tắt đột ngột W1 | Hình ■; ô W1 "dừng giữa chừng"; “Vừa xảy ra” ghi thư nào được giao lại cho ai; hóa đơn đó ghi "Giao lại" |
| 4 | Trang **④ Bằng chứng** (Message Queue) → **Kiểm tra yêu cầu** | T1, T2 ĐẠT; ô gạch ở hàng W1, ↻ ở hàng khác |
| 5 | Trang **③ Publish/Subscribe**, bấm **Gửi 6 lượt** | Mỗi sự kiện tách thành 4 hình; nhãn đăng ký (binding) trên từng hàng đợi |
| 6 | Chọn SV001, bấm **Hủy** ở TH301 | 3 hình ○, không hình nào tới Enrollment Audit; “Vừa xảy ra”: “Enrollment Audit – không nhận, vì chỉ đăng ký student.enrolled” |
| 7 | Trang **④ Bằng chứng** (Publish/Subscribe) → **Cấu hình RabbitMQ** | `audit.events` chỉ có `student.enrolled`; tab Kiểm tra yêu cầu: T10 ĐẠT |
| 8 | Về trang ③; Đăng tắt Notification; Đức bấm **Gửi 6 lượt** | Ô Notification "đang tắt", `notification.events` có 6 ô đặc, kết nối 0; “Vừa xảy ra”: “đang tắt, 6 bản sao đang chờ trong notification.events” |
| 9 | Bấm **Gửi tin lỗi** | 4 dấu ✕ xuống `academic.dead-letter` (mỗi hệ thống từ chối bản của mình); trang ④ → **Hộp lỗi**: nội dung tin, queue đã từ chối, lý do |
| 10 | Đăng dừng RabbitMQ; Đức bấm **Đăng ký** 2–3 lần | Khung ⚠ ở đầu trang; ô Academic "outbox: N chờ gửi bù"; Đăng bật lại → về 0 |

Nếu trang báo "mất kết nối": tải lại trang (F5). Không thấy hình chạy: tab bị ẩn quá lâu – tải lại.

---

## 8. Việc Đức tự tay làm

Để khi thầy hỏi "em làm gì trong dự án", Đức có phần của riêng mình, commit bằng tài khoản của mình.

### Việc 1 – Deploy Vercel (mục 6)

**Xong khi:** link `*.vercel.app` chạy, chấm "trực tiếp" tô đen, bấm Đăng ký thấy hình chạy. Gửi link cho nhóm.

### Việc 2 – Lọc nhật ký theo event ID hoặc tiến trình (khoảng 1–2 giờ)

**Mục tiêu:** trang **④ Bằng chứng → tab Nhật ký** có thêm ô nhập; gõ `ev-dfdf` thì chỉ còn dòng của lần gửi đó, gõ `W2` thì chỉ còn dòng của worker W2.

**Hiện tại** (`components/EventFeed.tsx`):

```tsx
export function EventFeed({ records, scenario }: { records: EvRecord[]; scenario: Scenario }) {
  const recent = records
    .filter((r) => r.scenario === scenario)   // chỉ dòng của cách chuyển tin đang chọn
    .slice(-80)                               // 80 dòng cuối
    .reverse();                               // mới nhất lên đầu
  ...
```

**Các bước:**

1. Thêm `"use client";` ở dòng đầu file và `import { useState } from "react";`.
2. Trong component: `const [q, setQ] = useState("");`.
3. Lọc **trước** khi cắt 80 dòng – nếu cắt trước, gõ ID của một lần gửi cũ sẽ không ra gì vì dòng đó không nằm trong 80 dòng cuối:
   - chuẩn hóa: `const k = q.trim().toLowerCase();`
   - trong `.filter(...)` sẵn có: giữ dòng `r` nếu đúng cách chuyển tin **và** (`k` rỗng, hoặc một trong `r.event_id`, `r.service`, `r.instance` (chuyển chữ thường) chứa `k`). Lưu ý `event_id` có thể không có (dòng `subscribed`) – dùng `(r.event_id ?? "")`.
   - rồi mới `.slice(-80).reverse()`.
4. Thêm ô nhập ở đầu `<div className="ev">`, dùng lại kiểu của ô chọn sinh viên (class `select`):

   ```tsx
   <label className="feed-filter">
     <span>Lọc theo event ID hoặc tiến trình</span>
     <input className="select" value={q} onChange={(e) => setQ(e.target.value)} placeholder="vd ev-dfdf, W2, game" />
   </label>
   ```

5. Thêm vào cuối `app/globals.css`: `.feed-filter { display: grid; gap: 4px; max-width: 360px; font-size: 14px; }`.
6. Khi lọc mà không còn dòng nào, hiện "Không có dòng nào khớp …" thay vì "Chưa có bản ghi nào".

**Kiểm tra (đều phải đúng):**

- Gõ `ev-` + 4 ký tự của một lần gửi → chỉ còn các dòng của lần gửi đó.
- Gõ `W2` hoặc `w2` → chỉ dòng của worker W2.
- Chọn Publish/Subscribe, gõ `game` → chỉ dòng của Enrollment Audit.
- Xóa ô → như cũ.
- `npm run typecheck` và `npm run build` không lỗi; xem cả bản điện thoại (thu hẹp cửa sổ trình duyệt).

**Nộp:** commit vào `thht-27-fe` (ví dụ `feat: lọc nhật ký theo event ID / tiến trình`), push → GitHub Actions xanh → Vercel tự deploy → báo Đăng chạy `make deploy` để bản trên VPS cũng có.

**Khi vấn đáp, kể được:** dữ liệu bảng đến từ đâu (SSE → `useEventStream` → mảng `records` → props của `EventFeed`); vì sao lọc trước khi cắt 80 dòng; vì sao không cần gọi thêm API (dữ liệu đã có sẵn trong trình duyệt).

---

## 9. Tự kiểm tra

1. Trang web có kết nối RabbitMQ không? Lấy dữ liệu từ đâu?
2. Chấm chạy trên sơ đồ có phải giả lập không?
3. Vì sao dùng SSE mà không dùng WebSocket?
4. Vì sao bấm "Hủy" thì không có hình nào tới Enrollment Audit?
5. "Chờ" (Ready) và "đang xử lý" (Unacked) khác nhau thế nào? Vì sao chậm hơn hình chạy khoảng 1 giây?
6. Bản Vercel gọi backend ở đâu? Vì sao phải bật CORS?
7. Vì sao sửa `NEXT_PUBLIC_API_URL` trên Vercel xong phải Redeploy?
8. Kịch bản (i) và (ii) khác nhau thế nào – nói bằng hình ảnh hộp thư?
9. Bấm "Gửi 12 lượt" xong, nhìn đâu để biết mỗi sự kiện chỉ được xử lý một lần?
10. Kể lại câu chuyện mục 1 trong 1 phút.
11. Khung “Vừa xảy ra” lấy nội dung ở đâu? Có câu nào viết sẵn kết quả không? Vì sao trang chỉ dùng đen trắng?
12. Bấm Đăng ký từng học phần thì hàng đợi không có ô đặc nào, sao "Gửi 12 lượt" lại có 9?
13. Tin nào vào hộp lỗi? Xem nội dung tin trong hộp lỗi ở đâu?
14. Tab Cấu hình RabbitMQ ở Publish/Subscribe ghi Finance có 1 bên đọc, mà trang Message Queue có 3 worker – sai à?

---

## 10. Đáp án gợi ý

1. Không. Trình duyệt chỉ nói chuyện với **Dashboard API** (Go): nhận dữ liệu qua SSE, gửi lệnh qua `POST /api/send`. Dashboard đọc file nhật ký của các ứng dụng, hỏi RabbitMQ (trang quản trị) và Academic (outbox). AMQP không dành cho trình duyệt và không được để lộ tài khoản broker.
2. Không. Mỗi hình ứng với một dòng nhật ký thật (`published`, `received`, `rejected`…) mà ứng dụng ghi khi nó thực sự gửi/nhận. Số trong hàng đợi lấy từ RabbitMQ.
3. Dữ liệu chỉ cần đi một chiều server → trình duyệt; lệnh gửi đã có POST. SSE là HTTP thường, qua nginx dễ, trình duyệt tự kết nối lại.
4. Thư hủy mang nhãn `student.dropped`. Exchange chỉ chép thư vào hộp có binding khớp nhãn: `student.*` và `#` khớp, `student.enrolled` thì không. Hộp của Enrollment Audit không nhận được thư → Enrollment Audit không ghi `received` → không có hình.
5. Ready = thư đang chờ trong hộp, chưa giao cho ai (ô đặc). Unacked = đã giao cho một worker, worker chưa báo xong (ô viền). Hình chạy theo nhật ký (đẩy tức thì); số trong hàng đợi lấy từ trang quản trị RabbitMQ – RabbitMQ lấy mẫu mỗi 1 giây (`rabbitmq/demo.conf`) và Dashboard hỏi mỗi giây, nên chậm 1–2 giây.
6. Gọi `https://thht27.dangpham.id.vn/api/*` (Dashboard trên VPS). Trang Vercel ở domain khác, trình duyệt chặn đọc dữ liệu khác domain nếu server không trả header CORS cho phép.
7. Biến `NEXT_PUBLIC_*` được Next.js thay thẳng vào code JavaScript **lúc build**. Đổi biến mà không build lại thì code cũ vẫn chứa giá trị cũ.
8. (i): một hộp thư chung, ba người cùng lấy thư, mỗi thư một người – để chia việc. (ii): phòng phân loại chép thư vào hộp riêng của từng người đã đăng ký nhãn đó – mỗi người một bản sao.
9. Nhanh: dòng "Kết quả: 12/12 sự kiện đã xử lý…" của khung "Vừa xảy ra". Chắc chắn hơn: trang **④ Bằng chứng → Kiểm tra yêu cầu**, dòng T1 "Mỗi tin chỉ một worker xử lý" ĐẠT 12/12; ngay dưới là chi tiết từng tin theo worker. Cột "Worker" ở bảng hóa đơn cho biết worker nào lập.
10. Xem mục 1.1 và 1.3: Academic phát sự kiện qua RabbitMQ thay vì gọi từng hệ thống; (i) chia việc cho nhiều worker; (ii) phát bản sao theo đăng ký; thêm Enrollment Audit không sửa Academic; sự cố thì thư được giao lại, giữ hộ, hoặc vào dead-letter.
11. Từ nhật ký thật, giống sơ đồ: `Narration.tsx` tìm lần gửi gần nhất, gom các dòng nhật ký của lần đó rồi tạo câu – ví dụ đếm mỗi worker `processed` bao nhiêu, dòng `received` nào có `redelivered`, và dùng `expects()` (cùng quy tắc với `cmd/verify`) để biết hệ thống nào lẽ ra phải nhận. Không có câu viết sẵn: tắt Notification thì câu tự đổi thành “đang tắt, N bản sao đang chờ…”. Đen trắng để dễ đọc với mọi người (kể cả khi in, khi máy chiếu kém, người khó phân biệt màu); nghĩa của trạng thái nằm ở hình (● ○ ■ ✕) và chữ, không phụ thuộc màu.
12. Mỗi worker cần 2 giây một tin (VPS chạy `-delay 2s`), 3 worker xử lý khoảng 1,5 tin/giây. Bấm từng tin một thì luôn có worker rảnh nên RabbitMQ giao ngay, tin không phải chờ. Gửi 12 tin một lúc thì 3 tin đi ngay vào 3 worker (ô viền), 9 tin còn lại phải chờ (ô đặc), rồi worker nào xong trước lấy tin kế tiếp. Hàng đợi chỉ dài ra khi tin tới nhanh hơn bên nhận xử lý kịp – chính là lúc hàng đợi có ích.
13. Tin sai hợp đồng (nút **Gửi tin lỗi**: thiếu `student_id`, `course_id`, `credits = -1`): bên nhận `nack(requeue=false)`, RabbitMQ chuyển qua exchange `academic.dlx` vào `academic.dead-letter`; ở Publish/Subscribe là 4 bản vì mỗi hệ thống từ chối bản sao của mình. Ngoài ra tin xử lý lỗi hai lần liên tiếp (lần đầu trả lại queue, lần giao lại vẫn lỗi). Xem nội dung: trang **④ Bằng chứng → tab Hộp lỗi** (Dashboard đọc qua Management API rồi trả lại, tin vẫn còn); hoặc trang quản trị RabbitMQ → `academic.dead-letter` → Get messages, chọn "Nack message requeue true". Header `x-death` cho biết queue nào từ chối, lý do, mấy lần.
14. Không sai, đó là hai queue khác nhau. Message Queue: một queue chung `finance.work`, 3 worker cùng đọc để chia việc. Publish/Subscribe: Finance chỉ là một trong 4 hệ thống nhận bản sao, đọc queue riêng `finance.events` bằng một chương trình (`finance-sub`). Muốn Finance ở Pub/Sub chia việc thì chạy thêm `finance-sub` cùng đọc `finance.events` – kết hợp cả hai cách.

## Cập nhật: bằng chứng theo từng lần thử

- Giữ `run_id` khi đổi trang; không lấy lần mới nhất do người xem khác gửi làm kết quả của mình. Có tạm dừng hiển thị, xem event ID, lọc log và tải JSON.
- API `/api/runs` lấy đủ danh sách sự kiện từ CSDL Academic; kịch bản work đọc số hóa đơn thật trong Finance ở chế độ chỉ đọc. Manifest bao gồm cả sự kiện còn trong outbox. Không đọc được nguồn cần thiết thì chưa kết luận ĐẠT.
- Pub/Sub phải có đủ Finance, Notification, Analytics; các lỗi thiếu subscriber, tập rỗng, xử lý thành công lặp và nhận sai binding đều không được báo ĐẠT.
- Enrollment Audit thay Game: chỉ ghi nhật ký lượt đăng ký mới. Không có bản đồ, không quản lý trạng thái sinh viên đang học. Bật lại một queue đã tồn tại là nhận bù; thêm subscription mới phải dùng queue chưa tồn tại.
- T1–T13 và các ví dụ log từ 30/11 là minh chứng lịch sử, chưa thay thế việc chạy lại bộ E2E cho bản mới. Những chỗ dùng tên Game hoặc mã lần gửi cũ thuộc phiên bản đó.
