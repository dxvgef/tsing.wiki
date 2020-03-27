直接使用`context`标准包来实现优雅关闭，示例如下：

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

// 创建一个chan来监听退出信号
quit := make(chan os.Signal)
signal.Notify(quit, os.Interrupt)
<-quit

// 创建一个有生命周期的context
ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
defer cancel()

if err := svr.Shutdown(ctx); err != nil {
    log.Fatal(err.Error())
}
```