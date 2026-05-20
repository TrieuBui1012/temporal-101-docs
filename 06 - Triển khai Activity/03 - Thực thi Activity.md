# Thực thi Activities

## Chỉ định Activity Options

* Bước đầu tiên để thực thi Activity trong Workflow là khai báo các options điều khiển cách Activity được chạy.

```go
options := workflow.ActivityOptions{
        StartToCloseTimeout: time.Second * 5,
}
```

* Quan trọng nhất là `StartToCloseTimeout`.

* Nên luôn cấu hình timeout này.

* Giá trị timeout nên dài hơn thời gian tối đa mà bạn nghĩ Activity cần để chạy xong.

* Lý do:

  * Giúp Temporal Cluster phát hiện Worker bị crash.
  * Nếu Worker crash, attempt đó sẽ được xem là failed.
  * Temporal sẽ tạo task khác để Worker khác có thể pick up và xử lý.

* Có các loại timeout khác cũng có thể cấu hình.

* Tuy nhiên:

  * Ít được dùng hơn.
  * Không liên quan đến course này.

---

## Thực thi Activity

* Để yêu cầu thực thi Activity, dùng function `workflow.ExecuteActivity`.

* Argument đầu tiên là `context`.

* Context này được tạo bằng cách gọi `workflow.WithActivityOptions`.

* Khi gọi `workflow.WithActivityOptions`, truyền vào:

  * Context object được truyền vào Workflow.
  * `ActivityOptions` đã định nghĩa.

* Argument thứ hai của `ExecuteActivity` là tên function định nghĩa Activity.

* Nếu Activity có input parameter:

  * Truyền input đó làm argument thứ ba.

```go
ctx = workflow.WithActivityOptions(ctx, options)
future := workflow.ExecuteActivity(ctx, GreetInSpanish, name)
```

---

## Lấy kết quả trả về

* Workflow không trực tiếp thực thi Activity.

* Nghĩa là:

  * Workflow không tự gọi Activity Function.

* Thay vào đó:

  * Workflow gửi request đến Temporal Cluster.
  * Temporal Cluster sẽ schedule việc thực thi Activity.

* Tương tự Workflow Execution:

  * `ExecuteActivity` trả về một `Future`.
  * Vì result của Activity chỉ có sau khi Activity hoàn thành.

* Để lấy value từ `Future`:

  * Trước tiên, khai báo một variable có type tương ứng với value trả về.
  * Sau đó gọi function `Get` trên `Future`.

* Khi gọi `Get`, truyền vào:

  * Context đã truyền cho `ExecuteActivity`.
  * Address của variable sẽ nhận value.

* Cần check error trước khi dùng result.

* Lý do:

  * Nếu Activity Execution fail, variable sẽ không được assign value.

```go
var result string
err := future.Get(ctx, &result)
if err != nil {
    return err 
}

// do something with the result
```

* Có thể gọi `ExecuteActivity` và `Get` ở hai statement riêng biệt.

* Tuy nhiên, cách phổ biến là chain chúng lại với nhau như ví dụ tiếp theo.

---

## Ghép tất cả lại

* Ví dụ này cho thấy Workflow Definition:

  * Request execution của một Activity.
  * Lấy result của Activity.
  * Thực hiện cả hai việc trong một statement.

```go
func GreetSomeone(ctx workflow.Context, name string) (string, error) {
        options := workflow.ActivityOptions{
                StartToCloseTimeout: time.Second * 5,
        }
        ctx = workflow.WithActivityOptions(ctx, options)

        var spanishGreeting string
        err := workflow.ExecuteActivity(ctx, GreetInSpanish, name).Get(ctx, &spanishGreeting)
        if err != nil {
                return "", err
        }

        return spanishGreeting, nil
}
```
