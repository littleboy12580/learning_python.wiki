# 介绍
Json Web Token（JWT）是一个很轻巧的规范，该规范允许我们使用JWT在用户和服务器之间传递安全可靠的信息
# 组成
一个JWT实际上就是一个字符串，它由三部分组成：头部，载荷与签名
## 头部
## 载荷
首先一个添加好友的请求json示例如下：             
```python
{
    "iss": "John Wu JWT",
    "iat": 1441593502,
    "exp": 1441594722,
    "aud": "www.example.com",
    "sub": "jrocket@example.com",
    "from_user": "B",
    "target_user": "A"
}
```
前五个字段都是JWT标准所定义的    

* iss：该JWT的签发者
* sub：该JWT所面向的用户
* aud：接收该JWT的一方
* exp：什么时候过期
* ist：在什么时候签发的

将上面的JSON对象进行base64编码可以得到下面的字符串，该字符串即为JWT的载荷（Payload）
```python
eyJpc3MiOiJKb2huIFd1IEpXVCIsImlhdCI6MTQ0MTU5MzUwMiwiZXhwIjoxNDQxNTk0NzIyLCJhdWQiOiJ3d3cuZXhhbXBsZS5jb20iLCJzdWIiOiJqcm9ja2V0QGV4YW1wbGUuY29tIiwiZnJvbV91c2VyIjoiQiIsInRhcmdldF91c2VyIjoiQSJ9
```
