---
type: concept
up: "[[index_PILOTS]]"
source:
  - "https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/src/LammpsDumpReader.cpp"
  - "https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/src/measures/RegisterMSD.cpp"
  - "https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/src/measures/MeasureCommon.hpp"
  - "https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/docs/sphinx/source/groups.rst"
  - "https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/docs/sphinx/source/measures-reference.rst"
---

# 轨迹、选择与分析坐标

PILOTS 先把 LAMMPS 帧转成统一表示，再让多个 measure 共享选择和几何信息。

## 输入和选择

README 声明支持 xu/yu/zu，或 x/y/z 加 ix/iy/iz 的展开坐标重建，以及 triclinic/PBC。它是本次源码审查的输入范围，不代表其他轨迹格式已支持或所有边界组合已测试。

`[groups]`、`[topo_groups]` 和组合表达式支持原子与拓扑筛选。动态组的大小统计会写入结果索引；MSD 等要求粒子身份一致的观测量不能任意使用变化的选择集合。

`general.dt` 必须为正；具体 lag axis、dump timestep stride 与物理时间单位需要同时记录。结果索引中的 `simulation_time` 不是自动换算到秒的保证。

## Slab 变换

`slab_align_recenter` 使用周期分数坐标中的 anchor 对齐；`halfcell_fold` 将周期 electrolyte/OMIEC/electrolyte 单元折成 reservoir-to-slab 半单元。插入和 profile 分析共用这一类坐标变换。

下游不能把 bin 序号、分数坐标、原始盒坐标和折叠后的长度坐标混用。向 CHANNEL 输出时需要明确原点、方向、单位和对应厚度；规则见[接口契约](PILOTS-CHANNEL-Interface)。

参见[实现地图](PILOTS-Code)、[插入与介电](Insertion-And-Dielectric)、[结果协议](Results-And-Provenance)。

## 来源

- [PILOTS/src/LammpsDumpReader.cpp](https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/src/LammpsDumpReader.cpp)
- [PILOTS/src/measures/RegisterMSD.cpp](https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/src/measures/RegisterMSD.cpp)
- [PILOTS/src/measures/MeasureCommon.hpp](https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/src/measures/MeasureCommon.hpp)
- [PILOTS/docs/sphinx/source/groups.rst](https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/docs/sphinx/source/groups.rst)
- [PILOTS/docs/sphinx/source/measures-reference.rst](https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/docs/sphinx/source/measures-reference.rst)

See also: [主页](Home_PILOTS), [索引](index_PILOTS).
