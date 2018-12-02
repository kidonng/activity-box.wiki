- 数据交换格式均为 JSON。
- 进行部分操作（如修改、删除）时请求头会带上 token，注意验证权限（如防止发布者修改其他发布者发布的活动）。

# 用户
## 注册

- 地址：`/user/register`
- 方法: `POST`
- 请求:
```json
{
    "username": "用户名",
    "password": "密码 (已在前端用 SHA1 加密，直接存入数据库)",
    "realname": "发布者真实姓名",
    "groupname": "组织名/商家名"
}
```
- 响应:
```json
{
    "success": true
}
```
```json
{
    "success": false,
    "message": "具体错误原因（如用户名重复）"
}
```

## 登录

- 地址：`/user/login`
- 方法：`POST`
- 请求：
```json
{
    "username": "用户名",
    "password": "密码 (已在前端用 SHA1 加密，直接对比数据库)"
}
```
- 响应:
```json
{
    "success": true,
    "token": "可用来验证用户身份的 token，注意要保存到该用户的数据中"
}
```
```json
{
    "success": false,
    "message": "具体错误原因（如用户名不存在）"
}
```

## 修改信息

## 注销账户

- 地址: `/user/delete`
- 方法: `DELETE`
- 前端会进行与 GitHub 注销一致的验证逻辑，后端只需在收到请求后删除对应用户及其发布的活动等信息即可。

# 页面
## 搜索

- 地址: `/search`
- 方法: `GET`
- 请求：（请参见路由）
- 响应:（无匹配结果则返回空数组）
```json
[
    {
        "id": 1,
        "title": "活动标题",
        "description": "活动描述"
    },
    {
        "id": 2,
        "title": "活动标题",
        "description": "活动描述"
    }
]
```