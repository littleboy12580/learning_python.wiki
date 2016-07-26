# Python的类
## 运算符重载
在类中通过双下划线命名的方法(__X__)是特殊钩子，可以通过这种命名来对运算符进行重载
```python
class ThirdClass(SecondClass):    #继承了SecondClass
    def __init__(self,value):        #构造函数
        self.data = value
    def __add__(self,other):       #重载了+运算符
        return ThirdClass(self.data + other)
    def __str__(self):
        return '[ThirdClass: %s]' % self.data      #重载了字符串显示

a = ThirdClass('abc')
print(a)
b = a + 'xyz'
print(b)
```
上面代码最后的结果为
```python
[ThirdClass: abc]
[ThirdClass: abcxyz]
```
## 类的方法
类中的方法必须明确列出self参数，否则Python无法猜测简单函数是否最终会变成类的方法。
## 特殊类属性
Python中有两个常用的内省工具可以让我们访问对象实现的一些内部机制
### instance.__class__
该属性提供了一个从实例到创建它的类的链接，有一个__name__和一个__bases__序列，name显示实例对应的类的名称，bases显示对应类的基类
```python
bob = Person()
bob.__class__
bob.__class__.__name__
```
第一个返回的是类对象，第二个返回的是类对象的名称
### object.__dict__
该属性提供一个字典，能够获取对象中的各种属性
```python
list(bob.__dict__.keys)
```
返回的是bob实例里的各种属性名
## 对象持久化
Python通过3个标准的库模块来实现对象持久化
### pickle
任意Python对象和字节串之间的序列化：使用pickle把对象存储为简单的普通文件，载入的时候使用unpickle来还原最初的对象
### dbm
实现一个可通过键访问的文件系统，以存储字符串
### shelve
使用另两个模块按照键把Python对象存储到一个文件中：shelve使用pickle把一个对象转换为其pickle化的字符串，并将其存储在一个dbm文件中的键之下；随后载入的时候shelve通过键获取pickle化的字符串，并用pickle在内存中重新创建最初的对象
```python
bob = Person()
sue = Person()
tom = Person()
import shelve
db = shelve.open('filename')        #创建dbm文件系统
for object in (bob,sue,tom):
    db[object.name] = object          #将实例名称作为键值
db.close()
```
## 命名空间
### 变量名解析规则
* 无点号运算的变量名（eg：X）与作用域相对应
* 点号的属性名（eg：object.X）使用的是对象的命名空间
* 有些作用域会对对象的命名空间进行初始化（模块和类）

### 命名空间字典
* 模块的命名空间实际上是以字典的形式实现，类与实例对象也一样。
* 属性点号运算其实内部就是字典的索引运算，而属性继承其实就是搜索链接的字典
* 实例通过__class__属性链接到它对应的类，类则通过__bases__属性获得其父类的元组
* 当类为self属性赋值时，会填入实例对象。即属性最后会位于实例的属性命名空间字典内，而不是类的。
* 每个实例都有独立的命名空间字典

## 类与模块的关系
### 模块
* 是数据/逻辑包
* 通过编写Python文件或C扩展来创建
* 通过导入来使用

### 类
* 实现新的对象
* 由class语句创建
* 通过调用来使用
* 总是位于一个模块中
* 支持一些模块所不支持的额外功能，如运算符重载，多实例生成和继承