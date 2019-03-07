Welcome to the browser_crawler wiki!

# webserver.js
## 简介：基于phantomjs webserver的简易浏览器爬虫(Description: A simple browser crawler based on phantomjs webserver)
### 如何运行它？How to run it?
执行命令行:(Execute command line in shell)

_./phantomjs webserver.js `<`port`>`_

然后通过浏览器或者curl直接发起抓取请求：(Then open it in browser or by curl)

_http://`<`host`>`:`<`port`>`/?url=http://www.sohu.com/_

此外，还可以加入点击事件（结合css选择器）来完成登录，并注入javascript代码，让它持续产出数据
（Moreover, it could be used to do login by sending click event with css selector, even injects javascript code into source html, and make it producing data as well）

