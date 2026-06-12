# Mini-project 1: Trang HTML chuẩn đầu tiên

## 📌 Mô tả
Đây là mini-project đầu tiên trong khóa học **Bài 1: Ngôn ngữ HTML và cấu trúc nội dung trang web**.
Mục tiêu của project là tạo một trang HTML chuẩn, hiểu rõ và giải thích được các thành phần cơ bản
trong cấu trúc tài liệu HTML.

## 📂 Cấu trúc project
```
.
├── index.html      # Trang HTML chính
├── style.css       # File định dạng giao diện (CSS)
├── README.md        # File mô tả project (file này)
└── images/          # Thư mục chứa ảnh chụp thiết kế UI các page
    ├── home.png
    ├── about.png
    └── contact.png
```

> 💡 Ghi chú: hãy chụp ảnh thiết kế (mockup/wireframe) của các trang/section
> (Trang chủ, Giới thiệu, Liên hệ...) và lưu vào thư mục `images/`,
> sau đó tổ chức nội dung trong `index.html` theo đúng các phần đã thiết kế.

## 🧱 Giải thích cấu trúc tài liệu HTML

### `<!DOCTYPE html>`
Khai báo cho trình duyệt biết tài liệu này là **HTML5**.
Đây không phải một thẻ HTML, mà là một chỉ thị (declaration) giúp trình duyệt
hiển thị trang theo đúng chuẩn, tránh các lỗi hiển thị do "quirks mode" gây ra.

### `<html lang="vi">`
Là thẻ **gốc (root element)**, bao bọc toàn bộ nội dung của trang web.
Thuộc tính `lang="vi"` cho biết ngôn ngữ chính của trang là **tiếng Việt**,
giúp công cụ tìm kiếm và trình đọc màn hình hiểu đúng ngôn ngữ nội dung.

### `<head>`
Chứa các thông tin **không hiển thị trực tiếp** trên trang, bao gồm:
- `<meta charset="UTF-8">`: mã hóa ký tự, hỗ trợ hiển thị đúng tiếng Việt có dấu
- `<meta name="viewport" ...>`: giúp trang hiển thị tốt trên thiết bị di động
- `<title>`: tiêu đề hiển thị trên tab của trình duyệt
- `<link rel="stylesheet" href="style.css">`: liên kết tới file CSS để định dạng giao diện

### `<body>`
Chứa toàn bộ nội dung **hiển thị** cho người dùng, được chia thành các phần:
- `<header>`: phần đầu trang, gồm tiêu đề và menu điều hướng
- `<main>`: nội dung chính, chia theo các `<section>` (Giới thiệu, Nội dung, Liên hệ...)
- `<footer>`: phần chân trang, chứa thông tin bản quyền

## 🚀 Cách chạy project
1. Clone hoặc tải repo về máy
2. Mở file `index.html` bằng trình duyệt để xem trang web

## 🌐 GitHub Pages
Project được triển khai bằng **GitHub Pages**. Để bật:
1. Vào repo trên GitHub → **Settings** → **Pages**
2. Ở mục **Source**, chọn nhánh `main` và thư mục `/ (root)`
3. Lưu lại, đợi vài phút và truy cập đường link được GitHub cung cấp
   (dạng: `https://<tên-người-dùng>.github.io/<tên-repo>/`)

🔗 **Link demo:** *(điền link GitHub Pages của bạn vào đây)*

## ✅ Trạng thái
- [x] Tạo cấu trúc HTML chuẩn (DOCTYPE, html, head, body)
- [x] Viết file CSS định dạng cơ bản
- [ ] Bổ sung ảnh chụp thiết kế UI các page vào thư mục `images/`
- [ ] Bật GitHub Pages và cập nhật link demo
