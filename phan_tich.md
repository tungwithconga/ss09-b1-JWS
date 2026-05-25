# Phân tích: Vì sao không dùng System.out.println() trên Production

- Không kiểm soát được log: System.out.println() chỉ in ra console, không có mức độ log (INFO, WARN, ERROR), không thể lọc hay tìm kiếm theo mức độ.
- Không lưu trữ lâu dài: Khi server restart hoặc log quá dài, toàn bộ thông tin in ra console sẽ mất, khiến hệ thống trở thành "hộp đen".
- Không tích hợp với hệ thống giám sát: Các công cụ monitoring (ELK, Splunk, Prometheus...) không thể thu thập log từ System.out.println(), gây khó khăn cho việc phân tích và cảnh báo.
