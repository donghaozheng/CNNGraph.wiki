[Linux eBPF Tracing Tools](https://www.brendangregg.com/ebpf.html)
https://www.brendangregg.com/ebpf.html


systrace
Systrace: https://source.android.com/devices/tech/debug/systrace
https://developer.android.com/topic/performance/tracing
https://developer.android.com/studio/profile/cpu-profiler?hl=zh-cn

simplePerf
https://android.googlesource.com/platform/system/extras/+/master/simpleperf/doc/README.md
https://developer.android.com/ndk/guides/simpleperf?hl=zh-cn
https://developer.android.com/ndk/guides/simpleperf.html
Simpleperf提供火焰图及每个采样点调用栈关系及大致耗时比例(非精确运行时间)，支持native和Java进程；


Nanotrace提供App及Frameworks层的高性能Java调用栈实时跟踪，可精确分析调用关系及准确的函数运行耗时；
Nanotrace: https://github.com/uber/nanoscope

Hitrace提供分布式业务调用栈跟踪分析 鸿蒙方案？
https://blog.csdn.net/Forever_wj/article/details/119080920


perfetto抓取callstack
https://perfetto.dev/docs/quickstart/callstack-sampling
https://perfetto.dev/docs/reference/trace-config-proto  PerfEventConfig
使能traced_perf服务，/etc/init/traced_perf.rc root用户
安卓构建版本userdebug或eng
perfetto配置文件增加perf数据源PerfEventConfig


perfetto基础
核心理解好track
https://perfetto.dev/docs/analysis/trace-processor#tracks

一个track（轨道）对应视觉上的一行，比如cpu上的调度事件，一个线程上的所有事件。比如：线程track，cpu track。
每个线程用utid作为唯一标识，每个进程用upid做唯一标识。
线程表： utid（唯一）tid（原本的线程id） name（线程名）
面向对象的表，父表，子表的表字段，跟父类子类类似，子表中包含父表的字段。其中Track 父表是root table
In trace processor, any context associated with all events on a track is found on the associated track tables.
所有track上事件的上下文信息（比如所属线程，进程等）都在关联的track表里找。
每个slice都有一个track_id，用这个track_id去关联相关的track表（id）
 
典型的track：
1. process_counter_track
每个进程的counter类型的track都有一条track记录
比如这里的VSYNC-app, VSP-ts等都是一条track，都有一条 track记录。
这个表里有track对应的名称，以及所属的进程，字段upid，所以，这个表是从进程level去统计每条counter track的信息的。
如果要把进程名称也关联出来，那么可以再通过upid键去关联进程表。

例：
1. 找SF里的图层：
查SF进程下BufferTX 的信息， counter表+process_counter_track表 + process表
    "Buffer": "select xxx  FROM counter JOIN process_counter_track as track ON counter.track_id = track.id JOIN process ON process.upid = track.upid ",

2. 查xxx进程里的触控事件
slice表 + process_track表 + process 表
    "deliver_input": "SELECT xxxx FROM slice JOIN process_track AS track ON slice.track_id = track.id JOIN process ON track.upid = process.upid ORDER BY ts ",