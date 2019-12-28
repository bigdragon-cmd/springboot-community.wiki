###  
用户注册，不可以上传文件  
###  
POST  http://web.springboot.cn/user/save  
Content-Type: application/json  
  
{  
  "userName": "adc",  
  "userPassword": "123456"  
}  
  
###  
{  
  "code": 1,  
  "msg": "成功",  
  "data": {  
    "userId": 4,  
    "userName": "adc",  
    "userPassword": null,  
    "newPassword": null,  
    "userHeadImg": "http://192.168.23.1/abc.jpg",  
    "userFocus": 0,  
    "userFollow": 0,  
    "userArticles": 0  
  }  
}  
  
###  
用户登录  
###  
POST http://web.springboot.cn/user/login  
Content-Type: application/json  
  
{  
  "userName": "adc",  
  "userPassword": "123456"  
}  
  
{  
  "code": 1,  
  "msg": "成功",  
  "data": {  
    "userId": 4,  
    "userName": "adc",  
    "userPassword": null,  
    "newPassword": null,  
    "userHeadImg": "http://192.168.23.1/abc.jpg",  
    "userFocus": 1,  
    "userFollow": 3,  
    "userArticles": 0  
  }  
}  
  
用户登出  
###  
GET http://web.springboot.cn/user/logout  
{  
  "code": 0,  
  "msg": "注销成功",  
  "data": null  
}  
  
###  
根据用户id，如下面的1，修改名字和头像，都可以为空  
###  
PUT http://web.springboot.cn/user/intercept/updateById/1  
Content-Type: application/json  
  
{  
  "userName": "",  
  "userHeadImg": "data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQABAAD/2wBDAAgGBgcGBQgHBwcJCQgKDBQNDAsLDBkSEw8UHRofHh0aHBwgJC4nICIsIxwcKDcpLDAxNDQ0Hyc5PTgyPC4zNDL/2wBDAQkJCQwLDBgNDRgyIRwhMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjL/wAARCAFtAfQDASIAAhEBAxEB/8QAHwAAAQUBAQEBAQEAAAAAAAAAAAECAwQFBgcICQoL/8QAtRAAAgEDAwIEAwUFBAQAAAF9AQIDAAQRBRIhMUEGE1FhByJxFDKBkaEII0KxwRVS0fAkM2JyggkKFhcYGRolJicoKSo0NTY3ODk6Q0RFRkdISUpTVFVWV1hZWmNkZWZnaGlqc3R1dnd4eXqDhIWGh4iJipKTlJWWl5iZmqKjpKWmp6ipqrKztLW2t7i5usLDxMXGx8jJytLT1NXW19jZ2uHi4+Tl5ufo6erx8vP09fb3+Pn6/8QAHwEAAwEBAQEBAQEBAQAAAAAAAAECAwQFBgcICQoL/8QAtREAAgECBAQDBAcFBAQAAQJ3AAECAxEEBSExBhJBUQdhcRMiMoEIFEKRobHBCSMzUvAVYnLRChYkNOEl8RcYGRomJygpKjU2Nzg5OkNERUZHSElKU1RVVldYWVpjZGVmZ2hpanN0dXZ3eHl6goOEhYaHiImKkpOUlZaXmJmaoqOkpaanqKmqsrO0tba3uLm6wsPExcbHyMnK0tPU1dbX2Nna4uPk5ebn6Onq8vP09fb3+Pn6/9oADAMBAAIRAxEAPwDzDXEInIx3qhb2jSEcGug1e28yYkDIzSWNqFwSK51L3TZw1KsVkyAHFaVmhZgMVdaIeX2ptogSbNY3u9S7GrBYh4xkVbg01FPK1LbSoUAxV6PBroQ+UfBCka9BVgMB0qHNIWx3qxlnzPeoLpwYzzUTTBR1qncXG4HmnYhnK69b+cxxXI3FmUJOK767UP1rAvbcE9KtOxjJXMXS4z9qHFel6a2LdfpXC2sQjnBHrXa2EmYR9KxqS1NqcbI0HfNROkRX58ZpsjEDis6UysxAzSTKJJba3YmqjWEBfIxTyJQORUJMgPQ1dw5S1HapHyK0YGAXBrIjkkB5zWhCSQDWbY0Wnwao3eNpqZnIFUbmXINTKRSMyYcmoggYYqWRhk0sKg1kmVYrugjTJrKuWDP1q/qdx5aECuZe6JcnNdFNdTKc7aF4hSe1QSqADUAuTTXnLDitTFyTIZCc1Z02MvdpuHGaiihaZ+lb1hp5WWM45zQnZkWudM9p9mhhkA+XFZGrX21Nqnmu1uLMSeH9x4KrXnqWMt7dHgkZrmxOG5qvOXRnaPKVIUDyb5DW5aXFtHgEipYvDjuME02Xwy6HKsaapmvO0bNncwSEAYrWWMbciuWs7Ga1lGSSK660QvCDWiig52Z9xKsZOaz5b2HuRV7VLc84rCk0qWfkEihxQczHSSQvkg1m3UalGK+laUGhSA8saZe6VJDAxBJ4qXTDnOHlBklI967zwtpSLCrsASea4m2iL32zHO6vU9DgKRIOgxVzfQxitWyS58LW19GzEBTiuTuvCEg8zywSB0r05RhMCozb+g4NPm0DlVzx9PCl87AbCBmty28CsIwztzXoawqn8IqTauOBU8zHyo4A+D9kRwM1Xg8KP9qUuvyDrxXo/lhv4aR7dfSjmYcqMZNMt1tPJ8sAY9K5jWtE/dkxgcV20gCAg1k3hBUis3LUtJWPHr61MU7DBquDha6XxDbCOctjrXMueSK6Iu6MJKzsX9MkZJsg9qsXVy2SM0aDam4LkLnFO1CEK545q1Va0RzuS57GW7lm5oWMsas21m9w4CqTWr/Y0yDJjNRzpu19TScuVamL9kJXOKrvCVPArpBaMqkMtRfYN7Yx1q+UwVdI5xgVHSm5NdNcaMRHkLWLNZtGxGKTi0aQrxnsU9hNSxrg80oGDinhec0ja4FBmin7TRSFc9Emt"  
}  
{  
  "code": 1,  
  "msg": "成功",  
  "data": {  
    "userId": 1,  
    "userName": "张三",  
    "userPassword": null,  
    "newPassword": null,  
    "userHeadImg": "http://192.168.23.1/张三ac5fd6d7-a2fb-4e8e-b4c2-7f67c6ef82a9.jpg",  
    "userFocus": 0,  
    "userFollow": 0,  
    "userArticles": 14  
  }  
}  
  
