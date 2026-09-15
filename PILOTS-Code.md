---
type: source-summary
up: "[[index_PILOTS]]"
source:
  - "https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/src/main.cpp"
  - "https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/src/Runner.cpp"
  - "https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/include/pilots/measures/IMeasure.hpp"
  - "https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/src/measures/RegisterMSD.cpp"
  - "https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/include/pilots/correlate/FFTCorrelatorStubT6.hpp"
---

# PILOTS 实现地图

本页将静态源码结构对应到使用入口，存在代码不等于物理模型或 HPC 性能已验证。

| 层 | 源码位置 | 本次确认的职责 |
|---|---|---|
| CLI | `src/main.cpp` | 解析 config、threads、list-measures、validate-config，异常返回非零 |
| Runner | `src/Runner.cpp` | 初始化输入与选择、实例化 measures、统一逐帧循环、flush/index/checkpoint |
| Reader | `src/LammpsDumpReader.cpp` | LAMMPS 文本解析、帧字段、边界与展开坐标 |
| Core / Selection | `include/pilots/core/`、`select/` | Frame/SystemContext、原子组、拓扑组、组合表达式 |
| Algorithms / SDK | `include/pilots/alg/`、`sdk/` | 图、邻居、统计、映射及 measure 访问接口 |
| Measures | `src/measures/Register*.cpp` | 注册 MSD、结构、输运、介电、插入等分析 |
| Result protocol | `include/pilots/output/ResultsIndex.hpp` | 输出文件、列、参数、指纹和审计 |
| Python | `python/pilotsio/` | 配置生成、subprocess 启动和结果读取 |

`IMeasure` 的核心生命周期为 on_start → on_frame → finalize；flush_partial/save_state/load_state 是可选虚函数，后两者默认空实现。因此不能从 Runner 支持 checkpoint 推断所有 measure 都能恢复统计状态，见[流式与重启](Streaming-And-Restart)。

## 明确的实现边界

- `FFTCorrelatorStubT6` 的 start/push/finalize 抛出“stub”异常；它是占位接口，不能列为已实现 FFT 后端。
- `RegisterMSD.cpp` 要求静态、身份一致的选择；非 follow 的 exact 模式可通过 `resolve_exact_frame_end` 解析有效结束帧，不能只看 MSD 构造函数就认定默认 frame_end=-1 必然失败。
- 本次重点阅读 Runner、读取/输出接口、MSD 注册、插入与介电模块、Python 包装器；未逐项验证全部 measure 的数学与数值实现。

见[轨迹与选择](Trajectory-And-Selections)、[插入与介电](Insertion-And-Dielectric)、[结果协议](Results-And-Provenance)和[证据状态](Evidence-Status)。

## 来源

- [PILOTS/src/main.cpp](https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/src/main.cpp)
- [PILOTS/src/Runner.cpp](https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/src/Runner.cpp)
- [PILOTS/include/pilots/measures/IMeasure.hpp](https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/include/pilots/measures/IMeasure.hpp)
- [PILOTS/src/measures/RegisterMSD.cpp](https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/src/measures/RegisterMSD.cpp)
- [PILOTS/include/pilots/correlate/FFTCorrelatorStubT6.hpp](https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/include/pilots/correlate/FFTCorrelatorStubT6.hpp)

See also: [主页](Home_PILOTS), [索引](index_PILOTS).
