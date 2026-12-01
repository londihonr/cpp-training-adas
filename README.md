# C++ 企业软件开发实践（华为共建课程）实验作业

| 项目 | 内容 |
| --- | --- |
| 学号 | 2025150903029 |
| 姓名 | 刘敬浩 |
| 提交形式 | GitHub 仓库链接：<https://github.com/londihonr/cpp-training-adas> |
| 实验内容 | 实验1~实验4（4 次实验，5 个工程目录） |
| 测试情况 | 131 条 GoogleTest 用例全部通过 |

本仓库是课程四个实验（共 5 个工程目录）的完整实现，按实验顺序逐步演进：
同一个 ADAS `Executor` 组件从过程式代码重构为面向对象、再到函数式与面向泛型的设计。

> 说明：仓库只包含本人编写的代码、构建配置与测试；课程提供的《需求文档》《实验课件》
> 属于课程资料，未放入仓库，各 README 中的引用仅用于对照说明。

## 实验与目录

| 实验 | 目录 | 课件 | 主要任务 | 测试 |
| --- | --- | --- | --- | --- |
| 实验1 | `实验1-高质量编程基础/` | 实验1-高质量编程基础.pptx | 初始化/查询、M/L/R、批量执行 + 开发者测试 | 19 |
| 实验2 | `实验2-面向对象编程/` | 实验2-面向对象编程.pptx | 封装命令、`ICommand` 继承与多态、F 加速 | 25 |
| 实验3（上） | `实验3-1-面向对象编程/` | 实验3-1-面向对象编程.pptx | 抽离 `PoseHandler` 解耦循环依赖、表驱动 + STL/智能指针 | 21 |
| 实验3（下） | `实验3-2-面向函数式编程/` | 实验3-2-面向函数式编程.pptx | `std::function` 与 `operator()`、状态编码简化、B 倒车与 B/F 组合 | 20 |
| 实验4 | `综合实验/` | 实验4-综合实战.pptx | 泛型单体工厂、原子动作编排、TR 掉头、跑车/Bus 扩展 | 46 |

合计 **131 条测试用例，全部通过**（MinGW-w64 g++ 8.1 / C++17 / GoogleTest 1.12.1）。

## 演进脉络

| 阶段 | 指令分派方式 | 状态承载 | 新增能力 |
| --- | --- | --- | --- |
| 实验1 | `switch` 过程式分发 | `ExecutorImpl::pose` | M / L / R |
| 实验2 | `unique_ptr<ICommand>` 多态 | `ExecutorImpl::pose` + `fast` | F |
| 实验3-1 | 表驱动 `unordered_map<char, unique_ptr<ICommand>>` | `PoseHandler` | 无（纯重构，回归守护） |
| 实验3-2 | 表驱动 `unordered_map<char, std::function<...>>` | `PoseHandler`（`Point` + `Direction`） | B、B+F |
| 实验4 | 单体工厂 `CmderFactory` + 原子动作 `ActionGroup` | `PoseHandler` | TR、跑车、Bus |

## 构建与测试

每个实验目录都是独立可构建的工程，步骤相同：

```bat
:: Windows
script\build_and_run.bat
```

```bash
# Linux / macOS
bash script/build_and_run.sh
```

手动构建：

```bash
cmake -S . -B build -G "MinGW Makefiles"      # Linux/macOS 用 -G "Unix Makefiles"
cmake --build build -j 4
ctest --test-dir build --output-on-failure
```

约定：

- 每个实验目录都已附带课程提供的 GoogleTest 1.12.1（`tests/googletest`），拿到目录即可直接构建，无需额外准备。
  若删除该目录，`tests/CMakeLists.txt` 会自动回退到本机已安装的 `find_package(GTest)`。
- Windows 下 `mingw32-make` 无法解析含中文的工程路径（会报
  `No rule to make target .../实验1-.../src/Executor.cpp`），
  请按课件第 38 页在 ASCII 路径（如 `D:\workspace\cpp-training`）构建，或改用 Ninja / MSVC 生成器。
  仓库内代码已在该限制下验证通过。

## 每个实验目录的内容

```
<实验目录>/
├── CMakeLists.txt          # 顶层构建（C++17 + ctest）
├── README.md               # 本阶段任务、设计要点、测试清单
├── include/                # 对外接口（最小可见）
├── src/                    # 实现（按状态/动作/指令/工厂分层）
├── tests/                  # GoogleTest 用例 + PoseEq 辅助 + googletest（课程版本）
└── script/                 # build / build_and_run
```

## 提交记录

按课件“小步提交、每次一个独立变更”的要求分成 8 次提交：仓库初始化 → 实验1 → 实验2 →
实验3-1 → 实验3-2 → 综合实验 → 附带课程版 GoogleTest → 填写学号姓名（最终版）。

## 实验报告

`实验报告/` 目录按《标准实验报告模板》（电子科技大学）提供 4 份简短报告，封面与表单字段与模板一致：

| 文件 | 对应实验 | 主要内容 |
| --- | --- | --- |
| 实验报告/实验1-高质量编程基础-实验报告.docx | 实验1 | 需求1 的接口设计、正交分解测试（19 条） |
| 实验报告/实验2-面向对象编程-实验报告.docx | 实验2 | 封装/继承/多态重构、F 加速指令（25 条） |
| 实验报告/实验3-面向对象与函数式重构-实验报告.docx | 实验3 | PoseHandler 抽离与表驱动、函数对象改造、B 指令（21+20 条） |
| 实验报告/实验4-综合实战-实验报告.docx | 实验4 | 单体工厂、原子动作编排、TR 掉头、跑车/Bus 扩展（46 条） |