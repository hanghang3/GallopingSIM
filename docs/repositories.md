# GallopingSIM 仓库与版本管理

> **本地迁移与 GitHub 发布分开进行。** 下文描述 `migration/module-repos` 的布局。发布前，直接克隆 GitHub 上的 main 仍会得到旧版布局。

## 版本边界

主仓库负责集成。各级父仓库记录子仓库的精确提交号。开发者在模块内提交后，其他人检出的集成版本仍使用原来的提交。需要集成时，父仓库单独评审指针更新。修改公共接口时仍须验证所有使用方。

```text
GallopingSIM
├── HGFEM                 子模块
│   ├── Model             子模块
│   ├── ElementCalculator 子模块
│   ├── Task              子模块
│   └── Main              HGFEM 内的普通目录
├── Import                子模块
├── Export                子模块
├── Utility               子模块
├── TestData              子模块
├── ThirdParty            主仓库目录
├── Tests                 主仓库目录
└── docs                  主仓库目录
```

Import、Export 和 HGFEM 都直接检出到 GallopingSIM 下。每个子模块保存独立的提交历史。GitHub 上的仓库名使用同一前缀，检出后的层级由各级父仓库中的子模块路径决定。

| 路径 | 仓库名 | 维护内容 |
|---|---|---|
| 根目录 | GallopingSIM | 总体构建、设计文档、集成测试、ThirdParty 依赖清单 |
| HGFEM | GallopingSIM-HGFEM | 求解程序入口、模块依赖、计算核心集成 |
| HGFEM/Model | GallopingSIM-HGFEM-Model | 模型、Core/Types.h、模型单元测试 |
| HGFEM/ElementCalculator | GallopingSIM-HGFEM-ElementCalculator | 单元算法 |
| HGFEM/Task | GallopingSIM-HGFEM-Task | 求解任务，依赖 ElementCalculator |
| Import | GallopingSIM-Import | 模型输入 |
| Export | GallopingSIM-Export | 结果输出 |
| Utility | GallopingSIM-Utility | 公用工具 |
| TestData | GallopingSIM-TestData | 回归算例和参考数据 |

主仓库的 Tests 只放跨模块检查。模块自己的单元测试和实现一同维护。基础类型当前只被 Model 使用，等多个模块确实需要独立共享时再评估拆分。ThirdParty 目前只有占位文件，将来按具体依赖和许可选择管理方式。构建产物不属于任何源代码仓库。

## 首次迁移

迁移分支为 `migration/module-repos`。主仓库和 HGFEM 保留迁移前的 main。Import 沿用原提交。两层 .gitmodules 使用相对路径，要求远端仓库位于同一所有者下并按表中名称命名。

用 `git ls-tree HEAD` 和 `git -C HGFEM ls-tree HEAD` 核查已经提交的版本。模式为 `160000` 的条目应当分别有五条和三条。用 `git submodule status --recursive` 核对当前检出的八个子模块。

**首次发布前**，新增仓库只在本地存在。不要将引用未发布子提交的父提交先推送到 GitHub。切换回旧版时建议另建干净工作区，避免旧版的普通目录与新版的子模块目录相互覆盖。

1. 确认仓库归属、可见性和协作者访问权限。为六个新模块创建空仓库，不初始化 README。为每个模块单独配置 origin，检查后发布该模块的 main。
2. 确认 HGFEM 所引用的三个提交在各自远端可达，再发布 HGFEM 迁移分支。复核通过后发布主仓库迁移分支。旧版 main 保持可用，直到新检出验证通过。
3. 从 GitHub 在空目录递归检出迁移分支。执行主仓库 README 的构建和测试步骤，核对八个子模块提交，再依次合并 HGFEM、主仓库。若合并方式改变了 HGFEM 提交号，先更新主仓库指针。

## 日常检出与开发

以下命令用于迁移发布后的正常版本。在已发布的主分支上检出完整项目：

```powershell
git clone --recurse-submodules https://github.com/hanghang3/GallopingSIM.git
cd GallopingSIM
git submodule status --recursive
git status --short --ignore-submodules=none
```

已有工作区在更新前先检查各仓库的未提交修改。确认工作区干净后，在集成分支执行：

```powershell
git pull --ff-only
git submodule sync --recursive
git submodule update --init --recursive
```

常规构建使用父仓库锁定的提交。避免把 `git submodule update --remote` 放入日常构建，它会尝试跟随远端分支。子模块检出时通常处于分离 HEAD，修改前先从锁定版本建立工作分支。

### 示例：只开发 Model

在项目根目录执行下列命令。独立检出 Model 时将源码路径换为当前目录即可。

```powershell
git -C HGFEM/Model switch -c feature/model-validation
cmake -S HGFEM/Model -B build/model-only
cmake --build build/model-only --config Release
ctest --test-dir build/model-only -C Release --output-on-failure
```

单独构建 Task 时，默认使用同级的 ElementCalculator。若检出在其他位置，通过 CMake 参数 `-DELEMENT_CALCULATOR_DIR=<源码目录>` 指定。

### 示例：将已评审的 Model 版本集成到主项目

先确保 Model 的目标提交已经推送。分别在 HGFEM 和主仓库的集成工作分支操作。每层只暂存对应的版本指针，按顺序发布。

```powershell
# 在 HGFEM 中评审并提交 Model 指针
git -C HGFEM diff --submodule=log -- Model
git -C HGFEM add -- Model
git -C HGFEM commit -m "Update Model revision"
# 发布 HGFEM 的提交并完成集成测试后，再在主仓库更新 HGFEM 指针
git diff --submodule=log -- HGFEM
git add -- HGFEM
git commit -m "Update HGFEM revision"
```

主仓库不会保存子模块中尚未提交的文件。使用 `git submodule foreach --recursive 'git status --short --branch'` 排查各层工作区。发布时可用 `git push --recurse-submodules=check` 检查直接子模块的提交是否已发布，仍需从空目录验证整个依赖链及访问权限。
