# Đăng ký Activities

* Trước đó, bạn đã biết rằng cần **register Workflows** khi khởi tạo Worker.

* Với Activities, bạn cũng cần làm một bước tương tự.

* Quy trình đăng ký Activity gần như giống hệt đăng ký Workflow.

* Điểm khác biệt duy nhất:

  * Function được gọi để đăng ký Activity có tên khác với function dùng để đăng ký Workflow.

---

## Ví dụ đăng ký Activity

* Code khởi tạo Worker bên dưới minh họa cách register một Activity.

* `app.GreetInSpanish` là reference đến fully-qualified name của function định nghĩa Activity.

* Ngoài dòng đăng ký Activity mới, phần code còn lại giống với code khởi tạo Worker ở bài thực hành trước.

```go
func main() {
        c, err := client.Dial(client.Options{})
        if err != nil {
                log.Fatalln("Unable to create client", err)
        }
        defer c.Close()

        w := worker.New(c, "greeting-tasks", worker.Options{})

        w.RegisterWorkflow(app.GreetSomeone)
        w.RegisterActivity(app.GreetInSpanish)

        err = w.Run(worker.InterruptCh())
        if err != nil {
                log.Fatalln("Unable to start worker", err)
        }
}
```
