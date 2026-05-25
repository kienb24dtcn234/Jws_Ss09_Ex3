# Phân tích: Tại sao Parameterized {} tối ưu hơn dấu +

- Khi dùng dấu +, phép cộng chuỗi luôn được CPU thực thi trước khi truyền vào hàm log,
  kể cả khi log level đang bị tắt (ví dụ Production chỉ bật ERROR mà code gọi info).
  Điều này gây lãng phí CPU và bộ nhớ vô ích.
- Khi dùng {}, SLF4J chỉ thực hiện ghép chuỗi khi log level đó thực sự được bật.
  Nếu level bị tắt, hàm log bỏ qua hoàn toàn việc xử lý chuỗi, tiết kiệm tài nguyên.
