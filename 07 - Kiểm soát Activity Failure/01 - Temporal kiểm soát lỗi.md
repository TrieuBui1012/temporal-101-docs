# Temporal xử lý Activity Failure như thế nào

## Hành vi mặc định

* Mặc định, Temporal sẽ tự động retry Activity khi Activity bị fail.

* Giữa mỗi lần retry sẽ có một khoảng delay ngắn.

* Temporal tiếp tục retry cho đến khi Activity:

  * Thành công.
  * Hoặc bị cancel.

* Điều này có nghĩa là với các lỗi tạm thời:

  * Bạn không cần tự xử lý gì thêm.
  * Khi một request sau đó thành công, code sẽ tiếp tục chạy như thể lỗi trước đó chưa từng xảy ra.

* Tuy nhiên, hành vi retry mặc định không phải lúc nào cũng phù hợp.

* Vì vậy, Temporal cho phép tùy chỉnh retry thông qua **custom Retry Policy**.

---

## Thay đổi thời gian và số lần retry

* Có 4 property quyết định thời gian và số lần retry:

| Property           | Description                                       | Default Value         |
| ------------------ | ------------------------------------------------- | --------------------- |
| InitialInterval    | Duration before the first retry                   | 1 second              |
| BackoffCoefficient | Multiplier used for subsequent retries            | 2.0                   |
| MaximumInterval    | Maximum duration between retries                  | 100 * InitialInterval |
| MaximumAttempts    | Maximum number of retry attempts before giving up | 0 (unlimited)         |

* `InitialInterval`:

  * Xác định sau bao lâu kể từ lần fail đầu tiên thì retry lần đầu.
  * Mặc định là 1 giây.

* `BackoffCoefficient`:

  * Là hệ số nhân áp dụng lên `InitialInterval`.
  * Dùng để tính delay giữa các lần retry tiếp theo.

* Với giá trị mặc định:

  * Retry sau 1 giây.
  * Retry tiếp sau 2 giây.
  * Sau đó là 4 giây.
  * Rồi 8 giây.
  * Và tiếp tục tăng như vậy.

* `MaximumInterval`:

  * Giới hạn delay tối đa giữa các lần retry.
  * Mặc định là `100 * InitialInterval`.

* Nghĩa là:

  * Delay vẫn tăng gấp đôi như trên.
  * Nhưng không vượt quá 100 giây nếu dùng default `InitialInterval`.

* `MaximumAttempts`:

  * Xác định số lần retry tối đa trước khi từ bỏ.

* Nếu Activity vẫn fail sau số lần retry tối đa:

  * Activity được đánh dấu là failed.
  * Workflow có thể xử lý failure này theo business logic của nó.

* Giá trị mặc định của `MaximumAttempts` là `0`, nghĩa là:

  * Retry không giới hạn.

## Ví dụ Retry Policy cho Activity

* Có 3 bước để dùng **custom Retry Policy** nhằm kiểm soát cách Workflow xử lý Activity failure:

  * Import package cần thiết từ SDK.

  * Chỉ định giá trị cho một hoặc nhiều policy properties, ví dụ:

    * `InitialInterval`
    * `BackoffCoefficient`
    * `MaximumInterval`
    * `MaximumAttempts`

  * Gắn Retry Policy vào `ActivityOptions` dùng cho Activity.

### Code minh họa Retry Policy

```go
import (
    "go.temporal.io/sdk/workflow"
    "go.temporal.io/sdk/temporal"
    "time"
)

func GreetSomeone(ctx workflow.Context, name string) (string, error) {
    retrypolicy := &temporal.RetryPolicy {
        InitialInterval:    15 * time.Second,  // first retry will occur after 15 seconds
        BackoffCoefficient: 2.0,               // double the delay after each retry
        MaximumInterval:    time.Second * 60,  // up to a maximum delay of 60 seconds
        MaximumAttempts:    100,               // fail the Activity after 100 attempts
    }

    options := workflow.ActivityOptions {
        StartToCloseTimeout: time.Second * 5,
        RetryPolicy: retrypolicy,
    }
    ctx = workflow.WithActivityOptions(ctx, options)

    var result string
    err := workflow.ExecuteActivity(ctx, GreetSomeone, name).Get(ctx, &result)

    // ... remainder of Workflow code would follow
```

### Ý nghĩa các phần trong ví dụ

* Bước 1: import package

  * Cần import package `go.temporal.io/sdk/temporal`.
  * Package này cung cấp `temporal.RetryPolicy`.

* Bước 2: khai báo policy values

  * `InitialInterval: 15 * time.Second`

    * Retry đầu tiên diễn ra sau 15 giây.

  * `BackoffCoefficient: 2.0`

    * Sau mỗi lần retry, delay sẽ tăng gấp đôi.

  * `MaximumInterval: time.Second * 60`

    * Delay tối đa giữa các lần retry là 60 giây.

  * `MaximumAttempts: 100`

    * Activity sẽ fail sau 100 attempts.

* Bước 3: gắn policy vào Activity options

  * Gán `RetryPolicy: retrypolicy` trong `workflow.ActivityOptions`.

* Sau đó:

  * Dùng `workflow.WithActivityOptions(ctx, options)` để đưa options vào context.
  * Dùng `workflow.ExecuteActivity(...)` để request execution của Activity.