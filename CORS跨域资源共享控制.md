## CORS功能启用及参数配置
`Tsing`能自动用`204`状态码响应`OPTIONS`方法的跨域复杂请求
```Go
tsing.New(tsing.Config{
    CORS: true, // 启用自动处理CORS功能

})
```