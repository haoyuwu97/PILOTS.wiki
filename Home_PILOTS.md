---
type: index
up: "[[index_PILOTS]]"
---

# PILOTS

PILOTS 是独立的分子轨迹与物理观测量分析 package；与 CHANNEL 通过明确的数据协议衔接。AI 相关组件归 CHANNEL，两个 package 均以无 AI 独立运行为架构要求。

先看[证据状态](Evidence-Status)：本次完成源码梳理与局部检查，Mac 构建失败和接口差距均已记录，未宣称 CRC 或端到端验证通过。

## Categories

### Source summaries

- [PILOTS-README](PILOTS-README) — 项目定位、构建入口与独立运行。
- [PILOTS-Code](PILOTS-Code) — 核心实现地图与覆盖范围。

### Analysis and outputs

- [Trajectory-And-Selections](Trajectory-And-Selections) — 输入、选择和 slab 坐标。
- [Insertion-And-Dielectric](Insertion-And-Dielectric) — 插入热力学、背景介电及参考态。
- [Results-And-Provenance](Results-And-Provenance) — 结果协议与跨电脑可移植性。

### Architecture and integration

- [Standalone-And-AI-Architecture](Standalone-And-AI-Architecture) — 两包独立、AI 归 CHANNEL 的用户决定。
- [PILOTS-CHANNEL-Interface](PILOTS-CHANNEL-Interface) — 非 AI 衔接的数据协议与缺口。

### Evidence and verification

- [Evidence-Status](Evidence-Status) — 已实现、已检查与未验证事项。
- [Local-Check-2026-09-15](Local-Check-2026-09-15) — 本次 Mac 构建和 Python 检查的实际结果。

### Wiki conventions

- [SCHEMA_PILOTS](SCHEMA_PILOTS) — 维护规则。
- [Edge-Types](Edge-Types) — 关系词汇。
- [log_PILOTS](log_PILOTS) — 操作日志。


See also: [主页](Home_PILOTS), [索引](index_PILOTS).
