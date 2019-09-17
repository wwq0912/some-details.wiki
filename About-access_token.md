### How to get access_token:

`https://api.weixin.qq.com/cgi-bin/token?grant_type=client_credential&appid=${conf.appid}&secret=${conf.secret}`

 How to get appid and secret: 开发 -> 管理员扫码生成

Period of validity access_token：
* If anyone call get access_token api, old access_token can't be used after 5mins
* access_token duration is 2 hours
