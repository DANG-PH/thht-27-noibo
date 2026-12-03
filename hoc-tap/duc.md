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
- [ ] Giải thích vì sao bấm "Hủy" thì không có hình nào chạy tới Game.
- [ ] Giải thích khung “Vừa xảy ra” lấy nội dung ở đâu (mục 3.5).
- [ ] Có link Vercel của chính mình chạy được.
- [ ] Đã commit tính năng lọc nhật ký bằng tài khoản GitHub của mình.
- [ ] Trả lời 11 câu ở mục 9 (đáp án ở mục 10).

---

## 1. Hệ thống làm gì

### 1.1. Câu chuyện

Sinh viên đăng ký học phần ở hệ thống **Academic** (phòng đào tạo). Bốn hệ thống khác cần biết chuyện này:

- **Finance** lập hóa đơn học phí;
- **Notification** gửi thư báo cho sinh viên;
- **Analytics** làm thống kê;
- **Game** cho nhân vật của sinh viên đi tới tòa nhà của học phần trên bản đồ trường.

Cách ngây thơ: Academic gọi API của từng hệ thống. Khi đó Academic phải biết địa chỉ cả bốn; một hệ thống sập thì đăng ký bị lỗi; thêm hệ thống thứ năm phải sửa Academic.

Cách của nhóm: Academic chỉ gửi một **sự kiện** ("SV001 đã đăng ký TH301") lên **RabbitMQ** – giống bưu điện trung gian. Ai cần thì tự đăng ký nhận. Academic không biết, cũng không cần biết, có bao nhiêu bên nhận.

### 1.2. Từ ngữ

| Thuật ngữ | Nói dễ hiểu | Ví dụ trong demo |
|---|---|---|
| Sự kiện / thông điệp | Một lá thư kể "điều đã xảy ra", có mã riêng | `student.enrolled`, mã `ev-dfdf-006` |
| Producer | Người gửi thư | Academic |
| Consumer / Subscriber | Người nhận thư | Finance Worker; Finance, Notification, Analytics, Game |
| Queue (hàng đợi) | Hộp thư: giữ thư tới khi có người lấy | `finance.work`, `game.events` |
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
                                                         └─► hộp riêng Game           student.enrolled
```

**Kịch bản (i) – Message Queue (chia việc).** Bấm "Gửi 12 lượt": 12 thư vào **một** hộp `finance.work`; ba worker cùng lấy thư từ hộp đó, mỗi thư chỉ một worker lấy được. Kết quả: mỗi worker lập khoảng 4 hóa đơn. Dùng khi có nhiều việc giống nhau cần làm nhanh.

**Kịch bản (ii) – Publish/Subscribe (phát bản sao).** Bấm "Đăng ký" một lần: thư tới phòng phân loại `academic.events`, được **chép** vào cả 4 hộp riêng → 4 bản sao, mỗi ứng dụng làm việc của mình. Bấm "Hủy": thư nhãn `student.dropped` chỉ được chép vào 3 hộp có mẫu khớp (`student.*`, `#`), **không** vào hộp của Game vì Game chỉ đăng ký `student.enrolled`.

### 1.4. Khi có sự cố – và trên màn hình thấy gì

