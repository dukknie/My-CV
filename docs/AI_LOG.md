# Nhật ký thay đổi

Ghi lại tại đây mỗi thay đổi đáng chú ý đối với dự án. Thêm mục mới ở đầu phần nhật ký, không ghi đè các mục cũ.

## Mẫu ghi nhận

### YYYY-MM-DD — Tóm tắt thay đổi

- **Nội dung:** Mô tả ngắn gọn điều đã thay đổi và lý do.
- **Tệp liên quan:** Liệt kê đường dẫn các tệp được thêm, sửa hoặc xóa.
- **Kiểm tra:** Ghi các kiểm thử/xác minh đã thực hiện; nếu chưa kiểm tra, nêu rõ lý do.

Không ghi thông tin bí mật như mật khẩu, token hoặc khóa API vào nhật ký.

## Nhật ký

### 2026-11-05 — Bổ sung minh chứng kiểm thử responsive

- **Nội dung:** Chụp ảnh giao diện tại các viewport mobile, tablet và desktop; cập nhật trạng thái và kết quả kiểm thử responsive trong báo cáo.
- **Tệp liên quan:** `docs/test_report.md`, `docs/screenshots/responsive-mobile.png`, `docs/screenshots/responsive-tablet.png`, `docs/screenshots/responsive-desktop.png`, `docs/AI_LOG.md`.
- **Kiểm tra:** Xác minh viewport 390×844, 820×1180 và 1440×1000; `scrollWidth` bằng `clientWidth` tại cả ba kích thước. Chưa kiểm tra trên thiết bị vật lý.

### 2026-11-05 — Tạo báo cáo kiểm thử trước bàn giao

- **Nội dung:** Soạn báo cáo kiểm thử v1.0 theo sáu nhóm tiêu chí; ghi rõ các phát hiện từ rà soát tĩnh, hạng mục chưa kiểm thử động và đề xuất trước bàn giao.
- **Tệp liên quan:** `docs/test_report.md`, `docs/AI_LOG.md`.
- **Kiểm tra:** Đã đối chiếu báo cáo với mã HTML/CSS và tài liệu hiện có; khi đó chưa chạy website hoặc kiểm thử trên trình duyệt/thiết bị.

### 2026-11-05 — Khởi tạo nhật ký thay đổi

- **Nội dung:** Tạo quy ước và mẫu để ghi lại các thay đổi đáng chú ý của dự án trong tệp này.
- **Tệp liên quan:** `docs/AI_LOG.md`.
- **Kiểm tra:** Đã đọc lại nội dung tệp sau khi cập nhật.