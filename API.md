- 参考：[GitHub API](https://api.github.com/)

# 盒事
## 搜索

- 地址: `/search`
- 方法: `GET`
- 请求：请查看**路由**页面
- 响应: 无匹配结果则返回空数组
```json
[
    {
        "activity_id": 1,
	"user_id": 1,
        "title": "活动标题",
        "description": "活动描述"
    },
    {
      	"格式": "同上"
    }
]
```

# 个人
## 注册

- 地址：`/user/register`
- 方法: `POST`
- 请求:
```json
{
    "phone": "手机号",
    "password": "密码 (已在前端用 SHA1 加密，请先直接存入数据库)",
    "confirm": "确认密码(后端在密码和确认密码不相同时会抛出false)",
    "nickname": "昵称",
    "realname": "真实姓名（可选）",
    "groupname": "组织名/商家名（可选）",
    "qq": "QQ 号（可选）",
    "wechat": "微信号（可选）"
}
```
- 响应:
```json
{
    "success": true,
    "token": "请直接返回 token，让用户可直接登录"
}
```
```json
{
    "success": false,
    "message": "错误信息（如唯一性信息重复）"
}
```

## 登录

- 地址：`/user/login`
- 方法：`POST`
- 请求：
```json
{
    "phone": "手机号",
    "password": "密码 (已在前端用 SHA1 加密，请直接对比数据库)"
}
```
- 响应:
```json
{
    "success": true,
    "token": "可用于验证用户身份的 token，需要有失效时间"
}
```
```json
{
    "success": false,
    "message": "错误信息（如手机号不存在）"
}
```

## 修改信息

真实姓名和组织名/商家名一经验证无法修改。

- 地址：`/user/edit`
- 方法：`POST`
- 请求：同注册，但所有项均为可选。
- 响应:
```json
{
    "success": true
}
```
```json
{
    "success": false,
    "message": "错误信息"
}
```

## 注销账户

- 地址: `/user/delete`
- 方法: `DELETE`
- 暂定方案：前端进行与 GitHub 注销一致的验证逻辑，后端在收到请求后删除对应用户及其发布的活动等信息即可。