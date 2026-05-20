# Worker cần được restart sau khi thay đổi code

* Temporal Workers dùng **caching** để đạt hiệu năng tốt nhất.

* Hệ quả:

  * Những thay đổi trong code sẽ chưa có hiệu lực ngay.
  * Code mới chỉ được áp dụng sau khi restart các Workers đang chạy application.

---

## Minh họa việc thay đổi Workflow Definition

* Cụ thể:

  * Thay đổi string trả về từ lời chào tiếng Anh `"Hello"`.
  * Sang lời chào tiếng Tây Ban Nha `"¡Hola!"`.

```go
package hello

import (
    "go.temporal.io/sdk/workflow"
)

func GreetSomeone(ctx workflow.Context, name string) (string, error) {
    return "¡Hola "   name   "!", nil
}
```

---

## Chạy lại Workflow sau khi sửa code

* Chạy lại 

* Khi refresh Web UI:

  * Click vào Workflow Execution mới nhất trong bảng.
  * Mở phần **Inputs and Results** ở trang chi tiết.
  * Output vẫn chưa phản ánh thay đổi vừa sửa.

---

## Vì sao output chưa thay đổi?

* Lý do:

  * Worker Process vẫn đang chạy version code cũ.
  * Thay đổi code chưa có hiệu lực vì Worker chưa được restart.

* Code mới chỉ được dùng sau khi restart Worker Process.

---

## Restart Worker Process

* Trong production:

  * Một Workflow có thể có hàng chục hoặc hàng trăm Worker Processes đang chạy.

* Trong ví dụ này:

  * Chỉ có một Worker Process.

* Vì Worker được chạy từ một tab terminal khác:

  * Chuyển sang tab terminal đó.
  * Nhấn `Ctrl-C` để dừng process.
  * Chạy lại command đã dùng trước đó để start Worker.

---

## Kiểm tra lại sau khi restart Worker

* Sau khi Worker đã được restart:

  * Execute Workflow lại lần nữa.
  * Mở trang chi tiết của Workflow Execution mới.
  * Mở phần **Inputs and Results**.
  * Kiểm tra output.

* Lúc này:

  * Thay đổi code đã có hiệu lực.
  * Output phản ánh lời chào mới.

---

## Lưu ý quan trọng khi phát triển với Temporal

* Quên restart Worker sau khi sửa code là lỗi khá phổ biến với người mới học Temporal.

* Khi đã sửa code nhưng không thấy kết quả như mong đợi:

  * Một trong những việc đầu tiên nên thử là restart Worker.

* Ghi nhớ:

  * Sửa code Workflow thôi chưa đủ.
  * Cần restart Worker để Worker load version code mới.