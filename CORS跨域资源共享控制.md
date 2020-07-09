## CORS处理器代码
```Go
// CORS配置
type CORSconfig struct {
    AllowOrigins     string
    ExposeHeaders    string
    AllowMethods     string
    AllowHeaders     string
    AllowCredentials bool
}

// CORS处理器
func CORSHandler(config CORSconfig) tsing.Handler {
    return func(ctx *tsing.Context) error {
        ctx.ResponseWriter.Header().Set("Access-Control-Allow-Origin", config.AllowOrigins)
        ctx.ResponseWriter.Header().Set("Access-Control-Allow-Methods", config.AllowMethods)
        ctx.ResponseWriter.Header().Set("Access-Control-Allow-Headers", config.AllowHeaders)
        ctx.ResponseWriter.Header().Set("Access-Control-Expose-Headers", config.ExposeHeaders)
        ctx.ResponseWriter.Header().Set("Access-Control-Allow-Credentials", config.AllowCredentials)
        if ctx.Request.Method == "OPTIONS" {
            ctx.ResponseWriter.WriteHeader(http.StatusNoContent)
            ctx.Abort()
            return nil
        }
}
```

## 使用CORS处理器
```Go
// 设置CORS参数
var corsConfig CORSconfig
corsConfig.AllowOrigins="*"
corsConfig.AllowMethods="GET,POST,PUT,DELETE,OPTIONS,PATCH"
corsConfig.AllowHeaders="Access-Control-Allow-Headers,token,Origin,X-Requested-With,Content-Type,Accept,X-Token"
corsConfig.AllowCredentials=true
corsConfig.ExposeHeaders="*"

// 注册成全局处理器
var app = tsing.New(tsing.Config{})
app.Append(CORSHandler(corsConfig))
```