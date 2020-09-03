## 章节一

#### 课时一

程序的执行

- 解释
- 编译

#### 课时二：

#### 课时三：

Eclipse：IDE集成开发环境

`system.out.println("hello");`系统输出打印一行【print不会换行】

做计算：println(24+3)

## 章节二

#### 课时一：

读取输入：

```java
scanner in=new scanner(system.in);
```

```
system.out.prinln(in.nextLine());
```

()说明这是一个动作，输出后换行

#### 课时二：

```
system.out.println(" "+" ");
```

字符串连接输出

#### 课时三：变量的定义

```
<类型名称> <变量名称>
```

标识符由字母、数字和下划线组成，数字不可在第一个位置，关键字不可做标识符

#### 课时四：赋值和 变化

next读一个单词，nextln读一整行，nextInt读一个整数

#### 课时五：变量类型

```
final int bill = 100;
```

bill的值不能被改变

当符号两边存在小数，则结果是带小数的

有效数字外的数不能保证其正确性

数据类型：

- long：长整数
- short：短整数（-32768~32767）
- char：字符
- byte：单字节整数（-128~127）

十六进制：在十进制之前加上“0x”

八进制：在十进制之前加上“0”

## 第三章：表达式计算

算子：常数/变量/返回值 是指参与运算的值

单目运算和赋值运算自右向左

当不同类型的算子混合运算时，要将结果转为最宽的类型

long>int>short>byte        double>float>long

一般带小数点的数默认为double

强制类型转换：

```
int i=(int)3013.0;
```

强制类型转换符<单目运算符

四舍五入：

```
(int)Math.round(-10.8)
```

变成-11结果是long

long型转化为byte型会丢失部分二进制数

*a++是a+1以前的值*

*++a是a加1以后的值*

字符串：用双引号括

字符用单引号括

两个紧紧相连的单引号也是一个字符，表示一个没有内容的字符

逃逸字符：用反斜杠“\”开头跟上单字符

`\b`：回退一格      `\t`:到下一个表格位      `\n`:换行    `\r`:回车

字符数值运算：相邻字符之间的间距为1

## 第四章：判断

赋值运算<关系运算<算术运算

对a取绝对值

```
Math.abs(a)
```

true和false可保存在boolean中

!>&&>||     逻辑与运算<关系运算

条件运算符自右向左

```
count=(count>20)?count-10:count+10;
```

条件运算符>赋值运算符 但低于所有其他运算符

## 第五章

```
do{

}while();
```

随机数：Math.random()是[0,1)

for循环定义可定义一个新变量

##### break和continue：

在循环前命名，在break后加名字意为跳出命名的循环

格式：

```
  for( ; ; ){}
  break A;
```

##### 数组：

数字可以为变量:

```
int[] number = new int[数字];
```

求数组长度：

```
print(a.lenthg);
```

直接初始化数组：

```
int[] number={   };
```

for -each循环：让k=a，a中所有数不会改变

```
for(int k ; a)
system.out.println(k);
```

##### 数组变量：

让a和b同时管理同一个数组

``` 
int[] a =new int[10];
int[] b =a;
```

##### 函数：

可无参数返回0个或1个值任何，任何函数必须是类的成员写在class中

eg：  <u>public</u>（任何人可访问）  <u>static</u>（全类的）  <u><类型></u>  <u><名字></u>

 用step into 调试函数

一个函数必须有一个返回值

##### 使用对象：

基础类型 包裹类型 

获得包裹类型的变量：integer i = 10

自动打包/解包

运算符：当需要让一个类或对象做事情的时候用“ . ”运算符

“类的名字.函数名字”则可访问变量：static

string：一个类对象的管理者

eg：string s(变量)="="(对象)    string s = new string("   ")     :

比较两个string ：   ==用来比较管理者是否在管理同一个对象

用string equals 比较字符串是否相等

compare to 比较两字符串大小

string不可修改   string所有函数对s做任何事不会被改变

charAt：取字符    substring(4,8):取四到八个字符

indexof(int   )找到字符的位置

## 第六章：设计类

在main外面：private int + 名字        public void()

对类制造对象：类 + 名字 = new + 类( )

##### 构造器和THIS

this.name:此函数正在处理的对象

public class：public结构对其进行补充

函数的名字可以相同，但参数不同

this( )去调用另一个与参数有关的构造函数

##### 成员变量和本地变量

成员变量的生存期大于本地变量

static不能访问成员变量

##### 对象作用成员变量

成员变量不写初值会默认为0

printf可以规定输出格式

包：package管理类

##### 继承

为类加一个item父类有很多个子类，有通用属性，子类可继承父类的所有属性

public class 子类

extends 父类

父类有private元素，则只能通过父类来使用

eg：private ArrayList <item>  item = new ArrayList<item>( )

super 调用父类的构造函数

super+函数

可把子类的对象交给父类的管理者

子类和父类也可强制类型转换

