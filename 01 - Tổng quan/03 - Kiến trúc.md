# Kiến trúc Temporal

## Temporal Architecture

* Temporal Platform có thể được chia thành 2 phía chính:

  * **Temporal Server**
  * **Clients**

![Temporal Architecture](./img/temporal-server-diagram.png)

### Temporal Server

* **Temporal Server** là phần trung tâm chịu trách nhiệm quản lý việc thực thi workflow.

* Temporal Server bao gồm:

  * **Frontend Service**
  * Nhiều **Backend Services**

* Các service trong Temporal Server phối hợp với nhau để quản lý quá trình chạy của application code.

* Các service này có thể **scale horizontally**:

  * Chạy nhiều instance.
  * Triển khai trên nhiều máy.
  * Tăng hiệu năng.
  * Tăng độ sẵn sàng của hệ thống.

### Clients trong Temporal

* Clients là các thành phần giao tiếp với Temporal Server.

* Một số loại client phổ biến:

  * **Temporal CLI**: công cụ dòng lệnh.
  * **Temporal Web UI**: giao diện web.
  * **Temporal Client** được nhúng trong application.

* **Frontend Service** trong Temporal Server đóng vai trò như **API Gateway**.

* Frontend Service là “frontend” cho client, không phải frontend cho end user.

* End user thường tương tác thông qua:

  * CLI
  * Web UI
  * Application sử dụng Temporal Client

### Cách Client giao tiếp với Temporal Server

* Client gửi request đến **Frontend Service**.

* Frontend Service xử lý request bằng cách gọi các backend service cần thiết.

* Sau đó, Frontend Service trả response lại cho client.

* Giao tiếp trong Temporal Cluster sử dụng **gRPC**.

* Message được encode bằng **Protocol Buffers**.

* Giao tiếp có thể được bảo mật bằng **TLS**:

  * Mã hóa dữ liệu khi truyền qua network.
  * Xác thực danh tính client và server thông qua certificate.

![Client giao tiếp với Temporal Server](./img/communication-v2.png)

## Temporal Cluster

* **Temporal Server** là thành phần cốt lõi, nhưng chưa đủ để tạo thành hệ thống hoàn chỉnh.

* Hệ thống đầy đủ được gọi là **Temporal Cluster**.

* Temporal Cluster bao gồm:

  * Temporal Server được deploy trên một hoặc nhiều máy.
  * Các component bổ sung cần thiết để vận hành.

![Temporal Cluster](./img/temporal-cluster-diagram.png)

### Database

* Component bắt buộc duy nhất của Temporal Cluster là **database**.

* Một số database có thể dùng:

  * Apache Cassandra
  * PostgreSQL
  * MySQL

* Database dùng để lưu:

  * Trạng thái hiện tại của từng Workflow Execution.
  * Lịch sử các Event xảy ra trong quá trình workflow chạy.
  * Durable timers.
  * Queues.
  * Các metadata cần thiết khác.

* Temporal dùng lịch sử Event để **reconstruct lại trạng thái hiện tại** khi có lỗi xảy ra.

### Elasticsearch

* **Elasticsearch** là component tùy chọn.

* Không cần Elasticsearch thì Temporal vẫn có thể hoạt động cơ bản.

* Khi thêm Elasticsearch, hệ thống có thêm khả năng:

  * Search nâng cao.
  * Sort.
  * Filter.
  * Tìm Workflow Execution theo nhiều tiêu chí.

* Elasticsearch hữu ích khi hệ thống chạy hàng triệu workflow và cần tìm một workflow cụ thể.

* Ví dụ tiêu chí tìm kiếm:

  * Thời điểm workflow bắt đầu.
  * Thời gian workflow chạy.
  * Trạng thái cuối cùng của workflow.

### Monitoring: Prometheus và Grafana

* **Prometheus** thường dùng để thu thập metrics từ Temporal.

* **Grafana** thường dùng để tạo dashboard từ các metrics đó.

* Hai công cụ này giúp đội vận hành theo dõi:

  * Sức khỏe cluster.
  * Sức khỏe application.
  * Hiệu năng hệ thống.

## Workers

* Một điểm dễ gây nhầm lẫn: **Temporal Cluster không trực tiếp chạy application code**.

* Temporal đảm bảo durable execution bằng cách **orchestrate** việc thực thi, không phải bằng cách tự chạy code.

* Application code được chạy bên ngoài Temporal Cluster.

* Thành phần thực thi code được gọi là **Worker**.

* Worker là một phần của application.

* Worker giao tiếp với Temporal Cluster để quản lý việc chạy Workflow.

![Worker](./img/temporal-platform-diagram.png)

### Vì sao cần nhiều Worker?

* Worker thường được chạy trên nhiều server.

* Chạy nhiều Worker giúp tăng:

  * Scalability
  * Availability
  * Khả năng xử lý nhiều workflow song song

* Worker có thể chạy ở một nhóm server riêng, thậm chí ở data center khác với Temporal Cluster.

### Application chứa gì?

* Application thường bao gồm:

  * Code khởi tạo Worker.
  * Workflow code.
  * Các function chứa business logic.
  * Code dùng để start workflow.
  * Code dùng để check trạng thái workflow.

* Mỗi máy chạy Worker cần có đầy đủ runtime dependency:

  * Libraries
  * Packages
  * Code liên quan
  * Bất kỳ dependency nào được application sử dụng

### Worker Connectivity

* Worker dùng Temporal Client để giao tiếp với Temporal Cluster.

* Mỗi máy chạy Worker cần kết nối được tới **Frontend Service** của Cluster.

* Mặc định, Frontend Service lắng nghe ở TCP port **7233**.