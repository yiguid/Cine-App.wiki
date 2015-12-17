####Host

http://fl.limijiaoyin.com:1337/

####七牛上传token

`GET /qiniuUploadToken`

返回：

```
{
  "token": "83T87fa6vQ2qKPz9L-fB4PqVoo4KPnfBcdHtEoYE:TVg_SpPX3-4w8uxOXt900R6dpgc=:eyJzY29wZSI6ImNoZW5nZHVhciIsImRlYWRsaW5lIjoxNDQ4MDg2MTUxfQ==",
  "domain": "http://chengduar.qiniudn.com/"
}
```

####排序

如果要按创建时间排序，那么所有的get 方法都可以传一个`sort`参数

比如：`sort=createdAt DESC` 按创建时间降序排列, `ASC`升序

####分页

skip: 跳过多少数据

limit：限制返回多少条数据

####Headers

除了用户相关的api，都需要在header里加一个access_token. token在用户登陆之后可以获取。

####根据id获取相关对象的说明

电影，定格或者标签，都可以用 `GET /object/:objectId` 来获取到对应id的对象。

####修改用户个人信息、定格内容等等的说明

比如：

`PUT /auth/:authId`
`PUT /post/:postId`

`PUT`要修改的资源＋资源的id

######参数

要修改的字断，比如要修改用户的`nickname`,那么就传`nickname`作为参数。如果要修改定格的`content`则传`content`作为参数。

####根据id删除资源

只需要传资源的id，加一个`DELETE`就可以了.

比如：

`DELETE /post/:postId` 根据定格id删除定格

`DELETE /story/:storyId` 根据说戏id删除说戏

####获取资源的个别字断的数据

只需要在后面加上字断，就会只返回该字断的数据

比如

获取用户的定格

`get /auth/:authId/posts`

获取用户的说戏

`get /auth/:authId/stories`


