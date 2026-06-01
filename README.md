# compiler-lab

这是一个面向编译原理课程实验的兼容增强版框架。它保留了原始实验仓库的 `make` / `submit` 语义，同时补上了更适合日常开发的 Gradle、IDEA、JUnit 和更完整的测试工作流。

## 项目定位

这个项目的目标不是替换原实验框架，而是在不破坏原提交方式的前提下，补齐下面几类能力：

- 保留原始 git trace 语义，避免和课程要求冲突
- 提供更适合 IDEA 使用的 Gradle 工作流
- 提供可维护的 JUnit 测试框架和更多测试集
- 让日常开发、调试和回归测试更顺手

## 更新记录

当前 README 描述的是第二版。相比第一版，第二版主要调整了测试体系；第一版相对课程原始框架的增强仍然保留。

- 第一版：在课程原始实验框架上补充 Gradle、IDEA 友好工作流、JUnit 测试和更多测试集
- 第二版：重构测试代码和测试集目录，改为按目录组织、按 case 自动发现的参数化测试

后文的使用说明都以当前版本为准。

## 相对课程原框架的改进

第一版相对课程原始实验框架，主要多了这几件事：

- `.gitignore` 从黑名单思路改成了白名单思路，减少误识别和额外维护
- 把原来 `Makefile` 里的核心能力迁移到了 Gradle，包括 ANTLR 生成、编译、运行、测试和 git trace 兼容逻辑
- 保留 `make` 路径，最终提交仍走原始课程流程
- 内置 JUnit 测试和更多测试集

如果你平时主要在 IDEA 里开发，这套工作流会比直接依赖 `make` 顺手很多；如果你只想严格照课程原流程走，也仍然可以继续用 `make`。

## 兼容性说明

日常开发可以使用 Gradle / IDEA，课程原始的 `Makefile` 和 `make submit` 仍然保留。Gradle 路径下也会写入和原框架兼容的 git trace，不会因为改用 Gradle 开发而绕过 trace 记录。

推荐的使用方式是：开发和调试时优先用 Gradle，最终提交时继续用 `make submit`。

## 快速开始

### 1. 克隆项目后先替换 `.git`

当前仓库里的 `.git` 追踪的是这个辅助框架本身，而不是课程实验原始仓库。为了让提交行为尽量和原实验一致，建议你在 clone 完项目后，先把 `.git` 替换成原始实验仓库里的 `.git`。

模板：

```bash
cd 当前 clone 下来的本框架目录
rm -rf .git
cp -r 课程原始实验仓库目录/.git ./
```

例如：

```bash
cd ~/codes/compilers/compilers-lab
rm -rf .git
cp -r ~/codes/compilers/Lab/.git ./
```

更稳妥的使用顺序是：

1. 先替换 `.git`
2. 再用 IDEA 打开项目

如果你已经在 IDEA 里打开了项目，再替换 `.git` 后建议直接重启 IDEA。

### 2. 修改 git trace 相关配置

先改 `Makefile.git`：

- `STUID = 你的学号`
- `STUNAME = 你的姓名`

再改 `build.gradle`：

- `studentId = '你的学号'`

原因很简单：

- `make` 路径用的是 `Makefile.git`
- Gradle 路径用的是 `build.gradle` 里的 `studentId`

如果两套流程你都要用，这两处都要同步。

### 3. 导入 Gradle 项目

如果 IDEA 没有自动识别 Gradle，可以按下面顺序处理：

1. 打开 `build.gradle`
2. 点击 `Load Gradle Changes` 或 `Import Gradle Project`
3. 如果没有提示，手动打开 `View -> Tool Windows -> Gradle`
4. 如果 Gradle 工具窗口里没有任务，点击刷新
5. 如果项目还没被识别成 Gradle 项目，在 `build.gradle` 上右键选择 `Link Gradle Project`

导入成功后，后面的 ANTLR 生成、编译、运行和测试都可以直接在 IDEA 里点任务。

## 日常开发流程

### 修改语法文件

主要改这两个文件：

- `src/main/antlr/SysY/SysYLexer.g4`
- `src/main/antlr/SysY/SysYParser.g4`

其中：

- `SysYLexer.g4` 放词法规则
- `SysYParser.g4` 放语法规则

