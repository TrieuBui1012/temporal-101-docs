# Workflow 

## Định nghĩa Workflow trong Go

* Trong Temporal, một **Workflow** trong Go được định nghĩa bằng một function.

* Phần code bên trong function đó được gọi là **Workflow Definition**.

* Workflow Definition mô tả logic mà Temporal sẽ thực thi và quản lý.

## Bắt đầu từ business logic thuần Go

* Có thể bắt đầu bằng cách viết business logic như một function Go bình thường.

* Ở bước đầu, function này chưa cần chứa code đặc thù của Temporal.

* Ví dụ function nhận tên của một người và trả về lời chào tương ứng:

```go
package app

func GreetSomeone(name string) string {
    return "Hello " + name + "!"
}
```

* Function trên hiện chỉ là một Go function bình thường.

* Chưa phải là Temporal Workflow Definition.

## Tách business logic khỏi code thực thi

* Business logic thường nên được tách riêng khỏi phần code dùng để gọi hoặc chạy nó.

* Ví dụ có thể viết một chương trình nhỏ để test function:

```go
package main

import (
    "app"
    "fmt"
    "os"
)

func main() {
    name := os.Args[1]
    greeting := app.GreetSomeone(name)
    fmt.Println(greeting)
}
```

* Chương trình này:

  * Lấy input từ command-line argument.
  * Truyền input vào function `GreetSomeone`.
  * Nhận kết quả trả về.
  * In kết quả ra standard output.

* Pattern này giống cách làm với Temporal:

  * Workflow chứa business logic.
  * Code dùng để execute workflow thường nằm riêng.

## Workflow Type

* Mỗi Temporal Workflow đều có một tên gọi.

* Temporal gọi tên này là **Workflow Type**.

* Có thể hiểu **Workflow Type** giống như tên đại diện cho workflow trong hệ thống.

* Trong Go SDK, mặc định Workflow Type chính là tên function dùng để định nghĩa workflow.

* Ví dụ function `GreetSomeone` sẽ có Workflow Type mặc định là `GreetSomeone`.

* Có thể override Workflow Type để dùng tên thân thiện hơn.

* Workflow Type được hiển thị trong Temporal Web UI, nên tên dễ hiểu sẽ giúp quan sát execution tốt hơn.

## Chuyển Go function thành Temporal Workflow Definition

* Để biến một Go function thường thành Temporal Workflow Definition, cần 3 thay đổi chính.

## 1. Import package `workflow`

* Cần import package `workflow` từ Temporal Go SDK:

```go
import (
    "go.temporal.io/sdk/workflow"
)
```

* Package này cung cấp kiểu `workflow.Context`.

## 2. Thêm `workflow.Context` làm parameter đầu tiên

* Function Workflow phải nhận `workflow.Context` làm input parameter đầu tiên.

* `workflow.Context` được Temporal client library dùng để truyền execution context vào Workflow.

* Đây là context đặc biệt của Temporal, không phải `context.Context` thông thường của Go.

## 3. Return thêm `error`

* Function Workflow phải có return value kiểu `error`.

* Nếu function ban đầu không trả về gì, cần trả về `error`.

* Nếu function ban đầu đã trả về giá trị khác, cần trả về thêm `error`.

* Trong ví dụ này, function trả về:

  * `string`: lời chào
  * `error`: lỗi nếu có

## Workflow Definition sau khi chuyển đổi

```go
package hello

import (
    "go.temporal.io/sdk/workflow"
)

func GreetSomeone(ctx workflow.Context, name string) (string, error) {
    return "Hello " + name + "!", nil
}
```

* Function trên đã là một **Temporal Workflow Definition**.

* Có thể được dùng để execute Workflow trong bài thực hành.

* Vì logic không có thao tác nào sinh lỗi, giá trị `error` được trả về là `nil`.

## Điều kiện export trong Go

* Workflow function phải là **exportable**.

* Trong Go, function exportable là function có tên bắt đầu bằng chữ cái viết hoa.

* Ví dụ:

  * `GreetSomeone` hợp lệ.
  * `greetSomeone` không exportable.