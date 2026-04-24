# python3语言学习
## 数据类型

type(object)查看数据类型，isinstance(object, class)判断object是不是class类型。

注意：type()不认为子类是父类类型，isinstance()认为子类是父类类型。

is用于比较身份。

### 不可变数据

#### Number

包含 int、float、bool、complex，int为长整型，bool是int的子类。

del可以删除对象引用。

注意：

* 可以为多个变量同时赋值，如a, b = 1, 2
* 一个变量可以通过赋值指向不同类型的对象（弱类型）
* 除法 / 返回一个浮点数， // 返回一个整数
* 混合计算时， 整型会转换为浮点数

#### String

单引号或者双引号包裹，反斜杠 `\` 转义特殊字符。

`+` 连接字符串，`*n` 复制字符串 `n` 次，三个引号可以跨越多行。没有单独的字符类型，一个字符是长度为1的字符串。

字符串赋值会报错。

注意：

- 反斜杠 `\` 可用于转义，使用 `r` 可以让 `\` 不转义
- `+` 连接字符串，`*` 重复字符串
- 索引从左向右从0开始，从右向左从-1开始
- 字符串不能改变

#### bool

只有两种，True或者False。连接符 not、and、or。

#### Tuple

使用 `()`，元素类型可以不相同。索引值0开始，-1为末尾的开始位置。字符串是一种特殊的元组。Tuple元素不可改变，可以包含可变对象。

空元组，tup1=()。单元素元组，tup2=(1,)。Tuple、List、String同属序列，即有序。

注意：

- 元素不可改变
- 可被索引和切片

#### bytes

不可变二进制序列，元素为整数值（0-255）。

使用 `b` 前缀或者 `bytes()` 创建bytes对象，支持切片、拼接、查找、替换等操作。`ord()` 函数可以将字符转换为对应的ASCII值。

### 可变数据

#### List

使用 `[]` ，元素类型可以不相同。索引值0开始，-1为末尾的开始位置。`+` 为连接符，`*` 为重复符。

注意：

- 列表使用方括号，元素之间用逗号分隔
- 列表可以索引和切片
- 元素可以改变

`remove(x)` 移除值为x的第一个元素

`pop([i])` 移除位置为i的元素，不填参数移除最后一个

#### Set

使用 `{}` 或者 `set()` 创建集合。可以求交集、并集和差集等操作。

注意：

创建空集合必须使用 `set()` ， `{}` 是创建一个空字典。

#### Dictionary

使用 `{}` 标识，是一个无序的键值集合。键使用不可变类型，并且在一个字典中，键是唯一的。`dict()` 为构造函数。

3.7开始字典会保证元素的插入顺序。

`dict([('Runoob', 1), ('Google', 2), ('Taobao', 3)])` `dict(Runoob=1, Google=2, Taobao=3)`

注意：

- 字典是映射类型，元素为键值对
- 字典的键为不可变元素，并且唯一
- 创建空字典使用 `{}` 

## 注释

使用 `#` ，多行使用多个 `#` 或者 `'''` 或者 `""" ` 。多行注释本质上是字符串，只是不使用。

`Docstring` 可以通过 `__doc__` 属性访问，或者 `help()` 函数查看。

`Docstring` 使用 `"""` 或者 `'''` 包围。`inspect` 模块可以提取文档。

`Docstring` 有多种风格，如谷歌风格、`numpy` 风格。

## 数据类型转换

### 隐式类型转换

自动完成。

在运算中，低数据类型（整数）会转换为高数据类型（浮点数）。

### 显式类型转换

使用类函数转换。

