http://fl.limijiaoyin.com:1337/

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

###创建标签

`POST /tag`

######参数

####根据id获取标签和标签的定格

`GET /tag/:tagId`

######参数

tagId: tag id

成功后返回：

```
{
  "posts": [
    {
      "user": "5636fbee17ac9b551b1fb20c",
      "content": "hell world",
      "image": "http://baidu.com",
      "votecount": 4,
      "watchedcount": 4,
      "createdAt": "2015-11-10T02:12:27.258Z",
      "updatedAt": "2015-11-10T05:38:05.478Z",
      "movie": "563ad218845552a11ed0b9fb",
      "coordinate": "5641528b2223ac5e05b67004",
      "id": "5641528b2223ac5e05b67002"
    }
  ],
  "name": "Good",
  "createdAt": "2015-11-05T06:19:19.793Z",
  "updatedAt": "2015-11-05T06:19:19.793Z",
  "id": "563af4e779078a61273e9a6b"
}
```

name: 标签名字


###创建电影

`POST /movie`

######参数

name: 电影名字

###创建定格

`POST /post`

######headers

access_token: 登陆以后获取到的token

######参数

content: 内容

image： 图片地址

user： user id

tags: tag id 数组

movie: 电影id

coordinates: 标签坐标数组 

参数用json格式，必入：

```
{
    "content": "hell world",
    "image": "http://baidu.com",
    "user": "5636fbee17ac9b551b1fb20c",
    "tags": ["563af4e079078a61273e9a69", "563af4e779078a61273e9a6b"],
    "movie": "563ad218845552a11ed0b9fb",
    "coordinates": [{"x": "123", "y": "123", "direction": "left"}, {"x": "123", "y": "123", "direction": "left"}]
}
```

成功以后返回：

```
{
  "user": "5636fbee17ac9b551b1fb20c",
  "content": "hell world",
  "image": "http://baidu.com",
  "votecount": 0,
  "watchedcount": 0,
  "createdAt": "2015-11-10T02:12:27.258Z",
  "updatedAt": "2015-11-10T02:12:27.258Z",
  "id": "5641528b2223ac5e05b67002",
  "movie": "563ad218845552a11ed0b9fb",
  "coordinate": "5641528b2223ac5e05b67004"
}
```

###获取所有的定格

`GET /post`

说明：标签只有名字。定格对应的标签坐标可以在返回的coordinates数组里找到。每个coordinate对应一个tag和post，通过比较tag和post的id就可以知道对应的是哪一个坐标。

######headers

access_token: 登陆以后获取到的token

成功后：

```
[
  {
    "comments": [],
    "tags": [
      {
        "name": "无与伦比",
        "createdAt": "2015-11-05T06:19:12.836Z",
        "updatedAt": "2015-11-05T06:19:12.836Z",
        "id": "563af4e079078a61273e9a69"
      },
      {
        "name": "Good",
        "createdAt": "2015-11-05T06:19:19.793Z",
        "updatedAt": "2015-11-05T06:19:19.793Z",
        "id": "563af4e779078a61273e9a6b"
      }
    ],
    "coordinates": [
      {
        "x": "123",
        "y": "123",
        "direction": "left",
        "tag": "563af4e079078a61273e9a69",
        "post": "563af5775850db7c27302658",
        "createdAt": "2015-11-05T06:21:43.071Z",
        "updatedAt": "2015-11-05T06:21:43.071Z",
        "id": "563af5775850db7c27302659"
      },
      {
        "x": "123",
        "y": "123",
        "direction": "left",
        "tag": "563af4e779078a61273e9a6b",
        "post": "563af5775850db7c27302658",
        "createdAt": "2015-11-05T06:21:43.075Z",
        "updatedAt": "2015-11-05T06:21:43.075Z",
        "id": "563af5775850db7c2730265a"
      }
    ],
    "user": {
      "phone": 18628070739,
      "password": "$2a$10$mpyAB2ECMos6K.iODUb5KenETRO9HsxnovFbsLJxjMigkxR1P8Jwq",
      "nickname": "john",
      "avatarURL": "",
      "gender": 0,
      "city": "",
      "createdAt": "2015-11-02T06:00:14.838Z",
      "updatedAt": "2015-11-03T01:34:06.566Z",
      "user": "5636fbee17ac9b551b1fb20d",
      "id": "5636fbee17ac9b551b1fb20c"
    },
    "movie": {
      "name": "Pirate",
      "createdAt": "2015-11-05T03:50:48.748Z",
      "updatedAt": "2015-11-05T03:50:48.748Z",
      "id": "563ad218845552a11ed0b9fb"
    },
    "content": "hell world",
    "image": "http://baidu.com",
    "createdAt": "2015-11-05T06:21:43.055Z",
    "updatedAt": "2015-11-05T06:21:43.087Z",
    "id": "563af5775850db7c27302658"
  }
]
```

