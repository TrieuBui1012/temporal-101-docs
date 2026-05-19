# Giới thiệu về temporal

## Temporal

* **Temporal** là nền tảng giúp đảm bảo code ứng dụng được thực thi bền vững và đáng tin cậy.

* Mục tiêu chính: giúp ứng dụng tiếp tục chạy ổn định dù gặp lỗi hạ tầng như mất mạng, server crash hoặc sự cố hệ thống.

* Developer có thể tập trung vào logic nghiệp vụ thay vì tự viết nhiều code để phát hiện lỗi, retry hoặc phục hồi trạng thái.

## Workflow

* **Workflow** là khối trung tâm trong Temporal, dùng để mô tả một quy trình xử lý nghiệp vụ bằng code.

* Workflow có thể được viết bằng các ngôn ngữ phổ biến như Go, Java, TypeScript hoặc Python.

* Code Workflow được viết trong quá trình phát triển cũng chính là code được chạy ở runtime.

* Workflow có khả năng chạy trong thời gian rất dài, thậm chí nhiều năm.

* Khi ứng dụng crash, Temporal có thể khôi phục lại trạng thái trước lỗi và tiếp tục chạy từ điểm đã dừng.

