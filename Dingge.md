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

####获取某个电影的定格

`GET /post`

参数

movie： movie id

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

####定格点赞＋1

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