# 第一年学习资料与在线资源清单（链接完整版）

> 用途：配合《第一年学习计划（周粒度 · 自查闭环版 · 系统知识嵌入版）》使用。
>
> 原则：每个阶段最多设 1 本主线书，其余按需查阅；碎片时间扫概念只要求“见到能认、知道它在解决什么问题”。


## 一、书籍

| 书名 | 获取方式 | 用途 | 对应阶段 |
|---|---|---|---|
| **《FFmpeg从入门到精通》**（刘歧、赵文杰） | 京东/当当搜索；电子版参考页：https://fwdebook.qq.com | API 常备参考，`libavcodec` 的 `send_frame/receive_packet`、`libavformat` 封装/推流 | Q2（W17—W22） |
| **《嵌入式C++实战：从C语言无缝切换到现代C++》**（人民邮电，2026） | 京东/当当搜索书名 | 把 C++ 从“读懂”拉到“能写工程级模块”，重点：类机制、C/C++互操作、HAL、设计模式 | Q1—Q2 穿插 |
| **《Mastering Embedded Linux Development》第4版**（Packt, 2025） | https://www.packtpub.com 或 Amazon 搜索 | 只精读**调试（GDB）**和**性能剖析（perf）**两章 + CMake 交叉编译章节 | Q1（W5—W8） |
| **《计算机系统开发与优化实战》**（人民邮电）第3—4章 | 京东/当当搜索 | Linux 内存管理（slab/mmap/缺页）+ 进程管理（pthread_create/do_fork/调度） | Q1—Q2 系统知识嵌入 |
| **《FFmpeg入门详解——流媒体直播原理及应用》**（梅会东，清华大学出版社，2023） | 京东/当当搜索 | RTSP/RTP/RTCP + Wireshark 抓包，第2章 RTSP 流程、第3章 RTP 分析 | Q1（W9—W10） |
| **《The H.264 Advanced Video Compression Standard》**（Iain E. Richardson） | Wiley 官网或 Amazon 搜索 | NAL Unit、SPS/PPS、I/P/B 帧码流表现 | Q2（W17—W19） |
| **《ONNX人工智能技术与开发实践》**（吴建明、吴一昊，化学工业出版社，2025） | 京东/当当搜索 | 1.2.2 节“在C++中使用ONNX运行时”，桌面参考 | Q3（W27—W28） |
| **《边缘人工智能》**（Daniel Situnayake & Jenny Plunkett，机械工业出版社，2025） | 京东/当当搜索 | 边缘 AI 设计模式和工程视角，通勤泛读 | Q3 碎片 |
| **《Android多媒体开发高级编程》** | 京东/当当搜索旧版即可 | MediaCodec 同步/异步、BufferQueue、ByteBuffer 语义 | Q4 之后（第二年预备） |


## 二、音视频

### 核心索引与博客

| 资源 | 链接 | 用途 | 对应周次 |
|---|---|---|---|
| **`0voice/awesome_audio_video_learning`** | https://github.com/0voice/awesome_audio_video_learning | 音视频学习资源地图（路线、书籍、论文、项目、面试题），**按需查阅，不通读** | 全程 |
| **雷霄骅 CSDN 博客** | https://blog.csdn.net/leixiaohua1020 | 《视音频编解码技术零基础学习方法》建立“采集→编码→封装→传输→解码→渲染”链路坐标系 | Q1 通勤 |
| **雷霄骅《视音频编解码技术零基础学习方法》单篇** | https://blog.csdn.net/leixiaohua1020/article/details/18893769 | 同上，碎片通读一篇即可 | W1 前后 |
| **刘歧（大师兄）· 极客时间《快手·音视频技术入门课》** | https://time.geekbang.org （搜索“刘歧 音视频”） | 生产架构视角的音视频问题，编码 flush、硬件加速 trade-off | Q2 碎片 |
| **刘歧：FFmpeg Filter 深度应用（LiveVideoStack）** | https://cloud.tencent.com.cn （搜索标题） | 理解 FFmpeg 的 filter 层在管线中的位置 | Q2 选读 |

### FFmpeg 官方文档

| 资源 | 链接 | 用途 | 对应周次 |
|---|---|---|---|
| **FFmpeg Libraries 文档总入口** | https://ffmpeg.org/documentation.html | `libavcodec`、`libavformat`、`libswscale` 的 API 权威来源 | Q2 全程 |
| **FFmpeg 官方 Wiki** | https://trac.ffmpeg.org | 按问题查阅，补官方文档的实践缺口 | Q2 按需 |

### V4L2

| 资源 | 链接 | 用途 | 对应周次 |
|---|---|---|---|
| **Linux 内核 V4L2 用户空间 API** | https://www.kernel.org/doc/html/latest/userspace-api/media/index.html | `VIDIOC_REQBUFS`/`QUERYBUF`/`DQBUF`/`mmap` 的语义 | W14—W16 |
| **V4L2 驱动框架参考（linuxtv.net）** | https://linuxtv.net | `v4l2-pci-skeleton` 等参考，理解驱动侧行为 | W14—W16 备查 |

### GStreamer

