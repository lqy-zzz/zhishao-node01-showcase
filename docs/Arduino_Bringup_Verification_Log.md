# Arduino 学习与硬件验证经历档案（完整更新版）

> **用途**：归档 Arduino 阶段的实际学习、ESP32 硬件 Bring-up、Wi-Fi / TCP / MQTT 通信实验、传感器与存储验证，以及 SANDBOX-01 水泵控制实验。供后续简历撰写、实习面试、项目复盘和技术能力核验使用。
>
> **资料依据**：此前的《Arduino 学习与硬件验证经历档案》与本次上传的 `engineering-labs.zip`。本版以 ZIP 中各 Lab 的 README、代码、串口日志说明、CSV 和证据说明为主要核对依据；对旧档案中证据不足或表述过强的内容进行了收敛。
>
> **真实性原则**：严格区分“有真实测试证据”“操作者确认做过但原始证据不完整”“代码归档但未重新上板验证”“仅接触或学习过”“尚未完成”。不能把复现代码当作当时实际烧录的原始代码，不能把 I2C 地址 ACK 当作 ADC 采样通过，也不能把单项实验结果扩大为完整产品能力。

---

## 1. 开发环境与技术定位

### 1.1 开发平台与工具

- **主要开发板**：ESP32-S3 DevKitC-1 v1.1（ESP32-S3-WROOM-1，N8R8），用于智哨防灾 / NODE-01 的 Arduino 阶段硬件 Bring-up 与通信实验。
- **开发工具**：Arduino IDE。
- **开发框架**：Arduino Framework / Arduino-ESP32。
- **编程语言**：Arduino `.ino` 程序由 Arduino 构建系统预处理后按 C++ 编译；因此这一阶段属于使用 Arduino Framework 进行 ESP32 C++ 开发，并不存在一门独立的“Arduino 语言”。
- **水泵控制实验平台**：ESP32-WROOM-32E，Arduino-ESP32 2.0.17-cn。
- **常用外设接口**：GPIO、ADC、LEDC PWM、UART、I2C、SPI、Wi-Fi。
- **网络实验涉及的工具**：ArduinoMqttClient、Python Paho MQTT Client、串口监视器、公共 MQTT Broker。

### 1.2 Arduino 阶段的工程定位

Arduino 主要用于：

1. 新硬件到货后的 Bring-up；
2. 单模块功能验证与接线检查；
3. 传感器识别、原始数据读取和基础记录；
4. Wi-Fi、TCP、MQTT 等基础网络链路验证；
5. 水泵 PWM 控制及沙盘水路实验。

智哨后续主板正式工程逐步转向 ESP-IDF。Arduino 阶段的模块测试是后续 ESP-IDF 集成的硬件验证基础，但不能把 Arduino 测试固件与 ESP-IDF 正式主板固件写成同一个工程或同一个开发框架。

### 1.3 需要区分的开发概念

- **语言**：C / C++。
- **框架 / SDK**：Arduino Framework、ESP-IDF。
- **IDE / 工具链**：Arduino IDE、VS Code / ESP-IDF 工具链等。
- **硬件平台**：ESP32-S3、ESP32-WROOM-32E 等。

理解到 Arduino API 对底层外设操作进行了封装。使用 Arduino 完成硬件验证是真实的 ESP32 开发实践，但不等同于已经掌握 ESP-IDF 的工程结构、驱动接口和底层开发方式。

---

## 2. 智哨防灾 / NODE-01：传感器与 I2C 硬件验证

### 2.1 双 ICM-42688-P IMU 的 I2C 识别与六轴数据读取

**平台与接线**

- 平台：ESP32-S3 + Arduino。
- 传感器：2 × ICM-42688-P。
- I2C：SDA GPIO8 / SCL GPIO9。
- IMU_TOP 地址：`0x68`，AD0 接 GND。
- IMU_TOE 地址：`0x69`，AD0 接 3.3 V。
- 两颗 IMU 的 CS 拉高至 3.3 V，使用 I2C 模式。

**有真实测试记录的内容**

- 扫描到真实 I2C 设备；
- 单颗 IMU 的 `WHO_AM_I` 读回值为 `0x47`；
- 两颗 IMU 分别识别为 `0x68` 和 `0x69`；
- 读取单颗 IMU 的加速度计与陀螺仪原始数据（Acc / Gyro raw）；
- 将 raw 数据换算为 `g` 与 `°/s`；
- 两颗同型号 IMU 共用 SDA / SCL 总线时，能够分别输出各自变化的数据；
- 双 IMU I2C Scanner 同时发现 `0x68` 和 `0x69`。

