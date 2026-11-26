# compiler-lab-framework

面向 NJU 编译原理课程实验（`lab1`–`lab6`）的兼容增强版开发框架：保留原实验的 `Makefile`、`Makefile.git` git trace 与 `make submit` 提交流程，在此基础上补齐 Gradle / IDEA 工程化支持、参数化 JUnit 5 测试体系与参考输出生成脚本（不含个人实验实现，完整实现归档见 [compiler-lab](https://github.com/X-Immortal/compiler-lab)）。

## 相对原框架的增强

- **Gradle + IDEA 工作流**：通过 `build.gradle` 接入 ANTLR 4（显式保证 `Lexer -> Parser` 生成顺序）、`llvm4j`、`JUnit 5` 与 `Guava`，告别手敲 `javac` / `java -jar`。
- **兼容课程 git trace**：Gradle 路径下通过 `traceCompile` / `traceTestCommit` 自动写入与 `Makefile.git` 相同格式的 `> make` / `> test` trace 提交，日常开发在 IDEA 中完成也不丢记录。
- **目录驱动的参数化 JUnit 测试**：测试类按包名自动扫描 `src/test/test-sets/` 下的 `.sy` 样例与参考输出，内置 `lab1`–`lab6` 测试集与 `src/test/tools/rars.jar`（RISC-V 模拟器），新增样例无需再写 `@Test` 模板代码。
- **自动生成参考输出**：提供 `scripts/` 下的 `llvm-gen.sh`、`llvm-opt-gen.sh`、`riscv32-gen.sh`，基于 `clang`、`opt` 和 `riscv64-linux-gnu-gcc` 一键生成并规范化 `.ll` / `.opt.ll` / `.s` 预期文件。
- **白名单式 `.gitignore`**：沿用白名单机制过滤构建产物与测试输出，保留纯净提交。

## 快速上手

### 1. 用课程原仓库的 `.git` 覆盖本仓库 `.git`

为保证提交历史与课程要求一致，建议先替换 `.git` 再用 IDEA 打开（若已打开请重启 IDEA）：

```bash
rm -rf .git
cp -r /path/to/origin-Lab/.git ./
```

### 2. 配置学号与姓名

同步修改以下两处：

- `Makefile.git`：`STUID`、`STUNAME`（供 `make` / `make submit` 使用）
- `build.gradle`：`studentId`（供 Gradle `traceCompile` / `traceTestCommit` 使用）

### 3. 导入 Gradle 并生成 ANTLR 代码

在 IDEA 中导入 `build.gradle` 后，运行一次 Gradle 任务生成词法/语法代码（输出位于 `build/generated-src/antlr/main/`）：

```bash
./gradlew generateProjectGrammars
```

## 日常开发与提交

在 `src/main/java/Main.java` 中切换当前实验阶段入口：

| 实验阶段 | 入口调用 | 语法 / 核心目录 |
| --- | --- | --- |
| `lab1` 词法分析 | `SysYLexerHelper.lexicalAnalysis(args)` | `src/main/antlr/SysY/SysYLexer.g4`、`src/main/java/lab1/` |
| `lab2` 语法分析 | `SysYParserHelper.handle(args)` | `src/main/antlr/SysY/SysYParser.g4`、`src/main/java/lab2/` |
| `lab3` 语义检查 | `TypeChecker.check(args)` | `src/main/java/lab3/` |
| `lab4` LLVM IR | `LLVMIRHelper.handle(args)` | `src/main/java/lab4/` |
| `lab5` RISC-V | `RISCVHelper.handle(args)` | `src/main/java/lab5/` |
| `lab6` IR 优化 | `OptHelper.handle(args)` | `src/main/java/lab6/` |

常用命令（也可直接在 IDEA 的 Gradle 面板或测试类左侧按钮运行/调试）：

```bash
# 运行 Main（自动触发 ANTLR 生成 + traceCompile）
./gradlew run -PappArgs=tests/test1.sysy

# 仅编译（不触发 trace 提交）
./gradlew testClasses

# 最终 OJ 提交仍走原生 Makefile 流程
make run FILEPATH=tests/test1.sysy
make submit
```

## 测试与脚本体系

`src/test/java/` 中的测试类与 `src/test/test-sets/` 按包路径一一映射（例如 `lab1.normal.SysYLexerNormalTest` 对应 `src/test/test-sets/lab1/normal/`）。测试基类会自动扫描对应目录下的全部 `.sy` 文件，并匹配同名的 `.out` / `.ll` / `.s` 参考输出。

```bash
# 运行某个测试类的全部样例
./gradlew test --tests lab1.normal.SysYLexerNormalTest

# 只跑该目录下指定单个样例（IDEA 测试配置里也可在 VM options 加 -Dcase=...）
./gradlew test --tests lab1.normal.SysYLexerNormalTest -Dcase=test1.sy
```

使用 `scripts/` 批量补充参考输出：

```bash
bash scripts/llvm-gen.sh src/test/test-sets/lab4/test1.sy
bash scripts/llvm-opt-gen.sh <constprop|unused|deadcode|all> src/test/test-sets/lab6/part1/test1.sy
bash scripts/riscv32-gen.sh src/test/test-sets/lab5/test1.sy
```

> 环境依赖：`lab4` / `lab6` 测试依赖本机安装 `lli`；`lab5` 测试直接调用仓库内的 `src/test/tools/rars.jar`（Java 11+）。

## 注意事项

- `SysYLexer.g4` 与 `SysYParser.g4` 顶部的 `@header { package SysY; }` 不可删除，否则 `src/main/java/lab*/` 包内代码无法引用生成的类。
- `build/generated-src/antlr/main/` 为自动生成产物，不要手动修改。
- 新增 `scripts/` 或 `src/test/` 文件不会打入 `make submit`（仅打包 `.git`，且受白名单 `.gitignore` 控制）。
