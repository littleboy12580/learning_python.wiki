# 概念
Scrapy是一个为了爬取网站数据，提取结构性数据而编写的应用框架。 可以应用在包括数据挖掘，信息处理或存储历史数据等一系列的程序中
# 入门教程
## 创建项目
进入打算存储代码的目录中，运行下列命令
```python
scrapy start project <项目名>
```
该命令将会创建包含下列内容的 tutorial (此处项目名为tutorial)目录
```python
tutorial/
    scrapy.cfg
    tutorial/
        __init__.py
        items.py
        pipelines.py
        settings.py
        spiders/
            __init__.py
            ...
```
## 定义Item
Item 是保存爬取到的数据的容器；其使用方法和python字典类似；它提供了额外保护机制来避免拼写错误导致的未定义字段错误；                                                         
类似在ORM中做的一样，可以通过创建一个 scrapy.Item 类， 并且定义类型为 scrapy.Field 的类属性来定义一个Item；例如编辑 tutorial 目录中的 items.py 文件来创建一个名为DmozItem的Item：                                                      
```python
import scrapy

class DmozItem(scrapy.Item):
    title = scrapy.Field()
    link = scrapy.Field()
    desc = scrapy.Field()
```
## 编写Spider
Spider是用户编写用于从单个网站(或者一些网站)爬取数据的类。其包含了一个用于下载的初始URL，如何跟进网页中的链接以及如何分析页面中的内容， 提取生成 item 的方法。

为了创建一个Spider，首先必须继承 scrapy.Spider 类， 且定义一些属性:

* name: 用于区别Spider。 该名字必须是唯一的，不可以为不同的Spider设定相同的名字。
* start_urls: 包含了Spider在启动时进行爬取的url列表。 因此，第一个被获取到的页面将是其中之一。 后续的URL则从初始的URL获取到的数据中提取。
* parse() 是spider的一个方法。 被调用时，每个初始URL完成下载后生成的 Response 对象将会作为唯一的参数传递给该函数。 该方法负责解析返回的数据(response data)，提取数据(生成item)以及生成需要进一步处理的URL的 Request 对象。

以下是一个spider代码实例，保存在tutorial/spiders 目录下的 dmoz_spider.py 文件中：
```python
import scrapy

class DmozSpider(scrapy.Spider):
    name = "dmoz"
    allowed_domains = ["dmoz.org"]
    start_urls = [
        "http://www.dmoz.org/Computers/Programming/Languages/Python/Books/",
        "http://www.dmoz.org/Computers/Programming/Languages/Python/Resources/"
    ]

    def parse(self, response):
        filename = response.url.split("/")[-2] + '.html'
        with open(filename, 'wb') as f:
            f.write(response.body)
```

## 爬取
进入项目的根目录，执行下列命令启动spider:
```python
scrapy crawl dmoz
```
scrapy为该spider的 start_urls 属性中的每个url创建了 scrapy.Request 对象，并将 parse 方法作为回调函数(callback)赋值给了Request。Request对象经过调度，执行生成 scrapy.http.Response 对象并送回给spider parse() 方法
## 提取Item
Scrapy使用了一种基于 XPath 和 CSS 表达式机制:Scrapy Selectors 来提取数据，推荐使用XPath方式，XPath的介绍见[XPath介绍](http://inter.gitlab.com/wanzeyao/my_project/wikis/xpath%E4%BB%8B%E7%BB%8D)

Selector有四个基本的方法:
* xpath(): 传入xpath表达式，返回该表达式所对应的所有节点的selector list列表 。
* css(): 传入CSS表达式，返回该表达式所对应的所有节点的selector list列表.
* extract(): 序列化该节点为unicode字符串并返回list。
* re(): 根据传入的正则表达式对数据进行提取，返回unicode字符串list列表。

## 提取数据
在spider中加入如下代码：
```python
import scrapy

class DmozSpider(scrapy.Spider):
    name = "dmoz"
    allowed_domains = ["dmoz.org"]
    start_urls = [
        "http://www.dmoz.org/Computers/Programming/Languages/Python/Books/",
        "http://www.dmoz.org/Computers/Programming/Languages/Python/Resources/"
    ]

    def parse(self, response):
        for sel in response.xpath('//ul/li'):
            title = sel.xpath('a/text()').extract()
            link = sel.xpath('a/@href').extract()
            desc = sel.xpath('text()').extract()
            print title, link, desc
```
现在尝试再次爬取dmoz.org，可以看到爬取到的网站信息被成功输出
## 使用Item
Item 对象是自定义的python字典。 可以使用标准的字典语法来获取到其每个字段的值。(字段即是之前用Field赋值的属性)；将爬取的数据返回，最终的代码如下：

```python
import scrapy

from tutorial.items import DmozItem

class DmozSpider(scrapy.Spider):
    name = "dmoz"
    allowed_domains = ["dmoz.org"]
    start_urls = [
        "http://www.dmoz.org/Computers/Programming/Languages/Python/Books/",
        "http://www.dmoz.org/Computers/Programming/Languages/Python/Resources/"
    ]

    def parse(self, response):
        for sel in response.xpath('//ul/li'):
            item = DmozItem()
            item['title'] = sel.xpath('a/text()').extract()
            item['link'] = sel.xpath('a/@href').extract()
            item['desc'] = sel.xpath('text()').extract()
            yield item
```
此时对dmoz.org进行爬取将会产生 DmozItem 对象

## 追踪链接(Following links)
当在回调函数中yield一个Request后, Scrpay将会调度,发送该请求,并且在该请求完成时,调用所注册的回调函数。基于此方法,可以根据所定义的跟进链接的规则,创建复杂的crawler,并且, 根据所访问的页面,提取不同的数据.

一种常见的方法是,回调函数负责提取一些item,查找能跟进的页面的链接, 并且使用相同的回调函数yield一个 Request:                                                  
```python
def parse_articles_follow_next_page(self, response):
    for article in response.xpath("//article"):
        item = ArticleItem()

        ... extract article data here

        yield item

    next_page = response.css("ul.navigation > li.next-page > a::attr('href')")
    if next_page:
        url = response.urljoin(next_page[0].extract())
        yield scrapy.Request(url, self.parse_articles_follow_next_page)
```

## 保存爬取到的数据
最简单存储爬取的数据的方式是使用 Feed exports:                                    
```python
scrapy crawl dmoz -o items.json
```
该命令将采用 JSON 格式对爬取的数据进行序列化，生成 items.json 文件