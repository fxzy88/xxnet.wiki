### XXnet使用方法和GoAgent差不多，简单地说，xxnet就是GoAgent和gogo的整合版。能够直观的看到运行代码

## 申请appid
* 首先你得有google账号，没有的去申请，然后通过去申请appid。（申请google账号在这里不多说明，不会的自行去百度）
   申请appid地址 https://appengine.google.com

 * 创建appid（应用id）：

      1.点击Creat Application，转到应用id创建页面，在Application Identifier:下面的输入框内输入应用id的名字（要求必须是6到30个字符之间。小写字母、数字和连字符是可以的。必须以字母开头，字母或者数字结尾，连字符结尾是被禁止的）

     2.点击Check Availability，如果提示“Sorry”那就修改一下（尽量用生僻的字符串，这样就不会出现Sorry），如果提示“Yes”就是这个名字可以用，然后勾选“I accept these terms”那一项，再点页面下方的Creat Application，如果跳转到的页面提示“Application Registered Successfully”那就表示这个id创建成功了。

    3.然后点击页面左上方的“Google app engine”转到id的列表页，再点Creat Application创建第2个id（注：每个谷歌账号允许创建25个appid，每个id每天是1G的流量，也就是说一个谷歌账号每天就是25G的流量，当天的流量用完后会在美国加州时间零时重置。一般个人使用只需要创建几个够用就行）

## 上传appid到服务端
1、打开http://127.0.0.1:8085/?module=goagent&menu=deploy ，按下图说明操作：
![](http://i4.tietuku.com/42cc5b145e4ccd76.png)
![](http://i4.tietuku.com/0252209010b5ad68.png)<br>
2、如果你成功做到这一步，那么恭喜你，你即将修成正果，只差最后一步。
打开http://127.0.0.1:8085/?module=goagent&menu=config ，然后老样子看图即可。
![](http://i4.tietuku.com/be7a1a71ab4ce795.png)<br>
3、当你点击“保存并重启”的那一刻，你就脱离了苦海，视频畅饮，没有任何限制<br>


