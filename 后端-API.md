- [参考文章](http://www.ruanyifeng.com/blog/2014/05/restful_api.html)
- 需要验证的操作会附带名为 `Authorization`，值为 Token 的请求头。
- 错误信息均在响应的 `message` 字段中返回。

## 活动 `/api/activity`

### 发布

- 方法 `POST`
- 请求 **需要验证**
```json
{
	"username": "发布活动的用户名",
	"title": "活动名",
	"category": "分类名",
	"place": "活动地点",
	"time":"发布时间（YY-MM-DD HH:mm）",
	"descrption": "活动详细描述",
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
	"id": "发布的活动 ID"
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
- 响应
```json
[
	{
		"同发布": "无匹配结果返回空数组"
	},
	{
		"...": "..."
	}
]
```

### 编辑

- 方法 `PUT`
- 请求 **需要验证**
```json
{
	"username": "执行修改的用户名",
	"id": "修改的活动 ID",
	"...": "同发布，但所有参数均为可选"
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

- 方法 `DELETE`
- 请求 `/api/activity?id=活动 ID` **需要验证**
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
	"username": "用户名",
	"password": "密码 (SHA1 加密)",
	"nickname": "昵称",
	"realname": "真实姓名（可选）",
	"groupname": "组织名（可选）",
	"bio": "简介（可选）"
}
```
- 响应
```json
{
	"success": true,
	"token": "Token，用于直接登录"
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
	"username": "用户名",
	"password": "密码 (SHA1 加密)"
}
```
- 响应
```json
{
	"success": true,
	"token": "Token"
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
- 请求
	- `/api/user` **返回请求附带的 Token 对应的用户信息**
	- `/api/user?name=用户名` **不返回用户名和真实姓名**
- 响应
```json
{
	"success": true,
	"username": "用户名",
	"nickname": "昵称",
	"realname": "真实姓名",
	"groupname": "组织名",
	"bio": "简介",
	"avatar": "头像",
	"verified": "是否经过验证（返回类型：布尔值）"
}
```
```json
{
	"success": false,
	"message": "用户不存在"
}
```

### 修改

- 方法 `PUT`
- 请求 **需要验证；用户只能设置一次 `realname` 和 `groupname`。**
```json
{
	"username": "用户名",
	"password": "密码 (SHA1 加密)",
	"nickname": "昵称",
	"bio": "简介",
	"realname": "真实姓名",
	"groupname": "组织名"
}
```
- 响应
```json
{
	"success": true,
	"token": "若修改了密码则返回"
}
```
```json
{
	"success": false,
	"message": "修改失败"
}
```

### 删除

- 方法 `DELETE`
- 请求 `/api/user?name=用户名` **需要验证**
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