**涉及的寄存器与数据处理知识**

- `0x68` / `0x69`：I2C 设备地址；
- `0x75`：`WHO_AM_I` 寄存器地址；
- `0x47`：`WHO_AM_I` 读回的身份值；
- `0x4E`：`PWR_MGMT0` 寄存器地址；
- `0x0F`：测试代码写入 `PWR_MGMT0` 的配置值；
- 从 `ACCEL_DATA_X1 = 0x1F` 开始连续读取 12 bytes，取得 Acc XYZ 与 Gyro XYZ 数据；
- 使用移位和按位 OR 合并高低字节，再转换为 `int16_t`，以保留正负值；
- 测试代码按 `2048 LSB/g` 与 `16.4 LSB/(°/s)` 系数进行物理量换算。

**验证边界**

- 上述灵敏度系数基于测试代码所采用的量程假设；归档资料没有完整证明实际量程、ODR、滤波寄存器均已配置并回读核验。
- 没有完成两颗 IMU 的硬件严格同步采样证明。
- 没有完成零偏、温漂、噪声、姿态和安装坐标系标定。
- INT1、FIFO、最终 ODR / 量程和长时间稳定性仍未验证。
- 不能把双 IMU 数据读取表述为已完成姿态解算、传感器融合或机器人状态估计。

### 2.2 NODE-01 整板 I2C 总线扫描

**测试条件**

- 平台：ESP32-S3 + Arduino。
- SDA：GPIO8；SCL：GPIO9。
- 三颗设备共同连接当前 I2C 总线。

**真实扫描结果**

| 地址 | 按现有接线映射的设备 | 本次可确认的结果 |
|---|---|---|
| `0x48` | ADS1115 | 地址获得 I2C ACK |
| `0x68` | IMU_TOP | 地址获得 I2C ACK |
| `0x69` | IMU_TOE | 地址获得 I2C ACK |

- 扫描共发现 3 个设备。
- 该测试证明当时整板接线状态下三个地址均有应答。
- I2C Scanner 本身不会识别芯片型号；设备名称是根据已有模块和接线映射对应的。

**重要修正：ADS1115 的验证范围**

本次 ZIP 中的 ADS1115 Lab 明确说明：`0x48` 地址应答已确认，但 ADC 转换 / 精度未测试。没有足够证据证明当时已完成 ADS1115 配置寄存器读写、A0/A1/A2 模拟输入转换、已知电压对照或三路 SEN0193 的正式原始 ADC 采集。因此，本档案不把 ADS1115 写成“三路 ADC 读取已通过”。

### 2.3 ADS1115 与 SEN0193 土壤传感器：当前可确认状态

- ADS1115 规划 I2C 地址：`0x48`。
- I2C 接线：SDA GPIO8 / SCL GPIO9。
- 三路 SEN0193 的通道规划：A0 对应 `soil_top_raw`、A1 对应 `soil_middle_raw`、A2 对应 `soil_toe_raw`，A3 预留。
- 目前归档中可直接确认的是 ADS1115 地址在整板扫描时获得 ACK。
- A0/A1/A2 实际 ADC 转换值、已知电压对照、噪声、串扰和土壤 AIR / WATER 标定，在该 Arduino Lab 中均标为未完成或未验证。
- 后续正式标定方案转向稳定 ESP-IDF 固件；不能把后续 ESP-IDF 标定工作倒算为 Arduino 阶段的成果。

**简历使用限制**：只能写“完成 ADS1115 I2C 地址应答验证 / 整板 I2C 扫描”，不能写“完成三路 SEN0193 ADC 采集与标定”，除非另有独立的原始数据和测试证据支持。

---

## 3. MicroSD：基础读写、连续记录与双 IMU 联合记录

### 3.1 MicroSD SPI 基础读写

**平台与接口**

- 平台：ESP32-S3 + Arduino IDE。
- 模块：MicroSD SPI 读卡模块。
- 存储卡：Kingston 32 GB microSD，曾被识别为 SDHC，库显示容量约 `30604 MB`（显示单位与标称容量口径可能不同）。
- SPI：CS GPIO10 / MOSI GPIO11 / SCK GPIO12 / MISO GPIO13。

**已确认的基础操作**

