### 轻闻 Server
### lightnews server 接口文档

### APP首页
热门文章&话题接口：
```
GET请求：/index/hot_articles/
返回值：
{
    errcode:'normal'/'err'
    data:{
        hotArticles:[{
            picURL:'xxxx'
            article_id:'xxxx'
            title:'吴亦凡事件始末'
        }]
        hotTopics:[{
            picURL:'http://fe.topitme.com/e/5e/c9/11702754126a7c95eel.jpg',
            topic_id:'1234567890',
            topic:'#吴亦凡艹粉#'
        }]
    }
}
```
关注的话题的最新文章：
`GET请求：/index/followedArticles?deviceid=xxxx`

新浪微博登录
```
GET请求：/index/weibo_login?uid=xxxx&portrait=xxxx&nickname=xxxx
```