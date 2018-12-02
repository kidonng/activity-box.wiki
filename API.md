_ 数据交换格式均为 JSON。
- 进行部分操作（如修改、删除）时请求头会带上 token，注意验证权限（如防止发布者修改其他发布者发布的活动）。

## 注册

- 地址：`/register`
- 方法: `POST`
- 请求数据:
```json
{
    "username": "用户名",
    "password": "密码 (已在前端用 SHA1 加密，直接存入数据库)",
    "realname": "发布者真实姓名",
    "groupname": "组织名/商家名"
}
```
- 返回数据:
```json
{
    "success": true
}
```
```json
{
    "status": false,
    "message": "具体错误原因（如用户名重复）"
}
```
## 登录

- URL: `/login`
- Method: `POST`
- Data:
    - username: 用户名
    - password: 密码 (SHA1 加密)
- Response:
    - status: 成功(`0`)/错误(`1`)
    - message: 可能的错误信息
        - `用户名不存在`
        - `密码错误`

## 注销

- URL: `/api/user/delete`
- Method: `POST`
- Data:
    - username: 用户名
    - password: 密码 (SHA1 加密)
- Response:
    - status: 成功(`0`)/错误(`1`)
    - message: 可能的错误信息
        - `密码错误`

## 搜索

在标题及活动详情里搜索

- URL: `/api/search`
- Method: `GET`
- Name: `keyword`
- Value: 搜素关键词
- Response: 搜索结果（为空则返回空）