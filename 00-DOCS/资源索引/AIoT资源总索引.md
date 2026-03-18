# AIoT资源总索引

## 📊 索引概览

**创建时间**: 2026-03-18
**更新频率**: 每日自动更新
**资源类型**: 芯片厂商、开发工具、操作系统、学习资源、项目示例

## 🏢 芯片厂商资源

### 1. 泰凌微电子 (Telink Semiconductor)
**官网**: https://www.telink-semi.com/
**GitHub**: https://github.com/telink-semi
**文档中心**: https://doc.telink-semi.cn/

#### 芯片系列:
- **B91系列** - 高性能蓝牙5.2 SoC
- **B85系列** - 低成本蓝牙5.0 SoC
- **B80系列** - 超低功耗蓝牙SoC
- **TLSR9系列** - 多协议无线SoC (BLE/Zigbee/Thread)

#### 开发资源:
- **Telink IoT Studio** - 集成开发环境
  - 用户指南: https://doc.telink-semi.cn/doc/zh/software/res/tools/telink_ide/Telink_IoT_Studio_User_Guide_cn/
- **SDK资源**:
  - BLE SDK - 蓝牙低功耗开发包
  - Zigbee SDK - Zigbee协议栈
  - Matter SDK - Matter协议支持
- **开发流程**:
  - 快速入门: https://doc.telink-semi.cn/doc/zh/software/res/quickstart/Telink_IoT_develop_process_cn/

#### 关键仓库:
- `telink_b91_sdk` - B91系列SDK
- `telink_matter_sdk` - Matter协议实现
- `telink_zigbee_sdk` - Zigbee协议栈

### 2. Nordic Semiconductor
**官网**: https://www.nordicsemi.com/
**GitHub**: https://github.com/NordicSemiconductor

#### 芯片系列:
- **nRF52系列** - 蓝牙5.0/5.1/5.2 SoC
- **nRF53系列** - 双核蓝牙5.2 SoC
- **nRF91系列** - LTE-M/NB-IoT蜂窝物联网
- **nRF70系列** - Wi-Fi 6协同芯片

#### 核心仓库:
- **Android-BLE-Library** (⭐2.3k) - Android蓝牙库
  - 功能: 简化Android BLE开发
  - 语言: Java
- **Android-nRF-Connect** (⭐1.6k) - Android调试工具
  - 功能: BLE设备扫描、连接、调试
  - 语言: Kotlin/Java
- **Android-nRF-Toolbox** (⭐1.2k) - 工具箱应用
  - 功能: 多种BLE应用集合
  - 语言: Kotlin
- **Android-DFU-Library** (⭐838) - 设备固件更新
  - 功能: 无线固件升级
  - 语言: Java

#### 开发框架:
- **nRF Connect SDK** - 基于Zephyr RTOS的完整SDK
- **nRF5 SDK** - 传统nRF5系列SDK

### 3. Espressif Systems (乐鑫)
**官网**: https://www.espressif.com/
**GitHub**: https://github.com/espressif

#### 芯片系列:
- **ESP32系列** - Wi-Fi + 蓝牙双模
- **ESP32-C系列** - RISC-V架构，低成本
- **ESP32-S系列** - AI加速，高性能

#### 开发框架:
- **ESP-IDF** - 官方开发框架
  - GitHub: https://github.com/espressif/esp-idf
- **ESP-ADF** - 音频开发框架
  - GitHub: https://github.com/espressif/esp-adf
  - 功能: 音频处理，语音识别，AI加速
- **ESP-MDF** - Mesh开发框架
  - 功能: Wi-Fi Mesh网络

## 🏠 智能家居平台

### 4. Home Assistant
**官网**: https://www.home-assistant.io/
**GitHub**: https://github.com/home-assistant
**演示**: https://demo.home-assistant.io/

#### 核心组件:
- **core** (⭐85.4k) - 核心后端
  - 语言: Python
  - 功能: 设备集成、自动化、服务
- **frontend** (⭐5.3k) - Web前端
  - 语言: TypeScript
  - 框架: Lit, Polymer
- **operating-system** (⭐6.9k) - 操作系统
  - 语言: Python/Shell
  - 支持: Raspberry Pi、x86、ARM
- **supervisor** (⭐2.1k) - 容器管理
  - 功能: Add-on管理、更新、备份

