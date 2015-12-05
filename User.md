##用户

####生成邀请码

`post invite`

```
{
  "invite": "a381f69a325f8d9442c465a84b09093edf451ed4a23e15ca616cfc7783b67dd792c2ca0b2b13608dc45a1cd1442daec2",
  "used": false,
  "createdAt": "2015-10-31T04:03:11.797Z",
  "updatedAt": "2015-10-31T04:03:11.797Z",
  "id": "56343d7fa7675ba21072ff10"
}
```

####获取手机验证码

`POST auth/sendSMSCode`

参数: 
phone
invite: 邀请码

发送成功 返回 200：

```
{
  "message": "短信发送成功"
}
```

发送短信过快：

```
{
  "original": null,
  "response": {
    "req": {
      "method": "POST",
      "url": "https://api.leancloud.cn/1.1/requestSmsCode",
      "data": {
        "mobilePhoneNumber": "18628070739"
      }
    },
    "header": {
      "server": "Tengine",
      "date": "Tue, 27 Oct 2015 05:32:33 GMT",
      "content-type": "application/json;charset=utf-8",
      "content-length": "62",
      "connection": "close",
      "cache-control": "no-cache,no-store",
      "pragma": "no-cache"
    },
    "status": 400,
    "text": "{"code":601,"error":"发送短信过快，请稍后重试。"}"
  },
  "status": 400
}
```

无效的手机号码:

```
{
  "original": null,
  "response": {
    "req": {
      "method": "POST",
      "url": "https://api.leancloud.cn/1.1/requestSmsCode",
      "data": {
        "mobilePhoneNumber": ""
      }
    },
    "header": {
      "server": "Tengine",
      "date": "Tue, 27 Oct 2015 05:40:56 GMT",
      "content-type": "application/json;charset=utf-8",
      "content-length": "47",
      "connection": "close",
      "cache-control": "no-cache,no-store",
      "pragma": "no-cache"
    },
    "status": 400,
    "text": "{"code":127,"error":"无效的手机号码。"}"
  },
  "status": 400
}
```

发送验证类短信已经超过一天五条的限制

```
{
  "code": 601,
  "error": "发送验证类短信已经超过一天五条的限制。"
}
```
####验证短信

`POST auth/verifySmsCode`

######参数

phone: 手机号
code: 短信验证码

验证成功:

code: 200

```
{
  "message": "验证成功"
}
```

无效的短信验证码:

```
{
  "original": null,
  "response": {
    "req": {
      "method": "POST",
      "url": "https://api.leancloud.cn/1.1/verifySmsCode/513053?mobilePhoneNumber=18628070739"
    },
    "header": {
      "server": "Tengine",
      "date": "Tue, 27 Oct 2015 05:57:20 GMT",
      "content-type": "application/json;charset=utf-8",
      "content-length": "47",
      "connection": "close",
      "cache-control": "no-cache,no-store",
      "pragma": "no-cache"
    },
    "status": 400,
    "text": "{\"code\":603,\"error\":\"无效的短信验证码\"}"
  },
  "status": 400
}
```

###注册

`POST /auth/register`

######参数

phone

password

nickname 昵称

avatarURL 投降骑牛图片地址

gender: 0男 1女

city: 城市

catalog: 用户认证等级（integer）：0是普通用户，1是匠人，2是达人。 

###登录

`POST /auth/signin`

######参数

phone
password

成功后返回
```
{
  "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiI1NjM2ZmJlZTE3YWM5YjU1MWIxZmIyMGN8dW5kZWZpbmVkIiwic3ViIjoic3ViamVjdCIsImF1ZCI6ImFwcCBuYW1lIiwiZXhwIjoxNDQ3MTE5Nzc2MzI3LCJuYmYiOjE0NDY1MTQ5NzYzMjgsImlhdCI6MTQ0NjUxNDk3NjMyOCwianRpIjoiMzRjNDljODAtODFjYy0xMWU1LTk5NjAtZjFmZTBhZjFlNTk3In0.w-O0IPkD_o78YpVuURFc8E5yraaOixOnO6lfqZjWEnI",
  "expires": 1447119776327,
  "user": {
    "user": "5636fbee17ac9b551b1fb20d",
    "phone": 18628070739,
    "password": "$2a$10$mpyAB2ECMos6K.iODUb5KenETRO9HsxnovFbsLJxjMigkxR1P8Jwq",
    "nickname": "john",
    "avatarURL": "",
    "gender": 0,
    "city": "",
    "createdAt": "2015-11-02T06:00:14.838Z",
    "updatedAt": "2015-11-03T01:34:06.566Z",
    "id": "5636fbee17ac9b551b1fb20c"
  }
}

```

