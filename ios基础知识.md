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

单帧模糊算法：下采样，水平垂直模糊叠合，亮度调节，上采样。
实时模糊：阶段性截图重新模糊，而不是直接扩大模糊半径。

Narrow_blur_23, 23是指采样的直径
动态模糊，每一帧的模糊程度是不一样的。直径约长，模糊程度越大。
基于中间已经模糊的图，进行模糊算法，而不是每次都基于最初始的图。这样可以减少计算量
Scaler是个截图的事件，在实时模糊过程中，会有截图事件触发。
上面这个函数序列是在每个narrow_blur 函数里都加了断点，这样就把执行序列整理出来了。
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