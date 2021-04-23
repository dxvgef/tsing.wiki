## CORS功能启用及参数配置
`Tsing`能自动用`204`状态码响应`OPTIONS`方法的跨域复杂请求
```Go
tsing.New(&tsing.Config{
    CORS: true, // 启用自动处理CORS功能，默认为false
    AllowOrigins: "" // 默认允许所有HTTP客户端来源
    ExposeHeaders: "*" // 默认值: "*"
    AllowMethods: "" // 默认值: "GET,POST,PUT,DELETE,OPTIONS,PATCH"
    AllowHeaders: "*" // 默认值: "*"
    AllowCredentials: true // 允许客户端请求携带Cookie数据，默认值:false
})
```