###  
更改用户密码，传入用户id，如下面的2  
###  
PUT http://web.springboot.cn/user/intercept/updatePassword/2  
Content-Type: application/json  
  
{  
  "userPassword": "123456",  
  "newPassword": "123456"  
}  
{  
  "code": 1,  
  "msg": "成功",  
  "data": {  
    "userId": 2,  
    "userName": "李四",  
    "userPassword": null,  
    "newPassword": null,  
    "userHeadImg": "http://192.168.23.1/abc.jpg",  
    "userFocus": 0,  
    "userFollow": 0,  
    "userArticles": 0  
  }  
}  
  
###  
根据sessionid查询用户，53DFEFBA26BF590F65B728E1C06E4753为sessionid  
###  
GET http://web.springboot.cn/user/getUser/53DFEFBA26BF590F65B728E1C06E4753  
###  
  
###  
根据用户名查找用户  
###  
GET http://web.springboot.cn/user/findByUserName  
Content-Type: application/json  
  
{  
  "userName": "张三"  
}  
{  
  "userId": 1,  
  "userName": "张三",  
  "userPassword": null,  
  "newPassword": null,  
  "userHeadImg": "http://192.168.23.1/张三ac5fd6d7-a2fb-4e8e-b4c2-7f67c6ef82a9.jpg",  
  "userFocus": 0,  
  "userFollow": 0,  
  "userArticles": 14  
}  
  
###  
新增帖子，可以没有图片，传入用户id，如下面的1  
多文件上传base64用 @ 符号连接在一起，用json上传，如下  
返回数据articlePhoto为用逗号分隔的字符串  
Photos为字符串数组，二者数据一样  
###  
POST http://web.springboot.cn/articleFourm/intercept/save/1  
Content-Type: application/json  
  