| 资源 | 链接 | 用途 | 对应周次 |
|---|---|---|---|
| **GStreamer 官方 Tutorials 总入口** | https://gstreamer.freedesktop.org/documentation/tutorials/index.html | Basic tutorial 1—8 | W25 |
| **Basic tutorial 7（tee/queue）源码** | https://cgit.freedesktop.org/gstreamer/gst-docs/tree/examples/tutorials/basic-tutorial-7.c | `tee → queue` 双分支参考实现 | W25 |

### 社区与实战

| 资源 | 链接/获取方式 | 用途 | 对应周次 |
|---|---|---|---|
| **OSCHINA《FFmpeg音视频开发实战指南》** | 在 https://my.oschina.net 搜索标题 | FFmpeg 四层架构（应用层/核心层/硬件加速层/编解码库）图解 | Q2 开始前 |
| **`Renkasha/real-time-ring-buffer`** | https://github.com/Renkasha/real-time-ring-buffer | SPSC 环形缓冲区的**结构参考**，自己用 C++17 重写，不照抄 | W2—W4 |
| **`PavelGuzenfeld/v4l2`** | https://github.com/PavelGuzenfeld/v4l2 | V4L2 C++ 封装的结构参考：RAII、`mmap`、单调微秒 pts | W14—W16 |
| **GDB 官方文档** | https://sourceware.org/gdb/documentation/ | Remote Debugging、Threads 两节 | W5—W6 |
| **perf Wiki** | https://perf.wiki.kernel.org | `perf record` / `perf report` / `perf stat` 基础用法 | W7—W8 |


## 三、C++ 工程化

| 资源 | 链接 | 用途 | 对应周次 |
|---|---|---|---|
| **`Tutorial_AwesomeModernCPP`** | https://github.com/Awesome-Embedded-Learning-Studio/Tutorial_AwesomeModernCPP | 现代 C++ 工程实践教程，目录即“问题地图”，按需查并发、性能、工程化章节 | Q2 按需 |
| **Memfault Interrupt：Embedded C/C++ Unit Testing Basics** | https://interrupt.memfault.com/blog/unit-testing-basics | stub/fake/mock、CppUTest，帮助设计硬件相关代码的可测试抽象 | W2—W4 碎片 |
| **Memfault Interrupt 博客总入口** | https://interrupt.memfault.com | 嵌入式 C/C++ 测试、断言、OTA、缺陷排查 | Q1—Q2 碎片 |


## 四、Linux 系统层

| 资源 | 链接 | 用途 | 对应周次 |
|---|---|---|---|
| **Linux阅码场 · 宋宝华《深入理解cache对写好代码至关重要》** | https://cloud.tencent.cn （搜索标题）或 https://blog.51cto.com （搜索标题） | 缓存行、伪共享、`perf` cache 统计的系统层解释 | W2—W4 |
| **Linux阅码场 · 伪共享问题总结** | https://cloud.tencent.com.cn （搜索“CPU Cache Line 伪共享”） | 伪共享的可观测信号和判断方法 | W2—W4 补充 |
| **coder-kung-fu（开发内功修炼）** | https://github.com/yanfeizhang/coder-kung-fu | CPU 利用率计算、负载与 CPU 开销不对应、内存/网络拆解 | W7、W23 碎片 |
| **dolinux 博客园** | https://www.cnblogs.com/dolinux | perf、bpftrace、eBPF 命令模式备查 | W7—W8 按需 |
| **GDB 官方文档** | https://sourceware.org/gdb/documentation/ | 多线程、remote debugging | W5—W6 |
| **perf Wiki** | https://perf.wiki.kernel.org | 采样、报告、`perf stat` | W7—W8、W23 |


## 五、边缘 AI / RKNN

### 工具链与官方仓库

| 资源 | 链接 / 命令 | 用途 | 对应周次 |
|---|---|---|---|
| **RKNN Toolkit2 GitHub** | https://github.com/airockchip/rknn-toolkit2 | PC 端模型转换、量化、性能评估的权威来源 | Q3 全程 |
| **RKNN Toolkit2 克隆（v2.3.x）** | `git clone -b v2.3.2 https://github.com/airockchip/rknn-toolkit2.git` | 固定版本，避免 API 漂移 | W29 前 |
| **RKNN Model Zoo** | https://github.com/airockchip/rknn_model_zoo | 主流算法部署示例，含 YOLOv5/v8 的 C/Python 推理代码 | W29—W33 |
| **RKNN Model Zoo 克隆** | `git clone -b v2.3.2 https://github.com/airockchip/rknn_model_zoo.git` | 与 Toolkit2 版本对齐 | W29 前 |
| **ONNX Runtime C/C++ API 文档** | https://onnxruntime.ai/docs/api/c/c_cpp_api.html | `Ort::Session`、`Ort::Value`、RAII wrapper | W27—W28 |

### 部署教程与踩坑

