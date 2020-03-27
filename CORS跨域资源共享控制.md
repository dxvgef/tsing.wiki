## CORS处理函数
```Go
// CORS配置
type CORSconfig struct {
    AllowOrigins     []string
    ExposeHeaders    []string
    AllowCredentials bool
    AllowMethods     []string
    AllowHeaders     []string
}

// CORS处理器
func CORSHandler(config *CORSconfig) tsing.Handler {
    return func(ctx *tsing.Context) error {
        if config.AllowOrigins != nil {
            if config.AllowMethods[0] == "*" {
                ctx.ResponseWriter.Header().Set("Access-Control-Allow-Origin", "*")
            } else {
                ctx.ResponseWriter.Header().Set("Access-Control-Allow-Origin", strings.Join(config.AllowOrigins, ","))
            }
        }
        if config.AllowMethods != nil {
            if config.AllowMethods[0] == "*" {
                ctx.ResponseWriter.Header().Set("Access-Control-Allow-Methods", "*")
            } else {
                ctx.ResponseWriter.Header().Set("Access-Control-Allow-Methods", strings.Join(config.AllowMethods, ","))
            }
        }
        if config.AllowHeaders != nil {
            if config.AllowHeaders[0] == "*" {
                ctx.ResponseWriter.Header().Set("Access-Control-Allow-Headers", "*")
            } else {
                ctx.ResponseWriter.Header().Set("Access-Control-Allow-Headers", strings.Join(config.AllowHeaders, ","))
            }
        }
        if config.ExposeHeaders != nil {
            if config.ExposeHeaders[0] == "*" {
                ctx.ResponseWriter.Header().Set("Access-Control-Expose-Headers", "*")
            } else {
                ctx.ResponseWriter.Header().Set("Access-Control-Expose-Headers", strings.Join(config.ExposeHeaders, ","))
            }
        }
        if config.ExposeHeaders != nil {
            if config.ExposeHeaders[0] == "*" {
                ctx.ResponseWriter.Header().Set("Access-Control-Expose-Headers", "*")
            } else {
                ctx.ResponseWriter.Header().Set("Access-Control-Expose-Headers", strings.Join(config.ExposeHeaders, ","))
            }
        }
        if config.AllowCredentials == true {
            ctx.ResponseWriter.Header().Set("Access-Control-Allow-Credentials", "true")
        }

        return nil
    }
}
```

## 使用CORS处理器
```Go
var app = tsing.New(&tsing.Config{})

// 定义CORS的配置
var corsConfig CORSconfig
corsConfig.AllowOrigins=[]string{"*"}
corsConfig.AllowMethods=[]string{"*"}
corsConfig.AllowHeaders=[]string{"*"}
corsConfig.AllowCredentials=true
corsConfig.ExposeHeaders=[]string{"*"}

// 注册全局的处理器
app.Append(CORSHandler(&corsConfig))
```