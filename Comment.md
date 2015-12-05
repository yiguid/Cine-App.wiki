####获取赞的最多的评论，降序排列

`GET /post/mostVoted`

####回复评论

`POST /comment`

######参数

user: user id

content: 评论内容

comment: 短评id

commentType: 3 (0 说戏, 1 定格, 3 短评)

####创建说戏评论

`POST /comment`

######参数

user: user id

content: 评论内容

story: 说戏id

commentType: 0 (0 说戏, 1 定格, 3 短评)

####创建定格评论

`POST /comment`

######参数

user: user id

content: 评论内容

post: 定格id

commentType: 1 (0 说戏, 1 定格, 3 短评)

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