####定格播放次数＋1

`POST post/:postId/watchedcount`

######参数

postId: post id


成功后返回定格：

```
{
  "comments": [],
  "tags": [
    {
      "name": "无与伦比",
      "createdAt": "2015-11-05T06:19:12.836Z",
      "updatedAt": "2015-11-05T06:19:12.836Z",
      "id": "563af4e079078a61273e9a69"
    },
    {
      "name": "Good",
      "createdAt": "2015-11-05T06:19:19.793Z",
      "updatedAt": "2015-11-05T06:19:19.793Z",
      "id": "563af4e779078a61273e9a6b"
    }
  ],
  "coordinates": [
    {
      "x": "123",
      "y": "123",
      "direction": "left",
      "tag": "563af4e079078a61273e9a69",
      "post": "5641528b2223ac5e05b67002",
      "createdAt": "2015-11-10T02:12:27.275Z",
      "updatedAt": "2015-11-10T02:12:27.275Z",
      "id": "5641528b2223ac5e05b67003"
    },
    {
      "x": "123",
      "y": "123",
      "direction": "left",
      "tag": "563af4e779078a61273e9a6b",
      "post": "5641528b2223ac5e05b67002",
      "createdAt": "2015-11-10T02:12:27.276Z",
      "updatedAt": "2015-11-10T02:12:27.276Z",
      "id": "5641528b2223ac5e05b67004"
    }
  ],
  "user": {
    "phone": 18628070739,
    "password": "$2a$10$mpyAB2ECMos6K.iODUb5KenETRO9HsxnovFbsLJxjMigkxR1P8Jwq",
    "nickname": "john",
    "avatarURL": "",
    "gender": 0,
    "city": "",
    "createdAt": "2015-11-02T06:00:14.838Z",
    "updatedAt": "2015-11-03T01:34:06.566Z",
    "user": "5636fbee17ac9b551b1fb20d",
    "id": "5636fbee17ac9b551b1fb20c"
  },
  "movie": {
    "name": "Pirate",
    "createdAt": "2015-11-05T03:50:48.748Z",
    "updatedAt": "2015-11-05T03:50:48.748Z",
    "id": "563ad218845552a11ed0b9fb"
  },
  "content": "hell world",
  "image": "http://baidu.com",
  "votecount": 0,
  "watchedcount": 2,
  "createdAt": "2015-11-10T02:12:27.258Z",
  "updatedAt": "2015-11-10T05:31:42.002Z",
  "coordinate": "5641528b2223ac5e05b67004",
  "id": "5641528b2223ac5e05b67002"
}
```

####定格👍评论＋1

`POST /post/:postId/votecount`

######参数

postId: post id

成功后返回:

```
{
  "comments": [],
  "tags": [
    {
      "name": "无与伦比",
      "createdAt": "2015-11-05T06:19:12.836Z",
      "updatedAt": "2015-11-05T06:19:12.836Z",
      "id": "563af4e079078a61273e9a69"
    },
    {
      "name": "Good",
      "createdAt": "2015-11-05T06:19:19.793Z",
      "updatedAt": "2015-11-05T06:19:19.793Z",
      "id": "563af4e779078a61273e9a6b"
    }
  ],
  "coordinates": [
    {
      "x": "123",
      "y": "123",
      "direction": "left",
      "tag": "563af4e079078a61273e9a69",
      "post": "5641528b2223ac5e05b67002",
      "createdAt": "2015-11-10T02:12:27.275Z",
      "updatedAt": "2015-11-10T02:12:27.275Z",
      "id": "5641528b2223ac5e05b67003"
    },
    {
      "x": "123",
      "y": "123",
      "direction": "left",
      "tag": "563af4e779078a61273e9a6b",
      "post": "5641528b2223ac5e05b67002",
      "createdAt": "2015-11-10T02:12:27.276Z",
      "updatedAt": "2015-11-10T02:12:27.276Z",
      "id": "5641528b2223ac5e05b67004"
    }
  ],
  "user": {
    "phone": 18628070739,
    "password": "$2a$10$mpyAB2ECMos6K.iODUb5KenETRO9HsxnovFbsLJxjMigkxR1P8Jwq",
    "nickname": "john",
    "avatarURL": "",
    "gender": 0,
    "city": "",
    "createdAt": "2015-11-02T06:00:14.838Z",
    "updatedAt": "2015-11-03T01:34:06.566Z",
    "user": "5636fbee17ac9b551b1fb20d",
    "id": "5636fbee17ac9b551b1fb20c"
  },
  "movie": {
    "name": "Pirate",
    "createdAt": "2015-11-05T03:50:48.748Z",
    "updatedAt": "2015-11-05T03:50:48.748Z",
    "id": "563ad218845552a11ed0b9fb"
  },
  "content": "hell world",
  "image": "http://baidu.com",
  "votecount": 4,
  "watchedcount": 4,
  "createdAt": "2015-11-10T02:12:27.258Z",
  "updatedAt": "2015-11-10T05:38:05.478Z",
  "coordinate": "5641528b2223ac5e05b67004",
  "id": "5641528b2223ac5e05b67002"
}
```

