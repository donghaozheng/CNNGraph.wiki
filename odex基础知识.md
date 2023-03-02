默认adb安装会进行verify，生成vdex和一个基础的odex。
没有profile，speed-profille odex不会发生改变，但会生成一个art文件.
有profile后，会生成较大的speed-profile。


adb shell pm path com.baidu.searchbox

adb 安装应用测试：
1. 实验室，adb 安装apk 是否会自动触发verify编译？ 
adb install  com.baidu.searchbox.apk
adb logcat | grep dex2oat 没有触发

安装完就有odex文件，201Kb的odex文件，说明没有机器码，只是做了个dex校验。
虽然没有dex2oat log，但从结果看adb 安装本身就会做verfiy级别的dex2oat
HN:/data/app/~~P9kBJJYFHhTHafFLsZY0FQ==/com.baidu.searchbox-kFUKmLS2lDWFGigUfKJTTg==/oat/arm # ls -l
total 29860
-rw-r--r-- 1 system all_a204   201400 2022-05-20 15:34 base.odex
-rw-r--r-- 1 system all_a204 30336528 2022-05-20 15:34 base.vdex

adb shell cmd package compile -m verify -f com.baidu.searchbox
verify编译执行完没有变化
HN:/data/app/~~P9kBJJYFHhTHafFLsZY0FQ==/com.baidu.searchbox-kFUKmLS2lDWFGigUfKJTTg==/oat/arm # ls -l
total 29860
-rw-r--r-- 1 system all_a204   201400 2022-05-20 15:37 base.odex
-rw-r--r-- 1 system all_a204 30336528 2022-05-20 15:37 base.vdex

adb shell cmd package compile -m speed-profile -f com.baidu.searchbox
speed-profile编译执行完多了个base.art，odex文件没有变化。 ==》odex没变化因为没有有效的profile文件
HN:/data/app/~~P9kBJJYFHhTHafFLsZY0FQ==/com.baidu.searchbox-kFUKmLS2lDWFGigUfKJTTg==/oat/arm # ls -l
total 29872
-rw-r----- 1 system all_a204    12288 2022-05-20 15:39 base.art
-rw-r----- 1 system all_a204   201400 2022-05-20 15:39 base.odex
-rw-r----- 1 system all_a204 30336528 2022-05-20 15:39 base.vdex

adb shell cmd package compile -m speed -f com.baidu.searchbox
speed编译执行完odex文件大幅变大，base.art消失
-rw-r--r-- 1 system all_a204 63090228 2022-05-20 15:42 base.odex
-rw-r--r-- 1 system all_a204 30336528 2022-05-20 15:42 base.vdex


【profile】
profile文件用来记录运行比较频繁的代码，用来进行 profile-guide 编译，使得 dex2oat编译代码更精准。
App安装的过程中，会调用到 isntalld的 create_app_data()函数，如果当前支持profile编译，则会为app创建 profile文件。【网文】

/data/misc/profiles
cur，是当前收集的profile数据 ，ref 是之前做speed-profile dex2oat使用的数据

【自验证】安装完应用，就会在ref下为应用生成profile文件，但size为0，没有内容；cur下默认为空。

HN:/data/misc/profiles/ref/com.baidu.searchbox # ls -l
total 0
-rw-r----- 1 50204 all_a204 0 2022-05-20 15:39 primary.prof

怎么生成profile？
HN:/data/misc/profiles/cur/0/com.ss.android.ugc.aweme #


com.ss.android.ugc.aweme

之前手机里有已经安装的抖音
HN:/data/misc/profiles/ref/com.ss.android.ugc.aweme # ls -l
total 308
-rw-r----- 1 50191 all_a191 313326 2022-05-20 12:15 primary.prof

/data/app/~~yOpw6yu6-aNDuHl3a9K27g==/com.ss.android.ugc.aweme-ezddu-9w5iURxuzydnGC-A==/base.apk
HN:/data/app/~~yOpw6yu6-aNDuHl3a9K27g==/com.ss.android.ugc.aweme-ezddu-9w5iURxuzydnGC-A==/oat/arm64 # ls -l
total 280144
-rw-r----- 1 system all_a191  10792960 2022-05-20 12:16 base.art
-rw-r----- 1 system all_a191  64505640 2022-05-20 12:16 base.odex
-rw-r----- 1 system all_a191 211280008 2022-05-20 12:16 base.vdex

安装相同版本 adb install -r -d com.ss.android.ugc.aweme.apk
profile被清空
HN:/data/misc/profiles/ref/com.ss.android.ugc.aweme # ls -l
total 0

-rw-r----- 1 50191 all_a191 0 2022-05-20 17:03 primary.prof

adb安装完，odex变很小
-rw-r--r-- 1 system all_a191   2229368 2022-05-20 17:03 base.odex
-rw-r--r-- 1 system all_a191 234165868 2022-05-20 17:03 base.vdex

测试生成新的profile
HN:/data/misc/profiles/cur/0/com.ss.android.ugc.aweme # ls -l
total 196
-rw------- 1 u0_a191 u0_a191 199016 2022-05-20 17:17 primary.prof


再次 speed-profile后，odex文件大幅增大
adb shell cmd package compile -m speed-profile -f com.ss.android.ugc.aweme