- 初始化 SPI 并挂载 SD 卡；
- 识别卡片类型和容量；
- 创建 / 打开测试文件；
- 写入文本；
- 关闭后重新打开文件；
- 读取并比对写入内容。

**证据边界**

- 基础读写曾由操作者确认成功，但该次原始烧录 `.ino` 和对应原始串口截图没有完整归档。
- ZIP 中的 `sd_spi_basic.ino` 是根据已通过流程重新整理的复现版本，尚未对该版本重新烧录实测。
- 后续 `sd_continuous_log` 的真实 600 行读回截图属于补充旁证，不能冒充基础测试那次的原始截图。

**工程注意事项**

- 曾发生 MicroSD 模块 VCC / GND 误接、模块明显发热的情况，之后断电纠正接线。
- 不能仅凭“MicroSD 模块”外观推断供电电压；应依据具体模块是否带稳压 / 电平转换电路核对供电与逻辑电平。
- 所有重新插拔或改线操作应先断电。
- 不能据此声称模块没有潜在损伤，也未完成突然断电恢复、写满空间和多小时稳定性验证。

### 3.2 MicroSD SPI 连续记录测试（600 行测试数据）

**测试配置**

- SPI：CS GPIO10 / MOSI GPIO11 / SCK GPIO12 / MISO GPIO13。
- SD SPI 频率：1 MHz。
- 计划间隔：每 200 ms 一行。
- 目标：600 行，约 120 秒。
- 文件：`/sd_continuous_test.csv`。
- CSV 字段：`row_index,uptime_ms,test_value`。

**实际验证内容**

- 挂载 SD 卡并创建 CSV；
- 按约 200 ms 的计划节奏写入 600 行；
- `test_value` 使用可预测的测试值 `row_index * 3 + 7`，用于后续内容核验；
- 每 5 行执行一次 `flush()`，结束时关闭文件；
- 重新打开 CSV，核对表头、行数、行序号和测试值；
- 真实串口截图显示 600 行写入、600 行读回，并输出 `[PASS] Continuous logging verified.`。

**重要边界**

- 该 Lab 的 `test_value` 是确定性生成的测试数据，不是传感器真实采样值。
- 原始 `/sd_continuous_test.csv` 没有归档；真实串口截图保留了 600 行写入和 600 行读回验证结果。
- ZIP 中的 `sd_continuous_log.ino` 是按原测试流程与观察到的日志整理的可复现实验版本，不保证与当时烧录代码逐行一致，也没有证据表明该归档副本重新上板验证过。
- `uptime_ms` 被解析，但该 Lab 未验证采样抖动的精度；`flush()` 也不等于掉电数据完整性保证。

### 3.3 双 ICM-42688-P + MicroSD 联合记录（真实传感器数据）

**测试配置**

- 平台：ESP32-S3 + Arduino IDE。
- 设备：2 × ICM-42688-P + SPI MicroSD。
- I2C：SDA GPIO8 / SCL GPIO9；IMU_TOP `0x68`、IMU_TOE `0x69`。
- SPI：CS GPIO10 / MOSI GPIO11 / SCK GPIO12 / MISO GPIO13。
- I2C 频率：100 kHz；SD SPI 频率：1 MHz。
- 记录目标：每约 200 ms 一行，共 600 行。

**真实测试结果**

- 两颗 IMU 的 `WHO_AM_I` 均读回 `0x47`；
- 写入 `PWR_MGMT0 = 0x0F` 后读取两颗 IMU 的六轴真实传感器数据；
- 每行包含序号、ESP32 相对运行时间和两颗 IMU 各自 6 轴数据；
- 600 行写入完成；
- 串口失败计数：IMU 读取失败 0、SD 写入失败 0；
- 文件关闭后重新打开，读回 600 行；
- 用户从真实 SD 卡导出 CSV，电脑端复核结果：600 行、14 列、序号 0～599 连续、无缺失值、无重复整行、相邻 `uptime_ms` 差值均为 200 ms。

**数据与测试边界**