文件里的 `@header { package SysY; }` 不要删。当前框架里的实验代码都在包内；如果 ANTLR 生成代码没有包声明，包内代码无法直接访问这些类。

### 生成 ANTLR 代码

在 IDEA 右侧的 `Gradle` 工具窗口里运行：

```text
Tasks -> build -> generateProjectGrammars
```

你也可以单独运行：

- `generateSysYSysYLexer`
- `generateSysYSysYParser`

`generateSysYSysYParser` 依赖 lexer 生成任务，所以单独运行 parser 任务时也会先生成 lexer。日常开发通常直接运行总入口更省心。

生成结果默认在：

```text
build/generated-src/antlr/main/
```

这些文件是生成产物，不要手改。

### 切换当前实验入口

统一入口在：

```text
src/main/java/Main.java
```

当前设计是通过注释切换实验阶段，例如：

- `SysYLexerHelper.lexicalAnalysis(args)` 对应 `lab1`
- `SysYParserHelper.handle(args)` 对应 `lab2`
- `TypeChecker.check(args)` 对应 `lab3`
- `LLVMIRHelper.handle(args)` 对应 `lab4`
- `RISCVHelper.handle(args)` 对应 `lab5`
- `OptHelper.handle(args)` 对应 `lab6`

也就是说，平时做哪一阶段实验，就把 `Main` 切到对应入口。

测试代码也会调用这些阶段入口。如果你改了入口类名、方法名，或者改了 `Main` 与各 lab 入口之间的绑定关系，记得同步调整对应测试。

### 运行主程序

不建议直接点 `Main` 左侧运行按钮，而是新增一个 IDEA 的 `Gradle` 运行配置：

1. 打开顶部运行配置，选择 `Edit Configurations`
2. 新建一个 `Gradle` 配置
3. `Tasks` 填 `run`
4. 在参数里填写 `-PappArgs=你的输入文件路径`

例如：

```text
-PappArgs=tests/test1.sysy
```

这个配置会自动先执行：

1. ANTLR 生成
2. `traceCompile`
3. 编译
4. 运行 `Main`

如果你要调试主程序，直接使用同一个配置点调试按钮即可。

### 运行测试

当前测试已经重构成了 JUnit 参数化测试框架。日常使用时主要分成两种场景。

#### 自动批量测试

如果你想跑某个 lab 或某个阶段下的全部样例，直接在 IDEA 里打开对应测试类，然后点击测试类左侧的运行按钮即可。

测试类会自动读取它对应的 `src/test/test-sets/...` 目录，并运行该目录下的全部 `.sy` 样例。调试测试时，也直接点测试类左侧的调试按钮。

#### 指定单个样例

如果你只想在某个测试类里跑一个样例，可以直接在 IDEA 里打开对应测试类，点击测试类左侧的运行按钮，然后在弹出的菜单中选择修改运行配置。接着在配置里的 VM options 中添加：

```text
-Dcase=样例文件名.sy
```

例如只跑 `test1.sy`：

```text
-Dcase=test1.sy
```

也就是说，你应该先选定测试类，再用 `-Dcase` 选择这个测试类目录里的某个样例。

命令行也可以做同样的事，但日常开发不需要优先使用命令行。例如：

```bash
./gradlew test --tests lab1.normal.SysYLexerNormalTest -Dcase=test1.sy
```

运行全部测试时可以直接执行：

```bash
./gradlew test
```

## 测试体系说明

### 基本约定

测试代码和测试数据是按同一套目录约定组织的：

- `src/test/java/`：测试代码
- `src/test/test-sets/`：测试输入和参考输出

测试类所在的包名会映射到 `test-sets` 下的同名目录。例如：

- `lab1.normal.SysYLexerNormalTest` 读取 `src/test/test-sets/lab1/normal/`
- `lab1.error.SysYLexerErrorTest` 读取 `src/test/test-sets/lab1/error/`
- `lab4.part1.LLVMIRPart1Test` 读取 `src/test/test-sets/lab4/part1/`
- `lab5.part2.RISCVPart3Test` 读取 `src/test/test-sets/lab5/part2/`

每个目录下的 `.sy` 文件都会被当作一个测试样例。测试运行时会根据输入文件名寻找同目录下的参考输出文件，例如：

