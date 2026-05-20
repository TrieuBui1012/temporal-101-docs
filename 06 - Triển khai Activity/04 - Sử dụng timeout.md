# Sử dụng timeout phù hợp

* Khi học công nghệ mới, developer thường bắt đầu từ một ví dụ đã chạy được.

* Sau đó sẽ:

  * Chỉnh sửa từng chút.
  * Chạy thử.
  * Quan sát kết quả.

* Ngay cả khi đã quen với công nghệ, đôi khi bắt đầu project mới bằng cách copy code có sẵn vẫn nhanh hơn.

* Có thể copy từ:

  * Code cũ.
  * Sample code.
  * Documentation.

* Cách này giúp tiết kiệm thời gian trong development.

* Tuy nhiên, có thể gây lỗi trong production nếu requirements thực tế khác với ví dụ ban đầu.

* Với Temporal, vấn đề này thường xảy ra khi developer:

  * Copy Workflow code hoặc Activity code từ ví dụ.
  * Nhưng quên chỉnh lại Timeout values cho đúng use case thực tế.

---

## Ví dụ về Start-to-Close Timeout

* `Start-to-Close Timeout` là khoảng thời gian cho phép một Activity Task được thực thi.

* Timeout này nên được set dài hơn một chút so với thời gian tối đa bạn nghĩ Activity cần để hoàn thành thành công.

* Ví dụ:

  * Với Activity trong Hello World cơ bản.
  * Activity chỉ trả về greeting trong một phần nhỏ của giây.
  * `Start-to-Close Timeout` là 5 giây có thể phù hợp.

```go
// Start-to-Close Timeout should be set a little longer than the maximum
// length of time you expect for the Activity to complete successfully
options := workflow.ActivityOptions{
    StartToCloseTimeout: time.Second * 5,
}
ctx = workflow.WithActivityOptions(ctx, options)

var result string
err := workflow.ExecuteActivity(ctx, MyActivity, input).Get(ctx, &result)
```

---

## Khi Activity thực tế chạy lâu hơn ví dụ

* Nếu bạn thay đổi Activity để làm các việc như:

  * Gọi remote service.
  * Xử lý file.
  * Query database.

* Thì execution thường sẽ mất nhiều thời gian hơn đáng kể.

* Nếu không tăng timeout lớn hơn expected execution time:

  * Activity rất có thể bị timeout.

---

## Không nên set timeout quá ngắn hoặc quá dài

* Timeout quá ngắn:

  * Activity chưa kịp hoàn thành đã bị xem là timeout.
  * Gây lỗi không cần thiết.

* Timeout quá dài:

  * Cũng không tốt.

* Lý do:

  * `Start-to-Close Timeout` là cách Temporal phát hiện Worker crash.

* Nếu timeout quá dài:

  * Temporal mất nhiều thời gian hơn để phát hiện Worker đã crash.
  * Quá trình recovery bị trì hoãn.
  * Throughput tổng thể bị giảm.

* Nguyên tắc:

  * Set `Start-to-Close Timeout` dài hơn một chút so với lần execution thành công chậm nhất mà bạn kỳ vọng cho Activity.

---

## Một số timeout khác

Trong **Temporal Activity**, có 4 loại timeout chính:

| Timeout                       | Ý nghĩa                                                                            | Áp dụng cho                       | Thường dùng để                                   |
| ----------------------------- | ---------------------------------------------------------------------------------- | --------------------------------- | ------------------------------------------------ |
| **Schedule-To-Start Timeout** | Thời gian tối đa từ lúc Activity Task được schedule đến khi có Worker bắt đầu chạy | Mỗi Activity Task attempt         | Phát hiện Worker không poll kịp / thiếu Worker   |
| **Start-To-Close Timeout**    | Thời gian tối đa cho **một lần chạy** Activity sau khi Worker đã nhận task         | Mỗi attempt                       | Phát hiện Worker crash hoặc Activity bị treo     |
| **Schedule-To-Close Timeout** | Thời gian tối đa cho **toàn bộ Activity Execution**, tính cả retry                 | Toàn bộ Activity, bao gồm retries | Giới hạn tổng thời gian Activity được phép chạy  |
| **Heartbeat Timeout**         | Thời gian tối đa giữa hai heartbeat liên tiếp từ Activity                          | Long-running Activity             | Phát hiện sớm Activity dài bị chết / mất kết nối |

Temporal docs có nói Activity phải set **ít nhất một trong hai**: `Start-To-Close` hoặc `Schedule-To-Close`, và Temporal khuyến nghị nên set `Start-To-Close Timeout`. 

Ví dụ dễ hiểu:

```text
Workflow schedule Activity
        |
        |--- Schedule-To-Start ---| Worker bắt đầu chạy
                                  |
                                  |--- Start-To-Close ---| Activity attempt xong
```

Nếu có retry:

```text
Schedule Activity
   |
   | attempt 1: Start-To-Close timeout
   | retry
   | attempt 2: Start-To-Close timeout
   | retry
   | attempt 3: success
   |
Schedule-To-Close bao toàn bộ đoạn này
```

**Cách chọn thực tế:**

Với Activity ngắn, thường set:

```ts
startToCloseTimeout: '30 seconds'
```

Với Activity có retry, nên thêm tổng deadline:

```ts
startToCloseTimeout: '30 seconds'
scheduleToCloseTimeout: '5 minutes'
```

Với Activity chạy lâu, ví dụ xử lý file lớn, crawl dữ liệu, batch job:

```ts
startToCloseTimeout: '2 hours',
heartbeatTimeout: '30 seconds'
```

và trong Activity phải gửi heartbeat định kỳ. Heartbeat Timeout giúp Temporal phát hiện sớm Activity bị chết thay vì phải chờ hết `Start-To-Close`.

**Rule of thumb:**
Set `Start-To-Close` cho hầu hết Activity. Dùng `Schedule-To-Close` để giới hạn tổng thời gian bao gồm retry. Dùng `Heartbeat Timeout` cho Activity chạy lâu. Hạn chế dùng `Schedule-To-Start` trừ khi bạn thật sự muốn fail khi Worker không nhận task đủ nhanh.