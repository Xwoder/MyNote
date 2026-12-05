- [HTTP Basic Auth](#http-basic-auth)
  - [时序图](#时序图)

# HTTP Basic Auth

中文名：HTTP 基本认证

## 时序图

> 演示用户使用客户端基于HTTP基本认证向服务器请求数据的过程的时序图

```mermaid
sequenceDiagram
    autonumber
    actor U as 用户
    participant C as 客户端
    participant S as HTTP 服务器

    C->>S: GET /api
    Note over C,S: 未携带 Authorization 请求头

    S-->>C: HTTP 401 Unauthorized
    Note right of S: 携带请求头<br/>WWW-Authenticate: Basic realm="REALM_NAME"

    C->>U: 请求输入用户名和密码
    U-->>C: 提供用户名和密码

    C->>C: 拼接 username:password
    C->>C: Base64 编码

    C->>S: GET /api
    Note over C,S: 携带请求头<br/>Authorization: Basic Base64(username:password)

    S->>S: 提取并识别 Basic 凭据
    S->>S: Base64 解码，解析用户名和密码
    S->>S: 验证用户名和密码

    alt 认证成功
        S-->>C: HTTP 200 OK + 响应数据
        C-->>U: 展示响应数据
    else 认证失败
        S-->>C: HTTP 401 Unauthorized
        Note right of S: 携带请求头<br/>WWW-Authenticate: Basic realm="REALM_NAME"
        C-->>U: 提示认证失败
    end
```