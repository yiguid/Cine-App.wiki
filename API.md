http://fl.limijiaoyin.com:1337/

###分页

skip: 跳过多少数据

limit：限制返回多少条数据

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

headers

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

####获取赞的最多的评论，降序排列

`GET /post/mostVoted`


####获取某个用户的定格

`GET /post?user=userId`

######参数

userId: 用户id

返回：

```
[
  {
    "comments": [
      {
        "user": "5636fbee17ac9b551b1fb20d",
        "content": "good movie",
        "post": "5641528b2223ac5e05b67002",
        "votecount": 1,
        "createdAt": "2015-11-10T05:42:37.905Z",
        "updatedAt": "2015-11-10T05:43:00.410Z",
        "id": "564183cd2dafd2521d9fee0e"
      }
    ],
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
  },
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
        "post": "564186c5b52b808d1d08cd91",
        "createdAt": "2015-11-10T05:55:17.331Z",
        "updatedAt": "2015-11-10T05:55:17.331Z",
        "id": "564186c5b52b808d1d08cd92"
      },
      {
        "x": "123",
        "y": "123",
        "direction": "left",
        "tag": "563af4e779078a61273e9a6b",
        "post": "564186c5b52b808d1d08cd91",
        "createdAt": "2015-11-10T05:55:17.339Z",
        "updatedAt": "2015-11-10T05:55:17.339Z",
        "id": "564186c5b52b808d1d08cd93"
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
    "content": "outstanding performance",
    "image": "http://baidu.com",
    "votecount": 0,
    "watchedcount": 0,
    "createdAt": "2015-11-10T05:55:17.308Z",
    "updatedAt": "2015-11-10T05:55:17.350Z",
    "coordinate": "564186c5b52b808d1d08cd93",
    "id": "564186c5b52b808d1d08cd91"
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

####创建说戏

`POST /story`

######参数

1. content: 内容
2. title：标题
3. image：图片
4. user：user id
5. tags: tag id数组
6. movie: movie id

####获取所有的说戏

`GET /story`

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
    "user": {
      "phone": 18628070739,
      "password": "$2a$10$L7BlHxoCIKB6.Kzo2E1Hau5VqQY2P.sMzW/UF6pYhD1ZvsbrmVdBO",
      "nickname": "john",
      "avatarURL": "",
      "gender": 0,
      "city": "",
      "createdAt": "2015-11-02T06:00:14.838Z",
      "updatedAt": "2015-11-11T06:10:16.352Z",
      "user": "5636fbee17ac9b551b1fb20d",
      "catalog": 1,
      "id": "5636fbee17ac9b551b1fb20c"
    },
    "movie": {
      "name": "Pirate",
      "createdAt": "2015-11-05T03:50:48.748Z",
      "updatedAt": "2015-11-05T03:50:48.748Z",
      "id": "563ad218845552a11ed0b9fb"
    },
    "content": "说戏",
    "title": "第一个说戏",
    "image": "http://baidu.com",
    "votecount": 0,
    "createdAt": "2015-11-11T06:10:41.868Z",
    "updatedAt": "2015-11-11T06:10:41.875Z",
    "id": "5642dbe1139c3fc8091093ad"
  }
]
```

####说戏赞＋1

`POST /story/:storyId/votecount`

######参数

1. storyId

####获取赞次数降序排列的说戏

`get /story/mostVoted`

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

####查看自己的信息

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

####获取所有的电影

`GET /movie`

####搜索电影标题

`GET /movie/search`

######参数

searchText

返回：