| Sự cố | Hệ thống làm gì | Trên màn hình |
|---|---|---|
| Một worker chết khi đang xử lý | Thư nó đang giữ chưa ack → RabbitMQ giao cho worker khác | Hình vuông **■** chạy tới worker khác; chỉ số "được giao lại" tăng; ô worker hiện "dừng giữa chừng"; khung "Vừa xảy ra" ghi thư nào được giao lại cho ai |
| Notification tắt | Hộp `notification.events` giữ thư hộ | Ô Notification "đang tắt" (viền nét đứt), số "chờ" trong hộp tăng, "bên nhận đang bật" 3/4; "Vừa xảy ra": "đang tắt, N bản sao đang chờ trong notification.events" |
| Thư sai định dạng | Bên nhận từ chối, thư vào dead-letter | Dấu **✕** chạy xuống ô `academic.dead-letter` (hộp lỗi) |
| RabbitMQ ngừng hẳn | Academic vẫn nhận đăng ký, ghi vào outbox, gửi bù khi broker sống lại | Khung viền đen có dấu ⚠ ở đầu trang; ô Academic "outbox: N chờ gửi bù"; chỉ số "chờ gửi bù (outbox)" tăng rồi về 0 |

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
```

Ba điều phải nói được:

1. **Trình duyệt không kết nối RabbitMQ.** RabbitMQ dùng giao thức AMQP, không dành cho trình duyệt, và không được để lộ tài khoản broker. Tắt trang web thì hệ thống vẫn chạy bình thường.
2. **Mọi thứ trên trang đều dựng lại từ dữ liệu thật.** Mỗi hình chạy là một dòng nhật ký thật; số "chờ" / "đang xử lý" lấy từ RabbitMQ; khung "Vừa xảy ra" cũng chỉ diễn giải nhật ký. Không có dòng code nào "giả vờ" sự kiện hủy không tới Game – Game đơn giản là không ghi dòng nhật ký nào cho sự kiện hủy.
3. **Web và công cụ kiểm tra `cmd/verify` đọc cùng nguồn** (nhật ký) và dùng cùng quy tắc, nên chữ ĐẠT trên web và trong file minh chứng nghĩa như nhau.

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
| `subscribed` | Bên nhận | Vừa bật, kèm binding | Ô ứng dụng sáng lại, bảng Topology |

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

Trang web chia thành **4 trang** để người mới không bị ngợp, và **cố định đen trắng** (không đổi theo chế độ tối của máy). Không có màu nào mang nghĩa: trạng thái được thể hiện bằng **hình** và **chữ**, nên đọc được cả khi in đen trắng hay máy chiếu kém. Mọi nhãn dùng lời thường; rê chuột vào ô hàng đợi hay chỉ số sẽ thấy tên kỹ thuật (Ready, Unacked, Consumer…).

### 3.1. Thanh đầu trang (có ở mọi trang)

| Thành phần | Nghĩa |
|---|---|
| **① Giới thiệu · ② Thử demo · ③ Ứng dụng nhận · ④ Bằng chứng** | 4 trang. Trang đang xem có số tô đen và gạch chân |
| Chấm "trực tiếp" (đặc) / "đang kết nối" / "mất kết nối, đang thử lại" (rỗng) | Trạng thái kết nối SSE (không hiện ở trang Giới thiệu vì trang đó không cần dữ liệu) |
| Nút **trình chiếu** | Phóng to cả trang 125% cho máy chiếu; trình duyệt nhớ lựa chọn |
| **mã nguồn**, **báo cáo** | Link GitHub |
| Hai tab **(i) Message Queue** / **(ii) Publish/Subscribe** (trang ②③④) | Chọn kịch bản. Dòng nhỏ dưới tab: "một hộp thư chung, 3 worker chia nhau xử lý" / "mỗi hệ thống đã đăng ký nhận một bản sao". Kịch bản đang chọn được nhớ khi chuyển trang (địa chỉ có `#i` / `#ii`) |
| Khung viền đen có dấu ⚠ (chỉ khi lỗi) | Không đọc được Dashboard, hoặc RabbitMQ không trả lời |

### 3.2. Trang ① Giới thiệu (`/`)

Dành cho người chưa biết gì: tiêu đề "Đăng ký học phần qua RabbitMQ", một đoạn nói trang mô phỏng gì, nút **Thử demo**, rồi hai cặp hình:

- **Vì sao cần RabbitMQ:** hình "gọi thẳng từng hệ thống" (một hệ thống tắt là lỗi) đặt cạnh hình "gửi qua RabbitMQ" (hệ thống tắt thì nhận khi bật lại).
- **Hai cách chuyển thông điệp:** (i) hàng đợi chung, 3 worker chia nhau; (ii) RabbitMQ sao thông điệp cho các hệ thống đã đăng ký, Game chỉ nhận thư "đăng ký". Mỗi hình có link "Thử kịch bản…" dẫn thẳng vào trang Thử demo đúng kịch bản.

Cuối trang là danh sách 3 trang còn lại. Code: `components/Home.tsx`, hình vẽ ở `components/Figures.tsx` (SVG tĩnh).

### 3.3. Trang ② Thử demo (`/demo`): khung Academic (bên trái)

Trang Thử demo chỉ có: tab kịch bản, khung Academic, sơ đồ, khung "Vừa xảy ra" và nút "Tiếp theo" sang trang Ứng dụng nhận. Đầu khung Academic có dòng hướng dẫn "Chọn sinh viên, rồi bấm Đăng ký (hoặc Hủy) ở một học phần". Dưới các nút gửi nhiều có một dòng gợi ý "bấm xong thì xem gì".

