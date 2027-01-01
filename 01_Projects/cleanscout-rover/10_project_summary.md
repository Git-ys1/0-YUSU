# CleanScout 重启阶段摘要

2027-01-01 C610 试验已独立编译，保持 ROS1 Dijkstra/TEB；仅显式 rotation_shim:=true 且 reverse_live 时启用。三场景隔离测试：去 B/回 A 首条为相反纯转、合成约 ±68° 后交还 TEB。正前 40 cm 仍有全局路径横偏 4.8 cm。未部署正式工作区、未发布、未发车。证据 OrangePi/docs/C-6.1.0_旋转过渡实验.md。

2027-01-01 C-6.0.8 已发正式 Release，远端 main 与 tag 一致 593a7dbd，基于 C607，仅 25 个车端与记录文件。板端 9 个关键文件一致。覆盖下面“尚未配对”旧状态：网页配对、去 A 和去 B 各一次均已成功并停稳，用户验收通过。证据：OrangePi/docs/C-6.0.8_网页导航控制.md、V 工作区 vue3/docs/CV-LAN-03_P3_V线交接报告.md。网页工作区和 V-3.0.4 在研 Agent 不在此次发布内；本地主分支另有未公开历史，不整支推送。

2026-12-31 LAN-03 P3 的 C 端与 Node 对照夹具已交接。常驻进程与 guard 上的远程目标保活分开；旧连接只读。尚无正式配对或网页实车验证。见 OrangePi/docs/CV-LAN-03_P3_V线开工单.md。

2026-12-31 C-6.0.7 已正式发布 cad8f131，启动文件与现场一致。C/V 未完成工作保留在本机；发布物不含网页写控制。证据：GitHub Release、vue3/backend/src/navigation/live.js 与板端 tools/rover.sh。

2026-12-31 C607 候选：普通 rover 第四组不按 A/B 特调，往返 30.61/22.24 秒，现场确认无接触卡顿；短直线 32 cm 终点横偏约 4 cm，长直线未过验收。同目标热切换会污染对照，分开启动回放。Edge 局域网录包两结果通过，不是网页真车控制。

2026-12-31 现场续测：普通 rover 冷启动全局膨胀参数应写 global_costmap 父层并读回实际 inflation_layer；单命令 A→B→A 23.32/22.94 s 停稳。Edge 先到的静态 TF 待发标志要跨地图接收保留；板到 PC 只读快照修复后成功，非网页验收。

2026-12-31 C606 只读 Edge：C 端 PC 合成 v1、V 旧 Express 真实摘要鉴权分开验证；旧 ack 不等于实车地图上线。证据见 OrangePi/docs/C-6.0.6_Edge.md。

## Memory Routing Audit

| Candidate Lesson | Route | Target File | Action | Evidence |
|---|---|---|---|---|
| C610 朝向交接与静态首轨迹证据只适用于本车配置和录包 | project-only | 10_project_summary.md | kept | tests/planner_replay.py --shim |
| C608 网页实机记录和 C61 运动基线仅适用本项目 | project-only | 10_project_summary.md | kept | 发布记录与 trial4.bag |
| LAN-03 控制契约仅适用于此项目 | project-only | 10_project_summary.md | kept | control_peer.mjs 与 noetic_control.py |
| C607 发布与 V302 只读限制仅适用本项目版本 | project-only | 10_project_summary.md | kept | cad8f131 与 navigation-live.test.mjs |
| 第四组实车与跨方向只读规划 | project-only | 10_project_summary.md | kept | OrangePi/docs/C-6.0.7_桌边与直线验证.md |
| C/V v1 只读与旧摘要分离，仅适用本仓库契约 | project-only | 10_project_summary.md | kept | test/express.mjs |
| 冷启动参数、单轮往返与真实静态 TF 顺序 | project-only | 10_project_summary.md | kept | OrangePi/docs/C-6.0.6_AB.md 与 C-6.0.6_Edge.md |
| 归位多转、网页验收 | deferred | 06_todo_next.md | pending | 独立接收端不等于网页 |