-rw-r----- 1 system all_a191  10362880 2022-05-20 17:20:03.292869047 +0800 base.art
-rw-r----- 1 system all_a191  41829880 2022-05-20 17:20:02.468869047 +0800 base.odex
-rw-r----- 1 system all_a191 234165868 2022-05-20 17:19:56.144869049 +0800 base.vdex


结论：性能模型安装完apk进行编译，apk实际上是verify编译，因为没有profile文件。
执行dex2oat命令后odex没差异，会多个base.art文件，对性能可能稍微有点影响


1. bg-dexopt-job 不是对单个应用，好像是对系统所有jar包和应用都会做
做这个的目的主要是对hoat升级完的系统做整个的优化，所以不是单个应用做编译
刚刷完的odex的系统，系统应用应该是自带编译优化的，所以对于滑动来说，只对单个包做优化也是可以的。
bg-dexopt-job有的是speed-profile编译，有的是speed编译

2. adb 安装完默认相当于verify编译。

3.  应用之前有profile，重新adb安装后原来的profile会消失吗？
adb install -r -d
   -r: replace existing application
   -d: allow version code downgrade (debuggable packages only)


3. 竞品
小米12pro 没有root权限，也可以执行bg-dexopt-job

其他命令：
adb shell pm bg-dexopt-job
adb shell cmd package bg-dexopt-job


***
Android 8.0在odex的基础上又引入了vdex机制，目的是为了降低dex2oat时间。
因为当系统ota后，用户自己安装的应用是不会发生任何变化的，但framework代码已经发生了变化，
所以就需要重新对这些应用也做dex2oat，所以如果有vdex的话，就可以省去重新校验apk里dex文件合法性的过程，节省一部分时间。

主要目的：降低dex2oat执行耗时
1、当系统OTA后，对于安装在data分区下的app，因为它们的apk都没有任何变化，那么在首次开机时，对于这部分app如果有vdex文件存在的话，执行dexopt时就可以直接跳过verify流程，进入compile dex的流程，从而加速首次开机速度；
2、当app的jit profile信息变化时，background dexopt会在后台重新做dex2oat，因为有了vdex，这个时候也可以直接跳过


VDEX优化的是verfiy流程，即校验dex文件的合法性

常见的编译类型：verify、quicken、space-profile、space、speed-profile、speed、everything，


Dex文件：Dex文件是Android 虚拟机识别的一种可执行文件，我们可以解压一个apk, 获取其中的class.dex文件， 通过dexdump 命令工具对dex 文件进行解析，查看文件内容，更多格式说明查看参考资料 1。

Oat文件：art执行的文件，dex2oat程序编译dex文件的产物。我们可以通过oatdump 查看oat文件具体内容。

Odex文件: Optimizied dexfile, dex文件已经dexopt操作优化后的产物，和dex文件类似，使用了一些优化操作码。

Art文件：Image文件，记录应用启动热点函数相关地址，方便寻址。

Vdex文件：Verified dex，主要包含dex和quicken info信息。Andorid 8.0新增机制产生的文件，其目的主要是为了跳过verified流程，减少dex2oat执行时间。


4.4  如何手动发起dex2oat操作
 
通过以上介绍参数含义后，我们可以在adb shell 下通过命令行方式直接发起dex2oat操作，例如强制编译微信：
 
adb shell cmd package compile -m speed-profile -f com.tencent.mm
 
清除配置文件数据并移除经过编译的代码：
 
adb shell cmd package compile --reset com.tencent.mm

***

一、ART简介

编译方式：具有JIT（Just-In-Time）和AOT(Ahead-of-Time)两种编译方式。
执行方式：解释器执行 和 执行编译后的机器码 两种执行方式。
机器码生成方式：JIT生成的机器码缓存在内存中，优化解释模式的执行，属于运行时优化。而OAT生成的机器码缓存为文件，属于持久化优化，每次编译会更新文件，但是更新频率并不高。

ART 包括一个编译器（dex2oat 工具）和一个为启动 Zygote 而加载的运行时 (libart.so)。dex2oat工具接受一个 APK 文件，并生成一个或多个编译生成文件，然后运行时将会加载这些文件。文件的个数、扩展名和名称会因版本而异，但在 Android O 版本中，将会生成以下文件：

.vdex：其中包含 APK 的未压缩 DEX 代码，另外还有一些旨在加快验证速度的元数据。
.odex：其中包含 APK 中已经过 AOT 编译的方法代码。
.art (optional)：其中包含 APK 中列出的某些字符串和类的 ART 内部表示，用于加快应用启动速度。
ART 如何编译 DEX 代码还有个compile filter以参数的形式来决定：从 Android O 开始，有四个官方支持的过滤器：

verify：只运行 DEX 代码验证。
quicken：运行 DEX 代码验证，并优化一些 DEX 指令，以获得更好的解释器性能。
speed-profile：运行 DEX 代码验证，并对配置文件中列出的方法进行 AOT 编译。
speed：运行 DEX 代码验证，并对所有方法进行 AOT 编译。
verify 和quicken 他俩都没执行编译，之后代码执行需要跑解释器。

而speed-profile 和 speed 都执行了编译，区别是speed-profile根据profile记录的热点函数来编译，属于部分编译，而speed属于全编。



执行效率上：
verify < quicken < speed-profile < speed

编译速度上：
verify > quicken > speed-profile > speed
