Welcome to the signClass wiki!

```Mermaid
sequenceDiagram
    participant A as 数字资产网
    participant B as 三方平台
    A ->> B: 调用三方登录页面.
    Note right of A: 必须包含state参数(自定义参数)
    B ->> B: 登录
    B ->> A: 回调数字资产网，返回临时code
    Note left of B: 原样返回state参数(自定义参数)
    A ->> B: 临时code换取用户id
    B ->> A: 返回用户id
    A ->> A: 绑定三方用户
```