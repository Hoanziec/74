# Website STEM – Khoa học lớp 4

## Phiên bản
Bản cập nhật trang quản lý giáo viên theo thiết kế đã chốt, bổ sung chức năng xóa hồ sơ học sinh. Nội dung bài học, hình ảnh, video, luồng học tập và phần ôn tập/mở rộng được giữ từ phiên bản v26.

## Nội dung trang quản lý giáo viên
- Nút Giáo viên được cố định ở góc trên bên phải, hiển thị xuyên suốt các trang.
- Đăng nhập giáo viên bằng Firebase Authentication Email/Password và kiểm tra quyền tại `teachers/{UID}`.
- Danh sách bài học riêng: Bài 1 hiện có; Bài 2 được để sẵn vị trí để bổ sung sau.
- Quản lý học sinh theo Bài 1; tìm kiếm tên, lọc lớp, sắp xếp họ tên A–Z theo tiếng Việt.
- Hồ sơ học sinh có lịch sử từng lượt tham gia; mỗi lượt được lưu thành một document riêng trong `students/{uid}/attempts/{attemptId}`.
- Thống kê theo từng câu hỏi: số lượt đúng/sai, tỷ lệ, phương án học sinh chọn, danh sách học sinh đúng/sai.
- Tự luận và ý tưởng được hiển thị riêng để giáo viên xem, không tự động chấm.
- Giáo viên có thể xóa một học sinh từ danh sách hoặc hồ sơ; hệ thống yêu cầu xác nhận, xóa toàn bộ tài liệu trong `students/{uid}/attempts` trước rồi mới xóa hồ sơ `students/{uid}`. Chỉ tài khoản giáo viên đã được xác thực và có `role: "teacher"`, `active: true` mới thực hiện được thao tác này.
- Việc xóa áp dụng cho dữ liệu đám mây Firebase. Dữ liệu lưu cục bộ trên trình duyệt/thiết bị không thể bị xóa từ xa bằng thao tác này; nếu thiết bị đó tiếp tục đồng bộ, hồ sơ có thể được tạo lại. Muốn xóa triệt để cả bản cục bộ và chặn đồng bộ tạo lại cần bổ sung cơ chế đánh dấu xóa (tombstone) và cập nhật Firestore Rules.
- Chỉ 6 câu hỏi trắc nghiệm/đáp án khách quan trong phần Học tập được tính thống kê đúng/sai. Không tính câu dự đoán, câu tự luận, Ôn tập hoặc Mở rộng.

## Firebase
Website đã điền Web config của dự án Firebase `stem-51222`. Cần bảo đảm:
1. Authentication bật Email/Password và Anonymous.
2. Tài khoản giáo viên đã có document `teachers/{UID}` với `role: "teacher"`, `active: true`.
3. Firestore Rules đã được Publish theo quy tắc đã cấu hình trong dự án.
4. Website được chạy qua hosting HTTPS (ví dụ GitHub Pages), không mở trực tiếp bằng `file://`.

## Lưu ý đồng bộ
Học sinh đăng nhập ẩn danh nên UID gắn với phiên trình duyệt/thiết bị. Nếu một học sinh dùng thiết bị khác, Firebase có thể tạo hồ sơ UID khác; muốn gom nhiều thiết bị vào cùng một hồ sơ cần bổ sung mã học sinh/tài khoản đăng nhập hoặc quy trình liên kết tài khoản.

## Chạy website
Giải nén toàn bộ ZIP, giữ nguyên cấu trúc tệp và tải toàn bộ nội dung lên GitHub Pages hoặc máy chủ HTTPS. Mở `index.html` qua địa chỉ website.