- `test1.sy` 对应 `test1.out`、`test1.ll` 或 `test1.s`
- 具体后缀由对应 lab 的测试基类决定

### 新增测试样例

大多数情况下，新增测试不需要再写新的 `@Test` 方法，只需要：

1. 找到目标测试类对应的 `src/test/test-sets/...` 目录
2. 放入新的 `.sy` 输入文件
3. 在同一目录补上同名参考输出文件

测试框架会自动扫描 `.sy` 文件并生成参数化测试。

### 生成参考输出

`scripts/` 目录里放的是辅助生成参考输出的脚本，主要用于维护测试集：

- `scripts/llvm-gen.sh`：把 `.sy` 临时当作 C 源文件交给 `clang`，生成并规范化 `.ll` 参考输出
- `scripts/llvm-opt-gen.sh`：调用 `clang` 和 `opt` 生成优化后的 `.ll` 参考输出，需要先指定优化模式
- `scripts/riscv32-gen.sh`：调用 `riscv64-linux-gnu-gcc` 生成 RV32 汇编，并规范化 `.s` 参考输出

`llvm-opt-gen.sh` 支持的优化模式有：

- `constprop`：只做常量传播优化
- `unused`：常量传播和未使用变量消除
- `deadcode`：常量传播、未使用变量消除和死代码消除
- `all`：循环迭代执行前三类优化

对于 `llvm-opt-gen.sh`，输入 `.sy` 时生成同名 `.ll`，输入 `.ll` 时生成 `.opt.ll`。

例如：

```bash
bash scripts/llvm-gen.sh src/test/test-sets/lab4/test1.sy
bash scripts/llvm-opt-gen.sh constprop src/test/test-sets/lab6/part1/test1.sy
bash scripts/riscv32-gen.sh src/test/test-sets/lab5/test1.sy
```

这些脚本会在输入文件同目录生成对应的参考输出。它们只用于维护测试数据，不参与 `make submit` 的提交流程。

### 过滤单个样例

`-Dcase=...` 只按文件名过滤当前测试类对应目录下的样例。因此使用时先选定测试类，再填写这个目录里的 `.sy` 文件名即可。

例如你正在运行 `lab1.normal.SysYLexerNormalTest`，并设置：

```text
-Dcase=test1.sy
```

那么实际只会运行 `src/test/test-sets/lab1/normal/test1.sy`。

## 项目结构

日常开发最相关的目录如下：

- `src/main/java/Main.java`
  - 统一程序入口，用来切换当前实验阶段
- `src/main/java/lab*/`
  - 各实验阶段的实现代码和辅助入口
- `src/main/antlr/SysY/`
  - ANTLR 语法文件
- `src/test/java/`
  - JUnit 测试代码
- `src/test/test-sets/`
  - 测试输入与参考输出
- `scripts/`
  - 维护测试集时使用的参考输出生成脚本
- `build.gradle`
  - Gradle 工作流、ANTLR 生成、trace 和测试配置
- `Makefile`
  - 与原实验兼容的 `make` 路径
- `Makefile.git`
  - 原实验风格的 git trace 配置

如果你在 IDEA 里开发，平时主要改的通常是：

- `src/main/antlr/SysY/*.g4`
- `src/main/java/**`

## Make 和 Gradle 怎么选

推荐这样理解：

- 想在 IDEA 里开发、调试、点按钮跑任务：优先用 Gradle
- 想走课程原始流程：继续用 `make`
- 想提交到 OJ：直接 `make submit`

当前项目里两条路都保留了，例如：

```bash
make run FILEPATH=tests/test1.sysy
make test
make submit
```

Gradle 路径则主要通过：

- IDEA 顶部的 `Gradle run` 配置运行主程序
- IDEA 左侧测试按钮或 `./gradlew test` 运行测试

## 注意事项

- 最终提交仍然建议用 `make submit`
- ANTLR 生成代码不要手改
- `lab4` 的测试依赖本机安装 `lli`
- `lab5` 的测试依赖仓库内的 `src/test/tools/rars.jar`

如果你只是想尽快进入开发状态，最短路径是：

1. 替换 `.git`
2. 改学号配置
3. 导入 Gradle
4. 切换 `Main.java` 到当前 lab
5. 运行 `generateProjectGrammars`
6. 开始写代码并跑测试