- 这次写入的是两颗 IMU 的真实传感器读数，不是上一节连续记录测试中的模拟 `test_value`。
- `uptime_ms` 是 ESP32 `millis()` 相对运行时间，不是 UTC 时间戳。
- 两颗 IMU 当时悬挂在线材上、未固定；测试期间是否受到人为扰动无法确认。
- 因此该 CSV 可用于证明集成读取与记录链路通过，但不能作为静态零偏 / 噪声标定数据，也不能据角速度峰值推断硬件故障。
- 固件读回主要核对非空行数；电脑端 CSV 核查了结构、行列、缺值和间隔，但不能声称每个传感器数值都经过独立的物理真值校验。
- 未证明两颗 IMU 硬件严格同步、ODR 精确符合 5 Hz、掉电情况下数据完整，或正式实验 CSV 契约已达标。

**本节最有价值的工程结果**：在指定 I2C / SPI 频率和当前接线条件下，完成双 IMU 真实数据读取与 MicroSD 600 行联合记录，并通过串口及导出 CSV 进行多层检查。

---

## 4. Wi-Fi 与基础网络连通性实验

### 4.1 Wi-Fi 扫描与目标 SSID 查找

**已完成的正向与反向测试**

- 将 ESP32-S3 设置为 STA 模式；
- 扫描附近 Wi-Fi 网络；
- 读取扫描结果中的 SSID、RSSI、Channel；
- 正向测试：扫描结果中存在目标 SSID，程序识别为“目标网络找到”；
- 反向测试：扫描结果中不存在目标 SSID，程序识别为“目标网络没有找到”。

**接触的 Arduino Wi-Fi API**

- `WiFi.mode(WIFI_STA)`：设置 STA 模式；
- `WiFi.disconnect(false, false)`：按该实验用法断开已有连接，不关闭 Wi-Fi、不删除保存配置；
- `WiFi.scanNetworks()`：扫描附近网络并返回结果数量或错误值；
- `WiFi.SSID(i)`：读取扫描结果 SSID；
- `WiFi.RSSI(i)`：读取信号强度；
- `WiFi.channel(i)`：读取信道；
- `WiFi.scanDelete()`：释放本轮扫描结果。

**边界**：该实验只证明扫描与目标查找逻辑，不证明已经连接网络、取得 IP、访问互联网或完成 MQTT 通信。

### 4.2 Wi-Fi STA 连接、IP / RSSI 读取与超时路径

**测试内容**

- 设置 STA 模式；
- 使用 `WiFi.begin()` 发起指定网络连接；
- 通过 `millis()` 记录连接开始时间；
- 最长等待约 15 秒，每 500 ms 输出一次等待标记；
- 连接成功时读取本地 IP 和 RSSI；
- 使用错误密码 / 无法连接条件进行反向测试，验证超时后退出等待循环。

**实际结果**

- 正向连接成功，读取到本地 IP `<DHCP_IP>`、RSSI `-48 dBm`；
- 失败场景最终输出 Wi-Fi connection timeout，并正常结束测试。

**边界**：该实验验证指定网络连接、IP / RSSI 读取和连接超时退出；没有验证网络中途断开、自动重连、互联网可达性或长期稳定性。

### 4.3 Wi-Fi 断线检测、周期重试与恢复连接

**测试流程**

1. ESP32-S3 初始连接 Wi-Fi；
2. 人为断开网络；
3. 程序识别 `[DISCONNECTED]`；
4. 断线期间周期性尝试重新连接；
5. 网络恢复后识别 `[RECONNECTED]`，重新读取 IP 和 RSSI。

**真实观察**

- 初始连接成功；
- 断开后输出 `[DISCONNECTED]`；
- 断线期间输出 `[RETRY]`；
- 网络恢复后重新连接，读取到 IP `<DHCP_IP>`、RSSI `-28 dBm`；
- 测试过程中观察到 `wifi:sta is connecting, return error`，说明在底层连接尚未结束时重复调用 `WiFi.begin()` 可能发生重叠。

**状态变量与理解**

- `wasConnected`：记录上一次检查时的连接状态；
- `lastReconnectTime`：记录上一次发起重连尝试的时间；
- 通过比较前后状态识别“连接→断开”和“断开→连接”。

**边界**

- 该实验通过了断线检测、周期重试和网络恢复后重新连接的主路径。
- 当前代码不是正式产品级重连状态机，且已观察到重复调用 `WiFi.begin()` 的底层 connecting 错误。
- README 对重试间隔的文字描述与归档 `.ino` 中的数值存在不一致，因此本档案不写死具体重试秒数。
- 不应描述为“完全可靠的 Wi-Fi 自动重连方案”。

### 4.4 Wi-Fi 局域网连接与外部 TCP 可达性正反向验证

