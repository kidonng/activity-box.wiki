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
    "password": "密码 (已在前端确认过密码并用 SHA1 加密，请直接存入数据库，后续加密等迭代)",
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
    "token":   "token(一串非常长的字符串。分为两段，由&隔开。)"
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
    "password": "密码 (已在前端用 SHA1 加密，请直接对比数据库)",
    "headers": {
	        "Authorization": "token"
	       }
}
```
- 响应:
```json
{
    "success": true,
    "token":   "token"
}
```
```json
{
    "success": false,
    "message": "手机号不存在"
}
```
```json
{
    "success": false,
    "token":   "token(重新生成的一个token)",
    "message": "请重新登录"
}
```

## 修改信息

真实姓名和组织名一经验证无法修改。

- 地址：`/user/edit`
- 方法：`POST`
- 请求： 同注册，所有信息可选,
        "headers":{
	           "Authorization": "token(这里利用token做身份验证，同时以token作为参考量在数据库中定位用户)"
	          }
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