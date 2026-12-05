# Zed Zhuang / 庄欣瓒

芯片后端、物理设计与 EDA 自动化工程师。关注 Innovus 物理实现、时序收敛、签核协同，以及 Tcl / Python / Shell 流程工具。

## 个人简介

- 毕业于 **山东大学（SDU）** 集成电路学院，微电子科学与工程 本科。
- 曾经外包 **华为（Huawei）** 与 **联发科（MediaTek）**，从事数字后端物理设计。
- 具备 3 / 7 / 14 / 28nm 流片经验。
- 数字实现以 Innovus 为唯一平台，签核侧使用 PrimeTime / StarRC / RedHawk / Calibre。
- 持续把 LLM / Agent 引入后端流程：自建芯片后端领域 Agent「芯站」及配套结构化知识库。

> Graduated from Shandong University (SDU); previously worked at Huawei and MediaTek on digital backend physical design.

## 当前开源项目：芯站 Chip Station

**面向芯片后端物理设计、EDA 答疑与脚本验证的 Agent。**

| 项目信息 | 内容                                               |
| ---- | ------------------------------------------------ |
| 当前版本 | Agent **v2.0.4**；回归资产 **v1.4.0 / 43 例**          |
| 主要领域 | Innovus netlist → GDS、时序与 ECO、DRC/LVS、IR/EM、数模接口 |
| 脚本能力 | 高正确率答疑，内置大量知识库内容。<br />高可用性代码，内置可验证环境脚本          |
| 开源许可 | **MIT License**                                  |

### 功能简介

- 本地知识库与多路联网并行检索，关键命令进行版本和独立来源交叉验证。
- 内置理解层与澄清门禁，减少多轮任务中的对象误判和上下文锚定。
- 提供便携 Tcl 8.6.18 获取器及统一脚本自检工具。
- 使用 `PASS_LOCAL` / `FAIL` / `BLOCKED_EDA` 明确区分本地验证和 EDA 阻塞。
- 注释集中在文件头或完整模块之前，避免打断 Tcl/Innovus 命令序列。

### 主要更新

1. 恢复并强化需求理解、话题切换和歧义澄清规则。
2. 补回官方资料与独立来源的并行检索和交叉验证。
3. 新增关键命令/API 的来源映射与实测状态记录。
4. 新增 Windows x64 便携 Tcl、验证工具和固定测试样例。
5. 收紧注释位置，降低语法中断及新增 warning/error 的风险。

### 适用说明

适用于芯片数字后端、物理实现和 CAD/EDA 工程师。数字实现以 Innovus 为唯一平台；不覆盖前端 RTL/DV，不替代真实 EDA 环境下的签核结论。

当前本地脚本自检为 **PASS_LOCAL 10/10**；43 例 Agent 行为回归尚未执行，真实 Innovus 验证为 **BLOCKED_EDA**。

### 关联链接

- [项目主页](https://github.com/zedXxz/chip_station)
- [完整分发包下载](https://github.com/zedXxz/chip_station/raw/main/dist/chip-station.zip)
- [安装与使用](https://github.com/zedXxz/chip_station#安装与使用)
- [完整更新说明](https://github.com/zedXxz/chip_station#主要更新)
- [验证状态与边界](https://github.com/zedXxz/chip_station#验证状态与边界)
- [MIT 许可证](https://github.com/zedXxz/chip_station/blob/main/LICENSE)

---

最近更新：2026-12-05。