| 函数       | 类型                                            |
| ---------- | ----------------------------------------------- |
| int        | 整数                                            |
| float      | 浮点型                                          |
| complex    | 复数                                            |
| str        | 字符串                                          |
| repr       | 表达式字符串                                    |
| eval       | 计算在字符串中的有效Python表达式,并返回一个对象 |
| tuple      | 元组                                            |
| list       | 列表                                            |
| set        | 集合                                            |
| dict       | 字典                                            |
| frozenset  | 不可变集合                                      |
| chr        | 整数转字符                                      |
| ord        | 字符转整数                                      |
| hex        | 整数转十六进制                                  |
| oct        | 整数转八进制                                    |
| bool       | 对象转布尔值                                    |
| bytes      | 对象转不可变字节序列                            |
| butearray  | 对象转可变字节数组                              |
| memoryview | 参数的内存视图对象                              |
| bin        | 整数转二进制                                    |
| ascii      | 对象的ASCII表示                                 |

## 运算符

`:=` 海象运算符，在表达式中同时进行赋值和返回赋值的值，py3.8新增。

### 成员运算符

`in` 和 `not in` 

### 身份运算符

`is` 判断两个标识符是不是引用自同一个对象

`not is` 判断两个标识符是不是引用自不同对象

`id()` 函数获取对象内存地址

## 数字

数据类型不可变，改变数字数据类型的值，重新分配内存空间

## print函数

参数有end，默认为换行

## 推导式

适用于生成列表、字典、集合和生成器，类似于Java中的流。

### 列表推导式

```python
[表达式 for 变量 in 列表] 
[out_exp_res for out_exp in input_list]

或者 

[表达式 for 变量 in 列表 if 条件]
[out_exp_res for out_exp in input_list if condition]
```

举例：

```python
>>> multiples = [i for i in range(30) if i % 3 == 0]
>>> print(multiples)
[0, 3, 6, 9, 12, 15, 18, 21, 24, 27]
```



```python
>>> names = ['Bob','Tom','alice','Jerry','Wendy','Smith']
>>> new_names = [name.upper()for name in names if len(name)>3]
>>> print(new_names)
['ALICE', 'JERRY', 'WENDY', 'SMITH']
```

### 字典推导式

```python
{ key_expr: value_expr for value in collection }

或

{ key_expr: value_expr for value in collection if condition }
```

举例：

```python
listdemo = ['Google','Runoob', 'Taobao']
# 将列表中各字符串值为键，各字符串的长度为值，组成键值对
>>> newdict = {key:len(key) for key in listdemo}
>>> newdict
{'Google': 6, 'Runoob': 6, 'Taobao': 6}
```

### 集合推导式

```python
{ expression for item in Sequence }
或
{ expression for item in Sequence if conditional }
```

举例：

```python
>>> a = {x for x in 'abracadabra' if x not in 'abc'}
>>> a
{'d', 'r'}
>>> type(a)
<class 'set'>
```

### 元组推导式（生成器表达式）

```python
(expression for item in Sequence )
或
(expression for item in Sequence if conditional )
```

元组推导式返回的是生成器对象，需要 `tuple(a)` 才能转换为元组

## 迭代器和生成器

### 迭代器

`iter()` 创建迭代器对象（字符串、列表或元组）

`next()` 输出迭代器下一个元素

迭代器可以使用 `for` 遍历或者 `next()` 遍历

类作为迭代器实现 `__iter__()` 和 `__next__()` 两个方法

`StopIteration`  异常用于标识迭代的完成，防止出现无限循环的情况

### 生成器

使用 `yield` 关键字的函数被称为生成器

生成器是一个返回迭代器的函数

生成器实现更加简洁，并且是惰性按需加载，对内存友好

## with

上下文管理协议，确保资源被正确释放

```python
with expression [as variable]:
    # 代码块
```

举例：

```python
with open('example.txt', 'r') as file:
    content = file.read()
    print(content)
# 文件已自动关闭
```

类似于 `Java` 中的 `try-with-resources` 

```java
try (...) {...}
try (BufferedReader br = new BufferedReader(new FileReader("a.txt"))) {
    String line = br.readLine();
    System.out.println(line);
}
```

### 原理

#### 上下文管理协议

