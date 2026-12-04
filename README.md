# thht-27-noibo – Tài liệu nội bộ của nhóm (Chủ đề 07)

Repo **private**: tài liệu chỉ dành cho ba thành viên (Đăng, Đức, Hùng) để chuẩn bị bảo vệ. Không phải sản phẩm nộp.

| Repo | Nội dung | Ai xem |
|---|---|---|
| [thht-27](https://github.com/DANG-PH/thht-27) (public) | Backend Go, kiểm thử, triển khai, **báo cáo và minh chứng nộp cho thầy** | Thầy, cả nhóm |
| [thht-27-fe](https://github.com/DANG-PH/thht-27-fe) (public) | Giao diện Next.js | Đức sở hữu |
| **thht-27-noibo** (private, repo này) | Phân công, câu hỏi vấn đáp, kịch bản trình diễn, tài liệu học | Ba thành viên |

Đường dẫn như `cmd/…`, `internal/…`, `scripts/…`, `docs/evidence/…` trong các tài liệu là trong repo **thht-27**; `app/…`, `components/…`, `lib/…` là trong repo **thht-27-fe**.

## Nội dung

| File | Dùng để |
|---|---|
| [phan-cong.md](phan-cong.md) | Ai làm gì, việc còn lại, việc mỗi người tự tay làm, lịch |
| [van-dap.md](van-dap.md) | Câu hỏi vấn đáp có đáp án, đánh dấu ai trả lời |
| [kich-ban-demo.md](kich-ban-demo.md) | Kịch bản trình diễn khoảng 12 phút, xử lý sự cố khi demo |
| [hoc-tap/dang.pdf](hoc-tap/dang.pdf) | Phạm Hải Đăng – backend, độ tin cậy, triển khai |
| [hoc-tap/duc.pdf](hoc-tap/duc.pdf) | Phạm Minh Đức – giao diện, dữ liệu, trình diễn |
| [hoc-tap/hung.pdf](hoc-tap/hung.pdf) | Nguyễn Việt Hùng – lý thuyết, kiểm thử, minh chứng |

Mỗi tài liệu học mới bắt đầu bằng **cùng 5 chương nền tảng**: bài toán → sơ đồ toàn cảnh → hai luồng RabbitMQ → đọc kết quả. Sau đó mới tới vai trò riêng, thứ tự đọc code/minh chứng, ba buổi thực hành và vấn đáp có đáp án. Học phần chung trước, không mở đầu bằng cấu trúc code. Ba sơ đồ SVG được nhúng sẵn trong từng PDF.

## Xuất lại PDF

Sửa file `.md` trong `hoc-tap/` rồi chạy từ thư mục gốc repo (cần python3 + gói `markdown`, Google Chrome / Chromium, mạng):

```bash
python3 scripts/md2pdf.py                  # cả 3 tài liệu học
python3 scripts/md2pdf.py hoc-tap/duc.md   # một tài liệu
```

## Lịch sử

Các file này trước nằm trong `docs/` của repo `thht-27`; được chuyển sang đây (giữ nguyên lịch sử commit) để repo nộp chỉ còn code, báo cáo và minh chứng.
