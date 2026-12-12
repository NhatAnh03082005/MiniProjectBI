# Configuration

- **Mục đích:** lưu ví dụ cấu hình an toàn để các thành viên thiết lập môi trường.
- **Loại file:** template cấu hình không chứa secret hoặc credential thật.
- **Trạng thái:** đã có template cho môi trường chính và môi trường kiểm thử; người dùng tự điền thông tin kết nối trên máy đang chạy.

- `amazon_primary/`: mẫu cấu hình và script vào môi trường Monitoring của database chính.
- `amazon_test/`: mẫu cấu hình cho môi trường kiểm thử tách biệt.

Không đưa mật khẩu, API key hoặc credential thật vào các file trong thư mục này.
