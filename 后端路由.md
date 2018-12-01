# 注意

- 不允许任何跨域请求
- 数据交换格式均为 JSON

# 用户
## 注册

`qq`和`wechat`至少需提供一个值。

- URL: `/api/user/register`
- Method: `POST`
- Data:
```json
{
    "username": "用户名",
    "password": "密码 (SHA1 加密)",
    "info": {
        "realname": "真实姓名",
        "identity": "所属校组织/商家名",
        "category": "主要发布的活动分类",
        "qq": "QQ 号",
        "wechat": "微信公众号"
    }
}
```
- Response:
    - status: 成功(`0`)/错误(`1`)
    - message: 可能的错误信息
        - `用户名重复`

## 登录

- URL: `/api/user/login`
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

遵循《信息安全技术个人信息安全规范》，提供此功能。

- URL: `/api/user/delete`
- Method: `POST`
- Data:
    - username: 用户名
    - password: 密码 (SHA1 加密)
- Response:
    - status: 成功(`0`)/错误(`1`)
    - message: 可能的错误信息
        - `密码错误`

## 忘记密码

## 信息修改

# 页面
## 首页

## 分类

## 搜索

在标题及活动详情里搜索

- URL: `/api/search`
- Method: `GET`
- Name: `keyword`
- Value: 搜素关键词
- Response: 搜索结果（为空则返回空）

## 活动详情

# 后台
## 活动列表

## 活动详情
