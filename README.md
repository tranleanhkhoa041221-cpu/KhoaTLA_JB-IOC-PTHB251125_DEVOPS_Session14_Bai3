1. Import JVM Dashboard Template & Khắc Phục Lỗi "No Data"

Bước 1: Cấu hình docker-compose.yml và khởi chạy hệ thống

1. Tạo file docker-compose.yml khởi chạy Prometheus và Grafana:

version: '3.8'

services:
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    restart: unless-stopped
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml

  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    restart: unless-stopped
    ports:
      - "3000:3000"
    depends_on:
      - prometheus

2. Khởi chạy hệ thống:

docker compose up -d


Bước 2: Các bước Import Dashboard ID 4701 vào Grafana

1. Truy cập http://localhost:3000 -> Đăng nhập tài khoản admin/admin.
2. Chọn menu Dashboards -> New -> Import.
3. Nhập Dashboard ID: 4701 (JVM Micrometer Dashboard) -> Nhấn Load.
4. Chọn Data Source là Prometheus -> Nhấn Import.

### 🖼️ Ảnh 1: Trạng thái Import Dashboard JVM (Micrometer ID 4701) thành công
![JVM Dashboard Imported](./jvm_dashboard_imported.png)


2. Giải Thích Lý Thuyết & Đáp Án

Ý nghĩa 3 biểu đồ quan trọng nhất đối với ứng dụng Java (JVM):
- JVM Heap Memory Used / Max: Theo dõi mức độ tiêu thụ bộ nhớ Heap thực tế so với giới hạn cấu hình (-Xmx). Cho phép cảnh báo sớm tình trạng bộ nhớ cạn kiệt dẫn đến rủi ro rò rỉ bộ nhớ (Memory Leak) hoặc lỗi OutOfMemoryError (OOM).
- Garbage Collection (GC) Time / Pauses: Đo tổng thời gian và tần suất thực thi GC. Nếu thời gian GC quá lớn, ứng dụng sẽ bị hiện tượng "Stop-The-World", khiến request của người dùng bị treo (High Latency).
- JVM Threads (Live / Peak / Daemon): Theo dõi số lượng luồng đang chạy trong JVM. Giúp phát hiện hiện tượng Thread Leak hoặc tắc nghẽn bộ cấp phát luồng (Thread Pool exhaustion) khi lượng request tăng cao.

Đáp án khắc phục lỗi "No data" do thiếu tag application (Câu hỏi bẫy):
- Nguyên nhân: Dashboard ID 4701 phụ thuộc vào biến `$application` trên thanh công cụ lọc. Mặc định nếu Spring Boot không được khai báo tag tên ứng dụng cho Micrometer, các metric xuất ra sẽ thiếu tag `application`, dẫn đến Grafana không thể query đúng dữ liệu.
- Cách khắc phục: Bổ sung chỉ thị tag tên ứng dụng vào file cấu hình `application.yml` của ứng dụng Spring Boot:

```yaml
management:
  metrics:
    tags:
      application: ${spring.application.name}
