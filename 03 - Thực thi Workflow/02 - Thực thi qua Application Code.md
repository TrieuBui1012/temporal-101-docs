# Thực thi qua Application Code

## Execute Workflow từ Application Code

* Ngoài cách dùng CLI, Workflow cũng có thể được start trực tiếp từ application code.

* Cả hai cách đều tạo ra Workflow Execution giống nhau.

* Start Workflow từ code phù hợp hơn với ứng dụng thực tế.

* Ví dụ:

  * User bấm button trên web/mobile app.
  * Backend nhận request.
  * Backend dùng Temporal Client để start Workflow.
  * Workflow xử lý logic phía sau.

## Vì sao start Workflow từ code?

* Tránh phải gõ command dài bằng `temporal` CLI nhiều lần.

* Dễ tích hợp Temporal vào application thực tế.

* Có thể start hoặc terminate Workflow dựa trên hành động của user.

* Phù hợp với các use case như:

  * Đặt hàng.
  * Thanh toán.
  * Gửi form.
  * Xử lý transaction.
  * Chạy quy trình backend nhiều bước.

## Example code

```go id="bdmk10"
package main

import (
    "context"
    "log"
    "app"
    "os"

    "go.temporal.io/sdk/client"
)

func main() {
    c, err := client.Dial(client.Options{})
    if err != nil {
        log.Fatalln("Unable to create client", err)
    }
    defer c.Close()

    options := client.StartWorkflowOptions{
        ID:        "my-first-workflow",
        TaskQueue: "greeting-tasks",
    }

    we, err := c.ExecuteWorkflow(
        context.Background(),
        options,
        app.GreetSomeone,
        os.Args[1],
    )
    if err != nil {
        log.Fatalln("Unable to execute workflow", err)
    }

    log.Println(
        "Started workflow",
        "WorkflowID", we.GetID(),
        "RunID", we.GetRunID(),
    )

    var result string
    err = we.Get(context.Background(), &result)
    if err != nil {
        log.Fatalln("Unable get workflow result", err)
    }

    log.Println("Workflow result:", result)
}
```

## Các bước chính để start Workflow từ code

* Cần làm 3 việc chính:

  * Import package `client` từ Temporal SDK.
  * Tạo và cấu hình Temporal Client.
  * Gọi API để yêu cầu start Workflow Execution.

### Temporal Client

* Temporal Client dùng để giao tiếp với Temporal Cluster.

* Code tạo client giống với code dùng khi khởi tạo Worker:

```go id="mvc5jt"
c, err := client.Dial(client.Options{})
```

* Trong ứng dụng thực tế, cùng một client có thể được dùng chung cho nhiều phần code.

* Ví dụ:

  * Phần start Workflow.
  * Phần Worker initialization.
  * Phần query/cancel Workflow.

* Trong khóa học, starter code và Worker code được tách riêng để dễ phân biệt vai trò.

### StartWorkflowOptions

* `StartWorkflowOptions` chứa thông tin cấu hình cho Workflow Execution.

```go id="8v3knr"
options := client.StartWorkflowOptions{
    ID:        "my-first-workflow",
    TaskQueue: "greeting-tasks",
}
```

* `ID`

  * Workflow ID.
  * Tương tự `--workflow-id` khi dùng CLI.

* `TaskQueue`

  * Tên Task Queue.
  * Tương tự `--task-queue` khi dùng CLI.
  * Phải khớp với Task Queue mà Worker đang poll.

### ExecuteWorkflow

* Workflow được start bằng cách gọi `ExecuteWorkflow`.

```go id="5u7gh9"
we, err := c.ExecuteWorkflow(
    context.Background(),
    options,
    app.GreetSomeone,
    os.Args[1],
)
```

* Các giá trị được truyền vào gồm:

  * `context.Background()`: context cho request start Workflow.
  * `options`: cấu hình Workflow Execution.
  * `app.GreetSomeone`: Workflow Definition function.
  * `os.Args[1]`: input truyền vào Workflow.

### Input khi start Workflow từ code

* Khi dùng CLI, input phải viết ở định dạng JSON.

* Khi start Workflow từ code, không cần tự viết JSON.

* Có thể truyền trực tiếp các kiểu dữ liệu được Temporal hỗ trợ, như:

  * String
  * Integer
  * Struct
  * Boolean

* Temporal SDK sẽ tự serialize input thành JSON phù hợp.

### ExecuteWorkflow không block

* `ExecuteWorkflow` chỉ gửi request để start Workflow.

* Lệnh này **không chờ Workflow chạy xong**.

* Sau khi Workflow được start, code tiếp tục chạy gần như ngay lập tức.

* Vì vậy, dòng log `"Started workflow"` có thể xuất hiện rất nhanh, kể cả khi Workflow mất nhiều ngày, nhiều tháng hoặc nhiều năm để hoàn thành.

### Workflow Execution handle

* `ExecuteWorkflow` trả về một object đại diện cho Workflow Execution.

* Trong ví dụ, object này được lưu vào biến `we`.

* Có thể dùng `we` để lấy:

  * Workflow ID
  * Run ID
  * Result của Workflow khi hoàn thành

```go id="yw7nc0"
we.GetID()
we.GetRunID()
```

### Lấy kết quả Workflow

* Không bắt buộc phải chờ hoặc lấy kết quả Workflow.

* Nếu cần lấy kết quả, dùng `Get`.

```go id="wmnh92"
var result string
err = we.Get(context.Background(), &result)
```

* Trước khi gọi `Get`, cần khai báo biến có type khớp với return type của Workflow.

* Trong ví dụ:

  * Workflow trả về `string`.
  * Biến `result` có type `string`.

### Future trong Temporal SDK

* `ExecuteWorkflow` trả về một **Future**.

* Future đại diện cho kết quả sẽ có trong tương lai.

* Kết quả chỉ có sau khi Workflow Execution hoàn thành.

* Gọi `Get` trên Future sẽ block cho đến khi Workflow hoàn tất.

* Nếu Workflow hoàn thành thành công:

  * Output của Workflow được gán vào biến `result`.

* Nếu Workflow gặp lỗi:

  * `result` không được set.
  * Biến `err` chứa thông tin lỗi.