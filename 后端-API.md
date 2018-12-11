- [参考文章](http://www.ruanyifeng.com/blog/2014/05/restful_api.html)（必读）
- 所有 ID 的返回类型为数值。
- 所有出错信息请在名为 `message` 的字段里返回，遇服务器/数据库问题则值为“操作失败”，以下内容仅为示例。
- **请勿随意修改请求地址。**

## 活动 `/api/activity`

### 发布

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
		"/image1.jpg",
		"/image2.jpg",
		"..."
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
	"success": false,
	"message": "修改失败"
}
```

### 查询

- 方法 `GET`
- 请求 `/api/activity?id=活动id`
- 响应 （参照发布活动）

### 搜索

- 方法  `GET`
- 请求
	- `/api/activity?keyword=关键词`
	- `/api/activity?place=地区范围`
	- `/api/activity?keyword=关键词&place=地区范围`
- 响应 （无匹配结果返回空数组）
```json
[
	{
		"title": "活动标题",
		"user_id": "发布活动的用户 ID"
	},
	{
		"...": "..."
	}
]
```

### 编辑

- 方法 `PUT`
- 请求
```json
{
	"user_id": "执行修改的用户 ID",
	"activity_id": "修改的活动 ID",
	"...": "同发布活动，但所有参数均可选"
}
```
- 响应
```json
{ 
	"success": true
}
```
```json
{
	"success": false,
	"message": "修改失败"
}
```

### 删除

（需要进一步安全措施）

- 方法 `DELETE`
- 请求 `/api/activity?id=活动 ID`
- 响应
```json
{
	"success": true
}
```
```json
{
	"success": false,
	"message": "操作失败"
}
```

## 用户 `/api/user`

### 注册

- 方法 `POST`
- 请求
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
- 响应
```json
{
	"success": true,
	"token":   "Token，用于直接登录"
}
```
```json
{
	"success": false,
	"message": "注册失败"
}
```

### 登录

如果请求只提供了下列两项数据则为登录，否则为注册。

- 方法 `POST`
- 请求
```json
{
	"phone": "手机号",
	"password": "密码 (SHA1 加密)"
}
```
- 响应
```json
{
	"success": true,
	"id": "登录用户的 ID",
	"token":   "Token"
}
```
```json
{
	"success": false,
	"message": "登陆失败"
}
```

### 查询

- 方法  `GET`
- 请求 `/api/user?id=用户 ID`（会附带名为 `Authorization`，值为 Token 的请求头（以下所有需要验证的请求与此相同），如无该请求头或 **Token 不等于欲获取详情用户的 Token** 则**不要返回真实姓名和手机号**。）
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

### 修改

若用户已经过验证，无条件忽略请求中的`realname`和`groupname`字段。

- 方法 `PUT`
- 请求  （同注册）
- 响应
```json
{
	"success": true
}
```
```json
{
	"success": false,
	"message": "修改失败"
}
```

### 删除

（需要进一步安全措施）

- 方法 `DELETE`
- 请求 `/api/user?id=用户 ID`
- 响应
```json
{
	"success": true
}
```
```json
{
	"success": false,
	"message": "操作失败"
}
```