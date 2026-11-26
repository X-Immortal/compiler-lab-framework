# compiler-lab-framework

NJU 编译原理课程实验（`lab1`–`lab6`）的增强版开发框架：保留原仓库的 `Makefile`、git trace 与 `make submit` 提交流程，补上 Gradle / IDEA 支持、`lab1`–`lab6` 测试集以及参考输出生成脚本（个人完整实现归档见 [compiler-lab](https://github.com/X-Immortal/compiler-lab)）。

## 相比原仓库多了什么

- **Gradle + IDEA 开发支持**：直接用 IDEA 导入 `build.gradle` 即可开发和调试，ANTLR 代码生成（按 `Lexer -> Parser` 顺序）以及 `llvm4j`、`JUnit 5` 等依赖均由 Gradle 自动管理。
- **兼容课程 git trace**：用 Gradle 运行或跑测试时会自动触发 `traceCompile` / `traceTestCommit`，写入与原 `Makefile.git` 相同格式的 `> make` / `> test` 记录。
- **内置测试与参考输出脚本**：整理了 `lab1`–`lab6` 常用测试集（`src/test/test-sets/`），内置 `rars.jar` 执行 RISC-V 测试，并提供 `scripts/` 脚本自动生成 `.ll` / `.opt.ll` / `.s` 预期输出；往对应测试目录放入新的 `.sy` 和预期文件即可直接参与测试。
- **白名单 `.gitignore`**：原仓库仅用黑名单忽略 `/classes`、`/out` 等目录，一旦引入 Gradle / 测试 / 脚本就会被 `Makefile.git` 的 `git add -A` 全部提交；这里改成了仅放行课程提交所需文件的白名单，本地怎么扩展工具链都不会污染课程 Git 历史。

## 快速上手

### 1. 用课程原仓库的 `.git` 覆盖本仓库 `.git`

为了让提交历史与课程 OJ 要求一致，建议先替换 `.git` 再用 IDEA 打开（如果已经打开，替换后重启一次 IDEA）：

```bash
rm -rf .git
cp -r /path/to/origin-Lab/.git ./
```

### 2. 修改学号与姓名

只需修改 `Makefile.git` 中的 `STUID` 和 `STUNAME`（`build.gradle` 会自动从 `Makefile.git` 读取 `STUID`）：

```makefile
STUID = 你的学号
STUNAME = 你的姓名
```

### 3. 生成 ANTLR 代码

在 IDEA 中导入 Gradle 项目，或先在命令行生成词法/语法代码（输出在 `build/generated-src/antlr/main/`）：

```bash
./gradlew generateProjectGrammars
```

## 日常开发与提交

在 `src/main/java/Main.java` 中注释切换当前实验入口：

| 实验阶段 | 入口调用 | 对应文件 / 目录 |
| --- | --- | --- |
| `lab1` 词法分析 | `SysYLexerHelper.lexicalAnalysis(args)` | `src/main/antlr/SysY/SysYLexer.g4`、`src/main/java/lab1/` |
| `lab2` 语法分析 | `SysYParserHelper.handle(args)` | `src/main/antlr/SysY/SysYParser.g4`、`src/main/java/lab2/` |
| `lab3` 语义检查 | `TypeChecker.check(args)` | `src/main/java/lab3/` |
| `lab4` LLVM IR | `LLVMIRHelper.handle(args)` | `src/main/java/lab4/` |
| `lab5` RISC-V | `RISCVHelper.handle(args)` | `src/main/java/lab5/` |
| `lab6` IR 优化 | `OptHelper.handle(args)` | `src/main/java/lab6/` |

常用命令（也可直接在 IDEA 的 Gradle 面板或测试类左侧按钮运行/调试）：

```bash
# 运行 Main（会自动先生成 ANTLR 代码并记一条 trace）
./gradlew run -PappArgs=tests/test1.sysy

# 仅编译，不记 trace
./gradlew testClasses

# 走课程原始流程 / 最终打包提交
make run FILEPATH=tests/test1.sysy
make submit
```

## 运行与补充测试

`src/test/java/` 里的测试类按包名读取 `src/test/test-sets/` 下的同名子目录（例如 `lab1.normal.SysYLexerNormalTest` 对应 `src/test/test-sets/lab1/normal/`），自动配对 `.sy` 与同名的 `.out` / `.ll` / `.s` 预期输出。需要新增用例时，直接把 `.sy` 和预期输出放进对应目录即可。

```bash
# 跑某个测试类的全部样例
./gradlew test --tests lab1.normal.SysYLexerNormalTest

# 只跑该目录下的单个样例（IDEA 测试配置里也可在 VM options 加 -Dcase=...）
./gradlew test --tests lab1.normal.SysYLexerNormalTest -Dcase=test1.sy
```

用 `scripts/` 生成预期输出（输入同目录直接生成对应文件）：

```bash
bash scripts/llvm-gen.sh src/test/test-sets/lab4/test1.sy
bash scripts/llvm-opt-gen.sh <constprop|unused|deadcode|all> src/test/test-sets/lab6/part1/test1.sy
bash scripts/riscv32-gen.sh src/test/test-sets/lab5/test1.sy
```

> 环境要求：`lab4` / `lab6` 测试依赖本机安装 `lli`；`lab5` 测试依赖内置的 `src/test/tools/rars.jar`（Java 11+）；`riscv32-gen.sh` 依赖 `riscv64-linux-gnu-gcc`。

## 注意事项

- `SysYLexer.g4` 和 `SysYParser.g4` 顶部的 `@header { package SysY; }` 不要删，否则 `src/main/java/lab*/` 包内代码找不到生成的类。
- `build/generated-src/antlr/main/` 下是自动生成的源码，不要手动编辑。
- 本框架新增的 `scripts/` 和 `src/test/` 默认在本框架 `.gitignore` 白名单之外，不会影响 `make submit` 提交。
