# GallopingSIM
Finite element software for galloping simulation

## 仓库结构

本项目正在迁移至两层 Git 子模块。请先阅读[仓库与版本管理](docs/repositories.md)，了解本地迁移状态、递归检出、独立构建和版本更新顺序。

## 当前示例

[Solution_main.cpp](HGFEM/Solution_main.cpp) 创建三节点、两段索的模型，打印校验后的节点连接与无应力长度。示例仅验证输入和拓扑，不计算平衡、位移或张力。

在项目根目录使用 PowerShell、CMake 3.28.3 或更高版本及 Visual Studio 2022 运行以下命令。

```powershell
cmake -S . -B build -DBUILD_TESTING=ON
cmake --build build --config Release
ctest --test-dir build -C Release --output-on-failure
.\bin\Release\Solution_main.exe
```

## 建模接口

1. 填充 [HGFEM::ModelInput](HGFEM/Model/Model.h) 的节点、材料、截面和索单元数组。坐标与无应力长度使用 m，弹性模量使用 Pa，密度使用 kg/m³，面积使用 m²。
2. 构造 `HGFEM::Model model(std::move(input))`。各类实体独立编号，允许 0 和非连续的 64 位无符号 ID。构建时检查重复编号、引用、有限性、正物性和长度。无效输入抛出 `std::invalid_argument`。
3. 通过 `model.Cables()` 遍历索单元。此时 `nodeI` 和 `nodeJ` 是 `model.Nodes()` 的连续数组下标，材料和截面同理。按外部 ID 查询可用 `model.NodeIndex(id)` 等方法，未知 ID 抛出 `std::out_of_range`。

模型测试见 [TestModel.cpp](HGFEM/Model/Tests/TestModel.cpp)，主仓库保留示例集成测试。关闭测试构建可传入 `-DBUILD_TESTING=OFF`。

## 设计文档

[GallopingSIM 长期架构设计（草案）](docs/architecture.md) · 核心数据、非线性求解、并行策略与分阶段验证
