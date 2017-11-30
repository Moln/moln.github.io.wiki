接口设计HTTP传输的内容序列化格式, 需要与请求头/响应头中的 `Content-Type` 所设置的类型一致:

常用数据序列化类型有:

- `application/x-www-form-urlencoded`
- `application/json`
- `multipart/form-data`

### 常用的 URL序列化 内容格式示例

请求头内容类型: `application/x-www-form-urlencoded`

```
POST /action HTTP/1.1
Host: localhost
Content-Type: application/x-www-form-urlencoded
Accept: application/json

test=test+content&arr[a]=vala&arr[b]=valb&arr[c][]=a&arr[c][]=b

HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: n

{"test":"test response content"}
```

### 常用的 JSON 内容格式示例

请求头内容类型: `application/json`

```
POST /action HTTP/1.1
Host: localhost
Content-Type: application/json
Accept: application/json

{"test":"test content","arr":{"a":"vala","b":"valb","c":["a","b"]}}

HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: n

{"test":"test response content"}
```