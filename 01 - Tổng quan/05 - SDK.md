# Temporal SDK

## Temporal SDK

* Temporal Workflow được phát triển bằng cách viết code bằng ngôn ngữ lập trình thông thường.

* Cách viết Workflow khá giống với cách viết các loại application code khác.

* Code Workflow sẽ gọi đến **Temporal APIs**.

* Các Temporal APIs sử dụng **Temporal Client** để giao tiếp với Temporal Cluster.

* Bộ thư viện hỗ trợ việc này được gọi là **SDK — Software Development Kit**.

## SDK là gì?

* **SDK** là bộ công cụ / thư viện giúp developer xây dựng ứng dụng trên một nền tảng cụ thể.

* Trong Temporal, SDK cung cấp các thành phần cần thiết để:

  * Viết Workflow.
  * Gọi Temporal APIs.
  * Tạo Temporal Client.
  * Giao tiếp với Temporal Cluster.
  * Tích hợp Temporal vào application code.

## Các ngôn ngữ được Temporal hỗ trợ

* Temporal cung cấp SDK cho nhiều ngôn ngữ, gồm:

  * Go
  * Java
  * TypeScript
  * PHP
  * Python

* Temporal cũng có kế hoạch hỗ trợ thêm các ngôn ngữ khác trong tương lai.

## Cài đặt Go SDK

* Môi trường bài tập trong khóa học đã cài sẵn **Go SDK**.

* Trong phạm vi khóa học, không cần cài đặt thêm Go SDK.

* Khi phát triển Temporal application riêng sau khóa học, cần cài SDK vào project.

* Lệnh cài Go SDK:

```bash
go get go.temporal.io/sdk
```