####用户认证

`POST /auth/:userId/catalog`

######参数

userId

catalog: 用户认证等级（integer）：0是普通用户，1是匠人，2是达人。

返回：

```
{
  "phone": 18628070739,
  "password": "$2a$10$prJA0WP8U9FiI8XPyrc2X.EXGjfpBnUKlWy2ZJt9OB7GXsmIkld1y",
  "nickname": "john",
  "avatarURL": "",
  "gender": 0,
  "city": "",
  "createdAt": "2015-11-02T06:00:14.838Z",
  "updatedAt": "2015-11-10T09:49:23.304Z",
  "catalog": 1,
  "id": "5636fbee17ac9b551b1fb20c"
}
```

###根据userId获取用户详情

`GET /auth/:id`

成功后返回:

```
{
  "user": "5636fbee17ac9b551b1fb20d",
  "phone": 18628070739,
  "password": "$2a$10$mpyAB2ECMos6K.iODUb5KenETRO9HsxnovFbsLJxjMigkxR1P8Jwq",
  "nickname": "john",
  "avatarURL": "",
  "gender": 0,
  "city": "",
  "createdAt": "2015-11-02T06:00:14.838Z",
  "updatedAt": "2015-11-03T01:34:06.566Z",
  "id": "5636fbee17ac9b551b1fb20c"
}
```

###根据user ID删除User

`DELETE /auth/:id` 

######参数

authID: user id

成功后返回返回删除的用户

###根据电话删除User

`DELETE /auth/deletePhone`

######参数

phone

成功后返回

```
{
  "message": "删除成功"
}
```

###修改密码

`POST /auth/changePassword`

######参数

phone:
newPassword: 新密码

成功后返回

```
{
  message: '密码修改成功'
}
```

####查看自己的信息,获取我的关注列表followed，粉丝列表following, 收藏的电影favoritemovies

`GET /me`

返回：

```
{
  "following": [
    {
      "phone": 18628070738,
      "password": "$2a$10$rhrM1Dx/vwWS3FWNxy6sle8JAv7DVzBH5nudRbRLU1gugq931RhFK",
      "nickname": "bob",
      "avatarURL": "",
      "gender": 0,
      "city": "",
      "catalog": 0,
      "createdAt": "2015-11-11T06:59:17.882Z",
      "updatedAt": "2015-11-11T06:59:17.902Z",
      "user": "5642e745e66ac4bb0b68407e",
      "id": "5642e745e66ac4bb0b68407d"
    }
  ],
  "followed": [],
  "user": "5636fbee17ac9b551b1fb20d",
  "phone": 18628070739,
  "password": "$2a$10$s91gD.yCdJ0Fq4SCNMLTiuipVyIzTAJixb7.g8.icsBrTz8IvSfHa",
  "nickname": "john",
  "avatarURL": "",
  "gender": 0,
  "city": "",
  "createdAt": "2015-11-02T06:00:14.838Z",
  "updatedAt": "2015-11-11T06:59:55.908Z",
  "catalog": 1,
  "id": "5636fbee17ac9b551b1fb20c"
}
```

####关注某个用户

`POST /me/follow/:userId`

######参数

userId

成功后返回：

```
{
    "message": "关注成功"
}
```

####获取所有用户

`GET /users`

####获取影匠、达人用户

`GET /auth`

参数

catalog: 用户认证等级（integer）：0是普通用户，1是匠人，2是达人


