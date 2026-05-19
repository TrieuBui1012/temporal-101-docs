# Temporal CLI

## Temporal CLI

* **Temporal CLI** là công cụ dòng lệnh có tên `temporal`.

* Công cụ này dùng để tương tác với Temporal Cluster.

* Một số việc có thể làm bằng `temporal`:

  * Tương tác với cluster.
  * Khởi động development server.
  * Start Workflow.
  * Xem trạng thái Workflow Execution.
  * Xem lịch sử thực thi của Workflow.
  * Debug và quản lý Temporal application.

## Cách dùng Temporal CLI

* Chạy lệnh `temporal` không kèm argument sẽ hiển thị hướng dẫn sử dụng cơ bản.

```bash
temporal
```

* CLI cho biết các chức năng chính như:

  * Chạy local Temporal Service.
  * Start Workflow Execution.
  * Gửi message đến Workflow đang chạy.
  * Inspect state.
  * Debug Temporal app.

## Một số command quan trọng

* `temporal server start-dev`

  * Khởi động local development Temporal Service.

* `temporal workflow`

  * Nhóm lệnh để start, list và thao tác với Workflow.

* `temporal activity`

  * Complete hoặc fail một Activity.

* `temporal task-queue`

  * Quản lý Task Queue.

* `temporal schedule`

  * Thao tác với Schedule.

* `temporal operator`

  * Quản lý Temporal deployment.

## Help trong Temporal CLI

* Không cần ghi nhớ tất cả command.

* Có thể thêm `--help` sau command để xem hướng dẫn chi tiết.

```bash
temporal workflow --help
```

* Ví dụ nhóm `workflow` có các subcommand như:

  * `execute`: start Workflow Execution mới.
  * `list`: liệt kê Workflow Execution.
  * `describe`: xem thông tin Workflow Execution.
  * `cancel`: gửi yêu cầu hủy Workflow Execution.
  * `count`: đếm số lượng Workflow Execution.
  * `delete`: xóa Workflow Execution.

## Cài đặt bằng Homebrew

* Trên máy có **Homebrew**, thường gặp trên macOS, có thể cài bằng lệnh:

```bash
brew install temporal
```

## Cài đặt trên hệ điều hành khác

* Cách cài đặt phụ thuộc vào package manager và hệ điều hành.

* Temporal documentation có hướng dẫn cho nhiều môi trường khác nhau, bao gồm:

  * macOS
  * Linux
  * Windows
