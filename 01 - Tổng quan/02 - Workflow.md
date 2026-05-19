# Workflow là gì?

## Workflow là gì?

* **Workflow** là một chuỗi các bước được thực hiện theo một trình tự nhất định.

* Trong Temporal, các bước của workflow được định nghĩa bằng code.

* Phần code mô tả workflow được gọi là **Workflow Definition**.

* Khi Workflow Definition được chạy, nó tạo ra một phiên thực thi cụ thể gọi là **Workflow Execution**.

## Ví dụ về workflow trong thực tế

* Đăng ký một dịch vụ giải trí.

* Mua vé concert.

* Đặt kỳ nghỉ / đặt tour du lịch.

* Gọi pizza.

* Gửi báo cáo chi phí.

* Các quy trình này đều có điểm chung: gồm nhiều bước nối tiếp nhau, có trạng thái, có thể thành công hoặc thất bại ở từng bước.

## Ví dụ Workflow: Expense Report

* **Expense Report** là quy trình gửi báo cáo chi phí để được hoàn tiền.

* Quy trình cơ bản:

  * Nhân viên tạo báo cáo chi phí.
  * Mô tả các khoản đã mua.
  * Đính kèm hóa đơn nếu cần.
  * Gửi báo cáo để xét duyệt.
  * Manager xem xét báo cáo.
  * Nếu bị từ chối, nhân viên nhận thông báo để chỉnh sửa và gửi lại.
  * Nếu được duyệt, bộ phận kế toán xử lý hoàn tiền.
  * Tiền được hoàn qua check hoặc chuyển khoản.
  * Nhân viên được thông báo sau khi hoàn tiền.
  * Báo cáo được lưu trữ để phục vụ audit sau này.

![Expense Report](./img/expense-report-workflow-diagram.png)

### Đặc điểm của workflow này

* Đây có thể là một quy trình **chạy trong thời gian dài**.

* Tùy tổ chức và số cấp phê duyệt, toàn bộ quy trình có thể kéo dài vài ngày, vài tuần hoặc lâu hơn.

* Workflow có **conditional logic**:

  * Nếu báo cáo được duyệt → chuyển sang bước hoàn tiền.
  * Nếu báo cáo bị từ chối → gửi thông báo yêu cầu chỉnh sửa và gửi lại.

* Workflow có thể chứa **cycle / vòng lặp**:

  * Báo cáo bị từ chối.
  * Nhân viên sửa lại.
  * Gửi lại.
  * Manager review lại.

* Workflow có nhiều điểm tương tác với con người:

  * Nhân viên
  * Manager
  * Bộ phận kế toán

* Workflow cũng tương tác với hệ thống bên ngoài:

  * Ngân hàng của công ty
  * Ngân hàng của nhân viên

## Ví dụ Workflow: Money Transfer

* Trong quy trình Expense Report, bước hoàn tiền có thể nhìn như một bước đơn giản.

* Thực tế, hoàn tiền là một workflow nhỏ hơn bên trong workflow lớn.

* Quy trình chuyển tiền gồm 2 bước chính:

  * Rút tiền từ tài khoản ngân hàng của công ty.
  * Nạp đúng số tiền đó vào tài khoản ngân hàng của nhân viên.

![Money Transfer](./img/money-transfer.png)

### Điều kiện quan trọng khi chuyển tiền

* Cả hai thao tác đều phải được thực hiện:

  * Rút tiền
  * Nạp tiền

* Mỗi thao tác phải được thực hiện **chính xác một lần**.

* Không được xảy ra các lỗi như:

  * Rút tiền nhưng chưa nạp tiền.
  * Nạp tiền nhiều lần.
  * Rút tiền nhiều lần.
  * Mất trạng thái giữa chừng.

### Money Transfer là distributed workflow

* Chuyển tiền thường liên quan đến nhiều tài khoản và nhiều hệ thống khác nhau.

* Các hệ thống này thường được gọi qua remote procedure calls hoặc API từ xa.

* Vì vậy, đây là một dạng **distributed system**.

* Distributed system có thể lỗi vì nhiều nguyên nhân:

  * Server bị lỗi.
  * Mất kết nối mạng.
  * Hệ thống ngân hàng phản hồi chậm.
  * Ứng dụng crash giữa chừng.

## Rủi ro nếu không có Temporal

* Nếu ứng dụng lỗi giữa bước rút tiền và nạp tiền, số dư tài khoản có thể bị sai.

* Nếu trạng thái hiện tại bị mất, khi restart ứng dụng có thể chạy lại từ đầu.

* Trường hợp nguy hiểm:

  * Tiền đã bị rút khỏi tài khoản công ty.
  * Ứng dụng crash trước khi nạp vào tài khoản nhân viên.
  * Khi chạy lại, hệ thống rút tiền thêm lần nữa thay vì tiếp tục bước nạp tiền.

* Developer phải tự xử lý các vấn đề như:

  * Phát hiện lỗi.
  * Retry an toàn.
  * Tránh chạy trùng thao tác.
  * Khôi phục đúng trạng thái.
  * Đảm bảo mỗi bước chỉ chạy đúng số lần cần thiết.

## Vai trò của Temporal

* Temporal giúp quản lý trạng thái workflow một cách bền vững.

* Khi có lỗi, workflow có thể tiếp tục từ đúng điểm đã dừng thay vì chạy lại từ đầu.

* Temporal giúp giảm gánh nặng xử lý lỗi trong distributed system.

* Với các quy trình quan trọng như chuyển tiền, Temporal giúp đảm bảo tính đúng đắn và độ tin cậy cao hơn.