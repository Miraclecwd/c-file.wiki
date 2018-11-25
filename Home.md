# c++标准库
## io流
cin.rdstate(); //记住cin的当前状态
endl //显示刷新缓冲区输出附加一个换行cout<<a<<endl;
flush //刷新缓冲区，但是不换行
ends //刷新缓冲区然后输出一个空格
unitbuf //cout<<a<<unitbuf 每次输出操作后都立即刷新缓冲区
nounitbuf //回到正常的缓冲方式
//标准库将输入和输出流关联在一起所以试图从输入流读取数据都会先刷新输出流
cin.tie()//返回指向输出流的指针  x.tie(&O)将流x关联到输出流O
ifstream //从一个文件读取数据
ofstream //...
####文件模式
 文件模式
in 读 out 写 app每次写操作前都定位到文件尾
ate 打开文件后立即定位到文件末尾
trunc 截断文件
binary 以二进制方式进行io

### c++顺序容器
vector 可变数组，能快速随机访问
deque 双端队列，能快速随机访问，头尾插入删除速度快
list 双向链表，任何位置插入删除都很快，只能顺序访问
forward_list 单向链表
array 固定大小数组，能快速随机访问，不能添加删除元素
string 专门保存字符串，随机访问快，尾部插入删除快

### 容器操作：
difference_type 保存两迭代器的距离
value_type 元素类型
reference 元素的左值类型
const_reference 
C c(b,d) 将b到d的元素拷贝到c，array不支持
C c{a,b,d,e} 列表初始化
swap 交换元素
c.size()
c.max_size()最大数目
c.empty() 
以下函数不支持array
c.insert()
c.emplace()
c.erase(a) 从c删除a
c.clear()

### 获取迭代器
c.begin() c的首元素
c.end()尾后迭代器
c.cbegin()和c.cend()返回const_iterator
### 返向容器的额外成员
reverse_iterator 按逆序寻址元素的迭代器
const_reverse_iterator
c.rbegin(),c.rend()  :c的尾元素和首元素之前
c.crbegin,c.crend()

forward_list不支持--运算符
除了array外每个容器都能用默认构造函数创建空容器

vector<string> v(10,"你好");//只有顺序容器（除了array）才支持这种初始化

### 比较特殊的顺序容器Array
array的大小是固定的
array<string,10> s;//初始化还要指定个数
array支持复制：	array<string,10> s1,s2;
	s1 = s2;

assign（）不适用于关联容器和array
	list<string> names;
	vector<const char*> oldstyle;
	names.assign(oldstyle.cbegin(), oldstyle.cend());
assign允许不同类型的对象容器赋值
names.assign(10，“hi”)

swap()交换两个相同类型的容器的内容
尽量使用非成员函数的swap（）

array和forward_list不支持push_back()
resize()改变容器大小,array不支持

`c.shrink_to_fit();//将capacity()减少到size()大小
c.capacity()//返回 不重新分配空间的话c可以保存多少元素
c.reserve(n)//分配至少能容纳n个元素的内存`
string的substr是字符截取
to_string()//转化为字符串
stod（）//字符串转化为浮点数
























