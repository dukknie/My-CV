# BÁO CÁO KIỂM THỬ VÀ ĐÁNH GIÁ TRƯỚC KHI BÀN GIAO

## 1. Thông tin chung

| Thông tin | Chi tiết |
|---|---|
| **Tên dự án** | Portfolio/CV cá nhân — Phan Minh Đức |
| **Phiên bản** | v1.0 |
| **Ngày kiểm thử/đánh giá** | 2026-11-05 |
| **Người thực hiện/đánh giá** | QA/QC — rà soát mã nguồn và kiểm tra responsive bằng trình duyệt; tên cá nhân chưa được cung cấp |
| **Phạm vi** | Đối chiếu mã nguồn HTML/CSS, tài liệu dự án, liên kết nội bộ và cấu trúc repository |
| **Môi trường kiểm thử** | Chrome, kiểm tra giao diện bằng viewport trình duyệt giả lập; chưa kiểm tra trên thiết bị vật lý |
| **Tài liệu tham chiếu** | `index.html`, `assets/css/styles.css`, `README.md`, `docs/RELEASENOTE.md` |

> **Lưu ý về kết quả:** Báo cáo này ghi nhận kết quả rà soát tĩnh. Các nội dung yêu cầu chạy website, đo hiệu năng, kiểm tra tương thích trình duyệt/thiết bị hoặc chụp ảnh minh chứng được đánh dấu **Cần cải thiện** nếu chưa có kết quả chạy thử, không được xem là đã đạt chỉ dựa trên việc đọc mã nguồn.

### Quy ước trạng thái

- **Đạt:** Có thể xác nhận từ mã nguồn hoặc tài liệu đã rà soát.
- **Chưa đạt:** Phát hiện lỗi hoặc thiếu sót cụ thể cần xử lý trước khi bàn giao.
- **Cần cải thiện:** Chưa có đủ kiểm tra/minh chứng, hoặc cần bổ sung để tăng độ tin cậy.

## 2. Bảng tổng quan trạng thái

| # | Nhóm tiêu chí | Trạng thái | Tóm tắt |
|---:|---|---|---|
| 1 | Tính đúng đắn và mức độ đáp ứng yêu cầu chức năng | **Chưa đạt** | Các mục nội dung chính hiện diện; tiêu đề phần kỹ năng không phù hợp, liên kết chi tiết dự án chưa hoạt động và chức năng được mô tả chưa được triển khai trong website. |
| 2 | Giao diện, trải nghiệm người dùng và khả năng tương thích | **Cần cải thiện** | Đã kiểm tra viewport mobile/tablet/desktop, không phát hiện tràn ngang; chưa kiểm tra thiết bị vật lý. Nội dung phần kỹ năng cần chỉnh sửa. |
| 3 | Khả năng vận hành, xử lý lỗi và hiệu năng cơ bản | **Cần cải thiện** | Website tĩnh, không có backend; chưa chạy thử, kiểm tra tải tài nguyên hoặc đo hiệu năng. |
| 4 | Bảo mật, quản lý cấu hình và dữ liệu | **Cần cải thiện** | Không thấy xử lý tài khoản, dữ liệu nhạy cảm, backend hoặc cấu hình môi trường; chưa có kiểm thử bảo mật. Liên kết mở tab mới cần được gia cố. |
| 5 | Chất lượng mã nguồn, cấu trúc repository và tài liệu bàn giao | **Cần cải thiện** | Repository có mã nguồn và README; một số nội dung trong mã/tài liệu chưa nhất quán với chức năng thực tế. |
| 6 | Khả năng triển khai, kiểm thử và cung cấp minh chứng | **Cần cải thiện** | Đã có minh chứng kiểm tra responsive ở ba viewport; chưa xác minh triển khai cục bộ/Docker hoặc có minh chứng cho các kiểm thử chức năng và hiệu năng. |

**Kết luận sơ bộ:** Chưa đủ cơ sở xác nhận sản phẩm sẵn sàng bàn giao. Cần xử lý các lỗi nội dung và liên kết, sau đó chạy kiểm thử trình duyệt và lưu minh chứng.

## 3. Nội dung kiểm tra chi tiết

### 3.1. Tính đúng đắn và mức độ đáp ứng yêu cầu chức năng

