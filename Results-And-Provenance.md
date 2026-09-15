---
type: concept
up: "[[index_PILOTS]]"
source:
  - "https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/include/pilots/output/ResultsIndex.hpp"
  - "https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/python/pilotsio/results.py"
  - "https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/tests/configs/_out/results.json"
  - "https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/docs/sphinx/source/results-json.rst"
  - "https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/src/measures/RegisterDielectric.cpp"
---

# 结果索引与来源追踪

`results.json` 是 PILOTS 下游工具的机器可读入口，measure 数据另存为文本文件。

## 当前协议

源码定义 `schema_version=1.0`。索引包括 config/input/topology 的路径与指纹、mapping spec hash、组选择审计、处理帧统计、measure 参数与输出 columns；列单位可选，可能为空。它尚不能替代明确的 SI 单位与参考态转换协议。

帧审计包括 timestep 范围与间隔、粒子数范围和盒变化；resume 后 run.frame_stats 针对本次处理段，不自动代表所有历史帧。输入 hash 可能未计算，`hash_computed=false` 不能当作数据内容已校验。

## Python 与跨电脑搬运

`PilotsResults` 根据索引的 path 读取数据。相对路径基于 output_dir，绝对路径按原值使用。本次仓库自带 MSD fixture 的索引仍指向原作者环境的 `/mnt/data/...`，在当前 Mac 中读取数据触发 FileNotFoundError；索引本身可以解析。见[实际检查记录](Local-Check-2026-09-15)。

`load_dataset_table()` 将所有数据字段转成 float。`slab_bg_dielectric` 的 `kind` 列包含 TOTAL_BG/物种名称，这种混合类型表不能直接使用这个纯数值读取方法；这是根据读取函数与输出格式得到的静态兼容性结论，本次未运行该 measure。

## 对工作流的要求

CRC 反馈包应携带数据文件、可移植相对路径、两包代码版本、配置、单位、处理区间和作业状态。原始大轨迹可留在 CRC，记录位置和适当指纹。此处是接口与工作流要求，尚未部署 CRC 自动反馈脚本。

参见[实现地图](PILOTS-Code)、[轨迹与选择](Trajectory-And-Selections)、[流式与重启](Streaming-And-Restart)、[接口契约](PILOTS-CHANNEL-Interface)。

## 来源

- [PILOTS/include/pilots/output/ResultsIndex.hpp](https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/include/pilots/output/ResultsIndex.hpp)
- [PILOTS/python/pilotsio/results.py](https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/python/pilotsio/results.py)
- [PILOTS/tests/configs/_out/results.json](https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/tests/configs/_out/results.json)
- [PILOTS/docs/sphinx/source/results-json.rst](https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/docs/sphinx/source/results-json.rst)
- [PILOTS/src/measures/RegisterDielectric.cpp](https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/src/measures/RegisterDielectric.cpp)

See also: [主页](Home_PILOTS), [索引](index_PILOTS).

关联阅读：[Insertion-And-Dielectric](Insertion-And-Dielectric)。
