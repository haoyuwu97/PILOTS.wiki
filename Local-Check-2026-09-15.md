---
type: synthesis
up: "[[index_PILOTS]]"
source:
  - "https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/CMakeLists.txt"
  - "https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/include/pilots/util/Parse.hpp"
  - "https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/tests/configs/_out/results.json"
  - "https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/python/pilotsio/results.py"
---

# 本地检查记录 — 2026-09-15

本页记录实际执行的构建与 Python 检查，全部针对 PILOTS `8a76891531a342b61b041b243efec33166e9453f` 和 CHANNEL `5ebf04826429dcb0b543dde7c210afc4b69555f1`；不是 CRC 生产验证。

## 环境与构建

当前环境：macOS arm64，Apple Clang 15.0.0（clang-1500.3.9.4）。PATH 中未找到 cmake，因此使用 CMakeLists.txt 对应源文件集合做直接串行编译，未声称执行 CMake/CTest。

编译参数：`clang++ -std=c++20 -O0 -DPILOTS_HAS_OPENMP=0 -DPILOTS_VERSION_STR='"0.1.0"' -Iinclude`；输入为 src/main.cpp、src/Runner.cpp、src/LammpsDumpReader.cpp 和 src/measures/*.cpp（排除 template_measure.cpp）。源码未修改，输出指向工作临时目录。

**实际结果：编译器退出码 1，未生成可运行程序，因此未运行 C++ smoke tests。**

```text
include/pilots/util/Parse.hpp:49:14: error: call to deleted function 'from_chars'
auto res = std::from_chars(b, e, value);
```

该环境 libc++ 的浮点 from_chars 重载不可用；此结果限定于上述 Mac 工具链，不据此判断 CRC 编译器能否构建。没有为绕过失败而修改源码。

## Python 检查

通过 sys.path 加入两包 python 目录，成功导入 pilotsio.results 与 channelio.api，未安装 AI/ML 依赖。读取仓库已有 `tests/configs/_out/results.json`，再调用 PilotsResults.load_dataset_table('msd') 和 discover_pilots_kernels。结果如下：

```json
{
  "scope": "checked-in PILOTS fixture, not a newly executed MD analysis",
  "python_imports": "pilotsio and channelio imported without installing dependencies",
  "fixture_schema": "1.0",
  "fixture_measures": [
    "msd"
  ],
  "fixture_output_exists": false,
  "discovery": {
    "epsr_file": "",
    "ns_file": "",
    "rho_base_file": "",
    "omega_extra_file": "",
    "hi_file.Na": "",
    "delta_mu0_file.Na": "",
    "phi_ex_file.Na": ""
  },
  "fixture_load": "FileNotFoundError: stored absolute output path is not portable to this checkout"
}
```

MSD fixture 不是 kernel 数据集，所以此目录未发现 kernels 是预期的；重要边界是调用只返回空路径而未据此报告输入缺失。fixture 的数据读取失败由绝对路径导致。成功 import 不等于两个 C++ package 已独立运行验证。

参见[证据状态](Evidence-Status)、[结果协议](Results-And-Provenance)、[接口契约](PILOTS-CHANNEL-Interface)。

## 来源

- [PILOTS/CMakeLists.txt](https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/CMakeLists.txt)
- [PILOTS/include/pilots/util/Parse.hpp](https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/include/pilots/util/Parse.hpp)
- [PILOTS/tests/configs/_out/results.json](https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/tests/configs/_out/results.json)
- [PILOTS/python/pilotsio/results.py](https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/python/pilotsio/results.py)

See also: [主页](Home_PILOTS), [索引](index_PILOTS).