####创建评论

`POST /comment`

######参数

user: user id

content: 评论内容

post: 定格id

成功后返回：

```
{
  "user": "5636fbee17ac9b551b1fb20d",
  "content": "good movie",
  "post": "563af5775850db7c27302658",
  "up": 0,
  "createdAt": "2015-11-10T02:02:21.714Z",
  "updatedAt": "2015-11-10T02:02:21.714Z",
  "id": "5641502d128fb316056db334"
}
```

####评论点赞+1

`POST /comment/:commentId/votecount`

参数

commentId： 评论id

成功后：

```
{
  "post": {
    "user": "5636fbee17ac9b551b1fb20c",
    "content": "hell world",
    "image": "http://baidu.com",
    "votecount": 4,
    "watchedcount": 4,
    "createdAt": "2015-11-10T02:12:27.258Z",
    "updatedAt": "2015-11-10T05:38:05.478Z",
    "movie": "563ad218845552a11ed0b9fb",
    "coordinate": "5641528b2223ac5e05b67004",
    "id": "5641528b2223ac5e05b67002"
  },
  "user": {
    "auth": "5636fbee17ac9b551b1fb20c",
    "nickname": "",
    "avatarURL": "",
    "gender": 0,
    "city": "",
    "createdAt": "2015-11-02T06:00:14.857Z",
    "updatedAt": "2015-11-02T06:00:14.857Z",
    "id": "5636fbee17ac9b551b1fb20d"
  },
  "content": "good movie",
  "votecount": 1,
  "createdAt": "2015-11-10T05:42:37.905Z",
  "updatedAt": "2015-11-10T05:43:00.410Z",
  "id": "564183cd2dafd2521d9fee0e"
}
```

####获取定格的评论

`GET /comment?post=postId`

########参数

postId: 定格的id

成功后返回：

```
[
  {
    "post": {
      "user": "5636fbee17ac9b551b1fb20c",
      "content": "hell world",
      "image": "http://baidu.com",
      "createdAt": "2015-11-05T06:21:43.055Z",
      "updatedAt": "2015-11-05T06:21:43.087Z",
      "movie": "563ad218845552a11ed0b9fb",
      "coordinate": "563af5775850db7c2730265a",
      "id": "563af5775850db7c27302658"
    },
    "user": {
      "auth": "5636fbee17ac9b551b1fb20c",
      "nickname": "",
      "avatarURL": "",
      "gender": 0,
      "city": "",
      "createdAt": "2015-11-02T06:00:14.857Z",
      "updatedAt": "2015-11-02T06:00:14.857Z",
      "id": "5636fbee17ac9b551b1fb20d"
    },
    "content": "good movie",
    "up": 0,
    "createdAt": "2015-11-10T01:59:44.256Z",
    "updatedAt": "2015-11-10T01:59:44.256Z",
    "id": "56414f90128fb316056db32f"
  },
  {
    "post": {
      "user": "5636fbee17ac9b551b1fb20c",
      "content": "hell world",
      "image": "http://baidu.com",
      "createdAt": "2015-11-05T06:21:43.055Z",
      "updatedAt": "2015-11-05T06:21:43.087Z",
      "movie": "563ad218845552a11ed0b9fb",
      "coordinate": "563af5775850db7c2730265a",
      "id": "563af5775850db7c27302658"
    },
    "user": {
      "auth": "5636fbee17ac9b551b1fb20c",
      "nickname": "",
      "avatarURL": "",
      "gender": 0,
      "city": "",
      "createdAt": "2015-11-02T06:00:14.857Z",
      "updatedAt": "2015-11-02T06:00:14.857Z",
      "id": "5636fbee17ac9b551b1fb20d"
    },
    "content": "good movie",
    "up": 0,
    "createdAt": "2015-11-10T02:02:21.714Z",
    "updatedAt": "2015-11-10T02:02:21.714Z",
    "id": "5641502d128fb316056db334"
  }
]
```
