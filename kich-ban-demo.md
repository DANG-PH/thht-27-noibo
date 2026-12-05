# Kịch bản bảo vệ — dễ theo dõi trong khoảng 10–12 phút

**Người điều khiển:** Phạm Minh Đức. **Kiến trúc/backend:** Phạm Hải Đăng. **Lý thuyết và minh chứng:** Nguyễn Việt Hùng. Cả ba phải trả lời được phần chung.

## 1. Chuẩn bị trước khi bắt đầu

Mở <https://thht27.dangpham.id.vn>. Bật trình chiếu trên màn hình lớn; giữ một tab dự phòng. Chuẩn bị thư mục minh chứng mới `docs/evidence/2026-12-04-audit` ở repo backend, báo cáo và PDF học. Kiểm tra kết nối Dashboard, các consumer còn hoạt động.

Tên demo: Phạm Hải Đăng (SV001), Nguyễn Việt Hùng (SV002), Phạm Minh Đức (SV003). Mã SV là mã giả lập. Dùng TH301 cho một sự kiện dễ theo dõi.

## 2. Luồng chính

| Thời gian | Người và thao tác | Lời giải thích, bằng chứng cần chỉ |
|---|---|---|
| 0–1 phút | Hùng mở Giới thiệu | “Khi đăng ký học phần, nhiều phần mềm cần biết. Nhóm dùng RabbitMQ; hai kịch bản giải hai nhu cầu khác nhau.” |
| 1–3 phút | Đức mở Message Queue, bấm Gửi 12 lượt | Bộ đếm sơ đồ cộng dồn; kết quả bên dưới theo lần gửi. Đăng chỉ một queue và W1/W2/W3. Một sự kiện giao cho một worker; tổng 12 sự kiện, mỗi event đúng một hóa đơn. Không cần phân bố đúng 4–4–4. |
| 3–4 phút | Đức mở Bằng chứng, chọn lần gửi và truy một Event ID | Hùng phân biệt tiếp nhận, confirm, xử lý; chỉ đối chiếu CSDL và log. Chọn theo loại tin và giờ gửi; đối chiếu cùng Event ID ở các dòng nhật ký. |
| 4–6 phút | Đức mở Pub/Sub → Thử đăng ký / hủy một học phần; chọn SV001, đăng ký TH301 | Hùng chỉ cùng event ID ở các subscriber; mỗi ứng dụng có queue riêng. Finance Pub/Sub là hoạt động từ log. |
| 6–7 phút | Đức bấm Hủy TH301 | Ba ứng dụng gốc nhận, Audit không nhận vì binding `student.enrolled`. Analytics là biến động của lần thử. |
| 7–9 phút | Đăng mở ca T6 trong bộ kiểm thử lab | Queue mới tự bind vào exchange; gửi sự kiện mới; mở commit chỉ thêm subscriber và T6. Không sửa/restart Academic để thêm bên nhận. |
| 9–10 phút | Hùng mở T5 hoặc T2; Đức chỉ nơi xem trên web | Subscriber tắt có queue giữ hộ; worker chết trước ack có giao lại. Dùng minh chứng đã chạy nếu không cần gây lỗi trực tiếp. |
| 10–12 phút | Hùng đối chiếu yêu cầu; ba người trả lời | Hai mô hình, ID/log, theo đăng ký, thêm subscriber đều có bằng chứng. Nói giới hạn của demo và phần mỗi người nắm. |

Nếu thời gian ngắn: giữ hai kịch bản, event ID, theo binding, thêm subscriber và ít nhất một ca lỗi/ngoại lệ (yêu cầu chung). Mở Kiểm thử → Bộ kiểm thử → Chạy toàn bộ 14 ca; có thể khởi động ngay đầu buổi rồi quay lại xem T1/T4/T6/T3. Mở ca để chỉ thao tác, expected result và log thật. Không tìm nút lỗi ở trang 2/3. Các lỗi nâng cao/outbox để hỏi thêm.

## 3. Chuẩn bị đúng phép thử thêm subscriber

Để thử lại bằng tay ngoài bộ tự động: ở môi trường riêng, có thể chạy `scripts/start-all.sh --core-only` trước. Nếu queue Audit đã tồn tại, dùng tên mới: `bin/audit-sub -queue audit.demo.<ma-duy-nhat>`. Không xóa queue dùng chung để làm đẹp kết quả. Mở code/commit `90720a8` và minh chứng T6 nếu thầy hỏi publisher có thay đổi không.

Thêm queue mới không nhận lịch sử trước lúc queue/binding tồn tại. Bật lại một queue cũ là phép thử nhận bù, không phải thêm subscription mới.

## 4. Khi demo không như dự kiến

- Chưa đủ xử lý: đợi và đọc ba mốc; không bấm gửi liên tục. Queue có độ trễ lấy mẫu.
- Mất Dashboard: trang có thể chưa nhận dữ liệu mới; kiểm tra kết nối và mở log/JSON dự phòng. Không nói RabbitMQ mất tin chỉ vì frontend mất kết nối.
- Kết quả bị nhầm: chọn lại ở Bằng chứng theo loại tin và giờ gửi; truy Event ID khi cần đối chiếu. Không trộn số của hai lần gửi.
- Lỗi xảy ra ngoài dự tính: dừng gây lỗi, khôi phục tiến trình dự án, dùng minh chứng sẵn để giải thích. Không restart tất cả dịch vụ VPS.

Bản ngày 04/12/2026 đạt 14/14 ca E2E với RabbitMQ thật. Log 30/11 còn tên Game là lịch sử, giữ nguyên. Điền MSSV thật trước khi nộp; không lấy SV001–SV003 làm MSSV.

Khi thầy hỏi một tình huống cụ thể, mở đúng ca → **Chạy lại ca này**. T6 tự chuẩn bị ba subscriber trước khi tạo Audit mới; không cần sửa/dừng publisher. Đọc kết quả 1/1 và thời điểm của ca vừa chạy; các ca khác giữ minh chứng trước đó, không gọi đó là một bộ 14 ca vừa chạy lại.