{  
  "articleContent": "abcdefghijklmn",  
  "articlePhoto": "data:image/jpeg;base64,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@data:image/jpeg;base64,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"  
}  
{  
  "code": 1,  
  "msg": "成功",  
  "data": {  
    "articleId": 18,  
    "articleContent": "abcdefghijklmn",  
    "user": {  
      "userId": 1,  
      "userName": "张三",  
      "userPassword": null,  
      "newPassword": null,  
      "userHeadImg": "http://192.168.23.1/张三ac5fd6d7-a2fb-4e8e-b4c2-7f67c6ef82a9.jpg",  
      "userFocus": 2,  
      "userFollow": 0,  
      "userArticles": 14  
    },  
    "articlePublicTime": "2019-12-28 19:25:36",  
    "articleLike": 0,  
    "articleCollect": 0,  
    "articlePhoto": "http://192.168.23.1/article8701a723-890c-455f-9bb9-36a268769ad9.jpg,http://192.168.23.1/article15f1a89b-f358-49bf-95d6-a36bf61b950a.jpg,http://192.168.23.1/article1bbb806c-473c-465f-b41e-200febdaea18.png",  
    "articleCommentTimes": 0,  
    "isLike": 0,  
    "collect": 0,  
    "photos": [  
      "http://192.168.23.1/article8701a723-890c-455f-9bb9-36a268769ad9.jpg",  
      "http://192.168.23.1/article15f1a89b-f358-49bf-95d6-a36bf61b950a.jpg",  
      "http://192.168.23.1/article1bbb806c-473c-465f-b41e-200febdaea18.png"  
    ]  
  }  
}  
  
###  
根据帖子的Id ，删除帖子  
###  
DELETE http://web.springboot.cn/articleFourm/intercept/deleteById/12  
{  
  "code": 1,  
  "msg": "成功",  
  "data": null  
}  
  
###  
点赞帖子传入帖子Id, 如下面的10  
###  
POST http://web.springboot.cn/articleLike/intercept/save/10  
Content-Type: application/json  
  
{  
  "userId": "1"  
}  
{  
  "code": 1,  
  "msg": "成功",  
  "data": null  
}  
  
###  
根据帖子的id，取消点赞，如下面的10  
###  
DELETE http://web.springboot.cn/articleLike/intercept/deleteById/1  
Content-Type: application/json  
  
{  
  "userId": "1"  
}  
{  
  "code": 1,  
  "msg": "成功",  
  "data": null  
}  
  
###  
根据帖子的内容模糊查询，传入用户id，如下面的1，（如果没有登录id就传入0）判断该用户是否已经点赞或收藏了帖子，num默认为0，即第一页，size默认为15，表示页面的大小  
isLike为是否已点赞（1为点赞，0为没有点赞）  
collect为是否收藏（1为收藏，0为没有收藏）  
user里的isFocus表示有没有关注该用户（1为关注，0为没有关注）  
###  
GET http://web.springboot.cn/articleFourm/findByContent/1?num=0&size=2  
Content-Type: application/json  
  
{  
  "articleContent":"a"  
}  
  
