# Thực thi qua CLI

## Execute Workflow từ Command Line

* Sau khi đã có:

  * **Workflow Definition**
  * **Worker** có khả năng chạy Workflow đó

  bước tiếp theo là chạy application và start Workflow Execution.

* Một cách để start Workflow là dùng Temporal CLI với lệnh `temporal workflow start`.

## Lệnh start Workflow

```bash
temporal workflow start \
  --type GreetSomeone \
  --task-queue greeting-tasks \
  --workflow-id my-first-workflow \
  --input '"Donna"'
```

### Ý nghĩa các argument

* `--type GreetSomeone`

  * Chỉ định **Workflow Type** cần chạy.
  * Trong Go SDK, Workflow Type mặc định là tên function định nghĩa Workflow.
  * Ở ví dụ này, Workflow Type là `GreetSomeone`.

* `--task-queue greeting-tasks`

  * Chỉ định **Task Queue** mà Workflow task sẽ được đưa vào.
  * Giá trị này phải khớp chính xác với Task Queue được dùng khi khởi tạo Worker.

* `--workflow-id my-first-workflow`

  * Chỉ định **Workflow ID** cho Workflow Execution.
  * Đây là identifier do người dùng tự đặt.
  * Workflow ID là optional nhưng nên dùng vì giúp dễ tìm và quản lý execution.

* `--input '"Donna"'`

  * Truyền input cho Workflow.
  * Input khi truyền qua CLI phải ở định dạng JSON.
  * Vì `"Donna"` là JSON string, nên cần double quotes bên trong single quotes khi chạy trên shell kiểu UNIX.

### Lưu ý về Task Queue

* Tên Task Queue phải khớp chính xác với Worker.

* Task Queue có phân biệt chữ hoa và chữ thường.

* Nếu gõ sai tên Task Queue, Temporal thường không báo lỗi ngay.

* Lý do: Task Queue được tạo động.

* Hậu quả của việc gõ sai:

  * Cluster sẽ tạo hoặc dùng một Task Queue khác.
  * Worker đang poll queue đúng sẽ không nhận được task.
  * Workflow Execution sẽ không tiến triển.

### Quote input trên command line

* Input truyền vào Temporal CLI luôn cần là JSON.

* Với shell kiểu UNIX, string `"Donna"` được viết như sau:

```bash
--input '"Donna"'
```

* Single quotes giúp shell giữ nguyên phần JSON string bên trong.

* Double quotes là một phần của JSON string.

### Quote input trên Windows

* Trên Windows, ví dụ khi dùng PowerShell, cách escape quote sẽ khác:

```bash
temporal workflow start --type GreetSomeone --task-queue greeting-tasks --workflow-id my-first-workflow --input '\"Donna"'
```

* Đây là cách xử lý quote theo kiểu Windows, không phải đặc thù riêng của Temporal.

### Khi input phức tạp hơn

* Gõ JSON trực tiếp bằng `--input` chỉ phù hợp với input đơn giản.

* Với dữ liệu phức tạp, nên lưu input vào file JSON.

* Sau đó dùng option `--input-file` thay vì `--input`.

* Cách này giúp tránh lỗi quote và dễ quản lý dữ liệu hơn.

### Workflow ID

* **Workflow ID** là định danh do người dùng đặt cho workflow.

* ID này thường nên có ý nghĩa nghiệp vụ.

* Ví dụ:

  * ID của expense report.
  * ID của employee.
  * ID của order.
  * ID của transaction.

* Nếu không truyền Workflow ID, Temporal sẽ tự tạo một UUID.

### Điều gì xảy ra khi chạy lệnh?

* CLI gửi request start Workflow Execution đến Temporal Cluster.

* Cluster nhận request và trả về:

  * **Workflow ID**
  * **Run ID**

* Workflow ID là ID được cung cấp trong command, hoặc UUID nếu không cung cấp.

* **Run ID** là định danh duy nhất cho một lần chạy cụ thể của Workflow.

#### Workflow ID vs Run ID

* **Workflow ID**

  * Định danh logic của Workflow.
  * Thường có ý nghĩa nghiệp vụ.
  * Có thể được chỉ định thủ công.

* **Run ID**

  * Định danh cho một execution cụ thể.
  * Được Temporal tạo ra.
  * Dùng để phân biệt các lần chạy cụ thể của cùng một Workflow ID.

## Vì sao command start không trả kết quả Workflow?

* Lệnh `temporal workflow start` chỉ submit yêu cầu start Workflow.

* Nó không chờ Workflow hoàn thành để trả kết quả.

* Lý do: Workflow có thể chạy rất lâu, thậm chí nhiều tháng hoặc nhiều năm.

* Để xem kết quả hoặc trạng thái Workflow, dùng lệnh `temporal workflow show`.

## Xem Workflow Execution

```bash
temporal workflow show --workflow-id my-first-workflow
```

* Lệnh này dùng để hiển thị thông tin execution, bao gồm kết quả nếu Workflow đã hoàn thành.

