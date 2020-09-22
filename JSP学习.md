## JSP page指令

#### jsp的三种注释

|   注释   |   格式   | 被转译 | 被发送 | 被执行 |
| :------: | :------: | :----: | :----: | :----: |
| 前端语言 |  <!-->   |   是   |   是   |   否   |
| java语言 |    //    |   是   |   否   |   否   |
| jsp语言  | <%-- --> |   否   |   否   |   否   |

#### page指令：

`<%@page 属性名="属性值"......%>`

- language：声明jsp要被转译的语言
- import：写java语言要导的包，不同的包用""隔开
- pageEncoding：contenType="text/html;charset=utf-8"设置jsp数
- extends：设置jsp转译的java文件要继承的父类
- session：设置转译的servlet中是否开启session
- errorpage：跳转到报错的网页

## Java局部代码块

特点：局部代码块中声明的Java代码会被原样转译到jsp对应的servlet文件的_JspService方法中

使用<%java代码块%>

## Java全局代码块

使用<%! %>

声明的Java代码作为全局代码使用

全局代码块需用局部代码调用

`<%= %>=out.print()`

## jsp的静态引入和动态引入

#### 静态引入

`<%@include file=".......jsp"%>`

当前jsp和引入的jsp引入一个servelt文件，引入的jsp不会单独单独转成Java文件

当前文件和静态引入的jsp文件中不能使用java代码声明同名变量

#### 动态引入

`<jsp:include page=".....jsp"> </jsp:include>`

将引入的jsp文件单独转译，当前文件转译好的Java文件中调用

引入的jsp文件的转译文件

允许声明同名变量

## Jsp的forward标签

`<jsp:forward page = "forward.jsp"></jsp:forward>`

一次请求，地址信息栏不变

在转发标签的两个标签中间除

`jsp:param value="str" name=" "/>`其他都会报错

home属性为附带数据的键名

value为附带内容

会将数据以？形式拼接

## JSP的九大内置对象

jsp文件转译中，自动生成的并声明的对象可在jsp中直接使用

只能在局部代码块或脚本代码块使用

内容：pagecontext:页面上下文对象封存了其他内置对象，封存了当前jsp的运行信息

<!--每个jsp文件单独有一个pagecontext，作用域为当前页面-->

request .getParameter()读取表单参数

### JSP过滤器

在客户端的请求访问后端资源之前，截取这些请求

在服务器的响应发送回客户端之前，处理响应

## JSP cookie处理

<!--调用本机的数据-->

cookie是存储在客户机的文本文件

1. 创建一个cookie对象：调用cookie的构造函数，使用一个cookie的各名称和值

   `cookie cookie = new cookie ("key","value")`

2. 设置有效期，用setMaxAgel

   `cookie.setMaxCookies(60*60*24)`

3. 将cookie发至http响应头

   `response.addCookie(cookie)`

## JSP session

<!--获得用户的访问信息-->

1. cookie

2. 隐藏表单域

3. 重写url

4. session对象：一般JSP允许会话跟踪，禁止会话跟踪显示地关掉它

   通过将page指令中session属性值设为false来实现

   `<%@page session = "false"%>`

## JSP文件上传

upload.jsp :文件上传表单

​                    用POST方法：erctype属性设置为multipart/from-data，action属性应该设置为在后端服务器上处理文件上传的servlet文件

request：封存当前请求数据对象，有tomcat创建一次请求

session：存储存储用户不同请求的共享数的一次会话

## JSP资源

绝对路径： /项目名/资源名