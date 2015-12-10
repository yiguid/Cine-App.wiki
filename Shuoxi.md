####创建说戏

`POST /story`

######json格式
```
{
    "content": "说戏",
    "title": "第一个说戏",
    "image": "http://img4.doubanio.com/view/photo/photo/public/p2272207559.jpg",
    "user": "564e934fc29cc83b070c2258",
    "tags": ["563af4e079078a61273e9a69", "563af4e779078a61273e9a6b"],
    "movie": "565c3e77c61b3d9312a73cf6"
}
```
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

####获取某个用户的说戏

`GET /story?user=userId`

######参数

userId: 用户id