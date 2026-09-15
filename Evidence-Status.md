---
type: synthesis
up: "[[index_PILOTS]]"
source:
  - "https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/CMakeLists.txt"
  - "https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/README.md"
---

# PILOTS 证据状态

本页为 2026-09-15 的源码入库与局部检查基线，区分用户要求、文档声明、实现事实和实测结果。

## 范围

- PILOTS 快照：`8a76891531a342b61b041b243efec33166e9453f`；CHANNEL 接口对照：`5ebf04826429dcb0b543dde7c210afc4b69555f1`。
- 已梳理 README、构建配置、架构/结果/流式/measure 文档、Runner、关键 measure 和 Python 接口；未审计所有物理公式或全部 measure。
- GitHub 现有源码与用户 2026-09-15 的架构要求是不同类型的来源；尚未公开或未纳入该快照的 AI 组件完成情况不能由本次审查判断。

| 能力 | 已见证据 | 本次结论 |
|---|---|---|
| 无 AI 的 CLI / Python 设计 | C++ core、可选纯 Python 包装器、空基础依赖 | 架构上独立；Python import 实际通过 |
| 本地 C++ 构建 | 实际编译日志 | 当前 Mac Clang 15 在浮点 from_chars 处失败 |
| Tests | CMake 注册五个测试，其中 partial-cover rejection 设置 WILL_FAIL | 未执行，不能计为通过 |
| 轨迹与选择 | Reader、Runner、MSD 的身份约束 | 静态已见；未做全面边界试验 |
| 插入/背景介电 | 实现、文档及 smoke 配置存在 | 非科学有效性验证；单位/参考态/误差仍需核验 |
| Checkpoint | Runner 框架存在，部分 measure 未保存状态 | 不能对所有分析保证恢复连续性 |
| FFT | FFTCorrelatorStubT6 抛出占位异常 | 未实现后端 |
| PILOTS→CHANNEL | CHANNEL 文件名发现与配置包装器 | 不是格式、单位和物理语义均验证的自动衔接 |
| CRC 性能、科学预测 | 本次无 CRC 或实验运行 | 未验证 |

## 优先后续

1. 在目标 CRC 编译器上建立可复现构建与现有测试结果；Mac 兼容性独立处理。
2. 先固定非 AI 的接口数据列、坐标、单位、参考态和显式缺失策略，防止静默回退常数。
3. 验证实际使用 measure 的重启连续性和误差估计，再部署 CRC 反馈。
4. 验收 PILOTS 独立、CHANNEL 独立、非 AI 串联，以及 CHANNEL 内可选 AI 的运行组合。

这些是根据当前审查列出的待办，尚未实施代码修复或 CRC 部署。

参见[检查记录](Local-Check-2026-09-15)、[架构约束](Standalone-And-AI-Architecture)、[接口契约](PILOTS-CHANNEL-Interface)、[实现地图](PILOTS-Code)、[插入与介电](Insertion-And-Dielectric)、[流式与重启](Streaming-And-Restart)。

## 来源

- [PILOTS/CMakeLists.txt](https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/CMakeLists.txt)
- [PILOTS/README.md](https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/README.md)

See also: [主页](Home_PILOTS), [索引](index_PILOTS).

关联阅读：[PILOTS-README](PILOTS-README)。
