Tsing只有事件的概念，事件触发后如何处理则由开发者自行决定，例如使用`uber-go/zap`这个包记录`404、405、500`事件：
#
```Go
package main

import (
	"github.com/dxvgef/tsing"
	"go.uber.org/zap"
	"net/http"
	"log"
)

//zap记录器的实例
var Logger *zap.Logger

func main()  {
	var dispatcher = tsing.New()

	Logger, _ = zap.NewDevelopment()

	//注册事件处理器
	dispatcher.Event.Handler = func(event tsing.Event) {
		event.ResponseWriter.WriteHeader(event.Status)
		event.ResponseWriter.Write([]byte(event.Message))
		Logger.Error(
			event.Message.Error(),
			zap.Int("status", event.Status),
			zap.String("method", event.Request.Method),
			zap.String("uri", event.Request.RequestURI),
			zap.Strings("trace", event.Trace),
		)
	}

	if err := http.ListenAndServe(":8080", dispatcher); err != nil {
		log.Fatal(err.Error())
	}
}
```