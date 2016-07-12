### 轻闻 Server
### lightnews server 接口文档

### APP首页
热门文章接口：
```
GET请求：/index/hot_articles/
返回值：
{
    errcode:'normal'/'err'
    data:[{
        picURL:'xxxx'
        article_id:'xxxx'
        title:'吴亦凡事件始末'
    }]
}
```

热门话题接口：
```
GET请求：/index/hot_topics/
返回值：
{
    errcode:'normal'/'err'
    data:[{
        picURL:'xxxx'
        topic_id:'xxxx'
        topic:'#吴亦凡艹粉#'
    }]
}
```

关注的话题的最新文章：
`GET请求：/index/followedArticles?deviceid=xxxx`