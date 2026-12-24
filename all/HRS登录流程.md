```mermaid
sequenceDiagram
    participant C as 客户端浏览器
    participant H as HRS
    participant S as SSO

    C ->>+ H: 访问地址: hrs.zlsoft.cn
    H ->> C: 返回登录页面
    C ->>+ S: 登录页面ifream内嵌访问SSO: https://sso.zlsoft.cn/

    S ->> C: 返回统一身份认证提供的登录页面

    C ->> S: 输入账号密码登录
    S ->> S: 校验
    S ->> C: 返回登录成功
    C ->> H: 调用回调接口：/api/User/SSOLoginBack
    H ->> S: 确认登录code是否合法
    S ->> H: 返回验证结果
    H ->> C: 登录成功，重定向到首页
```