使用`dxvgef/session`包，实现Session功能：

```Go
package main

import (
    "github.com/dxvgef/tsing"
    "net/http"
    "log"
    "github.com/dxvgef/sessions"
    "time"
)

//session管理器实例
var SessionManager sessions.SessionManager

func main()  {
    var err error

    //设置参数并获得session管理器实例
    SessionManager, err = sessions.NewSessions(sessions.Config{
        CookieName:     "sessionid",
        HttpOnly:       true,
        Path:           "/",
        MaxAge:         120,
        IdleTime:       time.Duration(20) * time.Minute,
        Secure:         false,
        RedisAddr:      "127.0.0.1:6379",
        RedisDB:        0,
        RedisPassword:  "",
        RedisKeyPrefix: "sess",
        Key:            "key",
    })
    if err != nil {
        log.Println(err.Error())
        return
    }

    var app = tsing.New(&tsing.Config{})
    // 在/admin路由组里传入session处理器
    adminRouter := app.GROUP("/admin", func(ctx *tsing.Context) error {
        //更新session空闲时间
        err := SessionManager.UpdateIdleTime(ctx.Request, ctx.ResponseWriter)
        if err != nil {
            return ctx.Source(err)
        }
        return nil
    })
    // 在路由组中定义GET路由测试session读写
    adminRouter.GET("/", func(ctx *tsing.Context) error {
        //使用session
        session, err := SessionManager.UseSession(ctx.Request, ctx.ResponseWriter)
        if err != nil {
            return ctx.Source(err)
        }

        //在session中写入数据
        if err := session.Set("test", "ok"); err != nil {
            return ctx.Source(err)
        }

        //从session中读取数据
        if test, err := session.Get("test").String(); err != nil {
            return ctx.Source(err)
        }

        log.Println(test)

        return nil
    })

    if err := http.ListenAndServe(":8080", app); err != nil {
        log.Fatal(err.Error())
    }
}
```