| Hạng mục kiểm tra | Trạng thái | Ghi chú/Minh chứng |
|---|---|---|
| Hiển thị các khu vực Giới thiệu, Kỹ năng, Dự án, Liên hệ | **Đạt** | Các section và ID `about`, `skills`, `projects`, `contact` có trong `index.html`. Đây là xác nhận từ mã nguồn, chưa phải kết quả chạy trình duyệt. |
| Điều hướng menu và nút CTA đến đúng section | **Đạt** | Các liên kết `href` trong menu và nút giới thiệu trỏ đến ID tương ứng trong trang. Cần kiểm tra thao tác thực tế sau khi chạy website. |
| Nội dung tiêu đề và mô tả phần Kỹ năng | **Chưa đạt** | Tiêu đề đang hiển thị “síc rịt”, mô tả “Những điều bí ẩn”; không phù hợp với danh sách kỹ năng bên dưới. Cần sửa thành nội dung đúng mục đích. |
| Liên kết “Xem chi tiết” của từng dự án | **Chưa đạt** | Các thẻ dự án dùng `href="#"`, chưa dẫn đến trang hoặc tài nguyên chi tiết. Cần thêm đích hợp lệ hoặc bỏ/đổi nhãn liên kết. |
| Tính nhất quán giữa mô tả dự án và chức năng thực tế | **Chưa đạt** | README mô tả website không sử dụng JavaScript/API, trong khi các thẻ Todo List và Weather Dashboard mô tả tính năng lưu trữ cục bộ/lấy dữ liệu API. Trong phạm vi website hiện tại, đây là nội dung giới thiệu dự án, chưa phải chức năng đã triển khai. Cần phân biệt rõ dự án mẫu với chức năng có thể dùng. |
| Liên kết email, GitHub và LinkedIn | **Cần cải thiện** | Có các liên kết `mailto:` và URL ngoài trong `index.html`; chưa kiểm tra đích đến hoặc tính chính xác của thông tin liên hệ. |

### 3.2. Giao diện, trải nghiệm người dùng và khả năng tương thích

| Hạng mục kiểm tra | Trạng thái | Ghi chú/Minh chứng |
|---|---|---|
| Bố cục thích ứng theo kích thước màn hình | **Đạt** | Đã kiểm tra viewport 390×844, 820×1180 và 1440×1000. Media query lần lượt nhận mobile, tablet và desktop; `scrollWidth` bằng `clientWidth` tại cả ba viewport nên không phát hiện tràn ngang. Chưa kiểm tra trên thiết bị vật lý. Ảnh minh chứng bên dưới. |
| Điều hướng và nội dung trên màn hình nhỏ | **Cần cải thiện** | Header/menu có `flex-wrap`; không phát hiện tràn ngang tại viewport mobile đã kiểm tra. Thao tác chạm trên thiết bị thật chưa được xác minh. |
| Trạng thái focus cho điều hướng bằng bàn phím | **Đạt** | CSS có `:focus-visible` với outline. Chưa thực hiện kiểm thử bàn phím thực tế. |
| Hỗ trợ giảm chuyển động | **Đạt** | Có quy tắc `prefers-reduced-motion: reduce` trong CSS. Chưa xác minh trên trình duyệt. |
| Văn bản thay thế cho hình ảnh | **Đạt** | Các ảnh đại diện và ảnh dự án trong `index.html` có thuộc tính `alt`. Cần kiểm tra lại nội dung alt có mô tả đúng ảnh thực tế hay không. |
| Khả năng đọc và chất lượng nội dung | **Chưa đạt** | Nội dung phần Kỹ năng không phù hợp (xem mục 3.1); cần rà soát chính tả, cách viết và tính nhất quán của toàn bộ nội dung trước bàn giao. |
| Tương thích trình duyệt và thiết bị | **Cần cải thiện** | Đã kiểm tra một trình duyệt Chromium ở các viewport nêu trên; chưa kiểm tra các trình duyệt khác hoặc thiết bị di động vật lý. Không kết luận tương thích đa trình duyệt chỉ dựa trên kết quả này. |

#### Minh chứng Responsive

Các ảnh được chụp từ trang chạy trong trình duyệt ở viewport tương ứng:

| Thiết bị mô phỏng | Viewport | Minh chứng |
|---|---:|---|
| Mobile | 390×844 | ![Giao diện mobile ở viewport 390×844](screenshots/responsive-mobile.png) |
| Tablet | 820×1180 | ![Giao diện tablet ở viewport 820×1180](screenshots/responsive-tablet.png) |
| Desktop | 1440×1000 | ![Giao diện desktop ở viewport 1440×1000](screenshots/responsive-desktop.png) |

### 3.3. Khả năng vận hành, xử lý lỗi và hiệu năng cơ bản