| Nút | Gửi gì (`POST /api/send`) | Kịch bản |
|---|---|---|
| Chọn sinh viên + **Đăng ký** (viền đậm) ở một học phần | `{"mode":"…","student_id":"SV001","course_id":"TH301"}` → 1 sự kiện `student.enrolled` | cả hai |
| **Hủy** (viền nhạt) | thêm `"type":"dropped"` → 1 sự kiện `student.dropped` | chỉ (ii) |
| **Gửi 12 lượt** (nền đen) / **Gửi 6 lượt** | `{"mode":"…","n":12}` → 12 / 6 sự kiện đăng ký liên tiếp | cả hai |
| **Gửi thông điệp lỗi** (viền nét đứt) | `{"mode":"…","bad_only":true}` → 1 thư sai định dạng | cả hai |

Gửi xong, khung hiện "Academic đã nhận sự kiện … (HTTP 202). Xem khung “Vừa xảy ra” bên dưới". `202 Accepted` nghĩa là Academic đã **lưu** đăng ký; việc gửi lên RabbitMQ diễn ra ngay sau, không bắt trình duyệt chờ. Trang công khai giới hạn 30 lần gửi mỗi phút và tối đa 50 sự kiện mỗi lần.

### 3.4. Trang ② Thử demo: sơ đồ luồng (bên phải)

| Thành phần | Nghĩa |
|---|---|
| Ba nhãn cột **1 · Bên gửi**, **2 · RabbitMQ (trung gian)**, **3 · Bên nhận**; khung **nét đứt** bao cột giữa | Phần trong khung nét đứt nằm **bên trong RabbitMQ** (hàng đợi, exchange, hộp lỗi); hai bên là các ứng dụng |
| Ô **Academic** ("bên gửi") | Số sự kiện đã gửi; khi RabbitMQ ngừng: "outbox: N chờ gửi bù" và viền đậm |
| Ô **finance.work** "hàng đợi" (i) / lục giác **academic.events** "bộ phân phối" (ii) | Hàng đợi chung / phòng phân loại (exchange) |
| Ô hàng đợi có hàng ô nhỏ | Ô **đen đặc** = thư đang chờ (Ready); ô **xám viền đen** = thư đang xử lý, chưa báo xong (Unacked). Dòng dưới: "chờ · đang xử lý · kết nối" đọc từ RabbitMQ mỗi giây |
| Nhãn nhỏ trên hàng đợi (ii) | Đăng ký (binding) đọc từ RabbitMQ: `student.*`, `#`, `student.enrolled` |
| Ô **Worker W1–W3** / **Finance, Notification, Analytics, Game** ("bên nhận") | Số đã xử lý. "đang làm" (viền đậm) = đang giữ thư; "dừng giữa chừng" (viền nét đứt) = thư nó giữ đã được worker khác xử lý, tức nó chết trước khi ack; "đang tắt" (viền nét đứt) = không có kết nối |
| Ô **academic.dead-letter** | Hộp lỗi: số thư hỏng đang chờ kiểm tra |
| **Hình chạy** | Một dòng nhật ký thật: **●** đăng ký, **○** hủy, **■** được giao lại, **✕** bị từ chối. Chú giải ngay dưới sơ đồ |

**Hình chạy theo đường nào** (hàm `pathFor` trong `FlowDiagram.tsx`, hình vẽ ở `PacketShape`):

| Dòng nhật ký | Đường | Hình |
|---|---|---|
| Academic `published` | Academic → queue (i) / exchange (ii) | ● hoặc ○; ✕ nếu là thư lỗi |
| `received` của một worker / subscriber | queue/exchange → ứng dụng đó (ii: đi qua queue riêng) | như trên; **■** nếu `redelivered` |
| `rejected` / `dead-lettered` | queue → hộp lỗi | ✕ |

Vì vậy khi bấm **Hủy** ở (ii): 1 hình ○ từ Academic tới exchange; chỉ Finance, Notification, Analytics ghi `received` → chỉ 3 hình ○ chạy ra. Game không ghi gì → không có hình nào tới Game.

### 3.5. Trang ② Thử demo: khung "Vừa xảy ra" – các bước của lần gửi gần nhất

Ngay dưới sơ đồ. Kể lại **lần gửi gần nhất** của kịch bản đang chọn thành các bước, mỗi bước một câu:

1. Academic lưu sự kiện vào CSDL của nó (bảng outbox) và trả lời ngay.
2. Academic gửi lên RabbitMQ, RabbitMQ xác nhận đã nhận – hoặc, nếu RabbitMQ ngừng: "RabbitMQ không trả lời: N thông điệp còn trong outbox của Academic, sẽ được gửi khi RabbitMQ chạy lại".
3. (i) "RabbitMQ chia thông điệp cho các worker, mỗi thông điệp một worker: W1 xử lý 4, W2 xử lý 4, W3 xử lý 4"; nếu có: "Thông điệp #006 được giao lại: W1 dừng khi chưa ack, RabbitMQ chuyển cho W3", "nhận lại nhưng thấy hóa đơn đã lập → không lập trùng".
   (ii) Danh sách từng hệ thống: "đã xử lý bản sao (binding …)" / "không nhận, vì chỉ đăng ký student.enrolled" / "đang tắt, N bản sao đang chờ trong …" / "bật sau lần gửi này nên không có bản sao".
4. Thông điệp lỗi (nếu có): bị ai từ chối, vào hộp lỗi.
5. Dòng **Kết quả** in đậm khi mọi bước xong, ghi số cụ thể, ví dụ "Kết quả: 12/12 sự kiện đã xử lý, không sự kiện nào bị xử lý hai lần".

Dấu đầu mỗi bước: **✓** tròn đen = xong; **…** viền nét đứt = đang diễn ra; **!** ô vuông = cần chú ý; **–** xám = không áp dụng.

Code: `components/Narration.tsx`. Mọi câu đều **suy ra từ nhật ký** (tìm lần gửi gần nhất, gom các dòng của lần gửi đó, dùng `subscribers()` / `expects()` trong `lib/derive.ts` – cùng quy tắc với `cmd/verify` – để biết hệ thống nào lẽ ra phải nhận). Không có câu nào viết sẵn kết quả: tắt Notification thì câu tự đổi thành "đang tắt".

### 3.6. Trang ③ Ứng dụng nhận (`/ung-dung`): dải 7 chỉ số

Rê chuột vào từng chỉ số để xem giải thích. Chỉ số **cần chú ý** (có giao lại, bên nhận tắt, có thư chờ gửi bù) được tô nền xám và gạch dưới.

| Chỉ số | Nghĩa | Lấy từ |
|---|---|---|
| đã gửi | Số `published` của Academic | nhật ký (tức thời) |
| đã xử lý xong / bản sao đã xử lý | Số `processed` | nhật ký |
| chờ trong hàng đợi (Ready) | Tổng thư chờ trong các queue của kịch bản | RabbitMQ (chậm ~1 giây) |
| đang xử lý dở (Unacked) | Tổng thư đã giao mà chưa báo xong | RabbitMQ |
| được giao lại | Số `received` có `redelivered` | nhật ký |
| trùng bị chặn (i) / bên nhận đang bật (ii) | Số `duplicate` / số queue `*.events` có consumer | nhật ký / RabbitMQ |
| chờ gửi bù (outbox) | Thư Academic đã nhận mà chưa gửi được lên RabbitMQ | Academic |

**Vì sao "chờ" / "đang xử lý" chậm hơn hình chạy khoảng 1 giây?** Hình chạy theo nhật ký (đẩy tức thì qua SSE); số trong hàng đợi do Dashboard hỏi RabbitMQ mỗi giây một lần.

### 3.7. Trang ③ Ứng dụng nhận: Cần quan sát · Thử tình huống lỗi

Hai cột ở cuối trang Ứng dụng nhận. "Cần quan sát" là 3 điều thầy nên thấy ở kịch bản đang chọn. "Thử tình huống lỗi" là các ô bấm mở ra, mỗi ô ghi cách tái hiện một sự cố và **lệnh** chạy trên VPS / trên máy (ví dụ `pm2 sendSignal SIGKILL thht27-W1`).

### 3.8. Trang ③ Ứng dụng nhận: dữ liệu từng hệ thống

Mỗi ứng dụng dựng lại dữ liệu từ nhật ký **của chính nó** – giống thực tế, mỗi hệ thống có CSDL riêng, không đọc của nhau.

