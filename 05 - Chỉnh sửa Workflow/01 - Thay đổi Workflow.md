# Thay đổi Workflow

* **Backward compatibility** là một yếu tố quan trọng trong Temporal.

* Một Workflow Definition có thể được thực thi:

  * Hàng trăm lần.
  * Hàng nghìn lần.
  * Thậm chí hàng triệu lần.

* Nếu execution bị lỗi:

  * Temporal sẽ dựng lại trạng thái Workflow trước khi lỗi xảy ra.
  * Sau đó tiếp tục chạy Workflow từ trạng thái đó.

* Cơ chế này ảnh hưởng đến cách bạn:

  * Phát triển Workflow Definition.
  * Bảo trì Workflow Definition.
  * Thay đổi Workflow Definition theo thời gian. 

---

## Tham số đầu vào và giá trị trả về

* Nhìn chung, nên tránh thay đổi:

  * Số lượng input parameters.
  * Kiểu dữ liệu của input parameters.
  * Số lượng return values.
  * Kiểu dữ liệu của return values.

* Temporal khuyến nghị Workflow Function nên nhận **một input parameter duy nhất**.

* Input parameter đó nên là một `struct`, thay vì nhiều input parameters riêng lẻ.

* Lý do:

  * Thay đổi các field bên trong `struct` không làm thay đổi type của chính `struct`.
  * Đây là cách giúp code có thể phát triển tiếp mà vẫn giữ backward compatibility.

* Lưu ý:

  * Các ví dụ trong course này không làm theo khuyến nghị trên.
  * Đây là lựa chọn có chủ đích để giảm độ phức tạp.
  * Mục tiêu là giúp người mới học Go dễ theo dõi hơn.

* Tuy nhiên, pattern dùng `struct` sẽ xuất hiện trong các Temporal tutorials viết bằng Go.

---

## Tính tất định

* Temporal thường được dùng để quản lý các công việc **non-deterministic**, ví dụ:

  * Gọi microservices.
  * Gọi LLMs.

* Tuy nhiên, **Workflow Definition** phải là phần code **deterministic** dùng để điều phối các công việc đó.

* Có thể hiểu đơn giản về determinism như sau:

  * Cùng một Workflow.
  * Cùng một input.
  * Thì mỗi lần execution phải tạo ra cùng một output.

* Vì vậy, không nên làm các việc như:

  * Dùng random numbers trực tiếp trong Workflow code.
  * Viết logic khiến kết quả thay đổi không kiểm soát được.

---

## Còn các thao tác không tất định thì sao?

* Yêu cầu determinism chỉ áp dụng cho **Workflow orchestration logic**.

* Hầu hết những thao tác tương tác với thế giới bên ngoài đều là non-deterministic, ví dụ:

  * Calling LLM APIs or invoking AI tools

  * Querying databases

  * Reading or writing files

  * Making HTTP requests to external services

* Temporal application vẫn có thể xử lý các thao tác này.

* Cách làm đúng:

  * Đưa code non-deterministic vào một function riêng gọi là **Activity**.
  * Sau đó reference Activity đó trong Workflow code.

* Activity:

  * Chạy bên ngoài Workflow replay path.
  * Được Temporal retry một cách reliable.

* Bạn sẽ học và bắt đầu dùng Activities ở chương tiếp theo.

---

## Điều này có nghĩa Temporal không dùng được cho AI không?

* Không — ngược lại.

* Workflow determinism chính là lý do Temporal rất phù hợp với AI applications.

* Với AI applications:

  * LLM calls được đưa vào Activities.
  * Tool use được đưa vào Activities.
  * Agent steps được đưa vào Activities.

* Workflow chịu trách nhiệm orchestrate thứ tự thực hiện.

* Temporal sẽ persist từng bước, nên agent có thể:

  * Recover sau crash.
  * Retry failed LLM calls.
  * Resume long-running tasks mà không mất state.

* Sự tách biệt giữa:

  * Deterministic Workflows.
  * Non-deterministic Activities.

* Đây là điều giúp Temporal cung cấp **Durable Execution**.

---

## Quản lý phiên bản

* Workflow Executions trong Temporal có thể chạy rất lâu:

  * Vài tháng.
  * Thậm chí vài năm.

* Vì vậy, đôi khi cần thay đổi lớn Workflow Definition trong khi một Workflow Execution vẫn đang chạy.

* Ví dụ:

  * Ban đầu Workflow gửi email khi đơn hàng được shipped.
  * Sau đó bạn muốn Workflow gửi cả email và text message.

* **Versioning** là tính năng giúp quản lý các thay đổi code một cách an toàn.

* Với Versioning:

  * New executions dùng code mới.
  * Existing executions tiếp tục chạy code cũ.

* Versioning đặc biệt hữu ích khi thay đổi code tạo ra **non-deterministic change**.

* Non-deterministic change ở đây là thay đổi làm đổi thứ tự execution trong một Workflow Execution đang chạy.

* Temporal SDK cho phép:

  * Theo dõi version.
  * Quản lý version.
  * Cho execution cũ dùng code gốc.
  * Cho execution mới dùng code đã thay đổi.

* Có thể dùng tính năng `"Versioning"` của SDK để xác định khi nào một non-deterministic change được đưa vào.