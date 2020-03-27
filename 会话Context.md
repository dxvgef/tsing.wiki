每当`Tsing`的路由匹配到了HTTP客户端请求，都会创建一个`tsing.Context`用来代表一个会话，它包含了客户端的信息和交互的方法。

注意：同一个会话不管执行了多少个路由处理器，都是在传递同一个`tsing.Context`。

`tsing.Context`封装了以下属性及方法：

属性：
- `Request`：`*http.Request`，记录了客户端的信息
- `ResponseWriter`：`http.ResposerWriter`，用于响应数据给客户端

客户端相关方法：
- `PathParms`： 获得所有路径参数，其中有`Get`和`Value`方法是获取单个参数
- `QueryValues()`：获得所有`GET`参数
- `Query()`：获得单个`GET`参数，并返回参数是否存在的结果
- `QueryValue()`：获得单个`GET`参数值的字符串类型
- `PostValues()`：获得所有`POST/PUT/PATCH`参数
- `Post()`：获得单个`POST/PUT/PATCH`参数值，并返回参数是否存在的结果
- `PostValue()`：获得单个`POST/PUT/PATCH`参数值的字符串类型
- `FormValues()`：获得所有HTTP方法的参数
- `Form()`：获得单个所有HTTP方法的参数值，并返回参数是否存在的结果
- `FormValue()`：获得单个所有HTTP方法的参数值的字符串类型
- `RemoteIP()`：获得客户端IP地址
- `Redirect()`：发送HTTP重定向的响应

流程控制相关方法：
- `SetValue()`：在`Context`中设置值
- `GetValue()`：从`Context`中读取值
- `Abort()`：停止处理器链式执行
- `IsAborted()`：是否已停止链式执行

事件相关方法：
- `Source()`：触发一个来源为当前行的`500`事件，前题是方法的入参不为`nil`