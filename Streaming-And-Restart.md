---
type: concept
up: "[[index_PILOTS]]"
source:
  - "https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/src/Runner.cpp"
  - "https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/include/pilots/measures/IMeasure.hpp"
  - "https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/src/measures/RegisterInsertionProfiles.cpp"
  - "https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/src/measures/RegisterDielectric.cpp"
  - "https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/docs/sphinx/source/checkpoint-follow.rst"
---

# 流式分析与重启边界

PILOTS 的 Runner 有 follow、周期输出和 checkpoint 机制，实际恢复能力取决于各 measure 是否保存完整状态。

## 已有机制

`general.follow=true` 等待轨迹增长；flush 可按帧数或时间触发；`checkpoint_out` 与 `resume_from` 指定状态文件。Runner 保存偏移、帧序号与来源元数据，恢复时检查配置 hash、输入路径、mapping 与 topology 等一致性，再调用 measure.load_state。

## 当前审查发现

- `IMeasure::save_state/load_state` 默认空实现。当前 `RegisterInsertionProfiles.cpp` 的 AccessibilityProfileMeasure/WidomProfileMeasure，以及 `RegisterDielectric.cpp` 的三个 measure 类没有覆盖它们；其内部统计量不通过此接口保存。不能宣称这些分析在中断后能延续完整累积统计。
- Runner 仅在 resume 路径非空且文件存在时进入恢复分支。拼错或不存在的 resume 文件可能从头开始，本次是静态控制流结论，没有执行恢复故障试验。
- 部分 measure 在 on_start 时写初始输出，Runner 随后才恢复 checkpoint。对统计量未保存的 measure，需验证恢复是否覆盖旧输出及最终结果范围。

## CRC 验收门槛

对实际使用的每个 measure，比较同一小轨迹的连续运行与中断恢复结果，再允许它参与长作业自动恢复。follow/flush 仅有文件并不代表作业完成；反馈摘要应标明 running、partial、failed 或 completed，并保留处理区间。

参见[实现地图](PILOTS-Code)、[结果协议](Results-And-Provenance)、[证据状态](Evidence-Status)。

## 来源

- [PILOTS/src/Runner.cpp](https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/src/Runner.cpp)
- [PILOTS/include/pilots/measures/IMeasure.hpp](https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/include/pilots/measures/IMeasure.hpp)
- [PILOTS/src/measures/RegisterInsertionProfiles.cpp](https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/src/measures/RegisterInsertionProfiles.cpp)
- [PILOTS/src/measures/RegisterDielectric.cpp](https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/src/measures/RegisterDielectric.cpp)
- [PILOTS/docs/sphinx/source/checkpoint-follow.rst](https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/docs/sphinx/source/checkpoint-follow.rst)

See also: [主页](Home_PILOTS), [索引](index_PILOTS).