| Ứng dụng | Hiển thị |
|---|---|
| **Finance** | Số hóa đơn, tổng phải thu, trùng bị chặn / đã hủy; bảng hóa đơn: số hóa đơn, sinh viên · học phần, số tiền (450.000 đ/tín chỉ), **Lập bởi** (worker nào, kịch bản i), trạng thái **Chờ thanh toán** / **Giao lại** / **Đã hủy** |
| **Notification** (ii) | Hộp thư: mỗi thư báo đăng ký / hủy thành công; khi tắt hiện băng "Đang tắt – N thông báo chờ trong notification.events" |
| **Analytics** (ii) | Số đang đăng ký, lượt hủy, tổng học phí; thanh ngang số lượt theo từng học phần. Analytics đăng ký `#` nên nhận mọi loại sự kiện |
| **Game** (ii) | Bản đồ trường: nhân vật của sinh viên đi tới tòa nhà của học phần vừa đăng ký |

### 3.9. Trang ④ Bằng chứng (`/bang-chung`, 3 tab)

| Tab | Nội dung |
|---|---|
| **đối chiếu** (i) | Mỗi worker một làn, mỗi ô là một sự kiện của **lần gửi gần nhất**. Ô **nền xám** = xử lý xong; ô **viền đậm** = đang xử lý; ô **gạch ngang** = worker chết trước khi ack, cùng số đó hiện ở làn khác với dấu ↻ = được giao lại; ô **viền nét đứt** = trùng, bị chặn; ô **nền đen** = sai hợp đồng → hộp lỗi. Chữ **ĐẠT** khi mỗi sự kiện xong đúng một lần |
| **đối chiếu** (ii) | Lưới sự kiện × subscriber: `✓` đã xử lý; `…` đã nhận, đang xử lý; `✗` trên nền đen = lẽ ra phải nhận mà chưa có (subscriber đang tắt); `–` không đăng ký loại này (đúng thiết kế); `·` subscriber tham gia sau lần gửi; `!` nhận sự kiện mình không đăng ký (lỗi định tuyến – không bao giờ được xuất hiện) |
| **topology** | Bảng binding của `academic.events` đọc từ RabbitMQ × loại sự kiện: queue nào nhận loại nào, bao nhiêu consumer |
| **nhật ký** | 80 dòng nhật ký mới nhất, mới nhất ở trên (Đức sẽ thêm ô lọc – mục 8) |

---

## 4. Đọc code web

### 4.1. Vài khái niệm React dùng trong dự án

| Khái niệm | Dùng để | Ví dụ |
|---|---|---|
| `"use client"` | File chạy ở trình duyệt (có state, sự kiện bấm) | đầu `components/DemoView.tsx` |
| `Link`, `usePathname` | Chuyển trang không tải lại; biết đang ở trang nào để tô đậm | `components/SiteHeader.tsx` |
| `useState` | Giữ một giá trị thay đổi theo thao tác | kịch bản đang chọn, tab phụ lục |
| `useEffect` | Chạy việc phụ sau khi vẽ: mở kết nối, đọc `localStorage` | mở `EventSource` |
| `useReducer` | Gom nhiều kiểu cập nhật state về một hàm | `useEventStream` xử lý `snapshot`/`records`/`queues`/`reset` |
| `useMemo` | Tính lại chỉ khi đầu vào đổi | chỉ số `kpis(...)` |
| Props | Dữ liệu cha truyền cho con | `<EventFeed records={records} />` |

### 4.2. Thứ tự đọc

