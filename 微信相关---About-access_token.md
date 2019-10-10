### How to get access_token:

`https://api.weixin.qq.com/cgi-bin/token?grant_type=client_credential&appid=${conf.appid}&secret=${conf.secret}`

 How to get appid and secret: 开发 -> 管理员扫码生成

Period of validity access_token：
* If anyone call get access_token api, old access_token can't be used after 5mins
* access_token duration is 2 hours

***

### How to push msg to user
https://api.weixin.qq.com/cgi-bin/message/wxopen/template/uniform_send?access_token=   POST


`
{
    "touser": --user's openId,
    "weapp_template_msg":{
        "template_id": --从微信后台模板消息中获取,
        "page": --点击查看详情 应该进入哪个页面,
        "form_id": --当用户通过小程序提交表单会自动生成 推送消息成功后form_id作废 如果没成功还可以使用,
        "data":{
            "keyword1":{
                "value":""
            },
            "keyword2":{
                "value":""
            },
            "keyword3":{
                "value":""
            }
        }
    }
}
`

***
小程序后台分为项目成员(运营者权限，开发者权限，数据分析者（基础分析）)和体验成员

 * 开发版本-->可设置为体验版
       --> 可提交审核
* 审核通过的版本 --> 可设置为线上版本


***
发布上线

预览（在开发者工具中） -> 上传代码 -> 提交审核