#### 集成生态:
- **1000+集成** - 支持各种设备协议
- **MQTT支持** - 轻量级消息协议
- **Zigbee2MQTT** - Zigbee设备支持
- **ESPHome** - ESP8266/ESP32集成

## 🖥️ 物联网操作系统

### 5. Zephyr RTOS
**官网**: https://www.zephyrproject.org/
**GitHub**: https://github.com/zephyrproject-rtos/zephyr
**Linux基金会项目**

#### 核心特性:
- **实时操作系统** - 确定性响应
- **高度可配置** - 模块化架构
- **多架构支持** - ARM、x86、RISC-V等
- **安全性** - 安全启动、加密、安全存储

#### 支持的硬件:
- **Nordic nRF系列** - 主要支持平台
- **ESP32系列** - Espressif芯片
- **STM32系列** - STMicroelectronics
- **Intel/AMD x86** - 桌面级支持

#### 关键功能:
- **蓝牙协议栈** - 完整BLE 5.x支持
- **网络协议** - TCP/IP、CoAP、MQTT
- **文件系统** - FAT、LittleFS
- **电源管理** - 低功耗模式

## 📚 学习资源与教程

### 6. Microsoft IoT for Beginners
**GitHub**: https://github.com/microsoft/IoT-For-Beginners/
**课程**: 24周物联网入门课程

#### 课程结构:
- **第1-4周** - 物联网基础和历史
- **第5-8周** - 传感器和执行器
- **第9-12周** - 物联网设备和编程
- **第13-16周** - 物联网平台和云服务
- **第17-20周** - 物联网安全和隐私
- **第21-24周** - 物联网项目实践

#### 学习内容:
- **硬件平台**: Arduino, Raspberry Pi, ESP32
- **编程语言**: Python, C/C++, JavaScript
- **云平台**: Azure IoT, AWS IoT, Google Cloud
- **通信协议**: MQTT, HTTP/HTTPS, Bluetooth/BLE

### 7. Android 开发教程
**GitHub**: https://github.com/hussien89aa/AndroidTutorialForBeginners
**语言**: Java/Kotlin

#### 学习路径:
1. **Android基础** - Activity、Fragment、Intent
2. **UI开发** - Layout、View、RecyclerView
3. **数据存储** - SharedPreferences、SQLite、Room
4. **网络通信** - Retrofit、Volley、OkHttp
5. **多线程** - AsyncTask、Handler、Coroutines

#### 物联网相关:
- **蓝牙开发** - BLE扫描、连接、通信
- **位置服务** - GPS、网络定位
- **传感器** - 加速度计、陀螺仪、环境传感器

## 🔧 开发工具链

### 硬件开发工具:
1. **Telink IoT Studio** - 泰凌专用IDE
2. **nRF Connect for Desktop** - Nordic开发套件
3. **ESP-IDF** - Espressif开发框架
4. **Arduino IDE** - 快速原型开发
5. **PlatformIO** - 跨平台物联网开发

### 软件开发工具:
1. **Visual Studio Code** - 主流开发环境
2. **Android Studio** - Android应用开发
3. **Docker** - 容器化部署
4. **Git** - 版本控制
5. **Postman** - API测试

### 调试工具:
1. **逻辑分析仪** - 信号分析
2. **示波器** - 波形观察
3. **串口调试助手** - 串口通信
4. **Wireshark** - 网络协议分析
5. **nRF Sniffer** - BLE数据包捕获

## 📈 技术趋势资源

### 边缘AI资源:
1. **TensorFlow Lite** - 移动端和嵌入式ML
   - GitHub: https://github.com/tensorflow/tensorflow
2. **PyTorch Mobile** - 移动端深度学习
   - GitHub: https://github.com/pytorch/pytorch
3. **ESP-DL** - ESP32深度学习库
   - GitHub: https://github.com/espressif/esp-dl

### Matter协议资源:
1. **Connected Home over IP** - Matter协议标准
   - GitHub: https://github.com/project-chip/connectedhomeip
2. **Matter SDK** - 各厂商实现
   - Telink: https://github.com/telink-semi/telink_matter_sdk
   - Nordic: nRF Connect SDK中的Matter支持

### 低功耗Wi-Fi资源:
1. **Wi-Fi 6/7标准** - IEEE 802.11ax/be
2. **ESP32低功耗模式** - 深度睡眠和轻睡眠
3. **Nordic nRF7002** - Wi-Fi 6协同芯片