| # | File | Làm gì | Mức |
|---|---|---|---|
| 1 | `lib/types.ts` | Kiểu dữ liệu: `EvRecord` (một dòng nhật ký), `QueueInfo`, `BindingInfo` | đọc hết |
| 2 | `lib/useEventStream.ts` | Mở SSE, nhận 4 loại sự kiện, gom bản ghi mới **80 ms một lần** rồi mới cập nhật giao diện (đỡ giật khi 12 sự kiện tới dồn dập), tự mở lại kết nối sau 3 giây nếu server đóng | đọc kỹ |
| 3 | `app/*/page.tsx` → `components/Home.tsx`, `DemoView.tsx`, `AppsView.tsx`, `EvidenceView.tsx` | Mỗi trang một file `page.tsx` rất ngắn, gọi một "View". Mỗi View mở SSE (`useEventStream`) và ghép các khối của trang đó | đọc kỹ `DemoView.tsx` |
| 3b | `components/SiteHeader.tsx`, `ScenarioTabs.tsx`, `Ticker.tsx`; `lib/scenarios.ts`, `lib/useScenario.ts` | Thanh đầu trang và 4 trang; tab kịch bản; dải chỉ số; nội dung "Cần quan sát", "Thử tình huống lỗi"; nhớ kịch bản qua các trang | hiểu ý |
| 4 | `components/RegistrationPortal.tsx` | Khung Academic: hàm `send` gọi `fetch(API + "/api/send", {method: "POST", body: ...})` | đọc kỹ |
| 5 | `components/FlowDiagram.tsx` | Sơ đồ SVG; `pathFor` quyết định hình chạy đường nào, `PacketShape` vẽ hình ●○■✕; `QueueBox` vẽ ô chờ / đang xử lý | đọc phần `pathFor`, `PacketShape` |
| 5b | `components/Narration.tsx` | Khung “Vừa xảy ra”: tìm lần gửi gần nhất, gom nhật ký của lần đó, tạo từng câu | đọc kỹ (hay bị hỏi) |
| 6 | `lib/derive.ts`, `lib/topic.ts` | Tính toán từ nhật ký: `kpis` (dải chỉ số), `latestRun` (lần gửi gần nhất), `expects` (subscriber có **phải** nhận sự kiện không – dùng quy tắc `*`/`#` trong `topic.ts`) | hiểu ý |
| 7 | `components/apps.tsx`, `CampusMap.tsx` | Finance, Notification, Analytics, Game | lướt |
| 8 | `components/WorkBoard.tsx`, `PubSubBoard.tsx`, `Topology.tsx`, `EventFeed.tsx` | Ba tab phụ lục | lướt; `EventFeed` đọc kỹ vì sẽ sửa |
| 9 | `components/Panel.tsx`, `app/globals.css` | Khung chung; toàn bộ giao diện: bảng màu đen trắng ở đầu file, phần “hình thay màu” và kiểu của hướng dẫn / “Vừa xảy ra” ở cuối file | lướt |
| 10 | `app/api/*/route.ts` | Chỉ dùng khi web chạy cùng máy Dashboard: chuyển tiếp `/api/*` | lướt |

### 4.3. Một dòng nhật ký đi qua code thế nào