{  
  "content": [  
    {  
      "articleId": 18,  
      "articleContent": "abcdefghijklmn",  
      "user": {  
        "userId": 1,  
        "userName": "张三",  
        "userPassword": null,  
        "newPassword": null,  
        "isFocus": 0,  
        "userHeadImg": "http://192.168.23.1/abc.jpg",  
        "userFocus": 2,  
        "userFollow": 0,  
        "userArticles": 14  
      },  
      "articlePublicTime": "2019-12-28 19:25:37",  
      "articleLike": 0,  
      "articleCollect": 0,  
      "articlePhoto": "http://192.168.23.1/article8701a723-890c-455f-9bb9-36a268769ad9.jpg,http://192.168.23.1/article15f1a89b-f358-49bf-95d6-a36bf61b950a.jpg,http://192.168.23.1/article1bbb806c-473c-465f-b41e-200febdaea18.png",  
      "articleCommentTimes": 0,  
      "isLike": 0,  
      "collect": 0,  
      "photos": [  
        "http://192.168.23.1/article8701a723-890c-455f-9bb9-36a268769ad9.jpg",  
        "http://192.168.23.1/article15f1a89b-f358-49bf-95d6-a36bf61b950a.jpg",  
        "http://192.168.23.1/article1bbb806c-473c-465f-b41e-200febdaea18.png"  
      ]  
    },  
    {  
      "articleId": 17,  
      "articleContent": "aaa",  
      "user": {  
        "userId": 5,  
        "userName": "aaa",  
        "userPassword": null,  
        "newPassword": null,  
        "isFocus": 1,  
        "userHeadImg": "http://192.168.23.1/abc.jpg",  
        "userFocus": 0,  
        "userFollow": 0,  
        "userArticles": 3  
      },  
      "articlePublicTime": "2019-12-28 18:56:24",  
      "articleLike": 0,  
      "articleCollect": 0,  
      "articlePhoto": ",http://192.168.23.1/articlebeb6e1c8-22ba-4c9b-9edc-18565c303be1.png,http://192.168.23.1/articlec67825f8-cee6-4f63-805b-62f6922f422c.jpg,http://192.168.23.1/article4d85f244-d8b5-4083-b1e8-989ddeb6ba53.jpg",  
      "articleCommentTimes": 0,  
      "isLike": 0,  
      "collect": 0,  
      "photos": [  
        "",  
        "http://192.168.23.1/articlebeb6e1c8-22ba-4c9b-9edc-18565c303be1.png",  
        "http://192.168.23.1/articlec67825f8-cee6-4f63-805b-62f6922f422c.jpg",  
        "http://192.168.23.1/article4d85f244-d8b5-4083-b1e8-989ddeb6ba53.jpg"  
      ]  
    }  
  ],  
  "pageable": {  
    "sort": {  
      "sorted": true,  
      "unsorted": false,  
      "empty": false  
    },  
    "offset": 0,  
    "pageNumber": 0,  
    "pageSize": 2,  
    "paged": true,  
    "unpaged": false  
  },  
  "totalPages": 8,  
  "totalElements": 15,  
  "last": false,  
  "number": 0,  
  "size": 2,  
  "sort": {  
    "sorted": true,  
    "unsorted": false,  
    "empty": false  
  },  
  "numberOfElements": 2,  
  "first": true,  
  "empty": false  
}  
  
###  
查询所有帖子，传入用户id，如下面的1，（如果没有登录id就传入0）判断该用户是否已经点赞或收藏了帖子，num默认为0，即第一页，size默认为15，表示页面的大小  
###  
GET http://web.springboot.cn/articleFourm/findAll/1?num=&size=  
  
结果格式同上  
  
