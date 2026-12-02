**W1**
## 笔记
ffmpeg命令：
查看帮助:
ffmpeg --help
查看支持协议:
ffmpeg -protocols

linux系统命令:
系统信息在/proc目录下的文件里，例如：
cpu: cat /proc/cpuinfo
内存: cat /proc/meminfo
交换分区: cat /proc/swaps
开机时间: cat /proc/uptime
系统版本: cat /proc/version

概念学习:
CmaTotal:CMA 连续内存分配器
CMA 主要是给**嵌入式 SOC（RK、全志等）、硬件编解码、摄像头**预留连续物理内存用的，通用 x86 虚拟机一般不需要。
ubuntu虚机中查看内存信息，未看到cma相关信息:
dwb@dwb-virtual-machine:~$ cat /proc/meminfo |grep -i "cma"
查看内核编译信息，发现未编译CMA:
dwb@dwb-virtual-machine:~$ cat /boot/config-6.8.0-149-generic |grep CONFIG_CMA
# CONFIG_CMA is not set
更新grub中的内核启动参数：
sudo nano /etc/default/grub
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash cma=256M"
sudo update-grub
重启
reboot
发现还是不行，原因：需要在编译内核时，打开CONFIG_CMA=y、CONFIG_DMA_CMA=y


## 验收标准
## 1.FFmpeg 环境 + Git 仓库 + README 
## 2.`ffmpeg -protocols \| grep rtsp` 有输出；`ffprobe` 能读任意视频帧信息；
## 3.仓库已建，README 含三个项目验收标准；`weekly_log.md` 有 W1 三行（环境/`CmaTotal`/仓库） 
## 4.编译失败先看 configure 日志最后 20 行，缺 `nasm`/`yasm`/`libx264-dev` 就装，不换系统