```
Dashboard gửi SSE "record" ──► useEventStream: pending.push(r); sau 80 ms dispatch({type:"records"})
   ──► records (mảng tất cả dòng) đổi ──► Dashboard vẽ lại:
   (trang Thử demo)
         ├─ FlowDiagram: pathFor(r) → thêm một hình chạy theo đường đó
         ├─ Narration: liệt kê các bước của lần gửi gần nhất
         ├─ kpis(records) → dải chỉ số
         ├─ FinanceApp / NotificationApp… lọc dòng của chính ứng dụng đó
         └─ WorkBoard / PubSubBoard / EventFeed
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

**10 phút trước:** mở trang, tab (i), bấm **trình chiếu**, rồi F11 (toàn màn hình).

| Bước | Đức làm | Chỉ vào đâu |
|---|---|---|
| 0 | Trang **① Giới thiệu**: chỉ hai cặp hình | Vì sao cần RabbitMQ; hai cách chuyển thông điệp. Bấm **Thử demo** |
| 1 | Trang **② Thử demo**, tab (i), bấm **Gửi 12 lượt** | Hình ● từ Academic vào `finance.work`, mỗi hình chỉ tới một worker; “đang xử lý dở” không quá 3; khung “Vừa xảy ra”: W1, W2, W3 mỗi worker làm bao nhiêu |
| 2 | Bấm trang **③ Ứng dụng nhận** → bảng Finance | Cột "Lập bởi"; dải chỉ số |
| 3 | Bấm **Gửi 12 lượt** lần nữa; Đăng tắt đột ngột W1 | Hình ■; chỉ số "được giao lại" tăng; ô W1 "dừng giữa chừng"; “Vừa xảy ra” ghi thư nào được giao lại cho ai |
| 4 | Trang **④ Bằng chứng → đối chiếu** | Ô gạch ở làn W1, ↻ ở làn khác, chữ ĐẠT |
| 5 | Tab (ii), bấm **Gửi 6 lượt** | Mỗi sự kiện tách thành 4 hình; nhãn đăng ký (binding) trên từng hàng đợi |
| 6 | Chọn SV001, bấm **Hủy** ở TH301 | 3 hình ○, không hình nào tới Game; “Vừa xảy ra”: “Game – không nhận, chỉ đăng ký student.enrolled” |
| 7 | Trang **④ Bằng chứng → topology** | `game.events` chỉ có `student.enrolled` |
| 8 | Đăng tắt Notification; Đức bấm **Gửi 6 lượt** | Ô Notification "đang tắt", số "chờ" của `notification.events` tăng, "bên nhận đang bật" 3/4; “Vừa xảy ra”: “đang tắt, 6 bản sao đang chờ trong notification.events” |
| 9 | Bấm **Gửi thông điệp lỗi** | Dấu ✕ xuống `academic.dead-letter` (hộp lỗi) |
| 10 | Đăng dừng RabbitMQ; Đức bấm **Đăng ký** 2–3 lần | Khung ⚠ ở đầu trang; "chờ gửi bù (outbox)" tăng; Đăng bật lại → về 0 |

Nếu trang báo "mất kết nối": tải lại trang (F5). Không thấy hình chạy: tab bị ẩn quá lâu – tải lại.

---

## 8. Việc Đức tự tay làm

Để khi thầy hỏi "em làm gì trong dự án", Đức có phần của riêng mình, commit bằng tài khoản của mình.

### Việc 1 – Deploy Vercel (mục 6)

**Xong khi:** link `*.vercel.app` chạy, chấm "trực tiếp" tô đen, bấm Đăng ký thấy hình chạy. Gửi link cho nhóm.

### Việc 2 – Lọc nhật ký theo event ID hoặc tiến trình (khoảng 1–2 giờ)

**Mục tiêu:** trang **④ Bằng chứng → nhật ký** có thêm ô nhập; gõ `ev-dfdf` thì chỉ còn dòng của lần gửi đó, gõ `W2` thì chỉ còn dòng của worker W2.

**Hiện tại** (`components/EventFeed.tsx`):

```tsx
export function EventFeed({ records }: { records: EvRecord[] }) {
  const recent = records.slice(-80).reverse();   // 80 dòng cuối, mới nhất lên đầu
  ...
```

**Các bước:**

1. Thêm `"use client";` ở dòng đầu file và `import { useState } from "react";`.
2. Trong component: `const [q, setQ] = useState("");`.
3. Lọc **trước** khi cắt 80 dòng – nếu cắt trước, gõ ID của một lần gửi cũ sẽ không ra gì vì dòng đó không nằm trong 80 dòng cuối:
   - chuẩn hóa: `const k = q.trim().toLowerCase();`
   - giữ dòng `r` nếu `k` rỗng, hoặc một trong `r.event_id`, `r.service`, `r.instance` (chuyển chữ thường) chứa `k`. Lưu ý `event_id` có thể không có (dòng `subscribed`) – dùng `(r.event_id ?? "")`.
   - rồi mới `.slice(-80).reverse()`.
4. Thêm ô nhập trong `<header>`, dùng lại kiểu có sẵn:

   ```tsx
   <label className="field">
     <span>Lọc theo event ID hoặc tiến trình</span>
     <input value={q} onChange={(e) => setQ(e.target.value)} placeholder="vd ev-dfdf, W2, game" />
   </label>
   ```

5. CSS hiện chỉ định kiểu cho `.field select`. Trong `app/globals.css`, sửa bộ chọn `.field select {` thành `.field select, .field input {` để ô nhập có cùng kiểu.
6. Khi lọc mà không còn dòng nào, hiện "Không có dòng nào khớp …" thay vì "Chưa có bản ghi nào".

**Kiểm tra (đều phải đúng):**

- Gõ `ev-` + 4 ký tự của một lần gửi → chỉ còn các dòng của lần gửi đó.
- Gõ `W2` hoặc `w2` → chỉ dòng của worker W2.
- Gõ `game` → chỉ dòng của Game.
- Xóa ô → như cũ.
- `npm run typecheck` và `npm run build` không lỗi; xem cả bản điện thoại (thu hẹp cửa sổ trình duyệt).

**Nộp:** commit vào `thht-27-fe` (ví dụ `feat: lọc nhật ký theo event ID / tiến trình`), push → GitHub Actions xanh → Vercel tự deploy → báo Đăng chạy `make deploy` để bản trên VPS cũng có.

**Khi vấn đáp, kể được:** dữ liệu bảng đến từ đâu (SSE → `useEventStream` → mảng `records` → props của `EventFeed`); vì sao lọc trước khi cắt 80 dòng; vì sao không cần gọi thêm API (dữ liệu đã có sẵn trong trình duyệt).

---

## 9. Tự kiểm tra

1. Trang web có kết nối RabbitMQ không? Lấy dữ liệu từ đâu?
2. Chấm chạy trên sơ đồ có phải giả lập không?
3. Vì sao dùng SSE mà không dùng WebSocket?
4. Vì sao bấm "Hủy" thì không có hình nào tới Game?
5. "Chờ" (Ready) và "đang xử lý" (Unacked) khác nhau thế nào? Vì sao chậm hơn hình chạy khoảng 1 giây?
6. Bản Vercel gọi backend ở đâu? Vì sao phải bật CORS?
7. Vì sao sửa `NEXT_PUBLIC_API_URL` trên Vercel xong phải Redeploy?
8. Kịch bản (i) và (ii) khác nhau thế nào – nói bằng hình ảnh hộp thư?
9. Bấm "Gửi 12 lượt" xong, nhìn đâu để biết mỗi sự kiện chỉ được xử lý một lần?
10. Kể lại câu chuyện mục 1 trong 1 phút.
11. Khung “Vừa xảy ra” lấy nội dung ở đâu? Có câu nào viết sẵn kết quả không? Vì sao trang chỉ dùng đen trắng?

---

## 10. Đáp án gợi ý

1. Không. Trình duyệt chỉ nói chuyện với **Dashboard API** (Go): nhận dữ liệu qua SSE, gửi lệnh qua `POST /api/send`. Dashboard đọc file nhật ký của các ứng dụng, hỏi RabbitMQ (trang quản trị) và Academic (outbox). AMQP không dành cho trình duyệt và không được để lộ tài khoản broker.
2. Không. Mỗi hình ứng với một dòng nhật ký thật (`published`, `received`, `rejected`…) mà ứng dụng ghi khi nó thực sự gửi/nhận. Số trong hàng đợi lấy từ RabbitMQ.
3. Dữ liệu chỉ cần đi một chiều server → trình duyệt; lệnh gửi đã có POST. SSE là HTTP thường, qua nginx dễ, trình duyệt tự kết nối lại.
4. Thư hủy mang nhãn `student.dropped`. Exchange chỉ chép thư vào hộp có binding khớp nhãn: `student.*` và `#` khớp, `student.enrolled` thì không. Hộp của Game không nhận được thư → Game không ghi `received` → không có hình.
5. Ready = thư đang chờ trong hộp, chưa giao cho ai. Unacked = đã giao cho một worker, worker chưa báo xong. Hình chạy theo nhật ký (đẩy tức thì); số trong hàng đợi do Dashboard hỏi RabbitMQ mỗi giây.
6. Gọi `https://thht27.dangpham.id.vn/api/*` (Dashboard trên VPS). Trang Vercel ở domain khác, trình duyệt chặn đọc dữ liệu khác domain nếu server không trả header CORS cho phép.
7. Biến `NEXT_PUBLIC_*` được Next.js thay thẳng vào code JavaScript **lúc build**. Đổi biến mà không build lại thì code cũ vẫn chứa giá trị cũ.
8. (i): một hộp thư chung, ba người cùng lấy thư, mỗi thư một người – để chia việc. (ii): phòng phân loại chép thư vào hộp riêng của từng người đã đăng ký nhãn đó – mỗi người một bản sao.
9. Khung "Vừa xảy ra" ở trang Thử demo ghi "Kết quả: 12/12 sự kiện đã xử lý…". Chắc chắn hơn: trang **④ Bằng chứng → đối chiếu** – mỗi ô một sự kiện, chữ ĐẠT khi mỗi sự kiện xong đúng một lần. Cột "Lập bởi" ở bảng Finance cho biết worker nào.
10. Xem mục 1.1 và 1.3: Academic phát sự kiện qua RabbitMQ thay vì gọi từng hệ thống; (i) chia việc cho nhiều worker; (ii) phát bản sao theo đăng ký; thêm Game không sửa Academic; sự cố thì thư được giao lại, giữ hộ, hoặc vào dead-letter.
11. Từ nhật ký thật, giống sơ đồ: `Narration.tsx` tìm lần gửi gần nhất, gom các dòng nhật ký của lần đó rồi tạo câu – ví dụ đếm mỗi worker `processed` bao nhiêu, dòng `received` nào có `redelivered`, và dùng `expects()` (cùng quy tắc với `cmd/verify`) để biết hệ thống nào lẽ ra phải nhận. Không có câu viết sẵn: tắt Notification thì câu tự đổi thành “đang tắt, N bản sao đang chờ…”. Đen trắng để dễ đọc với mọi người (kể cả khi in, khi máy chiếu kém, người khó phân biệt màu); nghĩa của trạng thái nằm ở hình (● ○ ■ ✕) và chữ, không phụ thuộc màu.
