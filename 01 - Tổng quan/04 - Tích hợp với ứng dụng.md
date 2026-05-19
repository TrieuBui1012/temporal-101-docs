# Tích hợp với ứng dụng

## Tích hợp Temporal vào ứng dụng khác

* Trong khóa học, việc tương tác với **Workflow Execution** chủ yếu thông qua:

  * Command-line interface
  * Code chạy trong terminal

* Cách này phù hợp cho việc học vì dễ thử nghiệm và lặp nhanh.

* Trong thực tế, end user thường không tương tác trực tiếp với Temporal theo cách này.

* Temporal thường được dùng phía sau các hệ thống cần độ tin cậy cao.

* Ví dụ:

  * Xử lý đơn hàng e-commerce.
  * Giao dịch tài chính.
  * Quy trình thanh toán.
  * Các tác vụ nhiều bước cần đảm bảo chạy đúng.

* End user của các ứng dụng này thường không biết Temporal tồn tại.

* Hành động của end user vẫn có thể kích hoạt:

  * Workflow Execution
  * Tương tác với Temporal Cluster

* Ví dụ: người dùng bấm nút đặt hàng trên web/mobile app, phía sau có thể bắt đầu một Workflow Execution.

* Vấn đề cần giải quyết: làm sao kết nối Temporal application với overall application.

* Ví dụ cụ thể:

  * User bấm một button trên web app hoặc mobile app.
  * Hệ thống cần bắt đầu một Workflow Execution tương ứng.
  * Workflow xử lý các bước phía sau như order processing, payment, notification.

## Tích hợp trực tiếp từ frontend

* Có thể dùng **Temporal Client** trực tiếp bên trong frontend application.

* Cũng có thể gửi gRPC request trực tiếp từ frontend/mobile app đến Temporal Cluster mà không dùng Temporal Client.

* Tuy nhiên, đây không phải là cách phổ biến.

* Lý do chính:

  * Khó kiểm soát bảo mật mạng.
  * Temporal Cluster phải nhận kết nối trực tiếp từ nhiều end user.
  * Frontend/mobile app không phải nơi lý tưởng để chứa logic tích hợp với cluster.

![Tích hợp trực tiếp từ frontend](./img/integration-direct.png)

## Tích hợp thông qua backend application

* Cách phổ biến hơn là để frontend/mobile app gọi vào một backend service.

* Backend service có thể là:

  * Web application
  * REST API
  * Application gateway
  * Service xử lý nghiệp vụ

* Backend service sẽ dùng **Temporal Client** để giao tiếp với Temporal Cluster.

![Tích hợp thông qua backend application](./img/integration-indirect.png)

### Luồng xử lý điển hình

* End user submit form hoặc bấm button trên web/mobile app.

* Frontend gửi HTTP request đến backend endpoint.

* Backend endpoint nhận request và trích xuất dữ liệu cần thiết.

* Dữ liệu từ HTTP request được dùng làm input cho Workflow Execution.

* Backend dùng Temporal Client để start Workflow.

* Temporal Client gửi gRPC request đến Temporal Cluster.

* Temporal Cluster quản lý workflow execution phía sau.

### Các endpoint liên quan đến Workflow

* Backend application có thể cung cấp nhiều endpoint để thao tác với workflow.

* Ví dụ:

  * Endpoint để start workflow.
  * Endpoint để cancel workflow.
  * Endpoint để lấy kết quả workflow.
  * Endpoint để kiểm tra trạng thái workflow.

* Tất cả các thao tác này đều có thể được implement bằng Temporal Client trong backend.

### Lợi ích về bảo mật mạng

* Tích hợp qua backend dễ hỗ trợ hơn từ góc nhìn network security.

* Temporal Cluster Frontend Service chỉ cần nhận inbound connection từ backend server.

* Không cần mở Temporal Cluster để nhận connection trực tiếp từ mọi end user.

* Cách này giúp giảm bề mặt tấn công và kiểm soát quyền truy cập tốt hơn.