**实验目的**：验证“连接 Wi-Fi / 获得本地 IP”与“能够访问外部服务器”是两个不同层次。

**正向场景：手机热点有上游互联网**

- ESP32-S3 连接手机热点；
- 成功获得本地 IP `<DHCP_IP>`；
- 调用 `WiFiClient.connect("example.com", 80)` 成功；
- 输出 `[PASS] External server reachable.`。

**反向场景：手机热点没有上游互联网**

- 手机热点仍开启，但手机移动数据关闭且不连接其他上游网络；
- ESP32 仍能连接热点并获得本地 IP `<DHCP_IP>`；
- 对 `example.com:80` 的 TCP 连接失败；
- 输出 `[FAIL] External server unreachable.`。

**得到的工程认识**

- Wi-Fi Connected 不等于 Internet Reachable；
- DHCP 分配本地 IP 不代表存在可用的上游互联网路由；
- 使用域名建立 TCP 连接涉及从网络接入到外部 TCP 连接的多层链路；
- 实验条件不干净时，先核查热点是否仍有其他上游网络，再判断代码。

**边界**：该实验验证特定热点条件下对外部域名服务器的 TCP 可达性正反向结果；不是完整 DNS 专项测试，也没有测量吞吐量、延迟或长期网络稳定性。

---

## 5. MQTT 设备发布与 PC 端独立订阅验证

### 5.1 ESP32-S3 连接 Broker 并 Publish

**测试平台与配置**

- 发布端：ESP32-S3 + Arduino Framework。
- Arduino MQTT 库：`ArduinoMqttClient`。
- 底层网络客户端：`WiFiClient`。
- 公共 Broker：`test.mosquitto.org:1883`。
- Topic：`zhishao/node01/zzzlqy`。
- 测试 Payload：`NODE-01 MQTT LAB TEST`。

**真实测试流程**

1. ESP32-S3 连接 Wi-Fi 并获取本地 IP；
2. 通过 `WiFiClient` 提供底层 TCP 连接；
3. 创建 `MqttClient` 并连接公共 MQTT Broker；
4. 向指定 Topic 发布测试 Payload；
5. 串口输出 Broker connected、message published，并运行到测试结束。

**本 Lab 单独能够证明**：ESP32 能连接公共 MQTT Broker，并执行向指定 Topic 发布消息的操作。

### 5.2 PC Python Subscriber 端到端接收验证

**接收端配置**

- PC 端使用 Python；
- MQTT 客户端库：Paho MQTT；
- 连接同一个公共 Broker：`test.mosquitto.org:1883`；
- 订阅与 ESP32 发布端相同的 Topic。

**真实接收结果**

PC 端独立输出：

```text
Connected to MQTT Broker
Message received!
Topic: zhishao/node01/zzzlqy
Payload: NODE-01 MQTT LAB TEST
```

这证明消息从 ESP32 Publisher 经 Broker 转发后，被另一个独立 PC Subscriber 实际接收。

**本次接触的 Python 内容**

- 导入 Paho MQTT；
- 变量赋值；
- 函数定义与调用；
- `on_connect`、`on_message` 回调；
- `client.subscribe()`；
- `message.payload.decode()`；
- `client.loop_forever()` 持续处理网络事件。

**回调机制的理解**：通过 `client.on_message = on_message` 把消息处理函数登记给 MQTT 客户端库；消息到达时，由库调用该函数。PC 端 `loop_forever()` 用于持续处理网络事件和接收消息。

### 5.3 MQTT 实验的能力边界

已验证：

- ESP32 连接公共 Broker；
- ESP32 向指定 Topic 发布测试消息；
- PC 独立订阅相同 Topic；
- PC 实际收到与发布端一致的 Payload；
- 形成 ESP32 → MQTT Broker → PC Subscriber 的端到端消息接收证据。

尚未验证：

- 与项目真实昇腾 / 边缘 AI 设备的端到端接入；
- QoS 1 / QoS 2 的可靠性行为；
- MQTT over TLS / 8883、证书验证；
- 正式设备 Topic / Payload 设计；
- Broker、Publisher、Subscriber 断线恢复；
- 消息失败重试、重复消息处理和长期稳定性；
- 接收端业务程序对数据的实际处理。

**安全说明**：本实验使用公共 Broker 的明文端口 1883。不能把它描述为已经完成 TLS 加密、证书验证或生产级 IoT 安全接入。

---

## 6. SANDBOX-01 水路与水泵控制实验

