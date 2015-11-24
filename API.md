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

####分页

skip: 跳过多少数据

limit：限制返回多少条数据

####Headers

除了用户相关的api，都需要在header里加一个access_token. token在用户登陆之后可以获取。

####根据id获取相关对象的说明

电影，定格或者标签，都可以用 `GET /object/:objectId` 来获取到对应id的对象。




