主
要是介绍了IPython的使用技巧，Numpy的一些常用功能，Pandas的主要API，包括两个最重要的对象（Series和DataFrame），DataFrame的读写文件，数据转换、清理、合并、重塑、聚合等API，然后还介绍了时间序列的一些功能。也介绍了如何使用Matplotlib绘图的一些API。

IPython是一个交互式Python解释器，tab键自动完成功能，不只是搜索命名空间和自动完成对象或模块属性，还可以找出文件系统中匹配的内容。

变量的前面或后面加上问号就可以将该对象通用信息显示出来，如果对象是函数或方法，问号可以显示docstring，？？还显示函数源码，一些字符配合通配符（*）可显示出所有与该通配符表达式相匹配的名称。

%run命令 所有文件都可以通过%run命令当做python程序运行

%paste可以承载剪贴板中的一切文本，%cpaste和%paste差不多，只多了一个粘贴代码的提示符

IPython快捷键

Ctrl + P 或下箭头 后向搜索命令历史以当前输入的文本开头的命令

Ctrl + N 或上箭头 前向搜索命令历史以当前输入的文本开头的命令

Ctrl + R 反向历史搜索

Ctrl + Shift + V 从剪贴板粘贴文本

Ctrl + C 终止当前执行代码

Ctrl + A 将光标移动到行首

Ctrl + E 将光标移动到行尾

Ctrl + K 删除从光标至行尾的文本

Ctrl + U 清楚当前行所有文本

Ctrl + F 将光标向前移动一个字符

Ctrl + B 将光标先后移动一个字符

Ctrl + L 清屏

魔术命令

%quickref 显示IPython的快速参考

%magic 显示所有魔术命令的详细文档

%debug 从最新的异常跟踪的底部进入交互式调试器

%hist 打印命令的输入历史

%pdb 在异常发生后自动进入调试器

%paste 执行剪贴板中的Python代码

%cpaste 打开一个特殊提示符以便手工粘贴待执行的Python代码

%reset 删除interactive命令空间中的全部变量、名称

%page OBJECT 通过分页器打印输出OBJECT

%run script.py 执行一个Python脚本文件

%prun statement 通过cProfile执行statement，打印分析器的输出结果

%time statement 报告statement的执行时间

%timeit 多次执行statement计算平均执行时间

%who %who_ls %whos 显示interactive命令空间中定义的变量，信息级别、冗余度可变

%xdel variable 删除variable，并尝试清楚其在IPython的对象中的一切引用

最近的两个输出结果分别保存在_和__

执行%logstart记录日志，配套命令%logoff %logon %logstate %logstop

!cmd 执行系统cmd

output = !cmd args 执行cmd，并将stdout存放在output中

%alias alias_name cmd 为系统shell命令定义别名

%bookmark 使用IPython目录书签

%cd directory 将系统工作目录更改为directory

%pwd 返回系统的当前目录

%pushd directory 将当前目录入栈，并转向目标目录

%popd 弹出栈顶目录，并转向该目录

%dirs 返回一个含有当前目录栈的列表

%dhist 打印目录访问历史

%env 以dict形式返回系统环境变量

发生一次后，立即输入%debug命令，并直接跳转到引发异常的栈帧，输入u (up) 或 d(down)在栈跟踪各级别切换

执行%pdb命令可以让IPython出现异常后自动调用调试器

%run带-d选项，在执行脚本的代码前打开调试器，必须输入s才能进入脚本

调试器命令

q 退出

b(reak) number 第number行设置断点

b path/to/file.py:number 指定文件第number行设置断点

s(tep) 单步进入函数

n(ext) 执行当前行

u(p)/d(own) 调用栈向上/下移动

a(rgs) 显示当前函数的参数

debug statement 在新的调试器中调用语句

l(ist) 显示当前行

w(here) 打印当前位置

Numpy是高性能科学计算和数据分析的基础包，具有矢量算术运行和复杂广播能力的多维数组，对数组数据进行快速运算的标准数学函数，读写磁盘数据的工具和操作内存映射文件的工具，线性代数、随机数生成、傅里叶变换。

Numpy最重要的特点是其N维数组对象，利用这种数组对整块数据执行数学运算，语法跟表露元素之间运算一样。ndarray是一个通用的同构数据多维容器，所有元素必须是相同类型，每个数组都有一个shape（维度大小）和dtype（数据类型）

除np.array之外，zeros和ones分别可以创建指定长度或形状的全0和全1数组，empty可以床架一个没有任何具体指的数组

大小相等的数组之间的任何算术运算都会将运算应用到元素级，不同大小的数组运算叫广播。

数组切片是袁术数组的视图，不会被复制，任何修改都会直接反映到源数组上。

花式索引是利用整数数组进行索引，以特定顺序的整数列表或ndarray，一次传入多个索引数组返回的是一个一维数组其中的元素对应各个索引元组，花式索引和切片不一样，总是将数据复制到新的数组。

pandas

Series是一种类似于一维数组的对象，有一组数据及一组与之相关的数据标签（索引）组成。

DataFrame是一个表格型的数据结构，含有一组有序的列，每列可以是不同的值类型。DataFrame既有行索引也有列索引，可以被看做由Series组成的字典。

Pandas提供了很多文本、二进制、数据库、html、xml等格式读写的方便函数。

提供了合并、连接（join）的功能，移除重复数据映射、替换值、分箱等。