### 6.1 控制链路

- 控制器：ESP32-WROOM-32E。
- 开发环境：Arduino-ESP32 2.0.17-cn。
- PWM 输出：GPIO25。
- PWM 实现：LEDC。
- PWM 频率：1 kHz。
- PWM 分辨率：8 bit。
- 驱动链路：ESP32 PWM → MOSFET → 12 V 直流水泵。
- 急停：XMS-A8 红色开关切断水泵电源。
- 执行对象：喷头、水泵和沙盘实体水路。

### 6.2 已完成的控制与测试

- 使用 Arduino 代码输出 PWM 控制水泵；
- 测试不同 PWM 占空比下水泵启动和供水表现；
- 采用称重 / 流量测量方式记录阶段性流量数据；
- 测试程序使用直接设置目标占空比的方式启动，不使用启动助推；等待 10 秒后运行 5 秒并自动停止；
- 验证红色急停开关能够切断水泵。

### 6.3 已记录的流量数据

| PWM 占空比 | 测得流量 |
|---:|---:|
| 30% | 0.360 L/min |
| 35% | 0.540 L/min |
| 40% | 0.762 L/min |
| 50% | 0.894 L/min |
| 80% | 1.554 L/min |
| 100% | 1.872 L/min |

### 6.4 观察结果与限制

- 30%：可以启动，但运行断续，不适合作为稳定档位；
- 35% / 40%：偶尔出现供水不均匀现象；
- 50%：当时观察到喷淋覆盖约 60%，覆盖区域内相对均匀，是较低档位候选；
- 上述数据属于当时实验条件下的阶段性测量，不是经过完整计量认证的标准值；
- 尚不能据此认定最终 `rain_level` 0/1/2/3 的映射已完成；
- 不同土层、喷头状态和长时间运行条件下的喷淋一致性仍需进一步验证。

---

## 7. Arduino 阶段接触过的其他外设主题

此前学习或实验中还接触过以下主题，但当前 ZIP 未为每一项都提供独立、完整的实测 README、原始日志或验收证据：

- GPIO：LED、按键等基础输入输出；
- ADC：模拟量读取基础；
- PWM / LEDC：占空比控制；
- UART：串口通信与调试输出；
- I2C：IMU、ADS1115 地址扫描和器件通信；
- SPI：MicroSD 存储通信；
- OLED / SSD1306：显示模块相关实验；
- 数码管动态扫描；
- 舵机 PWM 控制；
- 定时器与外部中断基础实验；
- 温湿度传感器基础采集相关实践。

**简历使用原则**：优先写本档案第 2～6 节有明确测试条件和结果的内容。其他条目只有在能提供对应代码、截图或实验记录，并能解释实现过程时，才写成独立完成的实践；不要把看过教程或运行过示例写成独立开发成果。

---

## 8. Arduino 阶段形成的工程认识

通过上述实验，逐步建立了以下工程习惯：

1. **先单模块验证，再做联合集成。** 单个模块通过不代表多模块同时运行一定正常。
2. **区分地址应答、数据读取和数据精度。** I2C Scanner 扫描到地址，只能证明该地址在当前条件下有 ACK。
3. **区分 Wi-Fi 接入与外部网络可达性。** 获得本地 IP 不代表能访问互联网或目标服务。
4. **区分 Publish 执行与端到端接收。** 发送端日志不是接收端证据；独立 Subscriber 收到 Payload 才能证明消息已转发到另一客户端。
5. **数据写入后要做回读。** 不能只凭程序没有报错就认为文件内容正确。
6. **保留测试条件。** I2C / SPI 时钟、接线、供电、热点上游网络等都会影响测试结果。
7. **先检查实验条件，再判断代码。** 网络正反向测试中曾发现热点仍有其他上游连接，修正条件后才得到有效对照结果。
8. **区分发起操作与操作完成。** `WiFi.begin()` 返回不代表连接已完成；重复发起可能与底层 connecting 状态重叠。
9. **区分真实传感器数据与合成测试数据。** 连续 SD Lab 的 `test_value` 是程序生成的校验值；双 IMU + SD Lab 写入的才是 IMU 真实读数。
10. **保留原始数据和证据边界。** 串口截图、CSV、代码、复现版本应分别归档，不把重建代码说成原始烧录程序。
11. **执行器实验要有安全措施。** 水泵控制中保留独立急停开关，改线前断电。
12. **参数映射要由测量支持。** 不直接主观指定 PWM 占空比对应某个雨量等级。

