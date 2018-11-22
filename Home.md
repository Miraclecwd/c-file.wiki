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










