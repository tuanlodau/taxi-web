TAXI TAM KY - WEBSITE HTML/CSS/JAVASCRIPT

1. Cách chạy
- Giải nén thư mục.
- Mở thư mục taxi-tam-ky-website bằng VS Code.
- Mở file index.html bằng trình duyệt.
- Khuyên dùng extension "Live Server": nhấn chuột phải index.html > Open with Live Server.

2. Thêm hình ảnh
Đặt ảnh vào thư mục assets/images/ và giữ đúng tên file dưới đây:
- hero-taxi.jpg       : ảnh nền lớn đầu trang (nên dùng ảnh ngang 1920x1000)
- about-main.jpg      : ảnh giới thiệu chính
- about-driver.jpg    : ảnh tài xế
- service-airport.jpg : ảnh dịch vụ taxi sân bay
- service-tour.jpg    : ảnh taxi du lịch
- service-intercity.jpg: ảnh taxi liên tỉnh
- service-rental.jpg : ảnh cho thuê xe
- fleet.jpg           : ảnh đội xe / xe taxi

Nếu chưa có ảnh, giao diện vẫn hiển thị nền placeholder màu xanh xám.
Ảnh có thể là .jpg; nếu dùng .png hoặc .webp, hãy đổi tên file trong CSS tương ứng.

3. Tùy chỉnh thông tin
- Tìm số điện thoại 0339 556 557 trong index.html và thay bằng hotline thật.
- Sửa địa chỉ, nội dung giới thiệu và dịch vụ trong index.html.
- Link Zalo hiện dùng https://zalo.me/0339556557; thay nếu cần.
- Màu chủ đạo chỉnh trong :root đầu file css/style.css.

4. Cấu trúc
index.html
css/style.css
js/main.js
assets/images/ (thư mục ảnh để bạn tự thêm)

Lưu ý: Đây là giao diện front-end tĩnh, chưa có quản trị nội dung, đặt xe lưu vào database hoặc gửi form về máy chủ.
