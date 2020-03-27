`dxvgef/token`包仿照JWT实现了一种Token算法，以下是与`Tsing`整合的示例：

```Go
package main

import (
    "github.com/dxvgef/tsing"
    "net/http"
    "log"
    "github.com/dxvgef/token"
)

// 定义token的结构体
type TokenClaims struct {
    UserID int64
    token.ClaimsAttr
}

// 签名密钥
const key string = "secret"

func main()  {
    // 定义claims
    var claims TokenClaims
    claims.UserID = 123
    
    // 生成一个测试用的token
    tokenStr, err := token.NewString(claims, key)
    if err != nil {
        log.Println(err.Error())
        return
    }
    log.Println("测试Token:"+tokenStr)

    var app = tsing.New()

    // 在/admin路由组里定义token验证处理器
    adminRouter := app.GROUP("/admin", func(ctx *tsing.Context) error {
        // 解析token字符串，得到token对象
        tk, err := token.Parse(tokenStr, &TokenClaims{}, key)
        if err != nil {
            return ctx.Source(err)
        }

        // 将claims断言成*token.TokenClaims类型
        claims := tk.Claims.(*TokenClaims)

        // 检查token是否有效
        if !claims.Valid() {
            ctx.ResponseWriter.WriteHeader(401)
            ctx.ResponseWriter.Write([]byte("token无效"))

            // 中断处理器链式执行
            ctx.Abort()
            return nil
        }

        return nil
    })

    //在路由组中定义GET路由测试token验证
    adminRouter.GET("/", func(ctx *tsing.Context) error {
        log.Println("Token通过验证，执行了路由处理器")
        return nil
    })

    if err := http.ListenAndServe(":8080", app); err != nil {
        log.Fatal(err.Error())
    }}
```