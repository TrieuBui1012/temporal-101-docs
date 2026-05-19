# Khởi tạo Worker

## Khởi tạo Worker

* **Worker** là thành phần thực thi Workflow code.

* Worker được cung cấp bởi Temporal SDK.

* Application cần có code để:

  * Cấu hình Worker.
  * Khởi động Worker.
  * Đăng ký Workflow Definition với Worker.

* Khi chạy, Worker sẽ:

  * Kết nối liên tục tới Temporal Cluster.
  * Poll một **Task Queue** trên Cluster.
  * Tìm task cần xử lý.
  * Thực thi Workflow code tương ứng.

## Vai trò của Worker

* Temporal Cluster không trực tiếp chạy application code.

* Worker mới là nơi thực thi Workflow code.

* Workflow sẽ không tiến triển nếu không có Worker nào đang chạy.

* Temporal có thể lưu trạng thái và điều phối workflow, nhưng cần Worker để thực sự xử lý task.

## Code khởi tạo Worker trong Go

```go
import (
    "app"
    "log"

    "go.temporal.io/sdk/client"
    "go.temporal.io/sdk/worker"
)

func main() {
    c, err := client.Dial(client.Options{})
    if err != nil {
        log.Fatalln("Unable to create client", err)
    }
    defer c.Close()

    w := worker.New(c, "greeting-tasks", worker.Options{})

    w.RegisterWorkflow(app.GreetSomeone)

    err = w.Run(worker.InterruptCh())
    if err != nil {
        log.Fatalln("Unable to start worker", err)
    }
}
```

## Các thành phần cần để cấu hình Worker

* Thường cần 3 thành phần chính:

  * **Temporal Client**
  * **Task Queue name**
  * **Workflow Definition function**

### Temporal Client

* **Temporal Client** dùng để giao tiếp với Temporal Cluster.

* Trong ví dụ, client được tạo bằng:

```go
c, err := client.Dial(client.Options{})
```

* Sau khi tạo client:

  * Kiểm tra lỗi nếu tạo client thất bại.
  * Đóng client khi không còn dùng nữa bằng `defer c.Close()`.

* Khi dùng Temporal Cloud hoặc self-hosted cluster, phần cấu hình client thường cần thêm:

  * Địa chỉ Frontend Service.
  * Port.
  * Credential dùng để authentication.

### Task Queue

* **Task Queue** là hàng đợi task do Temporal Server quản lý.

* Worker sẽ poll Task Queue để lấy việc cần xử lý.

* Trong ví dụ, Task Queue có tên:

```go
"greeting-tasks"
```

* Tên Task Queue được truyền vào khi tạo Worker:

```go
w := worker.New(c, "greeting-tasks", worker.Options{})
```

### Register Workflow

* Workflow Definition function phải được đăng ký với Worker.

* Trong ví dụ:

```go
w.RegisterWorkflow(app.GreetSomeone)
```

* Mỗi Workflow Definition cần được register với ít nhất một Worker để có thể được thực thi.

* Một Worker có thể register nhiều Workflow Definition khác nhau.

### Chạy Worker

* Sau khi cấu hình xong, gọi `Run` để start Worker:

```go
err = w.Run(worker.InterruptCh())
```

* Khi chạy, Worker bắt đầu **long poll** trên Task Queue đã chỉ định.

* Nếu chạy Worker từ terminal, có thể chỉ thấy vài dòng output.

* Đây là hành vi bình thường.

* Worker không bị treo; nó đang chờ task từ Temporal Cluster và xử lý task khi nhận được.

## Lifetime của Worker

* Thời gian sống của Worker và thời lượng của Workflow Execution là hai khái niệm độc lập.

* `Run` là blocking function.

* Worker sẽ tiếp tục chạy cho đến khi:

  * Bị terminate.
  * Gặp fatal error.

* Một Worker process có thể chạy trong nhiều ngày, tuần hoặc lâu hơn.

### Worker và Workflow có vòng đời khác nhau

* Nếu Workflow ngắn, một Worker có thể xử lý hàng nghìn hoặc hàng triệu Workflow Execution trong vòng đời của nó.

* Nếu Workflow dài, Workflow có thể chạy trong nhiều năm.

* Worker process có thể bị restart hoặc server chạy Worker có thể được reboot trong lúc Workflow vẫn còn đang chạy.

* Workflow không phụ thuộc vào một Worker cụ thể để tồn tại.

### Khi Worker bị dừng

* Nếu Workflow Type đã được register với các Worker khác, những Worker đó có thể tiếp tục xử lý từ điểm Worker cũ dừng lại.

* Nếu không có Worker khác, Workflow sẽ tạm thời không tiến triển.

* Khi Worker ban đầu được restart, Workflow Execution sẽ tiếp tục từ điểm đã dừng.

* Downtime của Worker không làm Workflow Execution thất bại.

## Đặt tên Task Queue

* Tên Task Queue có phân biệt chữ hoa và chữ thường.

* Nên chọn tên:

  * Dễ hiểu.
  * Ngắn gọn.
  * Mô tả đúng mục đích.
  * Ít khả năng gõ sai.

* Ví dụ tốt:

```text
greeting-tasks
```

* Ví dụ không tốt:

  * `gtq`: quá ngắn, khó hiểu.
  * `task-queue-name-for-the-greeting-workflow`: quá dài, dễ gõ sai.