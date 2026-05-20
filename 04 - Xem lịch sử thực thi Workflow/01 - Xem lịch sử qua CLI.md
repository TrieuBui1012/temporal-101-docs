# Xem lịch sử thực thi Workflow qua CLI

## Viewing Workflow History with the CLI

* Temporal Service lưu lại **lịch sử chi tiết** của từng Workflow Execution.

* Đây là một lợi ích lớn khi dùng Temporal Platform:

  * Giúp hiểu điều gì đang xảy ra trong ứng dụng.
  * Theo dõi được Workflow đang chạy.
  * Kiểm tra được Workflow đã chạy gần đây.
  * Hữu ích cho debug và quan sát hệ thống.

---

## Lệnh xem Workflow History cơ bản

```bash
$ temporal workflow show --workflow-id my-first-workflow
```

* Lệnh trên dùng để xem lịch sử đơn giản của một Workflow Execution.

### Interpreting Command Output

* Khi chạy lệnh trên, Temporal CLI sẽ trả về danh sách các event đã xảy ra trong quá trình Workflow thực thi.

```text
Output

Progress:
  ID           Time                     Type
    1  2025-03-10T17:38:31Z  WorkflowExecutionStarted
    2  2025-03-10T17:38:31Z  WorkflowTaskScheduled
    3  2025-03-10T17:38:31Z  WorkflowTaskStarted
    4  2025-03-10T17:38:31Z  WorkflowTaskCompleted
    5  2025-03-10T17:38:31Z  WorkflowExecutionCompleted

Results:
  Status          COMPLETED
  Result          "Hello Donna!"
  ResultEncoding  json/plain
```

* Workflow Execution này có:

  * 5 event trong Event History.
  * Trạng thái thực thi.
  * Output/kết quả trả về.

* Các Event này sẽ được học kỹ hơn ở phần sau.

---

## Xem lịch sử chi tiết hơn

* Dùng thêm option `--detailed` để xem nhiều thông tin hơn về từng event.

```bash
temporal workflow show \
    --workflow-id my-first-workflow \
    --detailed
```

```text
Output

Progress:
--------------- [1] WorkflowExecutionStarted ---------------
attempt: 1
eventTime: 2025-03-10T17:38:31.755758Z
firstExecutionRunId: 69205cb9-6602-4224-80ed-b5ff9a6d7346
firstWorkflowTaskBackoff: 0s
identity: temporal-cli:tom@tomslaptop.temporal.io
input[0]: Donna
originalExecutionRunId: 69205cb9-6602-4224-80ed-b5ff9a6d7346
taskId: 1048587
taskQueue.kind: TASK_QUEUE_KIND_NORMAL
taskQueue.name: greeting-tasks
workflowExecutionTimeout: 0s
workflowId: my-first-workflow
workflowRunTimeout: 0s
workflowTaskTimeout: 10s
workflowType.name: GreetSomeone

--------------- [2] WorkflowTaskScheduled ---------------
attempt: 1
eventTime: 2025-03-10T17:38:31.755812Z
startToCloseTimeout: 10s
taskId: 1048588
taskQueue.kind: TASK_QUEUE_KIND_NORMAL
taskQueue.name: greeting-tasks

--------------- [3] WorkflowTaskStarted ---------------
eventTime: 2025-03-10T17:38:31.757841Z
historySizeBytes: 306
identity: 54755@tomslaptop.temporal.io@
requestId: 2a0ee2c1-4728-42d0-aa01-202349a5b281
scheduledEventId: 2
taskId: 1048593
workerVersion.buildId: 2021d3a95fec040f591d1a7abec4877e

--------------- [4] WorkflowTaskCompleted ---------------
eventTime: 2025-03-10T17:38:31.761103Z
identity: 54755@tomslaptop.temporal.io@
scheduledEventId: 2
sdkMetadata.langUsedFlags[0]: 3
sdkMetadata.sdkName: temporal-go
sdkMetadata.sdkVersion: 1.26.0
startedEventId: 3
taskId: 1048597
workerVersion.buildId: 2021d3a95fec040f591d1a7abec4877e

--------------- [5] WorkflowExecutionCompleted ---------------
eventTime: 2025-03-10T17:38:31.761194Z
result[0]: Hello Donna!
taskId: 1048598
workflowTaskCompletedEventId: 4

Results:
  Status          COMPLETED
  Result          "Hello Donna!"
  ResultEncoding  json/plain
```

* Output chi tiết vẫn gồm các event giống output cơ bản.
* Khác biệt là mỗi event có thêm nhiều metadata và context hơn.
* Từ output này có thể rút ra nhiều thông tin hữu ích khi debug.

### Cách đọc các event quan trọng

* Event đầu tiên cho biết:

  * Workflow Type là `GreetSomeone`.
  * Task Queue là `greeting-tasks`.
  * Input truyền vào là `Donna`.
  * Các timeout setting được dùng cho Workflow Execution.

* Ba event tiếp theo cho thấy:

  * Temporal Service đã schedule một Workflow Task.
  * Worker đã start task đó.
  * Worker đã complete task đó.

* Event cuối cùng xác nhận:

  * Workflow Execution đã hoàn tất.
  * Workflow trả về kết quả `Hello Donna!`.