要求对象实现 `__enter__()` 函数（进入上下文调用，返回值赋值给as后的变量）和 `__exit__()` 函数（退出上下文时调用，做清理工作）

代码中出现异常也会释放资源

#### 异常处理

`__exit__()` 接收三个参数：

- `exc_type` ：异常类型
- `exc_val` ：异常值
- `exc_tb` ：异常追踪信息

`__exit()__` 返回 `True` ，异常已被处理，返回 `False` 或 `None`，异常继续传播

`contextlib` 可以简化创建过程

## 函数

```python
def 函数名（参数列表）:
    函数体
```

###  参数传递

#### 不可变类型（元组、字符串、数字）

值传递，修改不影响对象本身，内部修改是新生成一个对象

#### 可变类型（列表、字典）

引用传递，修改影响对象本身

### 参数

- 必需参数

  如 `print(a)`

- 关键字参数

  如 `print(a = "7")`

- 默认参数

  如 `print(name, age = 35)` （注：Java不支持默认参数）

- 不定长参数

  如 `print(*var)` （会以元组形式导入）（注：Java中为 类型... args，本质为数组）

  `print(**var)` （以字典形式导入）

  `*` 可以单独出现，单独出现时 `*` 后面的参数必须关键字导入

### 匿名函数

```python
lambda [arg1 [,arg2,.....argn]]:expression
```

`lambda` 有自己的命名空间，无法调用参数列表之外或全局命名空间的参数

`C/CPP` 中内联函数的目的是调用小函数时不占用栈内存从而减少函数调用的开销，提高代码的执行速度

举例：

```python
x = lambda a : a + 10
print(x(5))
```

单独 `return` 返回 `None`

### 强制位置参数

`/` 指明函数形参必须使用指定位置参数

```python
def f(a, b, /, c, d, *, e, f):
    print(a, b, c, d, e, f)
```

形参 a 和 b 必须使用指定位置参数，c 或 d 可以是位置形参或关键字形参，而 e 和 f 要求为关键字形参

##  装饰器

### 函数装饰器

`@decorator_name` 语法应用在函数定义之前

内置装饰器 `@staticmethod` 和 `@classmethod`

用一个函数包装另一个函数

举例：

```python
def decorator_function(original_function):
    def wrapper(*args, **kwargs):
        # 调用前
        print("执行前")

        result = original_function(*args, **kwargs)

        # 调用后
        print("执行后")

        return result
    return wrapper

@decorator_function
def target_function():
    print("原函数执行")
```

- `decorator_function`：装饰器函数（接收原函数）
- `wrapper`：包装函数（真正被执行）
- `@decorator_function`：等价于函数替换

等价于 `target_function = decorator_function(target_function)`

如果原函数有参数，需要在 `wrapper` 中使用 `*args, **kwargs`

装饰器工厂，外层函数用于接收参数：

```python
def repeat(num_times):
    def decorator(func):
        def wrapper(*args, **kwargs):
            for _ in range(num_times):
                func(*args, **kwargs)
        return wrapper
    return decorator

@repeat(3)
def say_hello():
    print("Hello!")

say_hello()
```

### 类装饰器

#### 函数形式

```python
def log_class(cls):
    class Wrapper:
        def __init__(self, *args, **kwargs):
            self.wrapped = cls(*args, **kwargs)

        def __getattr__(self, name):
            return getattr(self.wrapped, name)

        def display(self):
            print("调用前")
            self.wrapped.display()
            print("调用后")

    return Wrapper

@log_class
class MyClass:
    def display(self):
        print("原方法")

obj = MyClass()
obj.display()
```

#### 类形式

单例模式

```python
class SingletonDecorator:
    def __init__(self, cls):
        self.cls = cls
        self.instance = None

    def __call__(self, *args, **kwargs):
        if self.instance is None:
            self.instance = self.cls(*args, **kwargs)
        return self.instance

@SingletonDecorator
class Database:
    def __init__(self):
        print("初始化")

db1 = Database()
db2 = Database()
print(db1 is db2)
```