C-6.0.6 实车候选已双向各跑通一次，未发布。导航迁至 OrangePi/catkin_ws，实测及复核见 OrangePi/docs/C-6.0.6_AB.md 与 06 最新记录。Memory Routing Audit：板端参数、地图和单次验证限本项目，不提升全局。

最新：[C-6.0.5 已发布](https://github.com/Git-ys1/CleanScout_rover/releases/tag/C-6.0.5)，标签 47e8b580。rover 默认带受保护倒车，点位 go 与 SSH cancel 可用，已核验独立 ROS 转发和取消，未做目标实跑，C606 巡逻、C607 联调见 06。下文开发状态为早期记录。

C605 后续新增 rover pose/mark/points/locate/detour 和一次启动定位，倒车先停再给重规划时间，见 06 最新条目。左右 GIF 是同包重算，非双实跑。

C-6.0.5 开发版：实车导航仅调整反馈侧转角系数。三档 18 段拟合得 0.23885，采用 0.239，6 段新样本与激光平均绝对差 0.166°。斜向两段定位跟得上但停车会多转约 10°，见[当前断点与证据](06_todo_next.md)。

C-6.0.4 [已发布 3e4a69b1](https://github.com/Git-ys1/CleanScout_rover/releases/tag/C-6.0.4)，答辩与可行性附件同步于 7bdcdcf5。AMCL 随行概率评分，两段同包回放平均贴图率 +26.1/+16.3 个百分点，P10 +38.3/+35.4；新版 B 段实车 14.4 秒内更新 31 次并到达。不是地面精度。停车补测 2 次，前进上限 0.20 m/s；普通入口仍禁倒车，360° 试验档保留方向性检查。未验收无人多圈；[下一步分速度标定与定点需求](06_todo_next.md)。

C-6.0.3（2026-12-28，已发布 50f8e572）：香橙派本地 Noetic 架空验证通过，操作者已落地跑通导航。半视野下有手动校准和连续超时，实时性与精度未验收。先看[当前断点](06_todo_next.md)及仓库 Raspberrypi/docs/C-6.0.3_单机导航实测与自动纠偏调研.md。以下版本状态为历史记录。

C-6.0.2：香橙派单机 Noetic，ROS 回环，NoMachine 调试。Raspberrypi/catkin_ws 同步至 ~/cleanscout_rover；run_rover.sh nav 或 mapping 为当前入口，雷达、只读底盘、TF、RViz、规划服务、原地建图和回载已验。树莓派保留回退，行驶和线上联调未验。以 [当前断点](06_todo_next.md) 为准。

## Most Important Things

8. C-6.0.3 无参实车入口已安装，桌面终端 rover，Ctrl+C，rover stop。实车模式不自动发目标，桌面不发车。单板板端静态验证与后续研究边界见[接手页](06_todo_next.md)。

7. 2026-12-27 更新：香橙派同一 Type-C 改用车载降压板并重启后，A3 单雷达通过，非 ROS 和 ROS 都可运行。[负责人提出的控制变量实验与适配器调查](C-6.0.2_A3_power_path.md)；[当前断点](06_todo_next.md)。下文未通过记录均为早期窗口。

6. 2026-12-27：接手先看 [当前断点](06_todo_next.md)。GPIO 全拔后 A3 已重新枚举，但最终换到另一控制器；别名缺失与按身份直查无应答是两个问题。未通过实物验收。跨项目沿用 [整机排障方法](../../04_Runbooks/embedded-fault-isolation.md)，不照搬本车参数。

5. C-6.0.2 静态联调：香橙派同型号 CH340 与 CP2102 的 tty 编号会变，依物理口和型号固定 clbarm、clbbase、clblidar。只读 RF1 10.04 Hz、odom 29.90 Hz、odom→base_link→laser 和无 HDMI RViz 通过；原版和当前 SDK 在设备信息查询均超时，尚无扫描，不能据此断定雷达损坏。见 Raspberrypi/catkin_ws/C-6.0.2.md、板端 odom-integrated.log、a3-no-camera-replug.log。
   交叉实测：同一 A3 在树莓派有 INFO/HEALTH 和约 7.1 Hz 扫描。香橙派仅接 A3，原始串口、libusb 无应答；默认 PWM 660 限时测试现场未转，USB 逻辑复位后官方入口仍超时。未实测电压，勿归因为供电。见 docs/05_测试与验收/VERIFY/C-6.0.2_WorkBuddy_A3_diagnosis.md。

1. C-6.0.0 在基线 02a29e57 上重整，GitHub Release 已核对指向 b03c721d，三端硬件和 Web 分开维护。交付包 238 项合入，来源及例外见 docs/06_版本记录/C-6.0.0_合并记录.md。
2. 板上不是交付包的镜像。2026-12-26 B 重启后复查 249 项中有 35 项内容不同，另 35 项路径未见；8 份取回的关键源码与三方清单一致。板端标定不直接覆写，语音服务运行不能证明识别可用。证据见 archive/local/来件 下的复查报告。
3. 用户否决 ROS2。后续从 Raspberrypi/catkin_ws 迁移 Noetic 到独立工作区，保留原控制协议与安全门；既有飞行工程不动。启动前核实串口和 GPIO。见 Raspberrypi/README.md 及本次用户决策。

4. 单板运行 PC 导航与本地 YOLO 为待验证方向。C-4.1.4 记录粒子从 1000–6000 降为 500–2500，60 束；仓库无 8000 上限佐证。见 Raspberrypi/releases/C-4.1.4 与 OrangePi/rk3588_ai/RESTORE_REPORT.md 第 312、325 行。尚无两者同机并发实测。

## Memory Routing Audit

2026-12-30 C605 正式版：project-only → 06/10，依据 Release 47e8b580、板端隔离转发；NoMachine 原因 deferred，缺少同步现场证据。

2026-12-30：C605 位姿、对照、保护边界只路由本项目 06/10，证据为 Raspberrypi/docs 的 C605 记录，不晋升全局。

| Candidate Lesson | Route | Target File | Action | Evidence |
| --- | --- | --- | --- | --- |
| 本车反馈系数与停车过冲分开验证 | project-only | 06_todo_next.md | updated | C-6.0.5_km.csv 及 v2.bag；系数依赖车体、负载与轮地接触，不跨项目复用 |
| 407 实车随行 AMCL 概率评分优于本车原评分，轮速转角偏差待外部验证 | project-only | 06_todo_next.md | updated | 两路实车同包回放；仅限本车两条路径，不将参数泛化 |
| 贴图与车轮积分分测，区分进程已加载与脚本已同步 | project-only | 06_todo_next.md | updated | 同车静止原地 43.6% → 79.8%；本车 407 地图隔离回放 26 请求 26 新位姿，非长线验收 |
| 单档低速起动失败先做同线序变速复测，不直接判定坏轮 | project-only | 06_todo_next.md | updated | C-6.0.4 架空提速四轮均转，落地直行和倒退均到达 |
| 不能把左后角度缺测等同正后有障碍；三帧聚合仍有持续缺口 | project-only | 06_todo_next.md | updated | 仅限该 A3 扫描与车体，90a3c486 实车斜后目标仍被拦截 |
| 360° A3 低速倒车需要同时检查速度门、最终驱动与路径朝向 | project-only | 06_todo_next.md | updated | 仅适用当前车体、雷达安装和 Noetic 参数；2026-12-29 板端 rosout、make_plan 和四轮回读 |
| 本机模型与商家 A1 尺寸不能混用；先查视野与连续可达性，再做物理夹持 | project-only | 06_todo_next.md | updated | 本机 URDF、当前配置与离线合成用例，实物待核 |
| C/V 共用唯一工作区和 main，按目录分工、错开发版，B 默认仅本地开发 | project-only | 06_todo_next.md | updated | 负责人更正、本地 V 线立项书第 2 节 |
| 固定桌面 my.rviz 与车端驱动门的导航入口只适用于本车 | project-only | 06_todo_next.md | updated | tools/rover.sh、板上解析与隔离 scope 测试 |
| 视场对照、Vizanti 及中继扩展尚未实测 | deferred | 06_todo_next.md | pending | Raspberrypi/docs/雷达视野与Vue3导航界面选型.md |
| C-6.0.3 实车导航可运行不表示按时控制；AMCL 更新与手动重置须分开 | project-only | 06_todo_next.md | updated | 用户落地反馈、10 条 WARN、drive_guard 与 Noetic 源码 |
| Noetic 1.17.3 边缘规划与传感器合流 | project-only | 06_todo_next.md | updated | 静态 TF 通过但首次规划崩溃，修复后验真实规划服务、地图更新和节点唯一性，不外推至其他版本 |
| 无相机、双 CH340 在位的独立雷达 ROS | project-only | 06_todo_next.md | updated | 401 帧无缺序；B 报告另指 RF1 无新鲜 VEL 导致静态 full 联动退出 |
| 双 CH340 别名通过不代表接线正确 | project-only | 06_todo_next.md | updated | 换口前 clbarm 有 VEL，换后 clbbase 正常；四路首测中 3-1 又重枚举，未发 PRAD |
| XSG-0505000HUS 铭牌、同型号报告与三组实测 | project-only | C-6.0.2_A3_power_path.md | written | 报告核对型号，实测仅证明本车工作组合 |
| 从成功侧移用一个条件，记录连带变量 | cross-project pattern | 04_Runbooks/embedded-fault-isolation.md、03_CrossProject/patterns.md、06_Maps/pitfall-map.md | updated | 换主机时漏记上游供电；同板移用成功侧供电并重启后，独立查询恢复 |
| 具体器件故障 | deferred | 06_todo_next.md | pending | 未测本体供电、线阻与瞬态，不凭无告警、铭牌或换源恢复判废 |
| 原树莓派降压板供香橙派的单雷达组合 | project-only | 06_todo_next.md | updated | 同一独立查询恢复，SDK 346 圈，ROS 401/405 帧；未隔离重启或测得电压，不推广具体根因 |
| 现场拨档与桥片速率分开核验 | project-only | 06_todo_next.md | updated | 此转接板带电拨档未切换，重接后匹配双向拨档，已回 256000；清 DTR 后仅 FF 有 IN，桥片队列与 xHCI 事件均复核，不外推其他硬件 |
| 先比较竞争解释，再跨层实验并即时记录断点 | cross-project pattern | 03_CrossProject/patterns.md、04_Runbooks/embedded-fault-isolation.md、00_START_HERE_FOR_CODEX.md | written | 用户要求跨会话复用；CP2102 可控队列实验定位到接口边界 |
| 旁支故障与主症状独立复验 | cross-project pitfall | 03_CrossProject/pitfalls.md、06_Maps/pitfall-map.md | written | I²C 超时停止，A3 仍无应答；拔插后控制器也发生变化 |
| 本车端口与静态验收 | project-only | 10_project_summary.md | updated | 仅此车拓扑与 RK3588 无 HDMI 的 OGRE 1.9 组合，不能推广物理口或固定帧参数 |
| A3 本体未回包 | project-only | 06_todo_next.md | updated | B 补测 FF 两次成功、INFO/HEALTH 失败。四份 boot 备份与运行树比对无直接 USB 改动；语音重试时 USB 计数不增。需区分附件板应答与本体应答，实物验收仍未通过。 |
| 本仓交付边界 | project-only | README.md | updated | 924 项决策表只适用于本次交接 |
| 现场版本与语音状态 | project-only | 10_project_summary.md | kept | 仅为本车重启后抽查快照 |
| 迁移 Noetic | project-only | README.md | updated | 用户指定本车技术路线 |
| 无 PC 联合运行 | deferred | 06_todo_next.md | pending | 台架采样尚缺，不能用独立吞吐量代替联合负载 |

此为增量整理，整车历史复盘尚未完成，参见 [[06_todo_next]]。
