Phần 1: Phân tích logic
Đoạn kiểm tra if (guestName == null) bên trong hàm hoàn toàn vô dụng vì cơ chế mặc định của Spring MVC:

Tính bắt buộc (Required by default): Theo mặc định, annotation @CookieValue có thuộc tính required được đặt là true.

Cơ chế Validation: Trước khi Spring cho phép mã nguồn bên trong hàm của bạn được thực thi, nó sẽ thực hiện một bước kiểm tra (intercept). Nếu nó không tìm thấy Cookie có tên guest_name trong Request gửi lên, nó sẽ ngay lập tức ném ra ngoại lệ MissingRequestCookieException và trả về lỗi 400 Bad Request.

Hệ quả: Luồng xử lý bị ngắt ngay tại tham số của hàm. Mã nguồn bên trong dấu { ... } (bao gồm cả lệnh check null) sẽ không bao giờ được chạy tới nếu thiếu Cookie.