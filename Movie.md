
电影会返回一个screenshots图片地址数组，图片地地址类似于：
｀http://img3.douban.com/view/photo/albumicon/public/p698868473.jpg｀
需要把`albumicon`改为`photo`，就会得出图片的正常大小图片.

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

####收藏电影

`post /movie/:movieId/favorite`

#######参数

movieId: 电影Id

返回：

```
{
message: '收藏成功'
}
```

####取消收藏电影

`post /movie/:movieId/unfavorite`

#######参数

movieId: 电影Id

返回：

```
{
message: '取消收藏成功'
}
```

####根据movie id获取电影

`GET /movie/:movieId`

######参数

movieId: 电影id

