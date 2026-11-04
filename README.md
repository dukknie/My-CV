# Portfolio CV cá nhân — Phan Minh Đức

Trang portfolio/CV cá nhân giới thiệu Phan Minh Đức, định hướng Frontend Developer. Website trình bày thông tin giới thiệu, kỹ năng, các dự án tiêu biểu và cách liên hệ.

Đây là website tĩnh được xây dựng bằng HTML và CSS thuần. Dự án không cần cài thư viện, không cần bước biên dịch (build), không cần máy chủ backend và không yêu cầu tệp cấu hình môi trường.

## Chức năng

- Giới thiệu cá nhân và định hướng nghề nghiệp.
- Trình bày các kỹ năng về HTML, CSS, JavaScript, responsive design, Git/GitHub và Figma.
- Hiển thị các dự án mẫu dưới dạng thẻ: Landing Page, Todo List, Weather Dashboard và Blog cá nhân.
- Điều hướng nhanh đến các phần Giới thiệu, Kỹ năng, Dự án và Liên hệ.
- Cung cấp email, GitHub và LinkedIn để kết nối.
- Bố cục responsive, hỗ trợ màn hình điện thoại, máy tính bảng và máy tính.

## Công nghệ

- **HTML5:** cấu trúc và nội dung trang.
- **CSS3:** giao diện, bố cục Flexbox/Grid, màu sắc và responsive.
- **Git/GitHub:** quản lý mã nguồn.
- **Docker + Nginx (tùy chọn):** phục vụ website tĩnh trong container.

Trang hiện không sử dụng JavaScript, framework, thư viện bên ngoài, API bắt buộc hay cơ sở dữ liệu.

## Yêu cầu môi trường

### Chạy trực tiếp hoặc bằng máy chủ cục bộ

- Trình duyệt hiện đại như Chrome, Firefox, Edge hoặc Safari.
- Git nếu muốn tải mã nguồn bằng lệnh `git clone`.
- Python 3 chỉ cần thiết nếu muốn chạy máy chủ HTTP cục bộ bằng Python.

### Chạy bằng Docker

- Docker Engine trên Linux, hoặc Docker Desktop trên Windows/macOS.
- Có kết nối Internet lần đầu để tải image `nginx:alpine`.

## Cài đặt

### Cách 1: Tải mã nguồn bằng Git

Mở Terminal, PowerShell hoặc cửa sổ dòng lệnh tại thư mục muốn lưu dự án, sau đó chạy:

```bash
git clone https://github.com/dukknie/My-CV.git
cd My-CV
```

### Cách 2: Tải ZIP

1. Mở [kho mã nguồn trên GitHub](https://github.com/dukknie/My-CV).
2. Chọn **Code → Download ZIP**.
3. Giải nén tệp ZIP vào thư mục trên máy tính.
4. Mở thư mục vừa giải nén để thực hiện các bước chạy bên dưới.

Không cần chạy `npm install` hoặc cài thêm package nào.

## Cấu hình và tùy chỉnh

Dự án không có cấu hình môi trường riêng (`.env`) hoặc máy chủ backend. Có thể chỉnh sửa trực tiếp các tệp:

- `index.html`: tên, nội dung giới thiệu, kỹ năng, dự án và thông tin liên hệ.
- `assets/css/styles.css`: màu sắc, kiểu chữ, khoảng cách và giao diện responsive.
- `assets/img/`: ảnh đại diện và ảnh minh họa dự án.

Khi thay ảnh, hãy giữ tên/đường dẫn hiện được tham chiếu trong `index.html`, hoặc cập nhật thuộc tính `src` tương ứng. Thông tin liên hệ và nội dung trong README cần được cập nhật nếu bạn thay đổi nội dung portfolio.

## Chạy thử

### Windows

**Mở trực tiếp:** dùng File Explorer mở thư mục dự án, sau đó nhấp đúp `index.html`. Trình duyệt sẽ hiển thị trang.

**Chạy máy chủ HTTP bằng Python 3:** mở PowerShell tại thư mục gốc của dự án:

```powershell
py -m http.server 8000
```

Nếu lệnh `py` không có trên máy, thử:

```powershell
python -m http.server 8000
```

Mở [http://localhost:8000](http://localhost:8000). Nhấn `Ctrl+C` trong PowerShell để dừng máy chủ.

### macOS

Mở Terminal tại thư mục dự án. Có thể mở thư mục hiện tại trong Terminal bằng lệnh `cd`, ví dụ:

```bash
cd /duong-dan/toi/My-CV
python3 -m http.server 8000
```

Mở [http://localhost:8000](http://localhost:8000). Nhấn `Control+C` để dừng máy chủ.

### Linux

Mở Terminal tại thư mục dự án (hoặc dùng `cd` để đến thư mục đó), sau đó chạy:

```bash
cd /duong-dan/toi/My-CV
python3 -m http.server 8000
```

Mở [http://localhost:8000](http://localhost:8000). Nhấn `Ctrl+C` để dừng máy chủ.

> Nếu máy chưa có Python 3, có thể mở trực tiếp `index.html` trong trình duyệt hoặc cài Python 3 theo hướng dẫn của hệ điều hành.

## Chạy bằng Docker

Dự án hiện chưa kèm `Dockerfile` hoặc tệp Compose. Có thể dùng image Nginx chính thức để phục vụ nội dung tĩnh; chạy lệnh tại thư mục gốc dự án. Lần đầu chạy, Docker sẽ tải image `nginx:alpine`.

### Windows (PowerShell)

```powershell
$projectPath = (Get-Location).Path
docker run --rm --name my-cv -p 8080:80 --mount "type=bind,source=$projectPath,target=/usr/share/nginx/html,readonly" nginx:alpine
```

### macOS và Linux

```bash
docker run --rm --name my-cv -p 8080:80 -v "$(pwd):/usr/share/nginx/html:ro" nginx:alpine
```

Sau khi container khởi động, mở [http://localhost:8080](http://localhost:8080). Lệnh gắn thư mục dự án ở chế độ chỉ đọc vào thư mục web của Nginx. Nhấn `Ctrl+C` trong cửa sổ đang chạy để dừng và xóa container.

Nếu cổng `8080` đang được sử dụng, đổi phần `-p 8080:80` thành một cổng trống khác, chẳng hạn `-p 8081:80`, rồi mở cổng tương ứng trên trình duyệt.

## Thông tin liên hệ

- **Tác giả:** Phan Minh Đức
- **Email:** [phanminhduc0308@gmail.com](mailto:phanminhduc0308@gmail.com)
- **GitHub:** [github.com/dukknie](https://github.com/dukknie)
- **LinkedIn:** [linkedin.com/in/phanminhduc](https://linkedin.com/in/phanminhduc)