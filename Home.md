Welcome to the browser_crawler wiki!

# webserver.js
## Description: A simple browser crawler based on phantomjs webserver(简介：基于phantomjs webserver的简易浏览器爬虫)
### How to run it? 如何运行它？
Execute command line in shell:(执行命令行)

_./phantomjs webserver.js `<`port`>`_

Then open it in browser or by curl：(然后通过浏览器或者curl直接发起抓取请求)

_http://`<`host`>`:`<`port`>`/?url=http://www.sohu.com/_


Moreover, it could be used to do login by sending click event with css selector, even injects javascript code into source html, and make it producing data as well（此外，还可以加入点击事件（结合css选择器）来完成登录，并注入javascript代码，让它持续产出数据）


# sina_weibo.js
## 简介：用来抓取新浪微博关注账号的实时消息
### 基于slimerjs（Firefox)，自动登录，自动执行3s定期轮训点击新消息提示，触发ajax数据并获取更新的微博消息，正则匹配出其中的JSON格式的结构化数据，输出至标准输出或下游处理。

命令行：slimerjs --headless --debug=false weibo.js '{"username":"xxxx","password":"xxxx"}' 2>/dev/null



