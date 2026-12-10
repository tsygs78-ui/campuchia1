# ONNIGHTT — bản nâng cấp full-stack

Website responsive tiếng Việt, phong cách đen–xanh/tím neon, có khu vực thành viên và Admin tách biệt.

## Chạy thử

- Node.js 20+
- `npm install`
- Thiết lập biến môi trường `SESSION_SECRET`, `ADMIN_USERNAME`, `ADMIN_PASSWORD` (mật khẩu Admin tối thiểu nên dài và riêng biệt).
- `npm start`
- Mở `http://localhost:3000`
- Trang quản trị: `https://TEN-MIEN/#admin`

Không có tài khoản/mật khẩu Admin mặc định được nhúng trong mã nguồn. Admin chỉ được khởi tạo khi đặt `ADMIN_USERNAME` và `ADMIN_PASSWORD` trên máy chủ.

## Deploy Render

1. Đẩy toàn bộ thư mục này lên GitHub, giữ `package.json` và `server.js` ở thư mục gốc repository.
2. Render → New → Web Service → chọn repository.
3. Root Directory để trống nếu `package.json` nằm ở gốc repo.
4. Build Command: `npm install`
5. Start Command: `npm start`
6. Environment: `NODE_VERSION=20`, `NODE_ENV=production`, `SESSION_SECRET` (chuỗi ngẫu nhiên dài), `ADMIN_USERNAME`, `ADMIN_PASSWORD`, `DATA_DIR=/var/data`.
7. Gắn Persistent Disk tại `/var/data` (mount path) để giữ SQLite và session sau khi deploy/restart.

## Tính năng có trong bản này

- Trang chủ, VOTE 1/2/3 (bình chọn miễn phí), ONNIGHTT tỉnh thành, giao lưu/tâm sự, rạp chiếu, tài khoản.
- Đăng ký/đăng nhập, băm mật khẩu bcrypt, session lưu SQLite.
- Hồ sơ, ví điểm nội bộ, gửi yêu cầu nạp/rút, liên kết ngân hàng (chỉ lưu tên ngân hàng, chủ tài khoản và 4 số cuối; không lưu số tài khoản đầy đủ), lịch sử và thông báo.
- Admin dashboard, quản lý yêu cầu nạp/rút, thành viên khóa/mở, liên kết ngân hàng xác minh/từ chối, bài viết, thông báo, nhật ký quản trị.
- Ghi nhận giao dịch và số dư trong transaction SQLite phía máy chủ; không cho client tự đặt số dư.

## Giới hạn cần biết trước khi chạy thật

- Chưa tích hợp cổng thanh toán/ngân hàng, nên nạp/rút chỉ là yêu cầu chờ duyệt nội bộ; duyệt yêu cầu không đồng nghĩa ngân hàng đã chuyển tiền. Chỉ triển khai tiền thật sau khi tích hợp đối tác thanh toán hợp pháp, đối soát và quy trình KYC phù hợp.
- VOTE hiện miễn phí, không dùng tiền/điểm và không có thưởng.
- Rạp chiếu chỉ là danh mục giao diện; cần tự thêm metadata/trailer/đường dẫn của đơn vị có bản quyền. Không có luồng phát phim lậu.
- Khu vực giao lưu dành cho người 18+, cần bổ sung kiểm duyệt, báo cáo/chặn người dùng và quy trình xử lý nội dung trước khi mở công khai.
- Admin cần bật HTTPS, đặt SESSION_SECRET mạnh, Persistent Disk và giới hạn quyền truy cập. Cần kiểm thử bảo mật độc lập trước khi vận hành công khai.
- Mẫu nội dung/phim/thành viên là dữ liệu giao diện, không đại diện người dùng thật.