###  
根据用户id查询用户发的帖子，num默认为0，即第一页，size默认为15，表示页面的大小  
###  
GET http://web.springboot.cn/articleFourm/findByUserId/1?num=&size=  
{  
  "content": [  
    {  
      "articleId": 17,  
      "articleContent": "aaa",  
      "user": null,  
      "articlePublicTime": "2019-12-28 18:56:24",  
      "articleLike": 0,  
      "articleCollect": 0,  
      "articlePhoto": ",http://192.168.23.1/articlebeb6e1c8-22ba-4c9b-9edc-18565c303be1.png,http://192.168.23.1/articlec67825f8-cee6-4f63-805b-62f6922f422c.jpg,http://192.168.23.1/article4d85f244-d8b5-4083-b1e8-989ddeb6ba53.jpg",  
      "articleCommentTimes": 0,  
      "isLike": 0,  
      "collect": 0,  
      "photos": [  
        "",  
        "http://192.168.23.1/articlebeb6e1c8-22ba-4c9b-9edc-18565c303be1.png",  
        "http://192.168.23.1/articlec67825f8-cee6-4f63-805b-62f6922f422c.jpg",  
        "http://192.168.23.1/article4d85f244-d8b5-4083-b1e8-989ddeb6ba53.jpg"  
      ]  
    },  
    {  
      "articleId": 15,  
      "articleContent": "aaa",  
      "user": null,  
      "articlePublicTime": "2019-12-28 17:19:56",  
      "articleLike": 0,  
      "articleCollect": 0,  
      "articlePhoto": ",http://192.168.23.1/article0b4daf37-cebf-4dc5-8188-bb3ffff977b9.jpg,http://192.168.23.1/articled05997ad-55c8-4994-914c-2e68898442c6.jpg,http://192.168.23.1/article69aeb83c-cc67-4f90-bab7-aecb4897c99a.png",  
      "articleCommentTimes": 0,  
      "isLike": 0,  
      "collect": 0,  
      "photos": [  
        "",  
        "http://192.168.23.1/article0b4daf37-cebf-4dc5-8188-bb3ffff977b9.jpg",  
        "http://192.168.23.1/articled05997ad-55c8-4994-914c-2e68898442c6.jpg",  
        "http://192.168.23.1/article69aeb83c-cc67-4f90-bab7-aecb4897c99a.png"  
      ]  
    },  
    {  
      "articleId": 14,  
      "articleContent": "aaa",  
      "user": null,  
      "articlePublicTime": "2019-12-28 17:13:34",  
      "articleLike": 0,  
      "articleCollect": 0,  
      "articlePhoto": ",http://192.168.23.1/article89eaa33e-caa6-4368-9680-8aac250f4188.jpg,http://192.168.23.1/article41deb3da-e9af-497d-b58a-439f40ef25e3.jpg,http://192.168.23.1/article26cd2af2-5a08-41af-b636-e01da6c8515b.png",  
      "articleCommentTimes": 0,  
      "isLike": 0,  
      "collect": 0,  
      "photos": [  
        "",  
        "http://192.168.23.1/article89eaa33e-caa6-4368-9680-8aac250f4188.jpg",  
        "http://192.168.23.1/article41deb3da-e9af-497d-b58a-439f40ef25e3.jpg",  
        "http://192.168.23.1/article26cd2af2-5a08-41af-b636-e01da6c8515b.png"  
      ]  
    }  
  ],  
  "pageable": {  
    "sort": {  
      "sorted": true,  
      "unsorted": false,  
      "empty": false  
    },  
    "offset": 0,  
    "pageNumber": 0,  
    "pageSize": 15,  
    "paged": true,  
    "unpaged": false  
  },  
  "totalPages": 1,  
  "totalElements": 3,  
  "last": true,  
  "number": 0,  
  "size": 15,  
  "sort": {  
    "sorted": true,  
    "unsorted": false,  
    "empty": false  
  },  
  "numberOfElements": 3,  
  "first": true,  
  "empty": false  
}  
  
###  
增加帖子的评论，传入帖子的id，如下面的2  
###  
POST http://web.springboot.cn/articleComment/intercept/save/2  
Content-Type: application/json  
  
{  
  "userId":"1",  
  "commentContent":"呃呃呃呃呃呃呃呃呃呃呃呃呃呃"  
}  
{  
  "code": 1,  
  "msg": "成功",  
  "data": {  
    "commentId": 1,  
    "userId": 1,  
    "commentContent": "呃呃呃呃呃呃呃呃呃呃呃呃呃呃",  
    "isTop": 0,  
    "commentLike": 0,  
    "commentReply": 0,  
    "commentCreateTime": "2019-12-28 14:25:12"  
  }  
}  
  
###  
根据评论id删除评论，如下面的8  
###  
DELETE http://web.springboot.cn/articleComment/intercept/deleteById/8  
{  
  "code": 1,  
  "msg": "成功",  
  "data": null  
}  
  
###  
点赞评论传入评论Id，如下面的3，传入点赞或取消点赞信息，如下的0（1为点赞，其他为取消点赞）  
###  
PUT http://web.springboot.cn/articleComment/intercept/updateLike/3/1  
{  
  "code": 1,  
  "msg": "成功",  
  "data": null  
}  
  
###  
评论置顶，传入评论id，如下面的1，传入置顶或取消置顶信息，如下的0（1为置顶，其他为取消置顶）  
###  
PUT http://web.springboot.cn/articleComment/intercept/updateTop/1/0  
{  
  "code": 1,  
  "msg": "成功",  
  "data": null  
}  
  