## 🎯 项目示例资源

### 开源项目示例:
1. **环境监测站**
   - 硬件: ESP32 + BME280 + PMS5003
   - 软件: MicroPython + MQTT + Web界面
   - GitHub搜索关键词: "environment monitor esp32"

2. **智能灯光系统**
   - 硬件: ESP32 + WS2812B LED
   - 软件: Home Assistant集成 + 手机App
   - GitHub搜索关键词: "smart light esp32 home assistant"

3. **BLE健康设备**
   - 硬件: Nordic nRF52 + 心率传感器
   - 软件: Android BLE应用 + 云端服务
   - GitHub搜索关键词: "ble health monitor nrf52"

4. **工业物联网网关**
   - 硬件: Raspberry Pi + 4G模块
   - 软件: Node-RED + MQTT + 数据库
   - GitHub搜索关键词: "industrial iot gateway"

### 商业产品参考:
1. **小米智能家居** - 产品生态和用户体验
2. **华为鸿蒙智联** - 分布式技术和生态
3. **涂鸦智能** - 物联网平台和解决方案
4. **阿里云IoT** - 云端服务和AI能力

## 🔄 资源更新机制

### 每日更新流程:
1. **GitHub仓库监控** - 关注star数、更新频率、issue活跃度
2. **官方文档检查** - 检查版本更新和新功能发布
3. **技术社区扫描** - 关注Reddit、Stack Overflow、中文技术论坛
4. **竞品分析** - 跟踪竞争对手产品和技术动态

### 资源质量评估标准:
1. **活跃度** - 最近更新时间，社区活跃度
2. **文档完整性** - 是否有完整的使用文档和示例
3. **社区支持** - issue响应速度，社区问题解答
4. **代码质量** - 代码结构清晰，注释完整，测试覆盖

### 资源分类标签:
- `芯片厂商` - 硬件芯片和SDK
- `开发工具` - IDE、调试工具、测试工具
- `操作系统` - RTOS、Linux发行版
- `学习资源` - 教程、课程、文档
- `项目示例` - 开源项目、商业产品
- `协议标准` - 通信协议、行业标准
- `云平台` - 物联网云服务
- `AI集成` - 边缘AI、机器学习

## 📋 资源使用指南

### 新手入门路径:
```
第1步: 选择硬件平台 (ESP32入门最简单)
第2步: 学习基础通信 (MQTT over Wi-Fi)
第3步: 实现简单项目 (环境监测站)
第4步: 学习复杂协议 (BLE/Matter)
第5步: 开发完整应用 (手机App + 云端)
```

### 进阶学习路径:
```
第1阶段: 单芯片单协议 (ESP32 + MQTT)
第2阶段: 多芯片多协议 (Telink + Nordic + BLE + Zigbee)
第3阶段: 系统集成 (Home Assistant + 云端服务)
第4阶段: 商业化部署 (产品化 + 量产)
```

### 资源搜索技巧:
1. **GitHub搜索** - 使用准确的技术关键词
2. **文档搜索** - 优先查看官方文档
3. **社区问答** - Stack Overflow、Reddit、中文论坛
4. **视频教程** - YouTube、B站技术视频

## 🔗 快速访问链接

### 每日必看:
1. **GitHub趋势** - https://github.com/trending
2. **Hacker News** - https://news.ycombinator.com/
3. **电子工程世界** - https://www.eeworld.com.cn/
4. **CSDN物联网专栏** - https://blog.csdn.net/nav/iot

### 技术社区:
1. **Stack Overflow IoT标签** - https://stackoverflow.com/questions/tagged/iot
2. **Reddit r/IoT** - https://www.reddit.com/r/IoT/
3. **Reddit r/embedded** - https://www.reddit.com/r/embedded/
4. **知乎物联网话题** - https://www.zhihu.com/topic/19551128

### 中文资源:
1. **泰凌中文论坛** - https://forum.telink-semi.cn/
2. **安信可论坛** - https://bbs.ai-thinker.com/
3. **乐鑫官方论坛** - https://www.esp32.com/
4. **阿里云IoT社区** - https://developer.aliyun.com/group/iot

---

**索引版本**: v1.0 (2026-03-18)
**更新计划**: 每日自动更新
**维护状态**: ✅ 活跃维护中
**使用建议**: 根据学习阶段选择合适的资源