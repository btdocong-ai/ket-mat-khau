# Két Mật Khẩu — bản web

Trình quản lý mật khẩu và ghi chú bảo mật cá nhân, chạy hoàn toàn trong trình duyệt.

- Mã hoá AES‑256‑GCM, khoá sinh từ mật khẩu chính bằng PBKDF2‑SHA256 (600.000 vòng), dùng Web Crypto.
- Dữ liệu chỉ nằm trong trình duyệt của người dùng (IndexedDB, đã mã hoá); repo này chỉ chứa mã giao diện, không chứa dữ liệu hay mật khẩu nào.
- Ghi chú bảo mật: sổ ghi chú, thẻ văn bản / hình ảnh / tập tin / việc cần làm, nhóm thẻ, thùng rác 30 ngày, phím tắt (Ctrl + /).
- Tuỳ chọn đồng bộ qua Google Drive (thư mục ẩn `appDataFolder`); chỉ bản đã mã hoá được tải lên.
- Tuỳ chọn xác minh 2 lớp (email + SMS qua Firebase của chính người dùng): `xac-minh.html` là trang phê duyệt; nó không bao giờ hỏi mật khẩu chính. `xac-minh.js` là Firebase JS SDK đóng gói sẵn, chạy cùng domain.
- Đăng nhập web bằng mã QR, xác nhận trên app điện thoại. Khoá két được mã hoá đầu-cuối (ECDH P-256) và chuyển qua thư mục ẩn trên Google Drive của chính người dùng. Thư viện tạo QR: qrcode-generator (MIT).