| Hạng mục kiểm tra | Trạng thái | Ghi chú/Minh chứng |
|---|---|---|
| Mở trang trực tiếp hoặc qua máy chủ HTTP tĩnh | **Cần cải thiện** | README cung cấp hướng dẫn mở `index.html` và chạy máy chủ HTTP bằng Python; chưa thực hiện các bước này trong lần đánh giá. |
| Tải CSS và hình ảnh | **Cần cải thiện** | `index.html` tham chiếu stylesheet và các ảnh trong `assets/img/`; chưa xác minh tải thành công trên trình duyệt hoặc mạng triển khai. |
| Xử lý lỗi runtime/API | **Đạt** | Website được mô tả là trang tĩnh, không dùng JavaScript/API bắt buộc; vì vậy không có luồng runtime/API tương ứng để kiểm tra trong mã đã rà soát. Các tính năng Todo/Weather được giới thiệu trong thẻ dự án nhưng không phải chức năng hiện có của trang. |
| Thời gian tải và hiệu năng | **Cần cải thiện** | Chưa đo bằng Lighthouse, DevTools hoặc công cụ tương đương; chưa có số liệu Core Web Vitals. |
| Kích thước và tối ưu ảnh | **Cần cải thiện** | CSS giới hạn ảnh theo khung hiển thị; chưa đo dung lượng ảnh hoặc kiểm tra tối ưu định dạng/nén. |
| Hành vi khi thiếu tài nguyên hoặc lỗi mạng | **Cần cải thiện** | Chưa mô phỏng mất CSS, ảnh thiếu hoặc mạng chậm để đánh giá khả năng suy giảm chức năng. |

### 3.4. Bảo mật, quản lý cấu hình và dữ liệu

| Hạng mục kiểm tra | Trạng thái | Ghi chú/Minh chứng |
|---|---|---|
| Xử lý dữ liệu người dùng, xác thực và backend | **Đạt** | Phạm vi mã đã rà soát là website tĩnh; README nêu không có backend hoặc cơ sở dữ liệu. Không thấy biểu mẫu gửi dữ liệu hay luồng xác thực trong trang. |
| Bí mật và cấu hình môi trường | **Đạt** | README nêu dự án không có `.env` hoặc cấu hình môi trường riêng; chưa thực hiện quét tự động toàn repository để tìm bí mật. |
| Liên kết ngoài mở tab mới | **Cần cải thiện** | Liên kết GitHub và LinkedIn dùng `target="_blank"` nhưng chưa khai báo `rel="noopener noreferrer"`. Nên bổ sung để gia cố an toàn và quyền riêng tư. |
| Nội dung đầu vào và nguy cơ chèn mã | **Đạt** | Không thấy chức năng nhận/hiển thị đầu vào người dùng trong trang tĩnh đã rà soát; chưa chạy công cụ phân tích bảo mật. |
| Kiểm thử bảo mật tổng thể | **Cần cải thiện** | Chưa chạy quét dependency, kiểm tra cấu hình hosting/HTTPS, header bảo mật hoặc công cụ phân tích mã. Không xem đánh giá tĩnh này là chứng nhận bảo mật. |

### 3.5. Chất lượng mã nguồn, cấu trúc repository và tài liệu bàn giao

| Hạng mục kiểm tra | Trạng thái | Ghi chú/Minh chứng |
|---|---|---|
| Phân tách HTML và CSS | **Đạt** | Cấu trúc nội dung nằm trong `index.html`; kiểu dáng nằm trong `assets/css/styles.css`. |
| Ngữ nghĩa HTML và metadata cơ bản | **Đạt** | Có `lang="vi"`, charset UTF-8, viewport, title, description, landmark và các phần tử heading/section. Chưa chạy validator HTML hoặc audit accessibility. |
| Nhất quán giữa README và website | **Chưa đạt** | README liệt kê kỹ năng và mô tả dự án; cần đối chiếu với nội dung hiện tại trong `index.html`, đặc biệt phần Kỹ năng và cách diễn đạt Todo/Weather là tính năng thực hay dự án minh họa. |
| Hướng dẫn cài đặt/chạy | **Đạt** | README có hướng dẫn chạy trực tiếp, dùng máy chủ HTTP cục bộ và tùy chọn Docker/Nginx. Các hướng dẫn chưa được thực thi để xác nhận. |
| Cấu hình đóng gói Docker | **Cần cải thiện** | README nêu chưa có `Dockerfile` hoặc tệp Compose; triển khai Docker dựa trên lệnh chạy image Nginx trực tiếp. |
| Tài liệu release note và báo cáo | **Cần cải thiện** | Có release note v1.0; báo cáo này ghi rõ trạng thái đánh giá. Cần bổ sung người thực hiện, kết quả chạy thử và minh chứng thực tế khi có. |

### 3.6. Khả năng triển khai, kiểm thử và cung cấp minh chứng

