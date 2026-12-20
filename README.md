<p align="center">
  <strong>简体中文</strong> &nbsp;·&nbsp; <a href="./README.en.md">English</a>
</p>

<p align="center">
  <img src="./docs/media/timing-bridge.webp" width="100%" alt="芯片布线铺满峡谷两岸，一座沿数字时钟方波起伏的长桥横跨谷底。">
</p>

<h1 align="center">Native EDA Agent</h1>

<p align="center">
  Agent 修改候选 RTL，宿主用固定的测试台、器件和时钟重新验收。
</p>

<p align="center">
  <a href="#先跑一次离线验证">离线试跑</a> &nbsp;·&nbsp; <a href="./docs/rtl-repair-2026-10-27.md">修复记录</a> &nbsp;·&nbsp; <a href="./docs/a7-eight-projects.md">A7 工程</a> &nbsp;·&nbsp; <a href="./docs/README.md">文档</a>
</p>

一个 4×4 包交换机刚把最后一个 beat 从 FIFO 弹出，下游却还没接收。此时释放输入端口，下一个包就可能被提前分给别的输出。这个错误在背压下才会暴露。

[这次修复](docs/rtl-repair-2026-10-27.md)中，宿主连续拒收了两版候选。最后，Agent 把释放时机移到真正的 LAST 握手，并调整了同周期释放和重新分配的顺序。原测试台走完 1,860 个包，工具随后完成综合、布局布线和 DRC。[通过的 RTL](projects/rtl-from-zero/repaired) 和 [验收数据](release/summary-rtl-repair.json) 都在仓库里。

## 先跑一次离线验证

在 Windows 上准备 Node.js 24、Python 3.13 和 PowerShell 7。在仓库根目录安装依赖。`setup:local` 会为本项目生成 Codex 和 Pi 的 MCP 配置，默认保留已有配置。

```powershell
npm ci --ignore-scripts
pwsh scripts/bootstrap-python.ps1
npm run setup:local
```

下面两条命令可分别运行，无需模型密钥、Vivado 或 FPGA 板卡。

```powershell
npm run verifier:plan -- examples/verification/counter.json
npm run verifier:demo
```

第一条预览 [计数器的验收计划](examples/verification/counter.json)。其中 `counter.v` 可以修改，计划会列出受保护的输入数量，并给出 4 轮、8 次调用的上限。第二条运行一个独立的[合成示例](scripts/demo-verifier-loop.mjs)。模拟的生成器第一轮就声称通过，宿主却从回执中读到了错误。第二轮修复后，输出中应出现以下字段。

```json
{
  "passed": true,
  "round_statuses": ["failed", "passed"],
  "original_rtl_preserved": true,
  "vivado_runs": 0
}
```

示例用替身模拟模型和 EDA 工具，实际执行任务管理、反馈、复验与交付。完整离线检查运行 `npm run validate:agent`。仓库默认关闭模型 API，接入提供商前请阅读[本机配置说明](docs/pi-provider-tuning.md)。

## 宿主怎样决定是否通过

```mermaid
flowchart TD
  U["Codex / Pi / CLI / 工作台"] --> T["固定输入、检查项和预算"]
  T --> P["Agent 分析与修复"]
  K["按失败原因检索规则和 SOP"] -.-> P
  P --> C["独立目录中的候选 RTL"]
  C --> V["宿主执行固定工作流"]
  V --> E["XSim / Vivado"]
  E --> R["回读功能、时序、布线和 DRC 报告"]
  R -->|失败证据与反馈| P
  R -->|通过| D["交付 RTL、报告和 delivery.json"]
  E -.-> L["执行轨迹与产物"]
  classDef default fill:transparent,stroke:#777,stroke-width:1px
  linkStyle default stroke:#888,stroke-width:1px
```

- **修改范围**　宿主保留原件，记录测试台、约束、器件、时钟和依赖。Agent 在候选目录修改指定 RTL。文件访问依赖工具策略，当前没有操作系统级沙箱。
- **验收依据**　宿主重读原始报告，分别判断仿真、时序、布线和规则检查。缺失的信息保留为未知。可接入 [NVIDIA ACE-RTL](docs/ace-rtl-adaptation.md) 反馈，在同一 Pi 会话里修复。
- **失败与恢复**　记录每轮输入、工具调用和失败原因。预算耗尽、输入变化或进展停滞时可以停止。恢复前重新检查输入和产物，从已记录的边界继续，累计使用的额度仍然有效。

