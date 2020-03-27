`Tsing`只有事件的概念，事件触发后如何处理则由开发者自行决定。

本示例演示使用`uber-go/zap`做为日志记录器将打印事件信息。

#
```Go
package main

import (
    "github.com/dxvgef/tsing"
    "go.uber.org/zap"
    "net/http"
)

func main()  {
    //zap记录器的实例
    var logger *zap.Logger
    logger, _ = zap.NewDevelopment()

    var app = tsing.New()
    //注册事件处理器
    app.Event.Handler = func(event *tsing.Event) {
        event.ResponseWriter.WriteHeader(event.Status)
        event.ResponseWriter.Write([]byte(event.Message))
        logger.Error(
            event.Message.Error(),
            zap.Int("status", event.Status),
            zap.String("method", event.Request.Method),
            zap.String("uri", event.Request.RequestURI),
            zap.Strings("trace", event.Trace),
        )
    }

    if err := http.ListenAndServe(":8080", app); err != nil {
        log.Fatal(err.Error())
    }
}
```