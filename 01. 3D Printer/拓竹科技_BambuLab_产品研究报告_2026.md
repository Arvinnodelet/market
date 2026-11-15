# 拓竹科技（Bambu Lab）产品研究报告

> **版本**：V1.2.0
> **更新日期**：2026-09-23
> **报告日期**：2026-09-04
> **调研方式**：本报告为独立重新调研，全部事实来自本报告文末 Sources 所列官方资料、行业媒体、专业评测与券商研报摘要，未继承任何既有报告内容
> **证据标记约定**：Fact（官方明确）/ Verified（多来源交叉验证）/ Reported（可靠第三方报道但未充分独立验证）/ Inference（工程推断）/ Estimate（估算）/ Assessment（分析判断）/ Unknown（未公开）
>
> **Change List**：
> | Version | Date | Change Description |
> |---------|------|-------------------|
> | V1.2.0 | 2026-09-23 | 新增 §3.6 测距激光深度拆解（官方 Wiki 机制与限制、曲面多点采样工作流、与 xTool 四代测距方案对照、五点工程评估）；切割能力口径补充（20mm 亚克力单次切割、18mm 木需长焦透镜）；Sources 增补官方 Wiki、TechRadar、3DPrint、china-gadgets |
> | V1.1.0 | 2026-09-23 | 新增 §3.6 R 系列——R1 激光切割/雕刻机章节（规格、自动光路校准/TriSense 等工程创新、安全设计、配件生态、竞争定位）；同步更新 §2 里程碑、§3 产品版图（5 线 10 机型）、§4.1 技术迁移判断、§5 软件栈（Bambu Suite）、§8.4 激光赛道竞争、§9 战略评估、§10 置信度与 Sources |
> | V1.0 | 2026-09-04 | 初始版本（独立重研版），覆盖公司概况、发展历程、产品版图、技术体系、生态系统、供应链、财务、竞争格局与战略评估 |

---

## 一、公司概况

