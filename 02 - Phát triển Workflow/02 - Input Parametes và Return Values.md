# Input Parameters và Return Values

## Input Parameters và Return Values

* Temporal lưu thông tin về các **Workflow Execution** hiện tại và trong quá khứ.

* Nhờ vậy, có thể dùng **Temporal Web UI** để xem lại chi tiết execution khi cần debug hoặc điều tra lỗi.

* Việc Temporal lưu lại input/output ảnh hưởng trực tiếp đến cách thiết kế **Workflow Definition**.

## Giá trị phải Serializable

* Để Temporal có thể lưu input và output của Workflow, dữ liệu trong:

  * Input parameters
  * Return values

  phải là dữ liệu **serializable**.

* **Serializable** nghĩa là dữ liệu có thể được chuyển thành format lưu trữ hoặc truyền qua network.

* Mặc định, Temporal có thể xử lý:

  * `null`
  * Binary values
  * Dữ liệu serialize được bằng JSON
  * Dữ liệu serialize được bằng Protocol Buffers

### Các kiểu dữ liệu thường dùng

* Hầu hết các kiểu dữ liệu phổ biến trong function đều được Temporal xử lý tự động.

* Ví dụ:

  * Integer
  * Floating point number
  * Boolean
  * String
  * Struct được tạo từ các kiểu dữ liệu serializable

* Các kiểu này phù hợp để dùng làm input parameter hoặc return value của Workflow.

### Các kiểu dữ liệu không được dùng

* Một số kiểu dữ liệu không phù hợp vì không thể serialize an toàn.

* Không nên dùng làm input hoặc output của Workflow:

  * Channel
  * Function
  * Unsafe pointer

* Các kiểu này bị cấm vì Temporal cần lưu và phục hồi trạng thái workflow một cách bền vững.

## Data Confidentiality

* Input parameters và return values được lưu trong **Event History** của Workflow Execution.

* Nếu dữ liệu có tính nhạy cảm, cần chú ý đến bảo mật.

* Có thể tạo **custom Data Converter** để:

  * Encrypt dữ liệu trước khi đi vào Temporal Cluster.
  * Decrypt dữ liệu khi dữ liệu đi ra khỏi Temporal Cluster.

* Cách này giúp giữ bí mật dữ liệu nhạy cảm trong input/output của application.

* Custom Data Converter là chủ đề nâng cao, không nằm trong phạm vi Temporal 101: https://docs.temporal.io/default-custom-data-converters#default-data-converter.

## Tránh truyền dữ liệu quá lớn

* Event History chứa input và output của Workflow.

* Dữ liệu này cũng được gửi qua network từ application đến Temporal Cluster.

* Truyền dữ liệu quá lớn có thể làm giảm hiệu năng.

* Nên giới hạn lượng dữ liệu truyền vào và trả ra từ Workflow.

### Ví dụ với xử lý audio file

* Nếu Workflow dùng để convert audio file từ format này sang format khác, không nên truyền toàn bộ nội dung file vào Workflow.

* Cách tốt hơn:

  * Truyền path của file.
  * Hoặc truyền URL của file.

* Workflow có thể dùng path/URL đó để tìm và xử lý file khi cần.

### Giới hạn của Temporal Server

* Temporal Server có các giới hạn để tránh lỗi do gửi hoặc lưu quá nhiều dữ liệu.

* Khi vượt ngưỡng, Temporal Server có thể:

  * Emit warning.
  * Emit error.

* Mức cảnh báo hoặc lỗi phụ thuộc vào độ nghiêm trọng của việc vượt giới hạn.

* Tài liệu Temporal có trang riêng mô tả chi tiết các limit này: https://docs.temporal.io/kb/temporal-platform-limits-sheet.