###  
增加评论的评论，传入评论的id，如下面的5  
###  
POST http://web.springboot.cn/articleReply/intercept/save/5  
Content-Type: application/json  
  
{  
  "replyType":"1",  
  "replyId":"1",  
  "toUserName":"zszs",  
  "fromUserName":"dsadada",  
  "replyContent":"测试"  
}  
{  
  "code": 1,  
  "msg": "成功",  
  "data": {  
    "id": 1,  
    "replyType": 1,  
    "replyId": 1,  
    "toUserName": "zszs",  
    "fromUserName": "dsadada",  
    "replyContent": "测试"  
  }  
}  
  
###  
根据评论的评论的id，删除评论的评论  
###  
DELETE http://web.springboot.cn/articleReply/intercept/deleteById/5  
{  
  "code": 1,  
  "msg": "成功",  
  "data": null  
}  
  
###  
根据评论的id，查找评论的评论，num默认为0，即第一页，size默认为15，表示页面的大小  
###  
GET http://web.springboot.cn/articleReply/findByCommentId/5?num=&size=  
###  
{  
  "content": [  
    {  
      "id": 3,  
      "replyType": 1,  
      "replyId": 1,  
      "toUserName": "zszs",  
      "fromUserName": "dsadada",  
      "replyContent": "测试"  
    },  
    {  
      "id": 4,  
      "replyType": 1,  
      "replyId": 1,  
      "toUserName": "zszs",  
      "fromUserName": "dsadada",  
      "replyContent": "测试"  
    },  
    {  
      "id": 5,  
      "replyType": 1,  
      "replyId": 1,  
      "toUserName": "zszs",  
      "fromUserName": "dsadada",  
      "replyContent": "测试"  
    }  
  ],  
  "pageable": {  
    "sort": {  
      "sorted": false,  
      "unsorted": true,  
      "empty": true  
    },  
    "offset": 0,  
    "pageNumber": 0,  
    "pageSize": 15,  
    "paged": true,  
    "unpaged": false  
  },  
  "totalPages": 1,  
  "totalElements": 3,  
  "last": true,  
  "number": 0,  
  "size": 15,  
  "sort": {  
    "sorted": false,  
    "unsorted": true,  
    "empty": true  
  },  
  "numberOfElements": 3,  
  "first": true,  
  "empty": false  
}  
  
###  
收藏帖子  
###  
POST http://web.springboot.cn/articleCollect/intercept/save  
Content-Type: application/json  
  
{  
  "userId":"1",  
  "articleId":"2"  
}  
{  
  "code": 1,  
  "msg": "成功",  
  "data": {  
    "collectId": 1,  
    "articleId": 2,  
    "userId": 1  
  }  
}  
  
###  
根据帖子的id，取消收藏，如下面的2  
###  
DELETE http://web.springboot.cn/articleCollect/intercept/deleteByArticleId  
Content-Type: application/json  
  
{  
  "userId":"1",  
  "articleId":"2"  
}  
{  
  "code": 1,  
  "msg": "成功",  
  "data": null  
}  
  
###  
根据收藏的帖子id查用户，传入帖子id，如下面的2，num默认为0，即第一页，size默认为15，表示页面的大小  
###  
GET http://web.springboot.cn/articleCollect/intercept/findArticle/2?num=&size=  
[  
  {  
    "userId": 1,  
    "userName": "张三",  
    "userPassword": null,  
    "newPassword": null,  
    "userHeadImg": "http://192.168.23.1/张三ac5fd6d7-a2fb-4e8e-b4c2-7f67c6ef82a9.jpg",  
    "userFocus": 0,  
    "userFollow": 0,  
    "userArticles": 14  
  },  
  {  
    "userId": 2,  
    "userName": "李四",  
    "userPassword": null,  
    "newPassword": null,  
    "userHeadImg": "http://192.168.23.1/abc.jpg",  
    "userFocus": 0,  
    "userFollow": 0,  
    "userArticles": 0  
  }  
]  
  
###  
根据用户id查询用户收藏的帖子，传入用户id，如下面的1，num默认为0，即第一页，size默认为15，表示页面的大小  
###  
GET http://web.springboot.cn/articleCollect/intercept/findUser/1?num=&size=  
  
