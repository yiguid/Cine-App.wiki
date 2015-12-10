###创建标签

`POST /tag`

######参数

name: 标签名字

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

####根据表情名字获取标签

`GET /tag`

######参数

name: 标签名字