---

## 9. Arduino 阶段与后续 ESP-IDF 智哨工程的边界

- Arduino 阶段主要完成前期硬件 Bring-up、模块验证、Wi-Fi / TCP / MQTT 基础通信实验，以及水泵 PWM 控制。
- 智哨后续主板正式工程逐步转向 ESP-IDF。
- 智哨主板后续在 ESP-IDF 工程中跑通的数据采集链路、FreeRTOS 多任务集成、正式实验数据交付算法组等成果，应归入 ESP-IDF / 智哨正式项目经历，不能错误写成 Arduino 固件完成。
- Arduino 阶段的双 IMU、I2C、MicroSD、Wi-Fi、MQTT 等验证，为后续 ESP-IDF 工程理解硬件接口、通信链路和测试方法提供了基础。
- Arduino 与 ESP-IDF 的 API、工程结构和底层实现不同；两阶段成果可以在项目时间线上连续描述，但必须标清各自开发框架。

---

## 10. 简历可用描述（按证据强度提供不同版本）

### 10.1 专业技能精简版

> **ESP32 / Arduino 硬件与通信验证：** 使用 Arduino Framework 在 ESP32-S3 上完成双 ICM-42688-P 的 I2C 识别与六轴数据读取、MicroSD 文件读写及双 IMU + SD 联合记录；完成 Wi-Fi 扫描、STA 连接与超时、断线重连、外部 TCP 可达性测试，以及 MQTT Broker 发布和 PC 独立订阅接收验证。

### 10.2 智哨项目中的 Arduino 前期验证描述

> **硬件 Bring-up 与模块验证：** 在 Arduino 阶段完成 ESP32-S3 与双 ICM-42688-P 的 I2C 地址识别（0x68 / 0x69）、WHO_AM_I 校验及六轴数据读取；完成 NODE-01 三设备 I2C 扫描（0x48 / 0x68 / 0x69），其中 ADS1115 本次仅验证地址应答；完成 MicroSD 基础读写、600 行连续测试数据写入与回读，以及双 IMU 真实数据 + MicroSD 600 行联合记录。

### 10.3 Wi-Fi / MQTT 通信实验描述

> **IoT 网络通信验证：** 基于 ESP32-S3 Arduino Framework 完成 Wi-Fi 扫描、目标 SSID 查找、STA 连接与超时处理、断线检测及网络恢复后重连；通过 WiFiClient 对外部 TCP 服务进行正反向可达性验证；使用 ArduinoMqttClient 连接公共 MQTT Broker 发布消息，并由 PC Python Paho Subscriber 独立订阅并实际接收相同 Payload，验证 ESP32 → Broker → PC 的端到端消息链路。

### 10.4 SANDBOX-01 水路控制描述

> **执行器控制实验：** 基于 ESP32-WROOM-32E 与 Arduino-ESP32，使用 GPIO25 LEDC PWM（1 kHz、8 bit）控制 MOSFET 驱动 12 V 水泵，完成多档占空比供水测试、流量记录及独立急停功能验证，为沙盘降雨实验参数选择提供阶段性测量依据。

### 10.5 简历表述时的禁止事项

不得写成：

- “精通 ESP32 Wi-Fi / BLE 底层协议栈”；
- “完成 MQTT over TLS、证书验证和 ACL 实际部署”；
- “完成昇腾开发板端到端 MQTT 接入”；
- “完成 ADS1115 三路 ADC 转换与 SEN0193 标定”（除非另有新的直接证据）；
- “完成双 IMU 严格同步、姿态解算或传感器融合”；
- “完成 SD 卡掉电保护与长期可靠性验证”；
- “完成正式产品级 Wi-Fi 自动重连状态机”；
- “完成 rain_level 0/1/2/3 的最终标定映射”。

---

## 11. 归档代码与证据的可信度说明

本次 `engineering-labs.zip` 中并非所有 `.ino` 都是当时直接烧录的原始文件：

- 部分代码是根据当时测试流程和串口输出整理的复现版本；
- 部分 Lab 只保存了证据截图或日志，没有完整原始代码；
- README 对每个 Lab 标注了代码来源与证据限制，应以各 Lab 的说明为准；
- `sd_continuous_log.ino`、`sd_spi_basic.ino`、`dual_imu_sd_log.ino` 等复现代码不能自动视为当时原始烧录版本；
- ADS1115 复现代码明确未单独实测，不能将预期输出当作实测证据。

