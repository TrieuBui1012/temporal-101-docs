# Activity là gì?

* Workflow code phải có tính **deterministic**:

  * Cùng input thì luôn phải tạo ra cùng output.
  * Không nên phụ thuộc vào yếu tố bên ngoài.

* Vì vậy, Workflow code không nên trực tiếp:

  * Truy cập file.
  * Truy cập network resources.
  * Gọi LLMs.
  * Gọi AI services.
  * Thực hiện các thao tác có thể trả về kết quả khác nhau mỗi lần gọi.

* Tuy nhiên, business logic thực tế thường cần làm những việc này.

* Trong Temporal, **Activities** được dùng để đóng gói các phần business logic dễ lỗi hoặc có tính non-deterministic.

* Khác với Workflow Definition:

  * Activity Definition không bắt buộc phải deterministic.

* Nguyên tắc chung:

  * Bất kỳ operation nào có khả năng thất bại nên được đặt trong Activity.
  * Không nên đặt trực tiếp trong Workflow.

* Activities vẫn được thực thi như một phần của Workflow Execution.

* Điểm quan trọng:

  * Nếu Activity fail, Temporal có thể retry Activity đó.

* Lợi ích:

  * Không cần chạy lại toàn bộ Workflow.
  * Chỉ retry phần bị lỗi.
  * Workflow tiếp tục chạy sau khi Activity hoàn thành thành công.

---

## Định nghĩa Activity

* Giống như Workflow Definition, Activity Definition cũng là một Go function có thể export.

* Activity Definition tuân theo các quy tắc tương tự Workflow Definition về:

  * Input parameters.
  * Return values.
  * Các type được phép sử dụng.

* Function phải return một giá trị kiểu `Error`.

* Function cũng có thể return thêm một giá trị khác thuộc type hợp lệ.

* Ví dụ type hợp lệ:

  * Những thứ có thể convert sang JSON.

* Ví dụ type không phù hợp:

  * Channels.
  * Unsafe pointers.

* Temporal không bắt buộc Activity phải được đặt tên theo một quy tắc cụ thể.

* Bạn có thể đặt Activity Definition:

  * Trong cùng source file với Workflow Definition.
  * Hoặc trong một source file khác.

* Temporal không bắt buộc parameter đầu tiên của Activity Definition phải là một type cụ thể.

* Tuy nhiên, nên dùng `context.Context` làm parameter đầu tiên.

* Lý do:

  * Giúp tận dụng các tính năng bổ sung.
  * Ví dụ: heartbeating để cải thiện failure detection cho long-running Activities.

* Dù hiện tại chưa cần dùng các tính năng nâng cao này:

  * Nên tạo thói quen thêm `context.Context` làm parameter đầu tiên.
  * Sau này sẽ dễ dùng các advanced features hơn.

---

## Ví dụ Activity Definition

* Code dưới đây là một Activity Definition tương tự cái sẽ dùng trong bài thực hành sắp tới.

* Giống Workflow Definition đã chạy trước đó:

  * Nhận input là `name` kiểu `string`.
  * Trả về output là greeting tùy chỉnh kiểu `string`.

* Điểm khác biệt:

  * Activity này gọi một microservice qua HTTP.
  * Microservice trả về lời chào bằng tiếng Tây Ban Nha.
  * Tên được truyền vào URL.
  * Greeting được lấy từ body của response.

```go
package serviceworkflow

import (
        "context"
        "errors"
        "fmt"
        "io/ioutil"
        "net/http"
        "net/url"
)

func GreetInSpanish(ctx context.Context, name string) (string, error) {
        base := "http://localhost:9999/get-spanish-greeting?name=%s"
        url := fmt.Sprintf(base, url.QueryEscape(name))

        resp, err := http.Get(url)
        if err != nil {
                return "", err
        }
        defer resp.Body.Close()

        body, err := ioutil.ReadAll(resp.Body)
        if err != nil {
                return "", err
        }

        translation := string(body)
        status := resp.StatusCode
        if status >= 400 {
                message := fmt.Sprintf("HTTP Error %d: %s", status, translation)
                return "", errors.New(message)
        }

        return translation, nil
}
```