| 项目 | 详情 | 证据 |
|---|---|---|
| **公司全称** | 深圳拓竹科技有限公司（Bambu Lab） | Fact |
| **成立时间** | 2020-11-09 | Fact |
| **总部** | 深圳市南山区（研发中心同址，另设美国奥斯汀研发点） | Fact |
| **创始人/CEO** | 陶冶——德国流体动力学博士，前大疆消费级无人机事业部负责人、Mavic Pro 产品经理 | Fact |
| **联合创始人** | 高修峰（CTO，前大疆系统工程部负责人）、刘怀宇（COO，前大疆 FPV 产品经理）、陈子涵（前大疆云台部门）、吴伟（前大疆高级工程师，Mavic Air 2 软件设计） | Fact |
| **核心团队** | 5 人创始团队全部出自大疆创新 | Fact |
| **2025 年营收** | 约 100 亿元人民币（官方口径约 93.7–94.7 亿元；多来源称突破百亿），全球首家营收破百亿的消费级 3D 打印企业 | Reported / Verified |
| **2025 年净利润** | 约 25 亿元，净利率 26–30% | Reported |
| **2025 年出货量** | 约 185–186 万台（占全球消费级打印机出货量约 29%） | Reported |
| **全球市占率** | 2025 年消费级/入门级（<$2,500）出货份额约 29–37%（口径不同）；中国国内超 50% | Reported |
| **估值** | 400 亿元人民币（2026 胡润全球独角兽榜）至约 100 亿美元（2025-11 腾讯参投轮）之间，各来源口径差异大 | Reported |
| **IPO 计划** | 2026–2027 年科创板上市（Pre-IPO 阶段） | Reported |
| **官网** | [bambulab.cn](https://bambulab.cn) ｜ [bambulab.com](https://bambulab.com) | Fact |

**创始人评估**：陶冶拥有物理学博士背景与 8 年大疆产品经验，是典型的"技术产品经理"型创始人——懂系统工程，也懂消费级产品的定义与交付。五名创始人均来自大疆，将无人机领域的运动控制、机电一体化、供应链管理方法论整体平移至 3D 打印行业。团队创业前 22 个月保持"隐身"研发（不开发布会、不接采访），迭代 7 版原型、制造 700 余台测试机，这一研发纪律本身就是大疆式产品文化的延续。

---

## 二、发展历程与里程碑

| 时间 | 事件 | 意义 | 证据 |
|---|---|---|---|
| 2020-07 | 5 人团队从大疆离职，在深圳宝安以不到 100 万元启动资金开始研发 | 创始起点 | Fact |
| 2020-11-09 | 深圳拓竹科技有限公司注册成立 | 公司实体确立 | Fact |
| 2020–2022 | 22 个月隐身研发，原型 V1→V7，700+ 台测试机、约 3 吨测试耗材 | 大疆式研发纪律 | Reported |
| 2022-04-28 | 发布首款产品 X1 系列（高速 CoreXY + 多色 + LiDAR） | 品类定义时刻 | Fact |
| 2022-05-31 | X1 上线 Kickstarter，6 月 30 日结束：5,575 名支持者、约 4,728 万元（约 700 万美元），创 3D 打印机众筹纪录 | 市场验证 | Fact |
| 2022-07 | X1 开始发货 | 商业化起点 | Fact |
| 2023 | 推出 P1P/P1S（封闭式中端）与 A1 mini（入门，1199 元）；发布 AMS 供料系统与 MakerWorld 模型社区 | 产品线下探 + 生态起步 | Fact |
| 2023-11 | B 轮融资（铭石投资、淡马锡、True Light、五源资本），投后估值约 20 亿美元 | 资本加持 | Reported |
| 2024-04 | C 轮融资约 1.5 亿元，IDG 资本领投（另有来源称大疆亦有战略投资，未获独立确认） | 资本加持 | Reported |
| 2024 | 全球消费级市占率约 35.5%（有来源口径），超越创想三维成为全球第一；出货超 120 万台；营收约 55–60 亿元 | 登顶行业 | Reported |
| 2025-03 | 发布 H2D——首款四合一"智造中心"（3D 打印+激光+刀切+绘图），双喷嘴 | 向上突破专业市场 | Fact |
| 2025 | 发布 P2S（P 系列升级，PMSM 伺服挤出）；上线 Bambu Farm Manager | 中端迭代 + 农场布局 | Fact |
| 2025-11 | 发布 H2C——Vortek 感应加热热端切换系统，多色近零废料 | 技术范式创新 | Reported |
| 2025-11 | 新一轮融资腾讯参投，估值或达 100 亿美元 | 资本加持 | Reported |
| 2025 | 年营收突破 100 亿元；耗材收入占比升至约 30% | 收入结构转变 | Reported |
| 2026-03-31 | X1 全系（X1/X1C/X1E）停产 EOL；固件功能更新至 2027-05、安全补丁至 2029-05、备件服务至 2031-03 | 首代旗舰退役 | Fact |
| 2026-04-14 | 发布 X2D——双喷嘴新旗舰，$649 起，接替 X1 Carbon | 产品线换代 | Fact |
| 2026-05-29 | 竞争对手创想三维（Creality）在港交所上市——消费级 3D 打印行业首家 | 行业资本化 | Fact |
| 2026-06-01 | 发布 A2L——大尺寸入门机（330×320×325mm），支持刀切/画笔模组 | 入门线扩尺寸 | Fact |
| 2026-06-30 | 子公司竹鹤科技以 1.412 亿元竞得深圳光明区 8.37 万㎡ 工业用地，建年产能 300 万台的"3D 打印智造总部基地" | 产能扩张 | Fact |
| 2026-08-13 | 官方首次预告 R1（预告图 + 社交平台预热），暗示"Big Job. Light Work." | 品类扩张信号 | Fact |
| 2026-09-14 | 官方在 X 平台确认 R1 采用 CO₂ 激光（非二极管激光） | 技术路线确认 | Fact |
| 2026-09-22 | 发布 R1——首款独立式 55W CO₂ 激光切割/雕刻机（$2,499 / €2,499，10 月起发货），同步开启预订并推出 Bambu Suite 软件 | 从 3D 打印跨入桌面激光制造 | Fact |
| 2026 | 以 400 亿元估值首次入选胡润全球独角兽榜；H2S 上市并随周年庆首次降价 | 估值/产品线定型 | Reported |

**里程碑解读**：拓竹用 3 年时间（2022–2024）完成了从"众筹新秀"到"全球第一"的跨越，再用 2025–2026 两年完成产品矩阵的全面换代（X1→X2D、A1→A2L、P1S→P2S、H2D→H2C/H2S）。迭代节奏约 18 个月/代，明显慢于创想三维等对手的 6–12 个月/变体，但每一代都带来结构性变化而非换壳。2026-09 发布的 R1 是公司史上首个非 3D 打印产品——路径与 2025-03 H2D 集成 10W/40W 激光模组的探索一脉相承（"先做打印机的激光附件，再做独立激光机"），标志着拓竹从"3D 打印机公司"向"桌面智造平台公司"迈出第一步。

---

## 三、业务与产品版图

截至 2026 年 9 月，拓竹在售产品为 **10 款机型、5 条产品线 + 1 个供料/软件生态**：

```
产品线      在售机型                          定位
─────────────────────────────────────────────────────────────
A 系列     A1 mini / A1 / A2L               入门级·开放式 Bedslinger
P 系列     P1S / P2S                        主流级·封闭式 CoreXY
X 系列     X2D                              专业旗舰·封闭式 CoreXY + 双喷嘴
H 系列     H2S / H2D / H2C                  大尺寸"智造中心"·CoreXY + 多喷嘴/多工具
R 系列     R1                               桌面激光·55W CO₂ 切割/雕刻 🆕
```

| 系列 | 定位 | 参考价格（USD） | 结构 | 核心用户 | 成熟度 |
|---|---|---|---|---|---|
| A 系列 | 入门 | $199–$569 | 开放式龙门（Bedslinger） | 家庭、初学者、教育 | 成熟 |
| P 系列 | 主流 | $399–$799 | 封闭式 CoreXY | 进阶玩家、学校、工作室 | 成熟 |
| X 系列 | 专业旗舰 | $649–$899 | 封闭式 CoreXY + 双喷嘴 | 专业用户、小批量生产 | 新（2026-04） |
| H 系列 | 大尺寸智造 | $1,249–$2,399 | 封闭式 CoreXY 大尺寸 | 创客、企业、打印农场 | 成长期 |
| R 系列 | 桌面激光 | $2,499 | 封闭式 55W CO₂ 激光（Class 1） | 创客、小微定制商家、木工/皮具手作 | 新（2026-09） |

> 价格为 2026 年 9 月美国市场参考价，促销与区域关税差异较大（如 A2L 欧洲 379 欧元、中国上市补贴价约 2,081 元起）。

### 3.1 A 系列 — 入门级（开放式 Bedslinger）

| 机型 | 打印尺寸 (mm) | 最高速度 | 喷嘴温度 | 热床 | 多色 | 参考价 | 状态 |
|---|---|---|---|---|---|---|---|
| A1 mini | 180×180×180 | 500 mm/s | 300°C | 80°C | 4 色（AMS Lite） | $199 起 | 在售 |
| A1 | 256×256×256 | 500 mm/s | 300°C | 80–100°C（口径不一） | 4 色 | $299 起 | 在售 |
| A2L | 330×320×325 | 500 mm/s，10 m/s² | 300°C | 80°C | 19 色（多台 AMS Lite） | $469 单机 / $569 Combo | 新品（2026-06） |

**A2L 要点**（2026-06-01 发布）：
- 打印体积比 A1 大 105%；延续开放式结构，**不适合 ABS/ASA 等需保温的工程材料**（官方定位为"创意游乐场"）
- 首个搭载**自适应振动补偿 + 双颗粒阻尼器**的桌面机；静音模式 49 dB
- **PMSM 伺服挤出机**（20,000 次/秒采样），流量 28 mm³/s（PLA）；快拆热端与 A1 系列互通
- 选配**刀切/画笔模组**（约 $69）：30×30 cm 切割区，可切贴纸、皮革、布料、纸、乙烯膜（≤0.5mm），模组化切换画笔
- 通过 UL GREENGUARD / UL 2904 室内空气质量认证
- 评测批评：本质是"放大版 A1"而非第二代产品；摄像头沿用 A1 低帧率方案；多色仍产生冲洗废料；AMS Lite 在桌面上可能缓慢振动移位（Uncle Jessy 测试）

### 3.2 P 系列 — 主流级（封闭式 CoreXY）

| 机型 | 打印尺寸 (mm) | 最高速度 | 挤出机 | 多色 | 参考价 | 状态 |
|---|---|---|---|---|---|---|
| P1S | 256×256×256 | 500 mm/s | 传统步进 | 4 色（AMS） | 约 $399–$449 | 在售，定位下移 |
| P2S | 256×256×256 | 600 mm/s（经销商口径） | **PMSM 伺服（DynaSense）** | 16 色（AMS 2 Pro ×4）/ 20 色（+AMS HT ×4） | $549 单机 / $799 Combo | 在售（2025 年发布） |

**P2S 要点**：
- 搭载 DynaSense 伺服挤出（峰值挤出力 8.5 kg，较前代 +70%）+ 涡流传感器主动流量补偿 + AI 打印错误检测（经销商资料标称 2 TOPS NPU，官方规格页未独立列出——Reported）
- 腔温 50°C（经销商口径）；多色上限 20 色；USB 直插打印
- 市场评价为同价位性价比标杆，是学校采购与进阶玩家的主力推荐

### 3.3 X 系列 — 专业旗舰

**X2D（2026-04-14 发布，$649 单机 / $899 Combo）**——X1 Carbon 的直接继任者：

| 参数 | 详情 | 证据 |
|---|---|---|
| 打印尺寸 | 256×256×260 mm（仅主喷嘴）；双喷嘴同用时限 X 235.5 mm | Fact |
| 最高速度 | 1000 mm/s（宣传值）；主喷嘴 1000 mm/s、辅喷嘴约 200 mm/s | Reported |
| 最高温度 | 喷嘴 300°C / 热床 120°C / **主动腔温 65°C** | Fact |
| 挤出系统 | 非对称"1.5 挤出"：主喷嘴直驱（PMSM 伺服，20 kHz 采样）+ 辅喷嘴 Bowden 远供 | Fact |
| 最大流量 | 40 mm³/s | Reported |
| 传感器 | 双摄像头（Live View 1920×1080 + 工具头摄像头 1600×1200）、门磁、耗材耗尽/缠绕传感器、断电续打；宣传"31 个集成传感器"；**Z 归零/调平所用传感器类型未在本次调研来源中确认（Unknown）** | Reported / Unknown |
| 选配 | Vision Encoder 视觉编码器（50 μm 级运动精度，用于紧公差与双喷嘴对位） | Reported |
| 过滤 | 三级（G3 预滤 + HEPA H12 + 活性炭） | Fact |
| 噪声 | < 50 dB | Reported |
| 重量 | 16.25 kg | Fact |

**X2D 产品逻辑**（Assessment）：
- 双喷嘴的价值不在"双色"，而在**支撑材料与主体材料分离**——PLA+PETG 互作支撑、PVA 水溶支撑，冲洗废料大幅减少，同时保留 AMS 多色（双喷嘴模式下最多 5 色）
- 主辅喷嘴非对称设计是明确的成本工程决策：直驱伺服只给主喷嘴，辅喷嘴用低成本 Bowden 承担"次级角色"（支撑/第二色/减少换料），使双喷嘴功能下探到 $649
- 评测共识：打印质量优秀（无拉丝、无 VFA），65°C 主动腔温对 ABS/ASA/PA 意义重大；辅喷嘴打印品质与速度明显逊于主喷嘴；TPU 仅能走主喷嘴且 AMS 2 Pro 不送 TPU；Bambu Studio 的双喷嘴耗材分配有学习成本
- 定位上填补 P2S（$549）与 H 系列（$1,249+）之间的空白，向下挤压 Prusa CORE One（$1,199 单色）与 Creality K2 系

> X1 Carbon/X1E 已于 2026-03-31 EOL：固件功能更新至 2027-05、安全补丁至 2029-05、备件至 2031-03（Fact）。X1 时代的两大标志性技术——7 μm Micro LiDAR 与 2 TOPS NPU 腔体视觉检测——随产品退役，其职能由涡流传感器与新一代 AI 检测接替。

### 3.4 H 系列 — 大尺寸智造中心

| 机型 | 打印尺寸 (mm) | 喷嘴 | 多色 | 核心能力 | 参考价 | 状态 |
|---|---|---|---|---|---|---|
| H2S | 340×320×340 | 单喷嘴（快拆） | 24 色 | 大尺寸单色量产、1000 mm/s | $1,249 起（Combo $1,499；2026-07 促销 $1,349） | 新品 |
| H2D | 350×320×325（双喷嘴组合） | 双独立喷嘴（可抬升） | 25 色 | 可溶支撑、软硬复合（PLA+TPU）、零冲洗双材料 | 约 $1,749–$1,999（来源口径不一） | 在售 |
| H2C | 330×320×325（双喷嘴组合） | **Vortek：1 固定 + 6 感应加热可换热端** | 24 色 | 多色多材料近零废料 | $2,399 Combo（促销 $2,149） | 新品（2025-11） |
| H2D Pro | 同 H2D | 双喷嘴（碳化钨） | 25 色 | 企业版：以太网、热稳定性改进 | 未在本次调研确认现价 | 在售 |

**H 系列通用平台**（全系共享）：350°C 喷嘴 / 120°C 热床 / 65°C 主动腔温 / CoreXY / 铝合金+钢框架 / 5 英寸触摸屏 / Bambu-Bus / 2 TOPS NPU / 三级过滤（G3+H12+活性炭）/ 10W 或 40W 激光模组与刀切、画笔模组选配 / 软件功能更新承诺至约 2030 年、安全补丁至约 2032 年（Reported，口径为官方公告摘要）。

**H2C 的 Vortek 系统（详见 §4.3）**是 H 系列最大的技术差异化。Tom's Hardware 的同模型对比测试（Reported）：

| 指标 | H2C（Vortek） | H2D（双喷嘴） | H2S（单喷嘴+AMS） |
|---|---|---|---|
| 废料 | **13 g** | 31 g | 52 g |
| 打印时间 | **2h26m** | 3h59m | 4h29m |

### 3.5 全系对比矩阵

| | A1 mini | A1 | A2L | P1S | P2S | X2D | H2S | H2D | H2C |
|---|---|---|---|---|---|---|---|---|---|
| 价格起（USD） | 199 | 299 | 469 | ~399 | 549 | 649 | 1,249 | ~1,749 | 2,399 |
| 结构 | 开放龙门 | 开放龙门 | 开放龙门 | 封闭 CoreXY | 封闭 CoreXY | 封闭 CoreXY | 封闭 CoreXY | 封闭 CoreXY | 封闭 CoreXY |
| 打印尺寸 (mm) | 180³ | 256³ | 330×320×325 | 256³ | 256³ | 256×256×260 | 340×320×340 | 350×320×325 | 330×320×325 |
| 喷嘴数 | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 2 | 7（Vortek） |
| 喷嘴最高温度 | 300°C | 300°C | 300°C | 300°C | 300°C | 300°C | 350°C | 350°C | 350°C |
| 热床最高温度 | 80°C | 80–100°C | 80°C | 100°C | 100°C | 120°C | 120°C | 120°C | 120°C |
| 主动腔温 | 无 | 无 | 无 | 无 | 50°C（经销商口径） | 65°C | 65°C | 65°C | 65°C |
| 多色上限 | 4 | 4 | 19 | 4 | 20 | 5（双喷嘴模式） | 24 | 25 | 24 |
| 伺服挤出 | 无 | 无 | PMSM 20kHz | 无 | PMSM 20kHz | PMSM 20kHz（主喷嘴） | PMSM | PMSM | PMSM |
| AI 检测 | 基础 | 基础 | 基础 | 无/可选摄像头 | 有 | 有（双摄像头） | 有 | 有 | 有（四摄像头） |
| 激光/刀切/画笔 | 无 | 无 | 刀切+画笔 | 无 | 无 | 无 | 选配 | 选配 | 选配 |

> 说明：多色上限与价格因 AMS 配置、区域促销差异较大，上表为公开资料交叉整理（Reported）。H 系列宣传最高速度 1000 mm/s，为运动系统峰值，不代表持续打印速度。

### 3.6 R 系列 — 桌面激光切割/雕刻机（独立品类 🆕）

**R1（2026-09-22 发布，$2,499 / €2,499，10 月起发货）**——拓竹首款非 3D 打印产品，55W CO₂ 激光切割/雕刻机，产品线从 FDM 向"桌面智造"横向扩张。路径沿袭 2025-03 H2D 的 10W/40W 激光模组探索（"先做打印机附件，再做独立机器"）。

| 参数 | 详情 | 证据 |
|---|---|---|
| 激光器 | 55W CO₂（玻璃管，非二极管激光） | Fact |
| 工作幅面 | 600 × 300 mm；配 Conveyor 穿仓进料配件可加工最长 3,000 mm 的板材/卷材 | Fact |
| 最高速度 | 雕刻 1,000 mm/s，加速度 20,000 mm/s² | Fact |
| 加工精度 | < 0.2 mm；配 Vision Encoder 选件可达 0.1 mm（600 mm 全行程绝对精度） | Fact |
| 切割能力 | 20 mm 亚克力单次切割（官方 TikTok）；18 mm 黑胡桃木胶合板（官方口径，需长焦透镜） | Fact |
| 材料范围 | 切割/雕刻：木材、亚克力、皮革、纸、织物、EVA 泡棉、贝壳片；雕刻：玻璃、陶瓷、涂层金属（CO₂ 波长被透明亚克力与玻璃吸收——二极管激光做不到） | Fact |
| 安全等级 | IEC 60825-1 Class 1（封闭工况免护目镜/独立房间）；开盖即停、火焰传感器 ×5、急停断电；横流风道 + 穿仓口气帘 | Fact |
| 软件 | Bambu Suite（Windows/macOS）+ Bambu Handy App；共用 Bambu 账户与 MakerWorld（激光模型区扩容中） | Fact |
| 价格/发货 | $2,499（美，税前含运费）/ €2,499（欧，含税不含运费）；2026-09-22 开启预订，10 月发货 | Fact |

**三个差异化工程创新**（官方博客 + 中外媒体交叉确认）：

1. **自动光路校准（Auto Laser Alignment）**——传统 CO₂ 机更换镜片/搬运后需"贴热敏纸打焦痕、逐面调镜片"的人工校准（熟练工十几分钟、新手近一小时）；R1 在工具头装带十字靶的校准传感器板读取光束位置，用电机驱动镜片执行器自动修正光路，最快约 1 分钟完成。官方称该功能为拓竹独家（Fact/Reported）。社区印证痛点真实存在——一位老用户评论："把旧 CO₂ 机往左挪了四英尺，一个周六就耗在校准上了"（YouTube 评论，8 赞）。
2. **TriSense 三重定位系统**——双摄像头（BirdsEye 全景 + 工具头俯视）+ 双激光（Pinpoint 落点标记 + 测距激光自动对焦，支持曲面物体）+ XY 双编码器（实时位置回传）。用途：材料/图案定位、曲面测高、沿打印轮廓描边切割（如贴纸轮廓）。这是 FDM 线"摄像头 + 编码器 + 传感器"感知体系向激光平台的移植（Fact）。
3. **主动振动补偿 + 速度同步功率**——振动补偿沿用 3D 打印的输入整形思路（官方称首次用于 CO₂ 激光机），抵消拐角机械共振；激光功率随运动速度自动调节（慢速处深、快速处浅），保证 1,000 mm/s 高速下雕刻色调均匀（Fact）。

**传感器清单**（官方物料逐项梳理，Fact；官方未公布总数）：

| 传感器 | 位置 | 功能 | 证据 |
|---|---|---|---|
| 光路校准传感器（十字靶板） | 工具头（校准时安装） | 读取光束落点位置，联动电机镜片执行器自动修正光路 | Fact |
| BirdsEye 全景摄像头 | 机身顶部 | 工作区全局视野、材料/图案定位 | Fact |
| 工具头摄像头 | 工具头 | 近距离目标定位、加工监控 | Fact |
| Pinpoint 定位激光 | 工具头 | 在材料表面标记精确加工落点 | Fact |
| 测距激光（Distance Measurement Laser） | 工具头 | 表面高度测量→自动对焦（平面与曲面物体） | Fact |
| XY 轴编码器 ×2 | X/Y 运动轴 | 实时位置回传（运动闭环） | Fact |
| Vision Encoder（选配） | 运动系统 | 0.1 mm 级绝对运动精度（漂移校正） | Fact |
| 火焰传感器 ×5 | 腔内多点 | 火焰监测→停机/联动自动灭火系统 | Fact |
| 开盖联锁传感器 | 上盖 | 开盖即停激光 | Fact |
| 急停按钮 | 机身 | 一键断电 | Fact |

**传感器融合架构**（Assessment）：

```text
感知链           传感器                                  职能
──────────────────────────────────────────────────────────────
定位链     BirdsEye 全景 + 工具头摄像头 + XY 编码器    图案定位/轮廓描边切割
对焦链     测距激光 + Pinpoint 定位激光                高度测量/自动对焦（含曲面）
光路链     光路校准传感器 + 电机镜片执行器              最快 1 分钟自动光路校准
安全链     开盖联锁 + 火焰传感器×5 + 急停               Class 1 安全闭环
```

- 与 FDM 线的继承与分野：涡流传感器（挤出压力闭环）不适用于激光平台，但"摄像头 + 编码器 + 专用光学"的融合范式与 X2D/H 系列一脉相承；官方未公布 R1 传感器总数（约 11+ 个，Estimate），少于 H2C 的"四摄像头 + NPU"感知配置，但安全链传感器密度（火焰 ×5）为全系最高——激光的火灾风险使传感器预算明显向安全倾斜（Assessment）
- 自动光路校准是全机传感器价值密度最高的创新：把传统上依赖人工的"光路维护"变成传感器闭环，与 2022 年 X1 用 Micro LiDAR 消灭 3D 打印人工调平属同一产品哲学——"用传感器替代手工校准"（Assessment）

#### 深度拆解：测距激光（Distance Measurement Laser）与自动对焦

**官方定义**：安装在激光模组上的测距探头，测量"物体表面→激光模组"的距离，据此自动把焦点设定到物体上表面；平面与曲面均适用（官方博客/官方 Wiki，Fact）。

**工作流**（官方 Wiki「材料厚度测量」页 + TechRadar 实测，Fact/Reported）：
- 高度测量 → 自动对焦 → 厚度间接推算（厚度 = 模组基准高度 − 表面距离）
- 曲面雕刻流程（TechRadar 实测）：放置曲面物体（碗、木段等）→ 软件选择曲面模式并手动确认刀头余量 → 机器对物体表面**多点采样、生成高度图** → 图案按高度图投影雕刻。实测结果："表面高度变化处雕刻线条保持清晰、锐利"，定位精度优于 0.2 mm
- 官方 Wiki 将该测量区域称为 "lidar measurement area"，3DPrint 则描述测距激光"帮助系统 triangulate 所有物体的位置"（Reported）——**具体传感原理（激光三角测距 / ToF / 结构光）官方未披露（Unknown）**，工程推断为点式激光测距探头（三角法或小型 ToF），与 xTool P2S 的 DistiMaster 同类（Inference）

**限制与边界**（官方 Wiki，Fact；TechRadar，Reported）：

| 限制 | 详情 |
|---|---|
| 厚度上限 | 自动测厚仅支持 ≤30 mm 材料，更厚需手动输入厚度 |
| 测量盲区 | 测量区存在盲区（约 X < 56 mm、Y < 40 mm），材料摆放位置影响自动测量 |
| 透明/镜面材料 | 透明亚克力、玻璃及严重不平表面可能导致自动测量失败，官方建议手动测量 |
| 机械流程 | 曲面测量过程中上盖需**手动升降**（无自动掀盖机构），TechRadar 实测提及 |

> 💡 透明度悖论：CO₂ 波长（约 9,000–11,000 nm）使 R1 能切割/雕刻透明亚克力与玻璃，但测距激光对透明表面恰恰不可靠——"能加工"与"能自动对焦"是两回事，透明材料用户需手动对焦兜底。

**对照 xTool 的测距技术梯度**（详见 04. Laser Engraver/xTool 产品报告 §7.6，本报告仅列对照）：

| 方案 | 承载机型 | 原理 | 标称精度 |
|---|---|---|---|
| ToF LiDAR（宣传口径）+ 多相机融合 | P3（4 相机）/ P2S（DistiMaster） | VCSEL 红外脉冲 + SPAD 计时（d = c·Δt/2）；xTool 报告标注实际为三角法 | ±0.5–1 mm（P3）；0.0254 mm（P2S 标称） |
| 被动立体视觉 + Curve-measure | F2 Ultra / UV | 双 48MP 相机视差三角测量（Z = f·B/d）+ 网格逐点曲面建模 | ~0.2 mm |
| 机械探针 + 编码器 | S1 | 接触式多点触碰 → 3D 表面重建 | 宣传"10× 相机精度" |
| 手动红蓝双点 | F1/F2 系列 fallback | 人工重合对焦 | 全材料可用 |
| **激光测距探头 + 双摄像头（R1）** | **R1** | **点式测距 + 多点采样高度图（具体原理未披露）** | **整体定位 <0.2 mm（官方）** |

**工程评估**（Assessment）：

1. **架构本质**：R1 = "点式测距 + 网格多点采样 + 高度图投影"，与 xTool S1 探针方案的曲面建模逻辑同构（多点 → 3D 表面），但用非接触激光替代物理触碰——更快、不伤材料（亚克力/皮革），代价是透明/镜面盲区（探针方案无此问题）
2. **BOM 成本信号**：测量盲区（X<56 / Y<40 mm）与 30 mm 厚度上限说明探头量程与布局是按成本优化的"够用即可"设计，未做全幅面覆盖——与 xTool P3 的 220 mm 电动升降 + 全套 ACS™ 有明确层级差，符合 $2,499 vs €6,300 的定价差（约 2.5 倍）
3. **曲面模式是"高级功能"而非默认体验**：上盖手动升降的流程摩擦（TechRadar 实测提及）意味着曲面雕刻存在操作门槛；xTool P3 以电动升降底座（220mm 行程）守住高端差异
4. **与 FDM 线的职能映射**：测距激光 ≈ A1 系列涡流传感器的"Z 归零 + 调平"职能（单器件多职能：对焦 + 厚度 + 曲面建模），延续"一个廉价传感器吃透一类校准任务"的工程哲学；但存在本质差异——涡流在打印中**连续闭环**测压，R1 测距只在**前置对焦阶段**工作，加工中依赖高度图开环执行，Vision Encoder 补的是 XY 精度而非 Z 轴跟随（这就是为什么 R1 没有宣传"曲面实时跟随雕刻"）
5. **创新定位**（对照德国媒体 china-gadgets.de 评测，Reported）："TriSense 并非拓竹发明，相机 + 自动测厚在高端段已是行业常规，真正的杀招是价格"——R1 的测距激光是成熟技术的成本工程化，与 FDM 线涡流挤出闭环的行业原创地位形成反差；R1 真正独占的创新仍是自动光路校准

**安全工程评估**（Assessment）：
- Class 1 是 R1 面向消费市场的关键设计——传统 CO₂ 裸机（K40 类）为 Class 4，须护目镜与独立房间；R1 将"封闭机身 + 联锁 + 火焰检测 + 排烟"做成默认配置，跟进 xTool/Glowforge 验证过的"桌面激光消费化"路径

> ⚠️ 降级风险：安装 Riser Base（增高罩）或 Conveyor（穿仓进料）会破坏封闭结构，官方明确机器降级为 Class 4 设备，须 CO₂ 护目镜 + 专业人员操作（Fact）。"附件破坏安全等级"是穿仓进料设计的固有代价。

- 排烟是运营成本大头：标配外排风扇，可选 E1 Pro 空气净化器（$899）内循环过滤；激光切割烟尘（尤其亚克力/皮革）远比 FDM 耗材挥发严重
- 社区对"18 mm 黑胡桃胶合板"切割能力的口径存疑：有 100W 老玩家指出实木比胶合板易切（胶水导热差），官方宣称更接近极限工况而非日常厚度（YouTube 评论，62 赞）

**配件生态**（全部单独售卖）：

| 配件 | 功能 | 参考价 |
|---|---|---|
| Conveyor | 穿仓进料，最长 3,000 mm 卷材连续加工 | 未公开（Unknown） |
| Riser Base | 增高封闭罩，容纳更高工件 | 未公开（Unknown） |
| Rotary | 圆柱体旋转雕刻 | 未公开（Unknown） |
| 中/长焦透镜 | 光斑/焦距切换 | 未公开（Unknown） |
| Vision Encoder | 0.1 mm 绝对运动精度 | 未公开（Unknown） |
| E1 Pro 空气净化器 | 排烟过滤（内循环） | $899 |
| 自动灭火系统 | 火焰监测联动灭火 | 未公开（Unknown） |

**社区初评**（发布后 24 小时窗口，Community）：
- 官方在 r/lasercutting 发帖招募 3 名 beta 测试者（2026-09-17，168 赞/601 评论）——直接在激光社区做发布前渗透，而非仅靠 3D 打印基本盘
- Beta 测试者共识：R1 "主要面向新手"——自动材料检测 + Bambu Suite 内置参数"开箱即用"，测试者刻意以新手方式使用内置设置即可作业（Reddit r/lasercutting，2026-09-22）
- 评测视频已上线：Adam Savage's Tested 的"Testing Its Limits"、Severna Builds 的"The R1 Is Not What I Expected"、NeedItMakeIt 的"can Bambu do for lasers what they've done for 3D printers?"；CreativeBloq 官方频道称经 2 周测试"对熟悉拓竹生态的创客会是爆款"（结论待完整评测，首评未出现颠覆性差评）
- 竞品对标口径：媒体与创作者普遍将 R1 与 xTool P2S（而非更高端的 P3）及 Glowforge Pro（45W）类比——"最接近的同类产品"（The Real Sam Prentice/Tested）
- 社区戏谑："本以为拓竹会先做光固化，没想到跳进激光；照这速度，xTool 出 3D 打印机也不远了"（r/lasercutting，2026-09-23）——反映桌面制造品类边界的模糊化

**竞争定位**（Assessment）：
- $2,499 定价瞄准 xTool P 系列（CO₂ 旗舰，如 P3 80W）与 Glowforge 区间；xTool 2024 年消费级激光雕刻/切割 GMV 份额约 47%（为第二名 6 倍），2026-01 港交所上市——R1 是挑战者姿态进入一个已有绝对龙头的品类（详见 04. Laser Engraver/xTool 产品报告）
- 拓竹的牌：MakerWorld 数百万存量用户 + FDM 积累的伺服运动/视觉感知/振动补偿工程能力 + "开箱即用"体验基因；短板：激光赛道渠道与品类心智从零起步、CO₂ 玻璃管与光路维护的售后体系待建
- 与 H 系列 10W/40W 激光模组（打印机的"副业"）互补而非替代：R1 面向以激光加工为主业的用户（木工、皮具、定制小商家），模组面向偶尔加工需求

---

## 四、技术体系

拓竹的技术体系可概括为：**以挤出为核心建立闭环、以传感器替代人工校准、以边缘 AI 替代人工看守**。三条主线贯穿全系：

```text
                      拓竹技术栈（2026）
┌─────────────────────────────────────────────────────────┐
│  应用层    Bambu Studio / Bambu Handy / MakerWorld / 云   │
├─────────────────────────────────────────────────────────┤
│  感知层    涡流传感器 / 摄像头+NPU / PMSM 伺服反馈 /       │
│           加速度计 / RFID / 温度传感器                     │
├─────────────────────────────────────────────────────────┤
│  执行层    CoreXY 运动 / PMSM 伺服挤出 / 感应加热热端 /     │
│           主动腔温 / Vortek 换端机构                       │
├─────────────────────────────────────────────────────────┤
│  平台层    自研电机驱动芯片 / Bambu-Bus / 统一热端平台      │
└─────────────────────────────────────────────────────────┘
```

### 4.1 技术路线总览：从 X1 到 2026 全系

| 代际 | 标志技术 | 承载机型 | 后续去向 |
|---|---|---|---|
| 第一代（2022） | CoreXY 高速（20 m/s²、500 mm/s）、Micro LiDAR 校准、腔体 AI 视觉、43 传感器全自动校准 | X1 系列 | LiDAR 路线随 X1 EOL 终止；AI 视觉延续 |
| 第二代（2023） | 涡流传感器（单器件实现 Z 归零+调平+流量补偿）、磁吸快拆热端 | A1 系列、P1S | 成为全系标配路线 |
| 第三代（2025） | DynaSense PMSM 伺服挤出（20 kHz 采样）、卡扣快拆热端跨系列平台 | P2S、H2D、H2S、X2D、A2L | 当前主力架构 |
| 第四代（2025-11） | Vortek 感应加热热端切换、多色近零废料 | H2C | 旗舰独占，预期下放 |

**路线判断**（Assessment）：拓竹的技术演进遵循清晰的"传感器收敛 + 执行器升级"双轨逻辑——传感从 LiDAR（昂贵、光学受限）收敛到涡流（$ 级成本、全工况可用），执行从步进升级到伺服，最终在 H2C 上把"热端"本身变成可自动切换的模块。每一步都在消除一个传统打印工作流中的人工环节。

**横向品类扩张验证（R1，2026-09）**：R1 激光机验证了上述技术栈的可迁移性——伺服运动控制、视觉感知（摄像头 + 编码器 + 专用光学）、输入整形振动补偿全部被复用于激光平台，另加激光专属的自动光路校准（光束位置传感器 + 电机镜片执行器）与安全链（联锁 + 火焰检测）。这说明拓竹的技术资产不是"3D 打印专用"，而是"桌面精密运动平台通用"（Assessment）。同时 R1 借 CO₂ 波长特性（透明亚克力/玻璃可加工）切入二极管激光无法覆盖的材料域，与 H 系列 10W/40W 模组形成"附件→独立品类"的技术递进关系。

### 4.2 深度拆解一：DynaSense 挤出闭环（PMSM 伺服 + 涡流传感器 + 主动流量补偿）

这是拓竹当前最核心、覆盖机型最广（P2S/H2D/H2S/H2C/X2D/A2L）的技术集群。其本质是把传统 FDM 的**开环挤出**改造成**双传感闭环伺服挤出**。

#### 物理背景：为什么高速打印需要挤出闭环

高速 FDM 的核心矛盾是挤出压力滞后：加速时熔腔压力尚未建立（欠挤、细线），减速入弯时残余压力未释放（堆料、拉丝）。传统方案（Klipper/Marlin 的 Pressure Advance）用固定 K 系数做开环预测补偿，无法适应耗材批次、温度、喷嘴磨损的变化。

#### 系统架构

```text
                 ┌───────────────────────────────────────┐
                 │          双传感闭环控制                 │
                 │                                       │
  G-code ──→ 挤出机指令 ──→ 实际挤出                       │
                 ↑              │                        │
                 │              ▼                        │
                 │   ┌─────────────────────┐             │
                 │   │ 涡流传感器：喷嘴压力  │ ← 物理量直接测量 │
                 │   └─────────────────────┘             │
                 │   ┌─────────────────────┐             │
                 └───│ PMSM 伺服：转矩+位置  │ ← 20 kHz 采样 │
                     └─────────────────────┘             │
                        ↓ 融合 → 实时修正挤出指令            │
                 └───────────────────────────────────────┘
```

| 传感通道 | 测量物理量 | 采样率 | 派生功能 |
|---|---|---|---|
| 涡流传感器 | 热端散热片微位移 → 喷嘴压力（非接触、阻抗变化原理） | 高频（具体数值官方未统一公开，Unknown） | Z 归零、热床调平、主动流量补偿、喷嘴在位/裹头检测 |
| PMSM 伺服（DynaSense） | 电机转矩（→挤出力）+ 转子位置（→实际挤出长度） | **20 kHz** | 打滑/研磨检测、堵头预警、挤出长度验证 |

- **峰值挤出力 8.5 kg**（较前代 +70%）——高流量挤出的基础
- **主动流量补偿**：涡流传感器出厂标定"阻抗↔压力"映射后，每次换料在吐料区自动挤出并拟合该卷耗材的 K 值；打印中全程闭环比较"实际压力 vs 期望压力"，在加速/减速/拐角各运动阶段实时修正挤出速率（官方 Wiki 与论坛技术贴描述的机制，Reported）
- 与 X1 时代 LiDAR 校准的本质区别：涡流测的是**挤出过程的力**（直接物理量、不依赖光学），LiDAR 测的是**打印后的线宽**（间接光学量）；因此涡流方案对透明/珠光/反光耗材与热床纹理不敏感——这是 LiDAR 被放弃的核心工程原因之一（Assessment）

**工程权衡**（Assessment）：双传感方案比纯步进开环增加约一个低成本线圈 + 伺服驱动成本（估计 $10–30 BOM 级），换来的是高速下的一致挤出质量和挤出故障的实时发现。对手（Creality K2、Elegoo CC2）目前均无等效的挤出压力闭环，这是拓竹在高速打印品质上保持代差的根本原因。

### 4.3 深度拆解二：Vortek 感应加热热端切换系统（H2C）

Vortek 是 2025 年末以来行业讨论度最高的创新，也是争议最大的创新。

#### 工作原理

```text
传统热端                     Vortek 热端
┌────────────────┐          ┌────────────────────────┐
│ 加热器线缆 + 端子 │          │ 20×15×56 mm / 约 10 g    │
│ 热敏电阻 + 线缆  │   →      │ 仅含：喷嘴+隔热断+热敏电阻+ │
│ 加热块 + 喷嘴    │          │ 小型 PCB（无线）           │
│ （有线、固定）    │          │ 通过电磁感应加热           │
└────────────────┘          │ 8 秒达到工作温度           │
                            └────────────────────────┘
        ↑                                ↑
 换喷嘴 = 人工拆装              换喷嘴 = 机械臂自动切换（6 工位热端架）
```

- 右挤出机配 6 个感应加热热端架 + 左侧 1 个固定抬升热端，共 **7 个喷嘴**，每个可绑定专用材料/颜色；配合 AMS 最多 24 色
- 无线化消除了加热器线缆与连接器（传统热端的主要故障点之一），使"热端"从维护件变成**可自动更换的耗材**
- 官方称研发耗时 3 年；共享冷却、供电与传感器系统以控制成本与体积（Reported）
- 实测效果（Tom's Hardware 同模型对比）：废料仅为 H2S 单喷嘴 AMS 方案的 1/4，打印时间快 46%（见 §3.4 表）

#### 争议与限制

| 质疑 | 内容 | 证据 |
|---|---|---|
| 换端速度 | 工具切换慢于真正的多工具头方案（Prusa XL、Snapmaker U1、Bondtech INDX 等独立工具头） | Reported（社区评测） |
| 价格 | 全套 2,399 美元起，比双喷嘴 H2D 更贵，被认为溢价过高 | Reported |
| 升级路径 | H2D→H2C 升级套件约 $599–799、安装 4–6 小时；H2S→H2C 官方不建议；早期 H2D/H2S 买家对快速迭代不满 | Reported |
| 收益边界 | CNC Kitchen 等评测认为对轻度多色用户优势不明显 | Reported |

**工程判断**（Assessment）：Vortek 真正解决的问题是**多色冲洗废料与时间成本**，实测数据证明其有效性。但它把复杂度从"材料浪费"转移到了"机构复杂度 + 价格"，且切换节拍慢于并行工具头方案。它是多色多材料工作流的一个局部最优解，而非普适解——这解释了为何其首发仅限旗舰 H2C。

### 4.4 深度拆解三：双喷嘴架构（X2D/H2D 的非对称设计）

X2D 与 H2D 采用同一哲学：**非对称双喷嘴**。

| 维度 | 主喷嘴（左） | 辅喷嘴（右） |
|---|---|---|
| 供料 | 直驱（direct drive） | Bowden 远供 |
| 驱动 | PMSM 伺服，20 kHz | 常规 |
| 速度上限 | 1000 mm/s | 约 200 mm/s |
| 角色 | 主体打印 | 支撑材料 / 第二色 / 减少换料 |

- 双喷嘴可各自抬升防拖拽（H2D/H2C），实现零冲洗双材料：PLA+PETG 互作支撑、PVA 水溶支撑、软硬复合
- X2D 双喷嘴模式下打印区 X 方向缩至 235.5 mm（喷嘴间距占用行程）；辅喷嘴不能打 TPU
- **成本逻辑**（Assessment）：第二套直驱伺服 + 独立抬升机构是 H2D（$1,999 级）的成本结构；X2D 以 Bowden 辅喷嘴把双喷嘴门槛压到 $649，代价是辅喷嘴性能明显降级。这是"功能下放必须伴随架构降级"的典型工程折衷。

### 4.5 AI 检测与边缘算力

| 层级 | 硬件 | 能力 | 推理位置 | 证据 |
|---|---|---|---|---|
| 入门（A 系列） | 低帧率摄像头 | 远程监控、基础检测 | 端侧/基础算法 | Fact |
| 中端（P2S） | 腔体摄像头 + 2 TOPS NPU（经销商口径） | 炒面检测、AI 打印错误检测 | 端侧 | Reported |
| 旗舰（H 系列） | 双/四摄像头 + 2 TOPS NPU | 炒面/裹头/空打印/废料堆积检测 | 端侧 | Reported |
| X2D | 双摄像头（Live View + 工具头） | 全路径 AI 失败检测 | 端侧 | Reported |

- NPU 本地推理使检测在离线（LAN 模式）下可用，不依赖云端——这是官方在固件争议中强调的立场
- 检测闭环为"识别→暂停→App 通知"，属于**监测/报警**而非主动闭环修正（按领域定义，不改变打印参数的视觉系统不算闭环控制）

### 4.6 技术评估总结

**Subsystem Assessments**（对照 FDM 领域子系统模型）：

| 子系统 | 位置 | 依据 |
|---|---|---|
| 挤出/挤出控制 | **行业领先** | 唯一的双传感伺服挤出闭环（涡流+PMSM 20kHz），竞品无等效方案 |
| 热端 | 领先 | 感应加热热端切换（Vortek）行业首创；卡扣快拆平台统一中高端 |
| 运动 | 领先 | CoreXY 600–1000 mm/s 级 + 自适应振动补偿（A2L） |
| 热管理 | 领先 | 65°C 主动腔温（X2D/H 系列）+ 三级过滤，工程材料闭环 |
| 传感器 | 领先 | 涡流单器件多功能，单位成本/功能比行业最优 |
| 视觉/AI | 领先 | 端侧 NPU 检测最先规模化 |
| 软件 | 领先但受争议 | 生态最完整；闭源性引发社区冲突（见 §5） |
| 材料体系 | 领先 | 自产耗材 + RFID + 官方 profile 闭环 |

**Innovation Assessment**（Assessment）：
- 真正原创：涡流传感器挤出压力闭环、Vortek 感应加热换端、非对称双喷嘴（$649 级）
- 行业标准运用：CoreXY、Input Shaping、压力补偿思想、PEI 磁板
- 无显著落后项（相对消费级竞品）

**Engineering Tradeoffs**：
1. 双喷嘴性能 vs 价格 → 非对称架构（X2D），辅喷嘴降级换取价格下探
2. 多色废料 vs 机构复杂度 → Vortek（H2C），废料归零但机构与价格上升
3. 封闭生态体验 vs 开放性 → 全栈整合（Bambu Studio/云/固件），换来开箱体验，代价是社区信任（2025–2026 固件风波）
4. 大尺寸（A2L 330mm） vs 结构成本 → 开放式 Bedslinger，放弃工程材料能力换取 $469 价格

---

## 五、生态系统

### 5.1 供料生态（AMS 家族）

| 型号 | 烘干 | 适配 | 参考价 |
|---|---|---|---|
| AMS（一代） | 无 | X1/P1/H 系列 | 约 $199 |
| AMS Lite | 无 | A1 mini/A1/A2L | 随 Combo |
| AMS 2 Pro | 65°C 主动烘干 | 全系（除 A 系列） | $299–$359 |
| AMS HT | 85°C 高温烘干 | H/P/X 系列 | $169 |

- 多色上限：H2D 25 色、H2S/H2C 24 色、P2S 20 色、A2L 19 色、X2D 双喷嘴模式 5 色（各来源口径，Reported）
- RFID 自动识别官方耗材材质/颜色/余量并同步 profile——**降低操作负担的同时构成耗材锁定**
- 社区实测反馈：AMS 2 Pro 是打印农场多机并联的主流选择，用户自发设计堆叠支架（BaBo duo drawer）并配 UPS 以实现不停机换料

### 5.2 软件栈

| 组件 | 性质 | 功能 | 状态 |
|---|---|---|---|
| Bambu Studio | 开源（AGPL-3.0，源自 PrusaSlicer/Slic3r） | 切片、多色绘制、校准 | 持续迭代 |
| Bambu Handy | 闭源 | 移动端远程控制/监控/多机管理 | 2026 年多轮更新（AMS 自动登记等），有升级稳定性投诉 |
| Bambu Suite | 闭源 | 激光切割/雕刻工作流软件（Windows/macOS，内置材料参数库） | 2026-09 随 R1 首发 |
| MakerWorld | 闭源平台 | 模型社区 + 云切片 + 一键打印 | 核心生态资产 |
| Bambu Farm Manager | 免费工具 | 局域网批量管理（教室/办公室/农场） | 2026-07 仍免费 |
| Bambu Connect | 官方中间件 | 第三方切片器接入通道 | Beta，争议焦点 |

**MakerWorld 数据**（招商证券研报摘要，Reported）：月活约 1,000 万、原创模型约 260 万个、注册用户超 200 万、一年留存率 83%。平台通过创作者积分（可兑换礼品卡/耗材/机器）激励头部设计师，形成"模型库→云切片→一键打印"的硬件引流闭环。这是拓竹生态中最强的网络效应资产。2026-09 R1 发布后 MakerWorld 同步扩展激光模型区——"模型库→软件→硬件"闭环首次跨品类复用，3D 打印积累的创作者与用户可直接转化为激光品类的双边网络基础（Assessment）。

### 5.3 耗材生态

自产全系耗材（PLA/PETG/ABS/ASA/PA/PC/TPU/PVA/BVOH 及 CF/GF 增强系列），RFID 同步 profile。耗材收入占比已从 2024 年约 20% 升至 2025 年约 30%（Reported）——打印机-耗材的剃须刀模式正在成形。

### 5.4 开放性与信任危机（2025–2026 固件风波）

这是评估拓竹生态不可回避的部分：

| 时间 | 事件 |
|---|---|
| 2025-01 | 固件引入"授权认证"机制（beta 01.08.03.00），敏感操作须经官方中间件 Bambu Connect；**LAN 模式亦需通过拓竹系统认证**，切断 OrcaSlicer 等第三方工具的直连 |
| 2026-04 | 波兰开发者 Paweł Jarczak 发布绕过 Bambu Connect 的 OrcaSlicer 分支恢复 LAN/云直连，收到拓竹律师函后撤下仓库 |
| 2026-05-21 | 拓竹向 GitHub 发起 DMCA 下架，称第三方项目"破解并分发专有固件代码" |
| 2026-05 起 | GamersNexus（260 万+ 订阅）公开对抗并托管被下架代码；Louis Rossmann 承诺 1 万美元法律支持；软件自由保护组织（SFC）指拓竹核心组件 bambu_networking 以闭源二进制形式提供，涉嫌违反 AGPL |
| 截至 2026-06 | 无诉讼落地，亦无和解；拓竹称漏洞"已修复"，坚持云服务属私有基础设施、有权控制访问 |

**影响评估**（Assessment）：
- 对大众用户影响有限（开箱体验与云端工作流未受影响），但对 Maker 社区、打印农场与采购决策者（政府/教育/企业客户重视可审计性与离线能力）构成实质信任损耗
- 对 OrcaSlicer/Bambu Connect 的收紧直接利好 Prusa（开放生态标签）与 Creality/Elegoo（原生支持第三方切片器）的差异化叙事
- 长期风险类比：MakerBot 2012 年的封闭化转向曾导致社区流失；拓竹的硬件/性价比优势目前仍足以对冲，但"硬件强、信任弱"的裂痕已经形成

---

## 六、制造与供应链

### 6.1 深圳布局

| 节点 | 位置 | 职能 |
|---|---|---|
| 总部/研发 | 南山区 | 管理、研发、首家线下旗舰店 |
| 工厂 | 宝安区（竹鹤科技、竹素科技） | 现有生产 |
| 新基地 | 光明区玉塘街道（2026-06-30 竞得） | 规划"全球规模最大 3D 打印智造总部基地" |

### 6.2 光明基地关键数据（Fact）

- 土地 8.37 万㎡（约 125 亩），建筑面积约 37.6 万㎡，成交价 1.412 亿元；生产厂房占 75.3%
- 规划年产能 **超 300 万台**（2026 年出货预估约 275 万台，扩产幅度与需求预期匹配）
- 5 年累计产值承诺不低于 225 亿元，投产后年均不低于 45 亿元
- 涵盖核心零部件研发生产、打印材料试产与整机制造，目标建立行业领先的自动化产线
- 拿地动因：此前总部/基地/仓库全部租赁且分散饱和（官方披露"用地焦虑"）；光明区具备传感器与自动化产业链配套

### 6.3 垂直整合与 DFM（Assessment）

- 垂直整合度高：自研电机驱动芯片（不依赖市售 TMC 类驱动）、自研固件/切片器/伺服算法、自有耗材体系、自有工厂
- 大疆式 DFM：全系预组装出厂、自动校准替代产线人工调校；快拆热端/卡扣结构显著降低螺丝与线束数量（行业基准参考：Bambu A1 约 20 颗螺丝 vs Ender 3 100+ 颗，Estimate）
- 供应链风险：关键芯片/传感器自研程度高是优势，但地缘关税（美欧对华 3D 打印机关税，Creality 32% 北美收入敞口为参照）对全行业均构成压力；拓竹海外收入占比超 70%，敞口更高

---

## 七、商业模式与财务

> 拓竹未上市，以下财务数据全部来自券商研报摘要与媒体报道，属 Reported 级别；未提供假设性的单位经济模型拆解。

### 7.1 收入与增长

| 指标 | 数据 | 证据 |
|---|---|---|
| 2024 年营收 | 约 55–60 亿元 | Reported |
| 2025 年营收 | 官方口径约 93.7–94.7 亿元，市场普遍认为破百亿；同比约 +64% | Reported |
| 2025 年净利润 | 约 25 亿元，净利率 26–30% | Reported |
| 2025 年出货量 | 约 185–186 万台 | Reported |
| 2026 年出货预估 | 约 275 万台 | Reported |
| 收入结构 | 耗材占比 20%（2024）→ 30%（2025）；海外收入超 70% | Reported |

### 7.2 商业模式判断（Assessment）

- **剃须刀-刀片模式加速成形**：耗材占比一年提升 10 个百分点，是安装基数（全球累计数百万台）变现的自然结果，也解释了为何拓竹敢以 $649 的 X2D 挤压利润率——硬件获客、耗材与生态留存
- **净利率 26–30%** 在消费硬件行业属于顶级水平（参照：主流消费电子 5–15%），反映品牌溢价 + 垂直整合 + 耗材高毛利的三重贡献
- **Pre-IPO 阶段**：腾讯参投轮（2025-11）估值传闻约 100 亿美元；2026 胡润口径 400 亿人民币；2026-04 分析师口径 500–600 亿人民币。三口径差异反映 Pre-IPO 估值的信息不对称，需以招股书为准（Unknown 直到披露）
- 对标：创想三维 2026-05-29 港交所上市（2025 年营收 30 亿+ 元、全球累计出货最大），为拓竹提供了直接的公开市场定价锚

---

## 八、竞争格局

### 8.1 市场数据（CONTEXT Q1 2026，Reported）

- 全球 3D 打印机硬件市场 Q1 2026 收入同比 **+32%**；入门级（<$2,500）出货 +39%、收入 +54%，占全行业收入 54%——**增长引擎在入门级**
- 入门级出货前四大（拓竹、创想三维、智能派、纵维立方）合计约 **88%**；细分消费级（<$2,500）合计约 94%，Prusa 约 5.8%
- 中端（$2,500–$20,000）出货 -22%、收入 -31%；工业级（$100K+）+18%
- 中国厂商占全球消费级出货约 90–95%；打印农场是增速最快的下游（Flashforge +120%）

### 8.2 主要玩家位置

| 玩家 | 2025–2026 关键动作 | 相对拓竹的优势 | 相对拓竹的劣势 |
|---|---|---|---|
| **创想三维 Creality** | 2026-05 港交所上市；K2 系（$528–$1,199，CFS 多色）；全球累计出货最大 | 渠道广度（140+ 国）、低价位渗透、资本市场弹药 | 品控稳定性差、软件（Creality Print）弱、产品线过快迭代 |
| **智能派 Elegoo** | Centauri Carbon（$321）与 CC2 Combo（$499–549，CANVAS 多色）；获大疆战略投资；2025 年出货约 80 万台、营收约 23.5 亿元 | 极致性价比、光固化全球第一的耗材/树脂生态 | 软件与生态年轻、实测打印速度上限约 200 mm/s |
| **纵维立方 Anycubic** | Kobra 系列持续迭代；光固化+FDM 双线 | 亚马逊渠道、光固化基本盘 | 中高端布局不足 |
| **Prusa Research** | CORE One（Kit $949 / 整机 $1,199，单色） | 开放生态、长期支持与备件、社区信任、可维修性 | 价格/性能比落后，多色（MMU3）体验远逊 AMS |
| **闪铸 Flashforge** | 打印农场渠道 +120% 增速 | 农场渠道先发 | 品牌势能弱 |

### 8.3 竞争位置评估（Assessment）

- 拓竹当前占据"体验与性能制高点 + 份额第一"，但**被包围的态势已形成**：上方是 Prusa 的信任/开放叙事，下方是 Elegoo/Creality 的价格绞杀（Centauri Carbon 以 $321 提供封闭式 CoreXY + 硬化钢喷嘴，几乎复刻 P1S 价值主张的 60% 价格）
- 拓竹的应对是"技术代差换溢价"：伺服挤出闭环、Vortek、主动腔温——这些功能竞品尚无等效物，但溢价空间正在被压缩（H2S/H2C 2026-07 首次官方降价即是信号）
- 固件风波给竞品提供了罕见的营销抓手，Prusa/Elegoo 均已利用"你真正拥有你的机器"叙事

### 8.4 激光赛道的跨界竞争（R1）

| 玩家 | 2026 状态 | 相对 R1 的竞争位置 |
|---|---|---|
| **xTool（创客工场）** | 消费级激光雕刻/切割 GMV 份额约 47%（2024，为第二名 6 倍）；2026-01 港交所上市；P 系列 CO₂（P3 80W Class 1）+ F 系列振镜双光源 + M/O 系列多合一，矩阵最宽 | 渠道、品类心智与产品矩阵全面领先；R1 以自动光路校准 + Bambu 生态作差异化（社区/媒体普遍将 R1 对标 xTool P2S） |
| **Glowforge** | 美国消费 CO₂ 激光先驱（Pro 45W/Aura） | 品牌与本地服务先发；近年被 xTool 反超，R1 定价与其正面竞争 |
| **Creality（创想三维）** | Falcon 系列二极管激光，低价走量 | 低端错位，不构成 CO₂ 直接竞争 |
| **Elegoo（智能派）** | Phecda 系列二极管激光 | 低端错位 |

- 竞争逻辑与 FDM 赛道同构：拓竹以"自动校准 + 全栈软件 + 生态"打体验牌，xTool 以产品矩阵 + 渠道 + 份额打规模牌（Assessment）
- 激光品类对拓竹的战略意义：MakerWorld 激光模型区 + 材料包复用剃须刀模式；同时拓宽 IPO 前 TAM 叙事——消费级激光赛道增速已被验证（xTool 2024 营收 24.76 亿元、+70%）
- > 💡 跨界信号：拓竹进激光、xTool 被社区反问"何时出 3D 打印机"——桌面制造的品类边界正在模糊，未来 2–3 年可能出现"FDM + 激光 + UV"全桌面制造平台的对撞（Assessment）

---

## 九、战略评估

### 9.1 维度评估

```
Product Portfolio:    Strong —— 5 线 10 机型覆盖 $199–$2,499（FDM）+ 激光新品类，换代节奏清晰
Technology:           Leading —— 挤出闭环与 Vortek 保持 1 代领先；技术栈已验证跨品类可迁移
Ecosystem:            Strong —— MakerWorld + AMS + RFID 闭环最强，但开放性受损
Manufacturing:        Strong —— 垂直整合 + 自动化产线 + 300 万台产能规划
Business Model:       Leading —— 30% 耗材占比 + 26–30% 净利率，硬件获客/耗材变现
Competitive Position: Leading（份额）——但价格带两端同时承压，溢价逻辑受考验
```

### 9.2 核心优势

1. **挤出闭环的工程代差**：涡流+PMSM 双传感闭环是竞品短期内无法复制（需自研驱动芯片+算法+传感器联合标定）的系统能力
2. **全栈垂直整合**：从芯片到切片器到耗材，一致体验的同时压缩成本
3. **生态网络效应**：MakerWorld 的模型库-云切片-一键打印闭环，83% 留存率
4. **制造能力**：大疆基因的 DFM 与自动化，300 万台产能支撑价格战能力
5. **财务健康**：Pre-IPO、高净利率、无公开偿债压力

### 9.3 结构性弱点

1. **信任赤字**：固件授权/闭源争议未解决，与开放社区持续对抗，损害企业/教育/政府采购与 Maker 核心用户
2. **多色技术路线分歧**：Vortek 溢价高且切换慢于并行工具头，若竞品工具头方案降价（Snapmaker U1 等），H2C 的价值主张将被侵蚀
3. **入门线防御薄弱**：A2L 沿用 A1 架构（旧摄像头、开放式），面对 Centauri Carbon 类"封闭式低价"冲击缺乏回应产品
4. **地缘与关税敞口**：海外收入 70%+，对美欧关税政策高度敏感
5. **快速迭代的社区代价**：H2D→H2C 一年内背刺早期买家，重复发生将损耗高价值用户忠诚

### 9.4 风险表

| 风险 | 可能性 | 影响 | 缓解迹象 |
|---|---|---|---|
| 竞品价格绞杀（Elegoo/Creality） | 高 | 中 | 2026-07 H 系首次降价、A2L 定价下探 |
| 社区/开源持续对抗升级 | 中 | 高 | 尚无和解迹象 |
| 美欧关税/供应链地缘 | 中 | 高 | 光明基地扩产为内需与产能冗余 |
| 工具头路线对 Vortek 的颠覆 | 中 | 中 | Vortek 升级套件留出兼容路径 |
| 专利诉讼（Stratasys 首案获赔 $2,760 万，第二案待决） | 中 | 低-中 | 赔偿额相对约百亿营收体量有限；第二案走向待观察（Reported） |
| 激光新品类执行风险（xTool 47% 份额的绝对龙头地位） | 中 | 中 | 复用 FDM 技术栈 + MakerWorld 用户基础；发布即开放预订 |
| IPO 前业绩波动 | 低 | 中 | 2026 出货预估 275 万台支撑增长 |

### 9.5 展望（Assessment）

- **12 个月轨迹**：稳中有压（增长延续，但份额保卫战升级、溢价承压）
- **3 年展望**：中性偏多——挤出闭环 + 制造规模 + 生态网络效应构成护城河；变量在于封闭性策略是否纠偏，以及 IPO 后资本开支兑现（光明基地 300 万台产能需要需求同步扩张，否则折旧压力将显现）
- **最值得观察的信号**：① 固件政策是否向"可审计离线"让步；② Vortek 是否向 P/X 系列下放及价格；③ 入门级是否有封闭式新机型回应 Centauri 冲击；④ R1 激光品类的首批用户转化（10 月发货后的复购/耗材/模型区数据）与 xTool 的反击动作

---

## 十、证据与置信度

| 关键结论 | 证据类型 | 置信度 | 备注 |
|---|---|---|---|
| 公司成立时间、创始团队构成 | Fact | 高 | 多来源一致 |
| 2025 年营收约百亿、净利约 25 亿 | Reported | 中 | 券商研报摘要；官方口径 93.7–94.7 亿，待招股书 |
| 2025 出货 185–186 万台、2026 预估 275 万台 | Reported | 中 | 单一研报口径 |
| 全球消费级份额 29–37% | Reported | 中 | 口径（金额/台数/价格段）差异大 |
| 估值 400 亿人民币–100 亿美元 | Reported | 低 | 三来源口径冲突，IPO 前属信息不对称 |
| X2D/A2L/H2C 规格与价格 | Fact/Verified | 高 | 官方发布 + 多家评测交叉 |
| P2S 2 TOPS NPU、600 mm/s、50°C 腔温 | Reported | 中 | 经销商规格页，官方未独立确认 |
| Vortek 废料/时间优势（13g vs 52g 等） | Reported | 中 | 单一媒体实测（Tom's Hardware） |
| 涡流+PMSM 闭环机理与 20 kHz 采样 | Fact/Reported | 高 | 官方文档 + 经销商 + 论坛交叉 |
| 固件风波时间线与各方立场 | Verified | 高 | 多来源交叉 |
| MakerWorld 月活/模型/留存数据 | Reported | 中 | 招商证券研报摘要，未经独立审计 |
| 光明基地产能与投资数据 | Fact | 高 | 官方土地出让公告 + 多家媒体 |
| X2D 的 Z 归零/调平传感器类型 | Unknown | — | 本次调研来源未确认（旧报告称涡流×2，本报告不沿用） |
| "90% 打印农场使用拓竹" | Reported | 低 | 单一研报摘要，未获独立验证 |
| R1 规格/价格/发货（55W CO₂、600×300、$2,499、10 月发货） | Fact | 高 | 官方发布博客 + 多家中外媒体交叉一致 |
| R1 自动光路校准 / TriSense / 振动补偿机制 | Fact/Reported | 中高 | 官方材料一致；媒体转述，尚无独立拆解实测 |
| R1 配件价格（除 E1 Pro $899 外） | Unknown | — | 官方未公布 |
| R1 测距激光传感原理（三角法/ToF/结构光） | Unknown | — | 官方仅功能描述；Wiki 称 "lidar 测量区"、3DPrint 称 triangulate，无拆解确认 |
| R1 测距限制（30mm 上限/盲区/透明材料失败） | Fact | 高 | 官方 Wiki 明示 |
| R1 曲面工作流与手动掀盖 | Reported | 中 | TechRadar 实测单源 |
| xTool P3 对比口径（€6,300、22mm 实木、R1 18mm 需长焦透镜） | Reported | 中 | china-gadgets.de 实验室实测单源 |
| R1 社区初评（新手友好、对标 xTool P2S） | Community | 低 | 发布后 24 小时窗口，样本有限且 beta 测试者物料受官方邀约影响 |
| Stratasys 诉讼获赔 $2,760 万 | Reported | 中 | 单一媒体（All3DP 经 HN），待官方/法院文件确认 |

---

## Sources

- [拓竹科技 3D 打印生态：5 年百亿估值、29% 市占率、MakerWorld 200 万用户生态护城河｜招商证券研报摘要](https://www.sgpjbg.com/labelsyh/tuozhukeji3ddayinshengtai/1/6715889.html)
- [2026 年拓竹科技份额：2025 年营收破百亿、出货超百万台，37% 入门级市占率领跑全球｜广发证券研报摘要](https://www.sgpjbg.com/labelsyh/tuozhukejibambulabfene/1/6702283.html)
- [AMPulse Asia · Fortnight 14: Bambu Lab hits 1M domestic sales, acquires $195M Shenzhen land for 3M-unit/year factory](https://www.ampulse.online/blog/asia-biweekly-2026-07-03-am-asia-digest)
- [陶冶 - 拓竹科技创始人｜百度百科](https://baike.baidu.com/item/%E9%99%B6%E5%86%B6/67454677)
- [从大疆辞职后，历时 22 个月研发 3D 打印机，众筹 1 个月总金额超 4 千万](https://m.sohu.com/a/573915086_120723807/)
- [从大疆出走，拓竹科技五年营收破百亿成 3D 打印新贵](https://m.finance.itbear.com.cn/html/2026-02/339675.html)
- [Bambu Lab A2L: Creative Playground. Extra Large. June 1, 2026 — 官方社区公告](https://forum.bambulab.com/t/bambu-lab-a2l-creative-playground-extra-large-june-1-2026-4-pm-cest/253907/197)
- [New Bambu Lab A2L 3D printer with cutting module and larger build space from 379 euros — 3druck.com](https://3druck.com/en/printers-and-products/new-3d-printer-bambu-lab-a2l-with-cutting-module-and-larger-build-space-from-379-euro-20157939/)
- [Bambu Lab A2L: How well can this 3D printer cut and print? — Notebookcheck](https://www.notebookcheck.net/Bambu-Lab-A2L-How-well-can-this-3D-printer-cut-and-print.1357202.0.html)
- [拓竹 3D 打印机 A2L 发布，2549 元起](https://www.toutiao.com/article/7646431582709924386/)
- [Bambu Lab X2D — PCMag 评测](https://uk.pcmag.com/3d-printers/165899/bambu-lab-x2d)
- [The Bambu X2D's Dual Nozzles Cut Waste and Save Time—With a Catch — Popular Mechanics](https://www.popularmechanics.com/technology/a71929682/bambu-x2d-3d-printer-tested/)
- [Bambu Lab X2D Combo review: Dual-nozzle 3D printer tested — Notebookcheck](https://www.notebookcheck.net/Bambu-Lab-X2D-Combo-review-Dual-nozzle-3D-printer-tested.1311491.0.html)
- [Bambu Lab X2D 3D printer review — TechRadar Pro](https://www.techradar.com/pro/bambu-lab-x2d-3d-printer-review)
- [New Bambu Lab X2D 3D printer adds nozzle-switching system — develop3d](https://develop3d.com/3d-printing/bambu-lab-x2d/)
- [Bambu Lab launches X2D dual-extrusion 3D printer — Engineering.com](https://www.engineering.com/bambu-lab-launches-x2d-dual-extrusion-3d-printer/)
- [拓竹 X2D 上手体验：36 小时打印测试揭示新旧之变](https://server.zhiding.cn/server/2026/0415/3184029.shtml)
- [Bambu Lab H2C: addio sprechi con la stampa multi-colore — Tom's Hardware IT 评测](https://www.tomshw.it/hardware/bambu-lab-h2c-addio-sprechi-con-la-stampa-multi-colore-test-recensione)
- [Bambu Lab H2C vs H2S: The next evolution in multi-material 3D printing — AzureFilm](https://azurefilm.com/blog/bambu-lab-h2c-vs-h2s-the-next-evolution-in-multi-material-3d-printing/)
- [Bambu Lab Reveals Vortek Automatic Hotend Changing System — 3D Printing Industry](https://3dprintingindustry.com/news/bambu-lab-reveals-vortek-automatic-hotend-changing-system-243620/)
- [Bambu Lab Vortek Upgrade Kit: Is It Worth Upgrading Your H2D or H2S to the H2C? — ADP Industries](https://www.adpindustries.com/blog/bambu-lab-vortek-upgrade-kit-guide/)
- [拓竹 H2C 发布后的口碑分析：技术创新与用户信任之间的平衡难题](https://www.bilibili.com/opus/1137986782351065093)
- [Bambu Lab P2S 官方 FAQ（多色上限与 AMS 配置）](https://bambulab.com/zh/p2s/faq)
- [The Ultimate Guide to Connecting Multiple Bambu Lab AMS Units Across Printer Models — MatterHackers](https://www.matterhackers.com/about/the-ultimate-bambu-lab-ams-guide)
- [Bambu Lab P2S 规格（DynaSense 伺服挤出 + 涡流传感器 + 2 TOPS NPU）— WOL3D 经销商规格页](https://wol3d.com/product/bambu-lab-p2s-3d-printer/)
- [Bambu Lab's 4th Anniversary Sale: What's Actually Discounted — 3DBite](https://3dbite.com/bambu-lab-4th-anniversary-sale-2026-prices/)
- [Which Bambu Lab Printer Is Right for You? A 2026 Buyer's Guide — PrintPal](https://blog.printpal.io/which-bambu-lab-printer-is-right-for-you-a-2026-buyers-guide/)
- [Imprimante Bambu Lab : guide complet de la gamme et prix en 2026 — make3dprinting](https://www.make3dprinting.com/post/imprimante-bambu)
- [All 8 Bambu Lab Models: Which One Should You Actually Buy? (Spring 2026)](https://note.com/central_wolf/n/n0d922181e839)
- [Bambu Lab P2S Combo $1099, A1 Combo $589, A1 Mini $299, H2C Combo $3199 — Ozbargain（澳元价格）](https://www.ozbargain.com.au/node/963155)
- [Setting the Record Straight on Cloud Access and Community — Bambu Lab 官方论坛](https://forum.bambulab.com/t/setting-the-record-straight-on-cloud-access-and-community/252164/142)
- [Bambu Lab vs the Community: How a 3D Printer Giant Turned Open Source Into a Toll Booth — abit.ee](https://abit.ee/en/soft/3d-print/bambu-lab-orcaslicer-3d-printing-open-source-drm-agpl-right-to-repair-bambu-connect-en)
- [Bambu Lab at the Heart of Controversy: An Update that Divides the User Community — 3Dnatives](https://www.3dnatives.com/en/bambu-lab-at-the-heart-of-a-controversy-an-update-that-divides-the-user-community-220120255/)
- [修复安全漏洞反遭舆论风暴，拓竹科技为何陷入开源纠纷？](https://www.sohu.com/a/1030800774_161795)
- [机智局｜拓竹风波背后：中国 3D 打印企业出海进入"深水区"](https://www.sohu.com/a/1032184318_121010226)
- [Firmware 01.08.05.00 - Authorization Control is here — Bambu Lab 官方论坛](https://forum.bambulab.com/t/firmware-01-08-05-00-authorization-control-is-here/152239/90)
- [3D Printer Market: CONTEXT reports 32 percent revenue increase in the first quarter of 2026 — 3druck.com](https://3druck.com/en/industry-2/3d-printer-market-context-reports-32-percent-revenue-increase-in-the-first-quarter-of-2026-25159962/)
- [AM Asia Watch: China Exported 2.46 Million 3D Printers in Four Months — 3DPrint.com](https://3dprint.com/326568/am-asia-watch-china-exported-2-46-million-3d-printers-in-four-months/)
- [深圳 3D 打印"四大龙头"如何崛起 — 21 世纪经济报道](https://www.21jingji.com/article/20260513/herald/88b5f07dc1f36e54ea0ccd86b53a46dc.html)
- [国内消费级 3D 打印龙头公司全景介绍](https://m.toutiao.com/article/7591377357940867636/)
- [Bambu Lab vs Creality vs Prusa: The Definitive 2026 Comparison — ADP Industries](https://www.adpindustries.com/blog/bambu-lab-vs-creality-vs-prusa-2026/)
- [Elegoo Centauri Carbon 2026: Specs, Price, Verdict — printara3d](https://printara3d.com/elegoo-centauri-carbon-2026-specs-price-verdict/)
- [Best 3D Printers Under $500 in 2026: Enclosed, Multicolor, and Easy-to-Use Picks — 3DPrintscape](https://3dprintscape.com/best-3d-printer-under-500)
- [O Fim de uma Era: Bambu Lab Descontinua a Série X1 — filamentos.pt](https://filamentos.pt/blogs/impressao3d/o-fim-de-uma-era-bambu-lab-descontinua-a-serie-x1)
- [The X1C is Gone—Meet the H2S, H2D, and H2C: Which Bambu Combo is Right for You? — Innoaddi](https://www.innoaddi.com/blogs/news/the-x1c-is-gone-meet-the-h2s-h2d-and-h2c-which-bambu-combo-is-right-for-you)
- [全球规模最大 3D 打印制造中心有望落地深圳，拓竹 1.412 亿拿地 — 凤凰网科技](https://tech.ifeng.com/c/8uXOUxae9Aq)
- [拓竹科技在深圳光明拿地，将建全球规模最大 3D 打印制造中心 — 南方网](https://www.nfnews.com/content/G3OANOvQor.html)
- [1.41 亿元！拓竹科技子公司深圳光明拿地，拟建智造总部 — 21 世纪经济报道](https://m.21jingji.com/article/20260630/herald/7b622d02064639b697d451d9bfedf73f_zaker.html)
- [拓竹要造 300 万台 3D 打印机，谁来买？— 界面新闻](https://www.jiemian.com/article/14823297.html)
- [Going to double down on my AMS 2 Pro — Bambu Lab 官方论坛](https://forum.bambulab.com/t/going-to-double-down-on-my-ams-2-pro/257272/7)
- [バンブーラボのアプリ完全ガイド【2026 年版】Handy・Studio・MakerWorld の違いと使い分け — SK 本舗](https://skhonpo.com/blogs/3dprinter-practice/bambu-lab-apps-guide-2026)
- [Bambu Handy — Google Play](https://play.google.com/store/apps/details?id=bbl.intl.bambulab.com&hl=us)

**R1 激光切割机（2026-09 更新新增）**

- [Big Job. Light Work. Bambu Lab Launches R1 — Bambu Lab 官方博客](https://blog.bambulab.com/big-job-light-work-bambu-lab-launches-r1/)
- [Material thickness measurement — Bambu Lab 官方 Wiki（测距激光限制与盲区出处）](https://wiki.bambulab.com/en/software/bambu-suite/manual/material-thickness-measurement)
- [Bambu Lab R1 官方规格短视频（20mm 单次切割口径）— TikTok @bambulab_official](https://www.tiktok.com/@bambulab_official/video/7688315596160716045)
- [拓竹发布消费级 CO₂激光切割机 R1，独家搭载自动光路校准功能 — 爱范儿 ifanr](https://www.ifanr.com/digest/1681563)
- [I tested the Bambu Lab R1 — it makes laser engraving surprisingly easy — TechRadar（曲面工作流实测出处）](https://www.techradar.com/pro/bambu-lab-r1-laser-cutter-and-engraver-review)
- [Bambu Lab Moves Beyond 3D Printing with R1 Laser Cutter — 3DPrint.com](https://3dprint.com/333248/bambu-lab-moves-beyond-3d-printing-with-r1-laser-cutter/)
- [Bambu Lab R1 vs xTool P3：aggressiver Preisangriff, aber kein technologisches Wunder — china-gadgets.de](https://www.china-gadgets.de/bambu-lab-r1-vs-xtool-p3-laser-vergleich/)
- [Bambu Lab R1 laser cutter gets full release — develop3d](https://develop3d.com/hardware/bambu-lab-r1-laser-cutter/)
- [Bambu Lab Unveils The R1, A 55W CO2 Laser Cutter Built For Home Workshops — Yahoo Tech](https://tech.yahoo.com/home/articles/bambu-lab-unveils-r1-55w-145939845.html)
- [Bambu R1 Laser Cutter – "Serious Capabilities Made Easier" — ToolGuyd](https://toolguyd.com/bambu-r1-laser-cutter-launch/)
- [Bambu Lab R1: CO2-Lasercutter kommt am 22. September 2026 — 3druck.com](https://3druck.com/diy/bambu-lab-r1-co2-lasercutter-kommt-am-22-september-2026-13163069/)
- [Big Job. Light Work - Bambu Lab Launches R1, A 55W CO₂ Laser Cutter & Engraver — PR Newswire（via Manila Times）](https://www.manilatimes.net/2026/09/22/tmt-newswire/pr-newswire/big-job-light-work-bambu-lab-launches-r1-a-55w-co-laser-cutter-engraver/2430639)
- [拓竹R1激光切割机正式发布 — 界面新闻](https://m.jiemian.com/article/15129593.html)

Community

- [Testers wanted for Bambu Lab R1! — r/lasercutting（官方招募帖，168 赞/601 评论）](https://www.reddit.com/r/lasercutting/comments/1wiqw3k/testers_wanted_for_bambu_lab_r1/)
- [I got to beta test Bambu Lab's first CO₂ laser: R1 — r/lasercutting](https://www.reddit.com/r/lasercutting/comments/1wnf1e7/i_got_to_beta_test_bambu_labs_first_co₂_laser_r1/)
- [What are your thoughts on Bambu R1? — r/lasercutting](https://www.reddit.com/r/lasercutting/comments/1wnvadc/what_are_your_thoughts_on_bambu_r1/)
- [Bambu Lab R1 Laser Cutter: Testing Its Limits — Adam Savage's Tested（YouTube）](https://www.youtube.com/watch?v=v6P-dX8FG7E)
- [The Bambu Lab R1 Is Not What I Expected — Severna Builds（YouTube）](https://www.youtube.com/watch?v=iairB8yEvmI)
- [Stratasys awarded $27.6M in damages in first of 2 cases against Bambu Lab — All3DP（经 Hacker News）](https://all3dp.com/6/stratasys-awarded-27-6-million-in-damages-in-first-of-two-cases-against-bambu-lab/)
