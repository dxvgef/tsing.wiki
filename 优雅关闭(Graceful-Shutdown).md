优雅关闭可以使HTTP服务进程在退出之前先只拒绝新连接，然后等待一段时间以便于现有连接的逻辑处理完成再退出程序。以下为实现示例：

```Go
app = tsing.New(&tsing.Config{})

//定义HTTP服务
svr := &http.Server{
    Addr:         ":8080",
    Handler:      app,
}

//在新协程中启动服务
go func() {
    if err := svr.ListenAndServe(); err != nil {
    log.Fatal(err.Error())
    }
}()

quit := make(chan os.Signal)
signal.Notify(quit, os.Interrupt)
<-quit

// context的生命周期就是关闭等待的时间
ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
defer cancel()

if err := svr.Shutdown(ctx); err != nil {
    log.Fatal(err.Error())
}
```