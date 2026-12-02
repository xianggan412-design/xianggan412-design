# 甘翔 | Xiang Gan

**机器人嵌入式软件开发实习生 · Embedded Linux / Robotics Software**

![C++14](https://img.shields.io/badge/C%2B%2B-14%2F17-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Embedded Linux](https://img.shields.io/badge/Embedded%20Linux-ARM64-FCC624?style=flat-square&logo=linux&logoColor=black)
![ROS 2 Humble](https://img.shields.io/badge/ROS%202-Humble-22314E?style=flat-square&logo=ros&logoColor=white)
![SocketCAN](https://img.shields.io/badge/Bus-SocketCAN-4B8BBE?style=flat-square)
![CMake](https://img.shields.io/badge/Build-CMake%20%7C%20Docker-064F8C?style=flat-square&logo=cmake&logoColor=white)

专注于 **C/C++、Embedded Linux 系统编程、ROS 2、SocketCAN 通信与机器人软硬件集成**。具备 ARM64 嵌入式 Linux 平台开发、多源传感器数据接入、多线程并发通信、控制系统集成及实机联调项目经验。

---

## 技术栈 | Technical Skills

| 方向 | 技术与实践 |
| :--- | :--- |
| **Programming** | C / C++14、STL、RAII、位操作与字节序编解码 |
| **Embedded Linux** | Ubuntu 20.04、ARM64（NVIDIA Orin / 华为 MDC610）、Shell、`setsid` 进程组管理、VLAN 网络、UEFI / RootFS 维护 |
| **Concurrency & I/O** | `std::thread`、`mutex`、`condition_variable`、`poll()`、`select()`、非阻塞 I/O、优雅退出与防背压队列 |
| **Communication** | SocketCAN（内核过滤与多路复用）、UDP、自定义二进制协议状态机、DDS、SOME/IP |
| **Robotics & Edge AI** | ROS 2 Humble（Node / Topic / 自定义消息 / 定时器 / YAML / Bag）、MBUF 零拷贝、DVPP、AscendCL |
| **Build & Debugging** | CMake、ARM64 交叉编译（Toolchain / Sysroot）、Docker、colcon、Git、`can-utils`、PlotJuggler、Foxglove、HIL 测试 |

---

## 精选项目 | Featured Projects

### 1. [低速两轮车抗扰自平衡控制系统](https://github.com/xianggan412-design/two-wheeler-balance-control)

**Embedded Software Development & Vehicle Testing** · `C++14` `ARM64 Linux` `NVIDIA Orin` `ROS 2` `SocketCAN` `Docker`

基于 NVIDIA Orin 搭建 **Linux + ROS 2 + SocketCAN** 整车控制链路，打通传感器反馈采集、姿态转换、周期控制计算与执行器指令下发闭环。

- **多路 SocketCAN 采集与协议解析**：基于 SocketCAN 管理 **4 路 CAN 接口**，使用 `select()` 监听组合惯导、独立 IMU 与前后轮/转向电机反馈报文，完成多帧 IMU 缓存聚合、符号位扩展与欧拉角转四元数。
- **多线程解耦指令下发**：独立 C++ 发送线程周期编码并下发驱动与转向报文，通过 `mutex` 保护共享指令快照，并加入指令超时保护与心跳计数。
- **闭环控制与实车验证**：基于 ROS 2 定时器构建标称 **100 Hz** 控制任务，使用 YAML 管理控制参数，参与离散三阶 LESO-ADRC 抗扰控制集成与实车验证；结合 **31 组实车实验记录**分析，挂物扰动工况下侧倾角标准差为 **0.417°**（LQR：0.442°），后轮实际转矩 RMS 为 **10.776 N·m**（LQR：12.552 N·m）。
- **仓库内容**：脱敏系统架构文档、Orin 启动排障与 RootFS 维护笔记、ROS 2 节点设计蓝图，以及独立可编译测试的 C++14 核心参考模块与仿真单元测试。

👉 查看仓库：**[`two-wheeler-balance-control`](https://github.com/xianggan412-design/two-wheeler-balance-control)**

---

### 2. [六旋翼无人机自主避障与飞控机载系统](https://github.com/xianggan412-design/uav-embedded-linux-pipeline)

**Embedded Linux Development & Flight Testing** · `C++14` `ARM64 Linux` `SocketCAN` `DDS` `SOME/IP` `AscendCL` `CMake`

基于异构域控制器（ARM64 Linux SoC + 实时 MCU）搭建机载软件链路，完成多源传感器接入、跨核/机地通信网关、边缘视觉推理部署与实机试飞联调。

- **双路 SocketCAN 接入与 `poll()` 饥饿排障**：基于 SocketCAN、`poll()` 与 `CAN_RAW_FILTER` 接入组合惯导与激光高度计；定位并修复高频通道单帧提前返回导致的低频通道饥饿与缓冲积压问题，改为 `O_NONBLOCK` 公平遍历排空至 `EAGAIN` 并设单次帧数上限，优化后接收 CPU 占用低于 **5%**；同步修复 16 位无符号偏航角溢出与 `NED → ENU` 坐标对齐。
- **跨核与机地通信网关**：基于 DDS / SOME/IP（无连接 UDP 事件，单包 `≤ 1396 B` 规避 IP 分片）实现 SoC 与 MCU 双向通信与双异步源缓存聚合；开发带 XOR 校验的二进制协议逐字节状态机，抵御无线数传粘包与断包，并实现 **300 MB 自动轮转**二进制飞行日志落盘与 10 Hz 地面站转发解耦。
- **高并发感知管道与安全退出**：采用 `mutex + condition_variable + deque` 构建**有界丢旧队列（Drop-Oldest）**解耦雷达接收与点云跟踪线程（单帧平均耗时 **60.9 ms**）；结合 `SO_RCVTIMEO`、`shutdown(SHUT_RDWR)` 与 `condition_variable::wait_for` 实现阻塞网络与长周期心跳线程的毫秒级安全退出。
- **零拷贝视觉推理与试飞验证**：基于 DDS + MBUF 零拷贝接入 1080p@30fps 相机流，解决私有 `UYVY` 格式适配与缓冲池耗尽断流问题，结合 DVPP 与 AscendCL 部署 YOLOv5（实测 mAP@0.5 达 **0.927**，端侧耗时约 **48 ms**）；支撑完成 **25 组 HIL 测试**与 **30 架次**户外飞行验证。
- **仓库内容**：脱敏异构架构与五大排障复盘文档、独立可编译运行的 C++14 核心通信/并发参考实现与单元测试，以及 `setsid` + `trap EXIT` 事务型多进程启停脚本模板。

👉 查看仓库：**[`uav-embedded-linux-pipeline`](https://github.com/xianggan412-design/uav-embedded-linux-pipeline)**

---

## 关注方向 | Focus Areas

- 机器人嵌入式软件与底层总线/网络通信（SocketCAN / UDP / DDS / SOME/IP）
- Embedded Linux 系统编程、多线程并发控制与高可靠守护运维
- ROS 2 机器人软件架构设计、模块集成与实机调试
- 传感器数据采集、控制闭环接口与端侧推理工程化部署

---

## 联系方式 | Contact

- **GitHub:** [@xianggan412-design](https://github.com/xianggan412-design)

---

<sub>注：主页关联的公开仓库均已完成脱敏处理，不含团队、实验室或厂商专有代码、私有通信协议表及内网配置，仅展示脱敏技术架构说明与本人独立编写的可编译 C++14 / ROS 2 参考实现。</sub>