后续如要更新本档案，应优先补充真实原始代码、串口日志、CSV 和硬件照片，并保留原始版本，不覆盖旧实验记录。

---

## 12. 本次与旧版 Arduino 档案相比的新增和修正

### 12.1 新增的实际实验内容

本次从 `engineering-labs.zip` 中补充了旧档案没有完整记录的内容：

1. **Wi-Fi 扫描正反向测试**：目标 SSID 存在时识别成功；目标不存在时输出未找到。
2. **Wi-Fi STA 连接与超时**：成功连接后读取 IP / RSSI；错误密码场景能够在约 15 秒后超时退出。
3. **Wi-Fi 断线重连测试**：断线检测、周期重试、网络恢复后重新连接；同时保留 `WiFi.begin()` 重复调用导致 connecting error 的问题。
4. **外部 TCP 可达性正反向测试**：热点有互联网时 TCP 成功；热点无上游互联网时仍能连 Wi-Fi、获得 IP，但外部 TCP 失败。
5. **MQTT Publish 测试**：ESP32-S3 连接 `test.mosquitto.org:1883` 并向指定 Topic 发布消息。
6. **MQTT 端到端订阅验证**：PC Python Paho Subscriber 实际收到 ESP32 发布的相同 Payload。
7. **MicroSD 连续日志测试**：每约 200 ms 写入一行确定性测试数据，完成 600 行写入和 600 行读回内容核验。
8. **双 IMU + MicroSD 联合测试的更完整数据核验**：600 行真实 IMU 数据、14 列 CSV、序号连续、无缺失值、时间间隔核对。
9. **整板 I2C 三地址扫描**：在同一总线状态下发现 0x48、0x68、0x69 三个地址。

### 12.2 对旧版内容的关键修正

- 旧版曾将 ADS1115 描述为已读取三路 SEN0193 原始 ADC 数据；本次 ZIP 的 Lab 明确只确认 `0x48` 地址 ACK，ADC 转换 / 精度 NOT TESTED。因此完整档案将该项修正为“ADS1115 I2C 地址应答已验证，ADC 转换未验证”。
- 旧版提到 MicroSD 连续记录 600 行，但没有明确区分测试值类型；本版区分为：`sd_continuous_log` 写入的是确定性生成的测试值，`dual_imu_sd_log` 写入的才是两颗 IMU 的真实读数。
- 旧版 Wi-Fi 部分只概括了扫描、连接和重连；本版补充了目标 SSID 正反向扫描、连接超时、断线重连中的真实错误，以及 Wi-Fi Connected 与外部 TCP Reachable 的区别。
- 旧版没有完整记录 MQTT；本版新增 ESP32 发布、PC 独立订阅的端到端接收证据，同时明确没有完成 TLS、QoS 1 / 2 和昇腾端接入。
- 旧版的水泵控制实验继续保留，但明确流量数据是阶段性测量，不代表最终雨量等级映射已完成。

---

## 13. 总结

Arduino 阶段的核心价值不是单纯“学会 Arduino IDE”，而是使用 Arduino Framework 在 ESP32 平台完成了真实的设备 Bring-up、传感器与存储模块验证、Wi-Fi / TCP / MQTT 基础通信实验，以及水泵 PWM 控制。

其中证据最完整、最值得在简历和面试中展开的经历包括：

- 双 ICM-42688-P I2C 识别与六轴数据读取；
- 双 IMU + MicroSD 600 行真实数据联合记录；
- Wi-Fi 扫描、连接超时、断线检测与恢复重连；
- Wi-Fi 局域网连接与外部 TCP 可达性正反向测试；
- ESP32 MQTT Publish → 公共 Broker → PC Python Subscriber 实际收包；
- SANDBOX-01 水泵 PWM 控制、流量阶段性测量与急停验证。

对于 ADS1115，应保守记录为整板 I2C 地址应答通过；对于 SD 连续日志，应区分模拟测试值与真实 IMU 数据；对于 MQTT，应明确已完成 PC 端独立接收，但尚未完成 TLS、QoS 高等级可靠性和真实昇腾业务端接入。

**总体而言，这些经历体现的是：从单模块硬件验证，逐步扩展到多设备 I2C / SPI 集成、存储验证、网络可达性和 MQTT 消息传输的 Arduino 阶段工程实践。**