[框架与源码](docs/framework-overview.md) · [任务生命周期](docs/agent-lifecycle.md) · [执行机制](docs/mechanisms.md) · [稳定性实测](docs/stability-2026-10-26.md)

## 在工作台查看工程

执行 `npm run workbench`，在本机打开 [127.0.0.1:4317](http://127.0.0.1:4317)。进入「工程资产」选中 RTL 行，预览差异并创建候选。回到会话查看固定计划和验证进度，完成后在「综合与实现」里对照时序、资源和原始报告。刚生成的候选会标为未验证。

![工作台中的 RTL 源码、工程文件和验证状态](docs/media/workbench-project.png)

工作台供本机单用户使用。重启可以重新查看任务和证据，中断的任务需要显式恢复。[工作台指南](docs/workbench-v08.md) · [完整工程示例](docs/workbench-visible-projects.md)

## 从离线检查到真实工具

```powershell
npm run knowledge -- "跨时钟总线一致性"
npm run sop -- fpga-timing-triage
npm run workflow -- plan examples/workflows/offline-review.json
npm run workflow -- run examples/workflows/offline-review.json
```

上面的示例只使用本地规则、操作步骤和前置检查。接入真实 FPGA 工程时，先按[工程索引](projects/README.md)准备固定版本的 RTL 依赖和本机许可，再把 `EDA_VIVADO_BIN` 指向 Vivado 的 `bin` 目录。已实跑的版本是 Vivado/XSim 2020.2。建议先读 [Counter 仿真](examples/workflows/counter-simulation.json)，再看 [AXI 互连的 OOC 实现](examples/workflows/axi-fabric-ooc.json)。

`workflow run` 和 `resume` 会按任务规格启动相应工具。物理优化工具 `eda_vivado_optimize` 的 `plan` 也会启动 Vivado。模拟电路支持用本机 LTspice 批处理和检查 RC 测量结果。[工具参考](docs/reference/tools.md)

## 怎样读实验结果

| 实验 | 仓库记录 | 适用范围 |
| --- | --- | --- |
| [AXI4 DMA 与包交换机](docs/rtl-repair-2026-10-27.md) | 首次验收 0/2，续修后 2/2 | 有诊断辅助，测试台和 XDC 固定，保留[早期失败](docs/from-zero-rtl-2026-10-27.md) |
| [A7-100T 工程](docs/a7-eight-projects.md) | 已有工程 8/8 通过 OOC 复跑，7/7 Pi 会话通过独立复核 | 复用已有设计，涵盖 SoC、DMA、UDP、AES、AXI、Ethernet、AES DMA SoC 与 FFT。上板仍需单独验证 |
| [24 道 RTL 题](docs/results.md) | 原协议 20/24，仅延长 watchdog 后同一批 RTL 为 23/24 | 测试可见，两种超时设置分别报告 |
| [离线软件检查](release/validation-rtl-repair.json) | 续修批次记录了 310 项通过 | 覆盖框架与协议，真实工具结果另列 |

[分类评测](docs/evaluation.md)保留不同任务的计分方式。[功能成绩](docs/results.md)还包括 CDC 告警、物理优化的实测收益、检索回归和 LTspice 案例。可用 `node scripts/results.mjs verify hard-projects-3` 核对一组[历史证据](results/catalog.json)。

## 继续阅读

- **写任务**　[知识与 SOP](docs/knowledge-and-sops.md) · [工作流示例](examples/workflows) · [工程复跑](projects/a7-validation/README.md)
- **读源码**　[仓库结构](docs/repository-layout.md) · [Agent 与执行轨迹](docs/agent-framework-and-traces.md) · [离线测试](tests) · [Windows CI](.github/workflows/validate.yml)
- **查版本**　[全部文档](docs/README.md) · [历史记录](docs/history/README.md) · [发布回执](release/README.md) · [更新日志](CHANGELOG.md)

[贡献指南](CONTRIBUTING.md) · [MIT 许可](LICENSE) · [第三方依赖与 IP](THIRD_PARTY_NOTICES.md)
