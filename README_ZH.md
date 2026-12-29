# OCPP 智能充电桩改造与充电优化系统

对既有电动汽车交流充电桩进行软硬件改造，引入基于 OCPP 的充电管理系统（CSMS），实现远程交互、充电计划优化、分时电流控制、运行监测及软硬件联合调试。

**Python · OCPP 2.0.1 · WebSocket · asyncio · Flask · SciPy · Raspberry Pi · Modbus RTU · PyQt5**

项目背景：德国达姆施塔特工业大学（TU Darmstadt），机电系统研究所（IMS）Advanced Design Project（ADP）。

[原始项目仓库](https://github.com/Jf-JIN/ADP_Ladesaeule_OCPP) · [项目报告（PDF）](https://github.com/Jf-JIN/ADP_Ladesaeule_OCPP/blob/main/paper/main.pdf)

<p align="center">
  <img src="image/Testing.jpg" width="48%" alt="实验室车辆充电测试">
  <img src="image/ChargeStationHardware.jpg" width="48%" alt="改造后的充电桩内部硬件">
</p>
<p align="center"><em>实验室车辆充电测试与充电桩硬件改造实物</em></p>

## 目录

- [项目目标与功能](#项目目标与功能)
- [系统架构](#系统架构)
- [充电管理与 Web 界面](#充电管理与-web-界面)
- [OCPP 通信与异步隔离](#ocpp-通信与异步隔离)
- [充电计划优化](#充电计划优化)
- [充电执行与动态计划修正](#充电执行与动态计划修正)
- [硬件控制与数据采集](#硬件控制与数据采集)
- [软件仿真与实验验证](#软件仿真与实验验证)
- [工程难点与局限性](#工程难点与局限性)
- [技术栈与代码结构](#技术栈与代码结构)
- [运行与复现](#运行与复现)
- [项目资料与团队](#项目资料与团队)

## 项目目标与功能

原有充电桩主要通过实体按钮控制固定速率充电。项目的目标是保留本地控制能力，并建立从用户充电需求、优化计算、协议传输到硬件执行与反馈的完整链路。

| 功能 | 实现方式 |
| :--- | :--- |
| 本地充电控制 | 实体 Start/Stop 按钮、固定速率充电及状态指示 |
| 智能充电 | 根据目标电量、离开时间、电价、家庭负载及供电能力计算充电计划 |
| 手动计划 | 支持上传 CSV 充电计划并由本地调度器执行 |
| 远程通信 | 通过 OCPP over WebSocket 交换充电需求、计划及响应 |
| 运行监测 | Web 界面查看充电状态、计划、实测电量、功率及日志 |
| 计划修正 | 依据实际充电电量与剩余时间重新申请计划 |
| 无硬件开发 | 通过模拟 EVSE、计量设备和 GPIO 测试软件逻辑 |

## 系统架构

系统由两个独立的 Python 应用构成：部署在充电桩侧的控制程序（Charging Station）和负责计划计算的中央管理程序（Charging Station Management System，CSMS）。

<p align="center"><img src="image/system_architecture.png" width="95%" alt="充电桩系统逻辑架构"></p>

| 层级 | 组件与职责 |
| :--- | :--- |
| 交互层 | 充电桩用户/管理界面，CSMS 优化参数配置及结果展示 |
| 业务协调层 | `Client` 组织用户操作、通信和设备控制；`Server` 组织协议交互与优化计算 |
| 通信层 | 封装 OCPP 客户端/服务端、通用 WebSocket 端口及本地信号 |
| 优化层 | `DataGene` 生成离散时间段与约束；`Optimizer` 计算充电计划 |
| 执行层 | `GPIOManager`、`ChargeUnit` 管理充电单元、计划调度及反馈 |
| 硬件层 | EVSE、Shelly 三相计量设备、按钮、指示灯及连接器锁止机构 |

充电桩不直接承担中央优化运算，优化器也不直接访问 EVSE。双方通过协议交换充电需求与计划，从而将优化策略与设备控制隔离。

## 充电管理与 Web 界面

两端均提供 Web 界面，由 Flask 与 Flask-SocketIO 支持交互及运行数据推送。

### 充电桩界面

- 配置充电目标、离开时间和优化策略；
- 查看充电计划、累计电量与状态；
- 上传手动充电计划、启动或停止充电；
- 查看设备运行信息与日志，进行管理及数据调试。

<p align="center"><img src="image/light_GUI.png" width="90%" alt="充电桩 Web 用户界面"></p>
<p align="center"><em>原项目充电桩 Web 界面</em></p>

### CSMS 优化器界面

用于显示优化器运行信息、家庭用电负载、计划结果及参数，便于对比优化前后的用电需求。

<p align="center"><img src="image/web_opt.png" width="90%" alt="CSMS 优化器 Web 界面"></p>
<p align="center"><em>原项目 CSMS Web 界面</em></p>

## OCPP 通信与异步隔离

### 智能充电协议交互

智能充电业务使用 OCPP 2.0.1 的 `NotifyEVChargingNeeds` 与 `SetChargingProfile` 消息。充电桩提交目标电量、离开时间及电气参数，CSMS 计算计划并下发，充电桩将协议数据转换为内部的计划任务。

<p align="center"><img src="image/ocpp_charging_sequence.png" width="95%" alt="智能充电 OCPP 交互时序"></p>


项目也包含 OCPP 1.6 与 2.0.1 的消息类型封装及适配器。消息生成器根据协议数据模型构建请求与响应，减少业务代码中直接组织嵌套协议数据的工作。部分优化模式、结果可视化消息为项目自身扩展，而非标准 OCPP 消息。

协议响应成功与设备实际开始充电是两个不同的状态：计划接收、计划有效性判断与充电执行分别由相应模块处理。

### 同步业务逻辑与异步网络层

OCPP 库基于 asyncio，而 Web 服务、设备轮询及部分业务逻辑使用线程或同步函数。项目对通信接口进行封装，使业务层可以提交发送任务，而不必直接管理 WebSocket 协程。

<p align="center"><img src="image/async_boundary.png" width="90%" alt="同步业务与异步网络通信边界"></p>


- `ManagerCoroutines` 负责组织异步通信任务；
- 端口内部维护待发送消息与异步事件，按队列处理请求；
- `XSignal` 提供同步及异步的信号与回调机制，用于传递请求、响应与状态；
- 对消息 ID、发送时间、响应结果及超时进行记录，支持业务层进行相应处理和部分重试。

这里的隔离主要是接口层面的职责分离，并不意味着所有跨线程操作均已具备线程安全保证。通用 WebSocket 端口亦保留了扩展其他本地通信的可能性。

## 充电计划优化

### 时间离散化与优化模型

充电需求与家庭用电需求并非恒定，因此将从当前时刻到用户离开时间的区间划分为若干充电时间段（默认配置为 15 分钟），为每段计算电价、背景负载及可用充电功率。

<p align="center"><img src="image/optimizer_flow.png" width="86%" alt="充电计划优化计算流程"></p>


将每个时段的充电功率 $P_i$ 作为决策变量。以固定时间步长 $\Delta t$（小时）表示当前模型，则：

$$
E = \sum_i P_i \Delta t,\qquad C = \sum_i P_i c_i \Delta t
$$

其中 $E$ 为累计充电电量（kWh），$C$ 为估算充电成本，$c_i$ 为分时电价。目标是在满足目标电量和各时段功率边界的条件下，权衡达到目标电量的时间与充电成本。

$$
\min_{P} \quad w_t T(P) + w_c \widetilde C(P)
$$

这里 $T(P)$ 表示首次达到目标电量对应的离散时段，$\widetilde C(P)$ 表示经电价归一化的成本项。实际代码使用 NumPy 与 SciPy 的数值优化方法求解，并将功率序列转换成充电计划。家庭负载及电价在实验配置中可由数据生成器提供，不等同于接入实时商业电价服务。

### 三种优化策略

| 策略 | 时间权重 | 成本权重 | 优化目标 |
| :--- | ---: | ---: | :--- |
| Dynamic adjustment（模式 0） | 0.5 | 0.5 | 兼顾时间与成本 |
| Shortest charging time（模式 1） | 1 | 0 | 尽快达到目标电量 |
| Minimum charging cost（模式 2） | 0 | 1 | 优先降低充电成本 |

模式 0 为报告中的动态调整策略；当前代码实际使用固定等权重，自动调整权重的调用未启用。它与运行过程中基于实测电量重新优化的功能是不同的机制。

<p align="center"><img src="image/modcomparison.png" width="85%" alt="三种充电优化策略对比"></p>
<p align="center"><em>原项目报告中的三种优化策略对比</em></p>

<p align="center">
  <img src="image/mod_0.png" width="32%" alt="时间成本均衡策略">
  <img src="image/mod_1.png" width="32%" alt="最短充电时间策略">
  <img src="image/mod_2.png" width="32%" alt="最低充电成本策略">
</p>
<p align="center"><em>不同优化策略下的负载与充电功率曲线（左至右：均衡、时间优先、成本优先）</em></p>

上述为原项目中的优化示例，并非生产环境节省成本或削峰效果的量化验证。当前模型对最低充电功率、首尾不完整时间段及供电余量的处理仍有简化；不保证所有情况下严格满足电网容量约束或达到全局最优。

## 充电执行与动态计划修正

### 充电模式与执行

控制程序将外部充电计划与底层设备控制统一到 `ChargeUnit` 中。除了无需优化器的固定速率充电，还支持手动 CSV 计划与 CSMS 生成的计划。

<p align="center"><img src="image/charging_execution.png" width="82%" alt="充电执行和反馈流程"></p>


充电单元维护待执行计划、当前充电动作及已完成计划，按绝对计划开始时间与相对时间偏移安排分段动作，并根据连接状态、计量结果、停止请求等更新执行状态。

<p align="center"><img src="image/manual_charge_plan.png" width="85%" alt="手动充电计划执行曲线"></p>
<p align="center"><em>原项目手动上传充电计划的执行示例</em></p>

### 时间对齐与反馈修正

通信延迟和设备启动延迟可能使计划下发时部分时间段已经过去。系统将过期时间段裁剪，并调整剩余计划，使其能够与当前执行进度衔接。

<p align="center"><img src="image/schedule_alignment.png" width="90%" alt="充电计划时间对齐与裁剪"></p>


智能充电过程中，系统读取已充电量，计算剩余目标，并在满足修正条件时向 CSMS 重新发送需求。CSMS 生成更新后的剩余计划，以应对实际充电与原计划之间的偏差。手动计划及直接充电不采用该自动重新优化机制。

<p align="center"><img src="image/optimizer_charge_plan.png" width="88%" alt="优化器下发计划与实际充电数据"></p>
<p align="center"><em>原项目优化充电计划执行与数据可视化示例</em></p>

## 硬件控制与数据采集

充电桩以 Raspberry Pi 为控制核心，通过不同硬件接口分离电流设定、计量及用户操作。

<p align="center"><img src="image/hardware_abstraction.png" width="90%" alt="硬件抽象与接口关系"></p>

| 组件 | 接口 | 职责 |
| :--- | :--- | :--- |
| Raspberry Pi | Linux / Python | 运行充电桩控制、通信及 Web 服务 |
| EVSE 控制器 | RS-485 / Modbus RTU | 充电控制、状态读取及电流设定 |
| Shelly Pro 3EM | HTTP | 采集电压、电流、功率及累计电量 |
| 按钮及 LED | GPIO | 本地操作与设备状态指示 |
| 连接器锁止机构 | GPIO 控制 | 配合充电过程管理连接器锁止状态 |

### 共享总线的访问管理

EVSE 读写和状态轮询可能由不同线程触发。为减少同一 Modbus 串口的资源竞争，项目使用 `ModbusIO` 封装访问，通过单例、线程锁与上下文管理器将访问串行化，并将设备轮询、状态处理与业务操作分开。

Shelly 采集数据通过数据管理及 CSV 记录模块提供给 Web 界面和充电计划修正逻辑。软件计量与反馈不等同于独立的实时电气保护系统。

## 软件仿真与实验验证

### 硬件模拟器

为降低日常开发对实验室硬件的依赖，项目实现了 EVSE、GPIO 与 Shelly 的替代接口。模拟数据经 JSON 状态文件、模拟 Modbus 接口和 Shelly HTTP 服务供充电桩程序使用；PyQt5 界面用于查看与调节模拟状态。

<p align="center"><img src="image/simulation_architecture.png" width="90%" alt="软件模拟器与实际设备对应关系"></p>

<p align="center"><img src="image/Simulator.png" width="92%" alt="PyQt5 硬件模拟器运行界面"></p>
<p align="center"><em>原项目 EVSE / Shelly 模拟器</em></p>

### 实验室测试

项目报告记录了从软件模拟到实验室实际车辆充电的验证过程，包括固定速率与计划充电控制、通信交互、数据可视化和硬件改造。

实际调试中还识别并处理了启动状态不易观察、共享串口资源竞争、设备状态与文档描述不一致等问题。

## 工程难点与局限性

| 工程难点 | 已实现的处理 | 进一步改进 |
| :--- | :--- | :--- |
| 同步与异步模块协同 | 通信端口、消息队列、信号回调 | 明确线程安全边界、隔离耗时优化计算 |
| 共享硬件资源访问 | 单例、锁、上下文管理器 | 完善多设备连接管理及异常恢复 |
| 计划与实测偏差 | 时间对齐、分段执行、剩余目标重新优化 | 改善非完整时段建模及反馈策略 |
| 电价与负载约束 | 离散化、功率边界、三种权重策略 | 严格处理低可用功率、停充区间及动态权重 |
| 硬件验证成本 | 模拟接口、GUI 模拟器、实验室验证 | 自动化故障注入及更完整的集成测试 |
| 系统规模及可靠性 | 原型通信与充电单元管理 | 多充电桩调度、动态设备注册、持久化及生产级安全 |

此外，当前实现尚未完成独立实时电流保护、完整 OCPP 一致性认证、生产级身份与通信安全、长时间运行及大规模部署验证。它是用于实验研究的工程原型，不是可直接投入商用的充电设施。

## 技术栈与代码结构

| 分类 | 技术 |
| :--- | :--- |
| 核心开发 | Python 3.11、threading、asyncio |
| 网络通信 | Python OCPP、websockets、HTTP |
| Web 服务 | Flask、Flask-SocketIO |
| 数值计算 | NumPy、SciPy |
| 硬件通信 | pymodbus、GPIO、requests |
| 模拟与可视化 | PyQt5、Matplotlib、CSV |
| 工程资料 | PlantUML、LaTeX |

```text
ADP_Ladesaeule_OCPP/
├── python_script/
│   ├── main_Client.py                 # Charging Station 入口
│   ├── main_Server.py                 # CSMS 入口
│   ├── server/                        # 两端业务协调
│   ├── const/                         # 系统和设备参数
│   ├── sys_basis/
│   │   ├── Ports/                     # WebSocket、OCPP 和 Web 端口
│   │   ├── Charge_Point/              # OCPP 协议适配
│   │   ├── Generator_Ocpp_Std/         # 协议消息生成
│   │   ├── Optimize/                   # 充电策略和计划优化
│   │   ├── GPIO/                       # 设备抽象、执行、轮询和数据采集
│   │   ├── CSV_Loader.py
│   │   ├── Manager_Coroutine.py
│   │   └── XSignal.py
│   ├── tools/                         # 数据生成、日志及辅助工具
│   ├── test/                          # 模拟器和接口测试
│   └── requirements.txt
├── dev/                               # 设计资料及测试文档
├── paper/                             # 项目报告及 LaTeX 源文件
├── ppt/                               # 项目汇报材料
├── image/                             # README 图片
└── plantuml/                          # README 补充图源文件
```


## 项目资料与团队

- [项目报告](https://github.com/Jf-JIN/ADP_Ladesaeule_OCPP/blob/main/paper/main.pdf)：*ADP – Charging Station Upgrade to OCPP Communication for Smart Charging*
- [LaTeX 报告源码](https://github.com/Jf-JIN/ADP_Ladesaeule_OCPP/blob/main/paper/main.tex)
- [开发资料](https://github.com/Jf-JIN/ADP_Ladesaeule_OCPP/tree/main/dev)
- [OCPP 官方资料](https://openchargealliance.org/)

项目团队：Junfan Jin、Can Zeng、Yunan Jiang、Huang Chen

指导: [**Dr.-Ing. Thomas Franzelin**](https://www.ims.tu-darmstadt.de/institut/team_ims/thomas_franzelin__m__sc__/index.de.jsp)

评审: [**Prof. Dr.-Ing. Stephan Rinderknecht**](https://www.ims.tu-darmstadt.de/institut/team_ims/stephan_rinderknecht/index.de.jsp)

TU Darmstadt · Institute for Mechatronic Systems (IMS)
