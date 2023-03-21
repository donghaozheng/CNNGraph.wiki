iproxy
usbmuxd

一、连接Mac本地与iphone的步骤：
 
1、在MacBook命令行窗口输入：
 
iproxy 2222 22
 
 
2、再开启一个窗口用于登陆iPhone：
 
ssh -p 2222 root@127.0.0.1
输入alpine密码即可
 
3、如果更换手机，需要先删除当前mac本地ssh下面的文件，然后重新认证
rm ~/.ssh/known_hosts
ssh -p 2222 root@127.0.0.1
输入alpine密码即可
 
 
二、MacBook本地与iphone之间拷贝文件的命令：
 
scp –P 2222 源文件路径 目标文件路径，例如：
scp -P 2222 root@localhost:/System/Library/Extensions/ xxxx
 
注意：iphone的文件路径前必须加 root@localhost:
 
 
三、给可执行文件签名（签名成功才能在手机里执行）
签名可以在mac本地执行，也可以在手机里执行
 
Mac本地:
jtool --sign --ent ./ent.xml --inplace ./test
 
iphone手机里:
ldid –S./python_entRegistry.xml fio
 
 
四、下载可执行插件（jtool、ldid等）
命令：brew install 插件名字
 
***
找业务相关关键的so，IDA反汇编后猜关键的函数
Frida 动态hook每个函数，打日志，然后执行看是否执行到。
GBD进行断点，断点后可以看调用栈，参数等

***
Frida  需要iphone root， 一般iphonex，iphone10
可以抓取栈和动态hook，断点调试。

基础知识的调研，业界通用算法，我们的实现方案，苹果so文件的架构，缩小范围到某些二进制库。
IDA：二进制文件反汇编成C的工具

instrument能抓取整个执行过程的全部的调用栈，有个外部工具，能恢复符号表。

hook：加代码，打参数日志
断点是单步调试。

最关键的是哪步？
找业务相关关键的so，反汇编后猜关键的函数，hook每个函数，打日志，然后执行看是否执行到。
GBD进行断点，断点后可以看调用栈，参数等