| 资源 | 链接 | 用途 | 对应周次 |
|---|---|---|---|
| **DEV 社区：How to Deploy YOLOv8 on RK3566** | https://dev.to （搜索标题 “Deploy YOLOv8 on RK3566”） | ONNX→RKNN→板端推理的完整步骤链 | W29—W33 |
| **嘉立创泰山派部署 YOLO 实例教程（CSDN）** | https://blog.csdn.net （搜索“嘉立创泰山派 RKNN YOLO 部署”） | RKNN Toolkit2 / RKNPU2 / Lite2 分工，PC 端与板端流程 | W29—W33 |
| **保姆级教程：泰山派 RK3566 从零部署 YOLOv5（CSDN）** | https://blog.csdn.net （搜索标题） | 环境配置避坑、模型转换实战 | W29—W33 备选 |
| **RK3588 NPU 推理时延抖动定位（博客园）** | https://www.cnblogs.com （搜索“RK3588 NPU 推理延迟波动定位”） | 单帧 79—128ms 抖动、调频器未锁定 performance 的归因方法论 | W34—W36 碎片 |
| **RK3588 NPU 调优：把 YOLOv8 稳定在 31ms（知乎）** | https://zhuanlan.zhihu.com （搜索标题） | CPU/NPU Governor 锁频对延迟抖动的影响 | W34—W36 碎片 |
| **瑞芯微 RKNPU 开发全指南（电子发烧友）** | https://m.elecfans.com （搜索标题） | Normal/KL-Divergence/MMSE 量化算法对比、余弦距离判据 | W29 前扫目录 |

### DMA / CMA / 零拷贝

| 资源 | 链接 | 用途 | 对应周次 |
|---|---|---|---|
| **DMA-BUF + CMA MIPI 摄像头零拷贝（CSDN）** | https://adg.csdn.net （搜索“rk3588 mipi 摄像头 0拷贝 DMA_BUF CMA”） | V4L2 采集 → RGA → NPU 的零拷贝链路参考 | W34—W36 |
| **RK3576 DMA-BUF 零拷贝车载双视觉（EET-China）** | https://www.eet-china.com （搜索“RK3576 DMA-BUF 零拷贝”） | 全链路 DMA-BUF 消除 5 次内存搬运的案例 | W34—W36 拓展 |
| **端侧 AI 异构切分与零拷贝（CSDN）** | https://blog.csdn.net （搜索“端侧 AI MNN ncnn NPU GPU 异构切分 零拷贝”） | CPU/GPU/NPU 边界避免 `memcpy` 的设计原则 | W40—W43 |


## 六、Android Native 层（Q4 之后预备，不设周次）

| 资源 | 链接/获取方式 | 用途 |
|---|---|---|
| **CSDN《Android音视频开发》四层架构与 HAL 概述** | 在 https://blog.csdn.net 搜索标题 | 建立 Android 与 Linux 侧的概念映射 |
| **《Android多媒体开发高级编程》** | 京东/当当搜索 | MediaCodec 同步/异步、BufferQueue、ByteBuffer |
| **AOSP Media 核心主题页** | https://source.android.com/docs/core/media | Stagefright/OpenMAX 备查，不通读 |


## 七、硬件

| 设备 | 获取方式 | 参考价 | 时机 |
|---|---|---|---|
| **USB 摄像头（任意 UVC 1080p）** | 京东/淘宝搜索“UVC 1080p 摄像头” | ¥50—150 | Q2（W14 前） |
| **鲁班猫1（RK3566，4+32GB）** | 野火官方淘宝店或天猫“鲁班猫” | ¥269—399 | Q3（W27 前） |
| **TF 卡（16GB 以上）** | 京东/淘宝 | ¥30—50 | 与板卡同购 |
| **USB 转 TTL（CH340/CP2102）** | 淘宝搜索型号 | ¥20—30 | 与板卡同购 |
| **电源/线材** | 按板卡要求 | ¥20—40 | 与板卡同购 |
| **MIPI 摄像头（可选）** | 按鲁班猫兼容型号搜索 | ¥80—150 | Q4 按需 |

**不建议购买**：泰山派无 DDR 版本（¥138），需自备 DDR/EMMC 并手动焊接，第一次上手翻车成本远高于省下的钱。RK3588 现阶段不必上，RK3566 的算力约束恰好逼你做预处理/后处理归因。

**主机要求**：16GB 内存舒适线，SSD 预留 100GB 以上；RKNN Toolkit2 需在 **x86 Linux** 下运行（物理 Ubuntu 或 VMware，**不建议 WSL**）。


## 八、资料使用优先级（避免“每本停在第三章”）

- **Q1 主线**：《Mastering Embedded Linux Development》调试与性能剖析两章 + GDB 官方文档 + perf Wiki。
- **Q2 主线**：《FFmpeg从入门到精通》作 API 索引，FFmpeg 官方 Libraries 文档 + `0voice/awesome_audio_video_learning` 按问题查。
- **Q3 主线**：RKNN Toolkit2 + RKNN Model Zoo + DEV/嘉立创教程，书只作桌面参考。
- **Q4**：不新增主线书，以岗位 JD 和面试反馈驱动补强。

**一条纪律**：碎片时间扫概念只要求“见到能认、知道它在解决什么问题”，不要求推导；每读一个概念，在 `weekly_log.md` 写一行“它可能在我第 X 周的任务里出现，解决的是______问题”。写不出来就跳过。