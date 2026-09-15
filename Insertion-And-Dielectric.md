---
type: concept
up: "[[index_PILOTS]]"
source:
  - "https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/src/measures/RegisterInsertionProfiles.cpp"
  - "https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/src/measures/RegisterDielectric.cpp"
  - "https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/docs/sphinx/source/measures-reference.rst"
  - "https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/tests/configs/insertion_smoke.ini"
---

# 插入热力学与背景介电 profiles

PILOTS 已有插入和介电分析源码，它们提供 CHANNEL 材料输入的候选观测量；下游映射仍需验证。

## Charge-off 插入

`accessibility_profile` 估计硬核可达比例 h = N_accessible/N_trial；`widom_profile` 用 −ln〈exp(−βΔU₀)〉/β 估计 charge-off 插入自由能。当前公开 soft backend 为 none 或 lj126，不能把它当作任意力场或带电完整化学势估计器。

`conditional_widom_profile` 分开输出硬核 h、可达域条件 Boltzmann 因子以及 full 因子。β 与 LJ 参数必须使用一致的能量单位；这些输入不会自动成为焦耳。

输出含 pooled 均值、跨帧 SEM、reservoir 相对量、mu_hard_rel/mu_cond_rel/mu_full_rel、identity residual 与粗细采样差异。跨帧 SEM 不等同于已处理时间自相关的独立采样误差。

## Reservoir 参考态的细节

源码分别对 h、full、conditional 的 reservoir bins 做归一化。绝对 pooled 因子按定义有 full=h×conditional；但空间平均一般不满足 mean(h×conditional)=mean(h)×mean(conditional)。因此分别归一化后的相对自由能是否仍满足目标分解，需要单独核验。当前 identity_residual 用的是绝对 pooled 因子，不能据其接近零就宣布相对参考态分解也通过。

CHANNEL q0 A 应避免重复计算硬可达项；q0 B 将 hard 纳入 full charge-off 并设 h=1。选择哪列、采用哪个 reservoir 锚点，必须由[接口契约](PILOTS-CHANNEL-Interface)固定。

## 介电的准确含义

`bulk_fragment_dielectric`、`slab_fragment_dielectric` 采用 fragment-internal dipole，表示 conduction-blocked 背景极化代理，不能直接称为导电电解质完整零频静态介电常数。

Slab 输出平行与垂直分量：ε_parallel=1+χ_parallel，ε_perp=1/(1−χ_perp)。`slab_bg_dielectric` 输出 TOTAL_BG 与物种贡献行；传入一维 CHANNEL 前，应明确选择与场方向一致的分量及背景组。源码在分母接近零时输出大幅值替代，输出为有限数不保证物理适用性。

参见[实现地图](PILOTS-Code)、[轨迹与选择](Trajectory-And-Selections)、[结果协议](Results-And-Provenance)、[证据状态](Evidence-Status)。

## 来源

- [PILOTS/src/measures/RegisterInsertionProfiles.cpp](https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/src/measures/RegisterInsertionProfiles.cpp)
- [PILOTS/src/measures/RegisterDielectric.cpp](https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/src/measures/RegisterDielectric.cpp)
- [PILOTS/docs/sphinx/source/measures-reference.rst](https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/docs/sphinx/source/measures-reference.rst)
- [PILOTS/tests/configs/insertion_smoke.ini](https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/tests/configs/insertion_smoke.ini)

See also: [主页](Home_PILOTS), [索引](index_PILOTS).
