# Phân công và lộ trình học của nhóm

Ba thành viên: **Phạm Hải Đăng (B24DCCC047), Nguyễn Việt Hùng (B24DCCC136), Phạm Minh Đức (B24DCCC070)**. Mỗi người đều phải hiểu toàn bộ bài toán và hai kịch bản. Phần dưới phân vai để chuẩn bị và trình bày; không thay cho việc mỗi người tự thực hành.

## 1. Cùng học trước, chia phần sau

1. Mỗi người đọc mục 1–5 trong PDF của mình: bài toán, luồng tổng thể, Message Queue, Pub/Sub, cách đọc kết quả.
2. Tự vẽ hai sơ đồ và kể một ví dụ đăng ký TH301 trong 2 phút.
3. Đọc mục 6–8 theo vai trò; tự tay thực hành.
4. Đổi vai: Đức giải thích MQ/PubSub, Hùng theo dấu event ID, Đăng giải thích giao diện lấy bằng chứng ở đâu.
5. Trả lời mục 9–10 mà không đọc đáp án; tập demo chung theo kịch bản.

## 2. Vai trò chính

| Thành viên | Phần cần nắm sâu | Sản phẩm cần chỉ được khi bảo vệ |
|---|---|---|
| Phạm Hải Đăng | Backend, hợp đồng sự kiện, RabbitMQ, ack/idempotency/outbox, vận hành | Luồng code; CSDL; verify; xử lý khi worker/broker lỗi |
| Phạm Minh Đức | Frontend, HTTP/SSE, giữ run ID, phân biệt nguồn dữ liệu, điều khiển demo | Nút gửi; sơ đồ; kết quả; truy Event ID; log filter; màn hình điện thoại |
| Nguyễn Việt Hùng | Lý thuyết, yêu cầu → test → minh chứng | Event ID; binding; 14 ca kiểm thử; giải thích vì sao đạt |

Hồ sơ học: [Đăng](hoc-tap/dang.pdf), [Đức](hoc-tap/duc.pdf), [Hùng](hoc-tap/hung.pdf). Mỗi file có đầy đủ phần chung; không cần đọc cả ba để hiểu bài toán.

## 3. Những gì đã có trong bản hiện tại

- Hai kịch bản độc lập, ba worker và ba subscriber gốc.
- Enrollment Audit thay Game, nhận đăng ký mới; thêm subscriber không sửa publisher.
- Kết quả giữ theo run ID; manifest từ Academic; số hóa đơn thật từ Finance; chọn lịch sử theo loại tin/giờ, truy Event ID và lọc log.
- 14 ca FE hồi quy, TypeScript/build; Go test/vet; 14/14 ca tích hợp RabbitMQ thật ngày 04/12/2026.
- Demo chính trên VPS. CI kiểm tra build/test; deploy tự động còn thiếu secrets, lần cập nhật này dùng SSH đã có. Vercel là phương án tùy chọn, không phải việc bắt buộc để hoàn thành bài.

## 4. Còn cần nhóm tự chuẩn bị

- [x] Điền MSSV thật vào báo cáo theo thông tin nhóm cung cấp. Mã SV001–SV003 vẫn chỉ là mã demo.
- [ ] Mỗi người tự kể lại luồng và chỉ được một event ID xuyên hệ thống.
- [ ] Mỗi người đọc code/minh chứng đúng phần và chỉ nhận công việc mình đã làm, hiểu.
- [ ] Tập demo hai lần: lần bình thường và lần có mất kết nối.
- [ ] Kiểm tra demo trước buổi bảo vệ; lưu ảnh và nhật ký của lần diễn tập mới.

Không chạy script reset/E2E vào dữ liệu production đang dùng. Phải có môi trường thử riêng cho những ca dừng broker, xóa queue hoặc CSDL.


## 5. Sản phẩm tối thiểu của từng vai trò

- **Đức:** tự nghiệm thu luồng bốn trang, nút chạy từng ca/cả bộ, kết quả theo run/job, Event ID/log và mobile; ghi lại lỗi phát hiện cùng cách sửa/kiểm tra lại.
- **Hùng:** hoàn thiện ma trận yêu cầu–ca thử–minh chứng, tự chạy và giải thích T1/T4/T6/T10 cùng ít nhất một lỗi; phân biệt lỗi hệ thống với lỗi harness, ghi nhận kết quả và giới hạn vào báo cáo.
- **Đăng:** backend và cơ chế tin cậy, môi trường lab/triển khai, rà cùng hai bạn các điểm nối API–UI–kiểm chứng.

Backend có khối lượng kỹ thuật lớn hơn; không tự gán ba tỷ lệ đóng góp bằng nhau. Đánh giá phần còn lại theo sản phẩm, việc tự thực hành và khả năng giải thích. Không thêm chức năng chỉ để chia đều số đầu việc. Bảng phân công không thay bằng chứng đóng góp thực tế của mỗi người.
