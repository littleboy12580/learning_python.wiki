# 运算符重载
## 意义
运算符重载只是意味着在类方法中拦截内置的操作，当类的实例出现在内置操作中，Python自动调用重载的方法，方法的返回值变成了相应操作的结果。
## 作用
* 运算符重载让类拦截常规的Python运算
* 类可重载所有Python表达式运算符
* 类也可重载打印，函数调用，属性点号运算等内置运算
* 重载使类实例的行为像内置类型
* 重载是通过提供特殊名称的类方法来实现的

## 常见的运算符重载方法

<table border="1" cellpadding="1" cellspacing="1" width="600">
<tbody>
	<tr>
	<td><strong>方法</strong></td>
	<td><strong>重载</strong></td>
	<td><strong>调用</strong></td>
	</tr>
	<tr>
	<td>__init__</td>
	<td>构造函数</td>
	<td>对象建立：X = Class(args)</td>
	</tr>
	<tr>
	<td>__del__</td>
	<td>析构函数</td>
	<td>X对象收回</td>
	</tr>
	<tr>
	<td>__add__</td>
	<td>运算符+</td>
	<td>如果没有_iadd_,X+Y,X+=Y</td>
	</tr>
	<tr>
	<td>__or__</td>
	<td>运算符|(位OR)</td>
	<td>如果没有_ior_,X|Y,X|=Y</td>
	</tr>
	<tr>
	<td>__repr__,__str__</td>
	<td>打印、转换</td>
	<td>print（X）、repr(X),str(X)</td>
	</tr>
	<tr>
	<td>__call__</td>
	<td>函数调用</td>
	<td>X(*args,**kargs)</td>
	</tr>
	<tr>
	<td>__getattr__</td>
	<td>点号运算</td>
	<td>X.undefined</td>
	</tr>
	<tr>
	<td>__setattr__</td>
	<td>属性赋值语句</td>
	<td>X.any = value</td>
	</tr>
	<tr>
	<td>__delattr__</td>
	<td>属性删除</td>
	<td>del X.any</td>
	</tr>
	<tr>
	<td>__getattribute__</td>
	<td>属性获取</td>
	<td>X.any</td>
	</tr>
	<tr>
	<td>__getitem__</td>
	<td>索引运算</td>
	<td>X[key],X[i:j],没__iter__时的for循环和其他迭代器</td>
	</tr>
	<tr>
	<td>__setitem__</td>
	<td>索引赋值语句</td>
	<td>X[key] = value,X[i:j] = sequence</td>
	</tr>
	<tr>
	<td>__delitem__</td>
	<td>索引和分片删除</td>
	<td>del X[key],del X[i:j]</td>
	</tr>
	<tr>
	<td>__len__</td>
	<td>长度</td>
	<td>len(X),如果没有__bool__,真值测试</td>
	</tr>
	<tr>
	<td>__bool__</td>
	<td>布尔测试</td>
	<td>bool(X),真测试</td>
	</tr>
	<tr>
	<td>__lt__,__gt__,</td>
	<td>特定的比较</td>
	<td>X &lt; Y,X &gt; Y</td>
	</tr>
	<tr>
	<td>__le__,__ge__,</td>
	<td>&nbsp;</td>
	<td>X&lt;=Y,X &gt;= Y</td>
	</tr>
	<tr>
	<td>__eq__,__ne__</td>
	<td>&nbsp;</td>
	<td>X == Y,X != Y</td>
	</tr>
	<tr>
	<td>__radd__</td>
	<td>右侧加法</td>
	<td>Other+X</td>
	</tr>
	<tr>
	<td>__iadd__</td>
	<td>实地（增强的）加法</td>
	<td>X += Y （or else __add__）</td>
	</tr>
	<tr>
	<td>__iter__,__next__</td>
	<td>迭代环境</td>
	<td>I = iter(X),next(I)</td>
	</tr>
	<tr>
	<td>__contains__</td>
	<td>成员关系测试</td>
	<td>item in X （任何可迭代的）</td>
	</tr>
	<tr>
	<td>__index__</td>
	<td>整数值</td>
	<td>hex(X),bin(X),oct(X),O[X],O[X:]</td>
	</tr>
	<tr>
	<td>__enter__,__exit__</td>
	<td>环境管理器</td>
	<td>with obj as var:</td>
	</tr>
	<tr>
	<td>__get__,__set__</td>
	<td>描述符属性</td>
	<td>X.attr,X.attr = value,del X.attr</td>
	</tr>
	<tr>
	<td>__new__</td>
	<td>创建</td>
	<td>在__init__之前创建对象</td>
	</tr>
</tbody>
</table>

## 分片与索引
分片的重载是__getitem__;而索引的重载是__index__,针对一个实例返回一个整数值
### 分片重载
```python
class Indexer:
    data = [5,6,7,8,9]
    def __getitem__(self.index):
        print('getitem:',index)
        return self.data[index]
X = Indexer()
X[0]
X[2:4]
```
最终结果为
```python
getitem:0
5
getitem:slice(2,4,None)
[7,8]
```
### 索引重载
```python
class C:
    def __index__(self):
        return 255
X = C()
oct(X)
('C' * 256)[X]
```
最终结果为
```python
'0o377'
'C'
```
## 属性引用：__getattr__与__setattr__
### __getattr__
当对未定义（不存在）属性名称和实例进行点号运算时，就会用属性名称作为字符串调用这个方法；但如果Python可以通过其继承树搜索流程找到这个属性，该方法就不会被调用。
```python
class empty:
    def __getattr__(self,attrname):
        if attrname == "age":
            return 40
        else:
            raise AttributeError,attrname
X = empty()
X.age
X.name
```
第一个语句结果为40，第二个会触发异常

此时的age变成了动态计算的属性
### __setattr__
想使用该方法，要确定是通过对属性字典做索引运算来赋值任何实例属性,即是使用self.__dict__['name'] = x而不是self.name = x
## __repr__和__str__返回字符串表达形式
打印操作首先尝试__str__和str内置函数，如果没有定义__str__，打印使用__repr__，不过在交互模式下只使用__repr__

为了确保一个定制显示能够在所有的环境中都显示而不管容器是什么，一般都是用__repr__
## 右侧加法__radd__
当+右侧的对象是类实例而左边对象不是类实例时，Python会调用__radd__方法，其余情况则由左侧对象调用__add__方法。
```python
class Commuter:
    def __init__(self,val):
        self.val = val
    def __add__(self,other):
        print('add',self.val,other)
        return self.val + other
    def __radd__(self,other):
        print('radd',self.val,other)
        return other + self.val
x = Commuter(88)
y = Commuter(99)
x + 1
1 + y
```
运行结果为
```python
add 88 1
89
radd 99 1
100
```
## Call表达式__call__
当调用实例时，使用__call__方法，该方法支持各种参数传递方式，传递给实例的任何内容都会传递给该方法，包括通常隐式的实例参数,例如
```python
class C:
    def __call__(self,a,b,c=5,d=6):pass
class C:
    def __call__(self,*args,**kwargs):pass
class C:
    def __call__(self,*args,**kwargs):pass
```
都能匹配如下所有的实例调用
```python
X = C()
X(1,2)
X(1,2,3,4)
X(a=1,b=2,d=4)
X(*[1,2],**dict(c=3,d=4))
X(1,*(2,),c=3,**dict(d=4))
```
具体例子如下：
```python
class Prod:
    def __init__(self,value):
        self.value = value
    def __call__(self,other):
        return self.value * other
x = Prod(2)
x(3)
x(4)
```
运行结果为6和8