#### 内置装饰器

1. **@staticmethod**：定义静态方法
2. **@classmethod**：定义类方法
3. **@property**：将方法变为属性

```python
class MyClass:
    @staticmethod
    def static_method():
        print("静态方法")

    @classmethod
    def class_method(cls):
        print(cls.__name__)

    @property
    def name(self):
        return self._name

    @name.setter
    def name(self, value):
        self._name = value
```

#### 多个装饰器堆叠

多个装饰器从下到上依次执行

## 数据结构

列表可以作为栈使用

`collections.deque` 可用于实现队列，其本质为双端队列

### 遍历

字典中：

```python
>>> knights = {'gallahad': 'the pure', 'robin': 'the brave'}
>>> for k, v in knights.items():
...     print(k, v)
...
gallahad the pure
robin the brave
```

序列中：

```python
>>> for i, v in enumerate(['tic', 'tac', 'toe']):
...     print(i, v)
...
0 tic
1 tac
2 toe
```

组合序列：

```python
>>> questions = ['name', 'quest', 'favorite color']
>>> answers = ['lancelot', 'the holy grail', 'blue']
>>> for q, a in zip(questions, answers):
...     print('What is your {0}?  It is {1}.'.format(q, a))
...
What is your name?  It is lancelot.
What is your quest?  It is the holy grail.
What is your favorite color?  It is blue.
```

反向序列：

```python
>>> for i in reversed(range(1, 10, 2)):
...     print(i)
...
9
7
5
3
1
```

排序序列：

```python
>>> basket = ['apple', 'orange', 'apple', 'pear', 'orange', 'banana']
>>> for f in sorted(set(basket)):
...     print(f)
...
apple
banana
orange
pear
```

## 模块

### `__name__`

模块被第一次引入时，主程序会运行

定义某一程序块不执行，使用 `__name__` 属性

```python
#!/usr/bin/python3
# Filename: using_name.py

if __name__ == '__main__':
   print('程序自身在运行') # 自身直接运行
else:
   print('我来自另一模块') # 被导入运行
```

`dir(模块名)` 可以找到模块中定义的所有名称

`dir()` 列出当前定义的所有名称

## 错误和异常

```
try:
  
  
expect Error:

expect (IOError, Exceptcion):

else:
  # else在try正常执行完成后调用
finally:
  # 不管有没有异常都执行
```

```
# 抛出异常
raise [Exception [, args [, traceback]]]
```

## 类

```
__init__(self)中的self代表实例
__str__()和__repr__()都是类的字符串函数，类似于Java的toString()，__str__()给用户看，__repr__()给开发者看
```

类方法第一个参数必须为实例本身，强烈建议使用 `self` 。

可以在构造函数中调用父类的构造函数，`class.__init__()`

python支持多继承，相同方法名自左向右查找父类中的方法，

`super(Child,c).myMethod()` 可以调用父类的 `myMethod()` 方法

### 属性和方法

#### 私有属性

`__` 开头表示私有属性

#### 私有方法

`__` 开头表示私有方法

#### 专有方法

```
- __init__ : 构造函数，在生成对象时调用
- __del__ : 析构函数，释放对象时使用
- __repr__ : 打印，转换
- __setitem__ : 按照索引赋值
- __getitem__: 按照索引获取值
- __len__: 获得长度
- __cmp__: 比较运算
- __call__: 函数调用
- __add__: 加运算
- __sub__: 减运算
- __mul__: 乘运算
- __truediv__: 除运算
- __mod__: 求余运算
- __pow__: 乘方
```

支持运算符重载

## 命名空间

- 内置名称
- 全局名称
- 局部名称

查找顺序为 局部命名空间->全局命名空间->内置命名空间

global可以让内部作用域修改外部作用域的变量

nonlocal可以让内部作用域修改嵌套作用域的变量

