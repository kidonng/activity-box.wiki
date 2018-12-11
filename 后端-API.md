- 响应头 `Content-Type: application/json`。
- 所有 ID 的返回类型为数值。
- 所有出错信息请在名为 `message` 的字段里返回，服务器问题一律归为“操作失败”。
- 涉及到手机号的先当用户名处理。

## 发布活动
- 地址 `/activity/publish`
- 方法 `POST`
- 请求
```json
{
　"user_id": "发布活动的用户 ID",
　"title": "活动名",
　"place": "活动地点",
  "time":"发布时间",
　"descrption": "活动详情",
　"images": [
　　'/image1.jpg',
　　'/image2.jpg',
　　'...'
　]
}
```
- 响应
```json
{
    "success": true,
    "activity_id": "发布的活动 ID"
}
```
```json
{
    "success": false
}
```
## 获取活动详情

- 地址 `/activity/活动 ID`
- 方法  `GET`
- 响应 （同发布活动）

## 重新编辑活动
- 地址 `/remake/activity
- 方法 `PUT`
- 请求
   ```json
     {
       "user_id": "修改者ID“，
       ”description":"修改“，
     }```
- 响应
   ```json
     { 
       "success":"true",
      }
     {
       "success":"false",
      }```
  - ` 
## 搜索活动

- 地址 `/search/activity/<keyword>`
- 方法  `GET`
- 请求
　- `/search/activity?keyword=关键词`
　- `/search/activity?place=地区范围`
　- `/search/activity?keyword=关键词&place=地区范围`
- 响应 （无匹配结果返回空数组）
```json
[
    {
        "title": "活动名 ",
        "user_id": "发布活动的用户 ID"
    },
　{
　　"...": "..."
　}
]
```

## 获取用户详情

- 地址 `/user/info/用户 ID`
- 方法  `GET`
- 请求 会附加名为 `Authorization`，值为 Token 的请求头（以下所有需要验证的请求与此相同），如无该请求头或 **Token 不等于欲获取详情用户的 Token** 则**不要返回真实姓名和手机号**。
- 响应
```json
 {
　"nickname": "昵称",
　"realname": "真实姓名",
　"group": "组织名",
　"phone": "手机号",
　"avatar": "头像地址",
　"verified": "是否经过验证（返回类型：布尔值）"
}
```

## 注册

- 地址：`/user/register`
- 方法: `POST`
- 请求:
```json
{
    "phone": "手机号",
    "password": "密码 (SHA1 加密)",
    "nickname": "昵称",
    "realname": "真实姓名（可选）",
    "groupname": "组织名（可选）",
    "qq": "QQ 号（可选）",
    "wechat": "微信号（可选）"
}
```
- 响应:
```json
{
    "success": true,
    "token":   "以 '&' 隔开的含时间戳的 Token（用于直接登录）"
}
```
```json
{
    "success": false
}
```

## 登录

- 地址：`/user/login`
- 方法：`POST`
- 请求：
```json
{
    "phone": "手机号",
    "password": "密码 (SHA1 加密)"
}
```
- 响应:
```json
{
    "success": true,
　"id": "登录用户的 ID",
    "token":   "Token"
}
```
```json
{
    "success": false
}
```

## 修改用户信息

若用户已验证，无论是否存在都忽略`realname`和`groupname`。

- 地址：`/user/edit/用户 ID`
- 方法：`POST`
- 请求： （同注册）
- 响应:
```json
{
    "success": true
}
```
```json
{
    "success": false
}
```

## 删除账号

- 地址: `/user/delete`
- 方法: `DELETE`
- （待定）