```
[
  {
    "url": "http://movie.douban.com/subject/1295038/?from=tag_all",
    "title": "哈利·波特与魔法石 Harry Potter and the Sorcerer's Stone",
    "year": "(2001)",
    "cover": "http://img4.douban.com/view/movie_poster_cover/spst/public/p804947166.jpg",
    "rating": 8.5,
    "director": "克里斯·哥伦布",
    "genre": [
      "奇幻",
      "冒险"
    ],
    "initialReleaseDate": "2002-01-26(中国大陆)",
    "starring": [
      "丹尼尔·雷德克里夫",
      "艾玛·沃森",
      "鲁伯特·格林特",
      "艾伦·瑞克曼",
      "玛吉·史密斯",
      "汤姆·费尔顿",
      "伊恩·哈特",
      "理查德·哈里斯",
      "约翰·赫特",
      "罗彼·考特拉尼",
      "朱丽·沃特斯",
      "邦妮·怀特",
      "约翰·克立斯",
      "肖恩·比格斯代夫"
    ],
    "createdAt": "2015-11-12T06:14:59.883Z",
    "updatedAt": "2015-11-12T06:14:59.883Z",
    "id": "56442e6330207207180dc33e"
  },
  {
    "url": "http://movie.douban.com/subject/2051007/?from=tag_all",
    "title": "哈利·波特与死亡圣器(上) Harry Potter and the Deathly Hallows: Part 1",
    "year": "(2010)",
    "cover": "http://img3.douban.com/view/movie_poster_cover/spst/public/p721429854.jpg",
    "rating": 7.8,
    "director": "大卫·叶茨",
    "genre": [
      "剧情",
      "奇幻",
      "冒险"
    ],
    "initialReleaseDate": "2010-11-19",
    "starring": [
      "丹尼尔·雷德克里夫",
      "艾玛·沃森",
      "鲁伯特·格林特",
      "海伦娜·伯翰·卡特",
      "拉尔夫·费因斯",
      "比尔·奈伊",
      "约翰·赫特",
      "艾伦·瑞克曼",
      "艾美达·斯丹顿",
      "费奥纳·肖",
      "邦妮·怀特",
      "朱丽·沃特斯",
      "米歇尔·费尔利",
      "杰米·坎贝尔·鲍尔"
    ],
    "createdAt": "2015-11-12T06:15:01.111Z",
    "updatedAt": "2015-11-12T06:15:01.111Z",
    "id": "56442e6530207207180dc341"
  },
  {
    "url": "http://movie.douban.com/subject/3011235/?from=tag_all",
    "title": "哈利·波特与死亡圣器(下) Harry Potter and the Deathly Hallows: Part 2",
    "year": "(2011)",
    "cover": "http://img3.douban.com/view/movie_poster_cover/spst/public/p917846733.jpg",
    "rating": 8.6,
    "director": "大卫·叶茨",
    "genre": [
      "剧情",
      "悬疑",
      "奇幻",
      "冒险"
    ],
    "initialReleaseDate": "2011-08-04(中国大陆)",
    "starring": [
      "丹尼尔·雷德克里夫",
      "艾玛·沃森",
      "鲁伯特·格林特",
      "海伦娜·伯翰·卡特",
      "拉尔夫·费因斯",
      "艾伦·瑞克曼",
      "玛吉·史密斯",
      "汤姆·费尔顿",
      "邦妮·怀特",
      "朱丽·沃特斯",
      "迈克尔·刚本",
      "伊文娜·林奇",
      "多姆纳尔·格利森",
      "克蕾曼丝·波西",
      "詹森·艾萨克",
      "海伦·麦克洛瑞",
      "马修·刘易斯",
      "梁佩诗"
    ],
    "createdAt": "2015-11-12T06:15:11.389Z",
    "updatedAt": "2015-11-12T06:15:11.389Z",
    "id": "56442e6f30207207180dc353"
  },
  {
    "url": "http://movie.douban.com/subject/1291842/?from=tag_all",
    "title": "当哈利遇到莎莉 When Harry Met Sally...",
    "year": "(1989)",
    "cover": "http://img3.douban.com/view/movie_poster_cover/spst/public/p2172960925.jpg",
    "rating": 8.2,
    "director": "罗伯·莱纳",
    "genre": [
      "剧情",
      "喜剧",
      "爱情"
    ],
    "initialReleaseDate": "1989-07-21",
    "starring": [
      "梅格·瑞恩",
      "比利·克里斯托",
      "凯丽·费雪",
      "布鲁诺·柯比"
    ],
    "createdAt": "2015-11-12T06:15:58.011Z",
    "updatedAt": "2015-11-12T06:15:58.011Z",
    "id": "56442e9e30207207180dc3aa"
  },
  {
    "url": "http://movie.douban.com/subject/1433330/?from=tag_all",
    "title": "哈利·波特与混血王子 Harry Potter and the Half-Blood Prince",
    "year": "(2009)",
    "cover": "http://img3.douban.com/view/movie_poster_cover/spst/public/p1108070214.jpg",
    "rating": 7.2,
    "director": "大卫·叶茨",
    "genre": [
      "剧情",
      "奇幻",
      "冒险"
    ],
    "initialReleaseDate": "2009-07-15(中国大陆)",
    "starring": [
      "丹尼尔·雷德克里夫",
      "艾玛·沃森",
      "鲁伯特·格林特",
      "汤姆·费尔顿",
      "迈克尔·刚本",
      "艾伦·瑞克曼",
      "邦妮·怀特",
      "朱丽·沃特斯",
      "海伦娜·伯翰·卡特",
      "吉姆·布劳德本特",
      "玛吉·史密斯",
      "伊文娜·林奇"
    ],
    "createdAt": "2015-11-12T06:16:03.204Z",
    "updatedAt": "2015-11-12T06:16:03.204Z",
    "id": "56442ea330207207180dc3b5"
  }
]
```