| Hạng mục kiểm tra | Trạng thái | Ghi chú/Minh chứng |
|---|---|---|
| Triển khai tĩnh bằng máy chủ cục bộ | **Cần cải thiện** | Có hướng dẫn dùng Python HTTP server trong README; chưa ghi nhận kết quả khởi chạy và truy cập thành công. |
| Triển khai bằng Docker/Nginx | **Cần cải thiện** | README có lệnh tham khảo và nêu rõ không có Dockerfile/Compose; chưa chạy container hoặc xác minh endpoint. |
| Bộ kiểm thử hồi quy và kết quả chạy | **Cần cải thiện** | Chưa có test case đã chạy, log kết quả, báo cáo tự động hoặc xác nhận hồi quy trong phạm vi đánh giá này. |
| Minh chứng trực quan | **Cần cải thiện** | Chưa đính kèm ảnh chụp màn hình hoặc video ghi nhận thao tác kiểm thử. |
| Khả năng tái lập kiểm thử | **Cần cải thiện** | README mô tả cách chạy, nhưng báo cáo chưa có trình duyệt/phiên bản, thiết bị, kích thước viewport và bước chạy thực tế. Cần điền các thông tin này sau khi kiểm thử. |

## 4. Đánh giá tổng kết và đề xuất

### Nhận định chung

Sản phẩm có phạm vi gọn, là website portfolio tĩnh dùng HTML/CSS; mã nguồn thể hiện bố cục phân khu, điều hướng nội bộ, stylesheet riêng và các quy tắc responsive cơ bản. README cung cấp các phương án chạy cục bộ và tham khảo triển khai bằng Nginx.

Tuy vậy, ở thời điểm lập báo cáo, **chưa đủ cơ sở xác nhận sản phẩm sẵn sàng bàn giao**: phát hiện vấn đề nội dung hiển thị và liên kết dự án chưa có đích; các hướng dẫn triển khai, responsive và hoạt động tải tài nguyên chưa được xác minh bằng chạy thử; chưa có kết quả kiểm thử hoặc minh chứng đính kèm.

### Các việc cần hoàn thành trước khi bàn giao

1. Sửa tiêu đề/mô tả phần Kỹ năng và rà soát nội dung tiếng Việt trên toàn trang.
2. Thay các liên kết `href="#"` bằng đích thực tế; nếu dự án chưa có trang chi tiết, hiển thị nội dung dưới dạng thông tin tĩnh thay vì liên kết giả.
3. Làm rõ trong portfolio và README đâu là sản phẩm đã triển khai, đâu là dự án mẫu; tránh mô tả chức năng như đang hoạt động nếu trang hiện tại chưa cung cấp chức năng đó.
4. Bổ sung `rel="noopener noreferrer"` cho các liên kết ngoài có `target="_blank"`.
5. Chạy website bằng ít nhất một máy chủ HTTP cục bộ; kiểm tra menu, CTA, email, liên kết ngoài, ảnh và stylesheet.
6. Kiểm tra giao diện ở màn hình nhỏ, tablet và desktop; thử điều hướng bằng bàn phím và xác minh nội dung/alt của hình ảnh.
7. Thu thập số liệu hiệu năng cơ bản và chạy validator HTML/audit accessibility nếu quy trình bàn giao yêu cầu.
8. Lưu ảnh chụp màn hình, thông tin trình duyệt/thiết bị, viewport và kết quả từng test case vào hồ sơ bàn giao.

### Tiêu chí đề nghị để chấp nhận bàn giao

- Không còn lỗi **Chưa đạt** ở nhóm chức năng và nội dung.
- Các liên kết nội bộ/ngoài và tài nguyên hiển thị được xác minh bằng chạy thử.
- Có kết quả kiểm tra responsive trên các kích thước mục tiêu và kiểm tra tối thiểu trên trình duyệt được thống nhất.
- Có minh chứng thực thi triển khai và kiểm thử; mọi hạn chế còn lại được chủ sản phẩm chấp thuận và ghi nhận.

## 5. Nhật ký thực hiện và minh chứng

| Ngày | Hoạt động | Kết quả | Minh chứng |
|---|---|---|---|
| 2026-11-05 | Rà soát tĩnh mã HTML/CSS, README và release note | Hoàn tất rà soát; phát hiện các điểm cần khắc phục được ghi trong báo cáo. | `index.html`, `assets/css/styles.css`, `README.md`, `docs/RELEASENOTE.md` |
| 2026-11-05 | Kiểm tra responsive bằng viewport trình duyệt | Đã chụp ảnh và xác nhận không tràn ngang tại 390×844, 820×1180 và 1440×1000. Chưa kiểm tra trên thiết bị vật lý. | `docs/screenshots/responsive-mobile.png`, `docs/screenshots/responsive-tablet.png`, `docs/screenshots/responsive-desktop.png` |

> Cập nhật bảng này sau mỗi lần chạy kiểm thử. Ghi rõ phiên bản được kiểm tra, môi trường, bước thực hiện, kết quả thực tế và đường dẫn minh chứng; không đánh dấu **Đạt** cho kiểm thử động nếu chưa thực hiện.