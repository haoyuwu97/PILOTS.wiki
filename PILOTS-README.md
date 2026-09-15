---
type: source-summary
up: "[[index_PILOTS]]"
source:
  - "https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/README.md"
  - "https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/CMakeLists.txt"
  - "https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/python/pyproject.toml"
---

# PILOTS README：定位与独立运行

PILOTS 是分子模拟轨迹分析程序，当前 README 将输入范围限定为 LAMMPS text dump，并可选读取 LAMMPS data 拓扑。

## 来源与贡献

来源为 haoyuwu97/PILOTS 的 README 和 CMakeLists.txt，固定到本次审查提交。README 的“high-performance”是项目定位，本次没有产生性能基准。

PILOTS 将轨迹读取、选择、拓扑、结果索引和可扩展 measure 分离。添加一个物理量通常只需新增并注册一个 measure，不应复制主循环。

## 构建与入口

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
./build/pilots --config path/to/config.ini --threads 8
./build/pilots --list-measures
./build/pilots --config path/to/config.ini --validate-config
```

这些是来源给出的使用方式；本次没有把这些命令全部运行通过。CMake 要求 C++20；OpenMP 默认尝试启用，找不到时有串行构建分支。Python `pilotsio` 是可选包装器，基础 dependencies 为空，pandas 是可选 extra。C++ CLI 本身不依赖 CHANNEL 或 AI 服务。

## 文档与版本边界

README 的 v1 是功能范围表述，CMake 项目版本为 0.1.0；不能把它们当作两次发布。文档站来源在 `docs/sphinx/source/`，本次读取源码文档而非另一次独立科学验证。

与 CHANNEL 的职责边界见[独立运行与 AI 归属](Standalone-And-AI-Architecture)，实际检查见[证据状态](Evidence-Status)。

## 来源

- [PILOTS/README.md](https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/README.md)
- [PILOTS/CMakeLists.txt](https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/CMakeLists.txt)
- [PILOTS/python/pyproject.toml](https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/python/pyproject.toml)

See also: [主页](Home_PILOTS), [索引](index_PILOTS).
