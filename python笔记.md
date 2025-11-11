# python笔记



## 字面量



## 数据类型

### 整数<font color = red>int</font>



### 浮点数<font color = red>float</font>



### 字符串<font color = red>str(string)</font>

字符串需要用引号<font color = red>(单引号，双引号，三引号)</font>包围，例如

```python
print("hello,world")
```



字符串在python中有三种定义形式：

```python
#单引号表示
name = 'tony'
#双引号表示
name = "tony"
#三引号表示
name = """tony"""
```

#### 字符串引号嵌套

单引号定义法中可以内含双引号

双引号定义法中可以内含单引号

可以使用“\”解除其后面的引号效用，即可输出引号，例如：

```python
print("\"hello,world\"")
```

#### 字符串拼接

多个字符串可以通过”+“号连接：

```python
print("hello" + "world")

name = "tony"
print("我的名字是：" + name + "你好！")
```

在python中，不能通过加号将字符串和数字连接起来，只能是**字符串+字符串**



#### 字符串格式化

##### 数据类型占位

%s       将内容转换成字符串

%d      将内容转换成整数

%f       将字符串转换成浮点数

例如：

```python
#使用字符串格式化-数据类型占位输出
name = "Tony"
age = 18
height = 1.82
print("我的名字是：%s,我的年龄是：%d,我的身高是：%fcm" % (name, age, height))#多个变量要用括号加逗号隔开
```

##### 数字精度控制

用辅助符号“m.n”控制数据的宽度和精度。m控制宽度，“，”也算一个宽度。若m小于数字本身的宽度，则不起作用；若m大于数字的宽度，则会在前面添加空格。

n控制精度，即控制有多少位小数部分，会四舍五入。

```python
#%5d：5位宽度

#%7.2f：7位宽度，2位小数

#%.2f:不限制宽度，2位小数
```

##### 快速写法

用语法f"内容{变量}"快速格式化。例如：

```python
#f"内容{变量}"快速格式化
name = "Tony"
age = 18
height = 1.82
print(f"我的名字是：{name},我的年龄是：{age},我的身高是：{height}")#f后面没有括号，f在引号前面
```



## 变量

定义格式：<font color = red>变量名= 变量的值</font>，将有边的值赋给左边

例如：

```python
age = 18
```

变量的内容可以用print语句输出

例如：

```python
print("hello")
```

若要输出多个内容，可以如下表示：

```python
print("a","b","c"....)
```



## 标识符

自己起的名字。

命名规范：

1. 只允许出现<font color = red>英文、中文，数字，下划线</font>

2. 不能将数字放在开头

3. 大小写敏感
4. 不可以使用关键字，可以用大小写敏感避开关键字

## 运算符

### 算术运算符

### 赋值运算符

### 复合赋值运算符

### 比较运算符



## type语句

作用：查看数据类型

格式：type()

```python
#type语句使用方法：

#1.在print语句中，直接输出类型信息：
print(type("hello"))
print(type(12))
print(type(12.3))

#2.用变量存储type()的结果，再输出：
str_type = type("hello")
int_type = type(12)
float_type = type(2.3)
print(type(str_type))
print(type(int_type))
print(type(float_type))

#3.可以查看变量中的数据类型：
name = "Tony"
print(type(name))
```

## 数据类型转换

语法：

int(x)       将x转换为整数

float(x)   将x转换为浮点数

str(x)      将x转换为字符串

**<font color = green>任何整数，浮点数都可以转换为字符串，但字符串不一定都能转换为整数、浮点数</font>**

## input函数

input():用来获取键盘输入

```python
#示例：
name = input("请输入你的名字：")
print(name)#运行结果会显示name收到的内容
```

## if语句

表示判断，符合条件才会执行if语句中后面的内容。

格式：if 条件：

​            else 条件:

​            elif 条件：

例子：

```python
#if-else组合
age = 17
if age >=18:#冒号一定要加
    print("已成年。")#前面有四个空格，表示归属于上一行的if。python中用空格判断归属于哪一个if语句。
#若不满足上面的条件，则执行下面的语句，若满足，则不执行。
else:#也要加冒号
    print("未成年。")
```

```python
#if-elif组合
num = 21
#输入第一次猜想的数字
first_num = int(input("请输入第一次猜想的数字："))
#判断是否相等
if first_num ==num:
    print("恭喜你，猜对了")
#若不相等，则执行下面的语句，相等则不执行后面的语句
elif first_num != num:
    second_num = int(input("不对，再猜第二次："))
    if second_num == num:
        print("恭喜你猜对了")
    elif second_num != num:
        third_num = int(input("不对，再猜第三次："))
        if third_num == num:
            print("恭喜你猜对了")
        elif third_num != num:
            print("sorry,全部猜错啦，我想的是:%d" % num)
```

if-elif组合中，如果满足if的条件，则后面elif的语句都不会执行；如果不满足才会执行。两者之间是互斥的。