[  
  {  
    "articleId": 2,  
    "articleContent": "abcdefghijklmn",  
    "user": {  
      "userId": 1,  
      "userName": "张三",  
      "userPassword": null,  
      "newPassword": null,  
      "userHeadImg": "http://192.168.23.1/张三ac5fd6d7-a2fb-4e8e-b4c2-7f67c6ef82a9.jpg",  
      "userFocus": 2,  
      "userFollow": 0,  
      "userArticles": 14  
    },  
    "articlePublicTime": null,  
    "articleLike": 0,  
    "articleCollect": 1,  
    "articlePhoto": null,  
    "articleCommentTimes": 10,  
    "isLike": 0,  
    "collect": 0,  
    "photos": null  
  },  
  {  
    "articleId": 3,  
    "articleContent": "abcdefghijklmn",  
    "user": {  
      "userId": 1,  
      "userName": "张三",  
      "userPassword": null,  
      "newPassword": null,  
      "userHeadImg": "http://192.168.23.1/张三ac5fd6d7-a2fb-4e8e-b4c2-7f67c6ef82a9.jpg",  
      "userFocus": 2,  
      "userFollow": 0,  
      "userArticles": 14  
    },  
    "articlePublicTime": null,  
    "articleLike": 0,  
    "articleCollect": 0,  
    "articlePhoto": null,  
    "articleCommentTimes": 0,  
    "isLike": 0,  
    "collect": 0,  
    "photos": null  
  }  
]  
  
###  
用户与用户之间的关注， 如下，2为粉丝id  
###  
POST http://web.springboot.cn/userFollow/intercept/save  
Content-Type: application/json  
  
{  
  "starId": "3",  
  "fansId": "2"  
}  
{  
  "code": 1,  
  "msg": "成功",  
  "data": {  
    "followId": 2,  
    "starId": 3,  
    "fansId": 2  
  }  
}  
  
###  
用户取消关注， 如下，2为粉丝id  
###  
DELETE http://web.springboot.cn/userFollow/intercept/deleteById  
Content-Type: application/json  
  
{  
  "starId": "3",  
  "fansId": "2"  
}  
{  
  "code": 1,  
  "msg": "成功",  
  "data": null  
}  
  
###  
根据用户id查询已关注的人num默认为0，即第一页，size默认为15，表示页面的大小  
  
###  
GET http://web.springboot.cn/userFollow/intercept/findFans/1?num=&size=  
###  
[  
  {  
    "userId": 3,  
    "userName": "abc",  
    "userPassword": null,  
    "newPassword": null,  
    "userHeadImg": "http://192.168.23.1/abc.jpg",  
    "userFocus": 1,  
    "userFollow": 3,  
    "userArticles": 0  
  },  
  {  
    "userId": 4,  
    "userName": "adc",  
    "userPassword": null,  
    "newPassword": null,  
    "userHeadImg": "http://192.168.23.1/abc.jpg",  
    "userFocus": 1,  
    "userFollow": 3,  
    "userArticles": 0  
  }  
]  
  
###  
根据用户id查询粉丝num默认为0，即第一页，size默认为15，表示页面的大小  
###  
GET http://web.springboot.cn/userFollow/intercept/findUser/3?num=&size=  
[  
  {  
    "userId": 1,  
    "userName": "张三",  
    "userPassword": null,  
    "newPassword": null,  
    "userHeadImg": "http://192.168.23.1/张三ac5fd6d7-a2fb-4e8e-b4c2-7f67c6ef82a9.jpg",  
    "userFocus": 2,  
    "userFollow": 0,  
    "userArticles": 14  
  },  
  {  
    "userId": 2,  
    "userName": "李四",  
    "userPassword": null,  
    "newPassword": null,  
    "userHeadImg": "http://192.168.23.1/abc.jpg",  
    "userFocus": 2,  
    "userFollow": 0,  
    "userArticles": 0  
  },  
  {  
    "userId": 4,  
    "userName": "adc",  
    "userPassword": null,  
    "newPassword": null,  
    "userHeadImg": "http://192.168.23.1/abc.jpg",  
    "userFocus": 1,  
    "userFollow": 3,  
    "userArticles": 0  
  }  
]  