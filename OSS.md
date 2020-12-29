# OSS域名
- 如果你使用OSS自带域名，如http://bucketname.oss.aliyuncs.com/object 访问静态文件时（文件类型包括：txt,html,htm,图片格式，视频格式，音频格式等），均限制在浏览器中以“另存为”下载的方式打开文件，而不能直接浏览该文件。若需要直接打开文件，请您绑定三级域名。也就是说您需要将自定义的域名访问绑定在属于自己的Bucket上面，即CNAME。域名绑定成功后，为了使用域名正常访问OSS，还需要添加CNAME记录指向存储空间对应的外网域名。

- OSS Bucket域名绑定可以参考：点击查看。图片处理服务绑定后，使用“域名/objectname@规则”的形式即可访问。

- 如果使用绑定域名也是直接下载，请查看下Object的HTTP头信息中Content-Type设置是否正确。比如：访问http://bucketname.oss.aliyuncs.com/index.html ，如果Object的Content-Type=application/octet-stream，访问会提示下载。设置为正确的格式例如Content-Type=audio/mp3就可以正常访问。
