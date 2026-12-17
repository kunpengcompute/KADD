# 安装指南

本指南说明 KADD SQL 注入检测引擎的安装步骤。前置：先获取KADD源码并解压/克隆到/opt/KADD（源码请参见 [KADD 开源仓库](https://gitcode.com/boostkit/KADD)）。

## KADD SQL简介

KADD SQL 是一个SQL注入检测工具，通过运行 `SQLi/build.sh` 一键构建。源码获取参见 [KADD 开源仓库](https://gitcode.com/boostkit/KADD)。

## 环境要求

### 硬件环境

建议预留充足的内存与磁盘空间（依赖包解压与多实例长稳Fuzz有明显容量开销）。

| 项目 | 已验证版本 |
|------|-----------|
| 处理器 | 鲲鹏920新型号（支持SVE） |
| 操作系统 | openEuler 24.03 LTS |

已验证平台为鲲鹏aarch64；x86等其他架构未验证（依赖包均为aarch64版本），不建议使用。可通过 `lscpu` 输出中的 `sve` 标志判断CPU是否支持SVE（SVE原生推理需CPU支持，不支持时自动回退ONNX Runtime推理）。

### 操作系统和软件要求

| 项目 | 要求 | 说明 |
|------|------|------|
| GCC | 10.3.1及以上 | 必选 |
| CMake | 3.16及以上 | 必选 |
| ONNX Runtime | 1.28.0及以上 | 必选 |
| cJSON | 1.7.19及以上 | 必选 |

可用以下命令验证当前版本：`gcc --version`、`cmake --version`、`python3 --version`。

## 环境配置与编译

以下操作需在/opt下创建目录并写入文件，通常需root或sudo（或对该目录有写权限的用户）。

说明：本节步骤5~6（编译运行demo）为快速验证，「构建指南」为完整构建，二者择一即可。

1. 下载ONNX Runtime预编译包（https 源，使用系统 CA 证书校验；若提示证书错误，请先安装或更新 ca-certificates 后重试）。

    ```bash
    mkdir -p /opt/KADD/SQLi/util/ && cd /opt/KADD/SQLi/util/
    wget https://github.com/microsoft/onnxruntime/releases/download/v1.28.0/onnxruntime-linux-aarch64-1.28.0.tgz
    ```

2. 解压ONNX Runtime。

    ```bash
    tar -xzf onnxruntime-linux-aarch64-1.28.0.tgz
    ```

3. 下载并安装cJSON。

    ```bash
    mkdir -p /opt/KADD/SQLi/util/cJSON && cd /opt/KADD/SQLi/util/
    wget https://github.com/DaveGamble/cJSON/archive/refs/tags/v1.7.19.zip -O cJSON-1.7.19.zip
    unzip cJSON-1.7.19.zip
    cp cJSON-1.7.19/cJSON.h cJSON-1.7.19/cJSON.c /opt/KADD/SQLi/util/cJSON/
    ```

4. 下载并安装Google Test。

    ```bash
    mkdir -p /opt/KADD/SQLi/util/gtest && cd /opt/KADD/SQLi/util/
    wget https://github.com/google/googletest/archive/refs/tags/release-1.12.1.tar.gz
    tar xzf release-1.12.1.tar.gz
    cp -rf googletest-release-1.12.1/googletest/include /opt/KADD/SQLi/util/gtest/
    cp -rf googletest-release-1.12.1/googletest/src /opt/KADD/SQLi/util/gtest/
    ```

5. 编译demo。demo程序源码位于 `/opt/KADD/SQLi/demo/` 目录，使用CMake编译。成功标志：demo目录下生成可执行文件（如kadd_sqli_demo），make无Error回显。

    ```bash
    mkdir -p /opt/KADD/SQLi/build && cd /opt/KADD/SQLi/build
    export ONNXRUNTIME_HOME=/opt/KADD/SQLi/util/onnxruntime-linux-aarch64-1.28.0  # 指向解压后的ONNX Runtime根目录（含lib/），必选；CMake配置期需读取
    export LD_LIBRARY_PATH=/opt/KADD/SQLi/build/src:$ONNXRUNTIME_HOME/lib:$LD_LIBRARY_PATH  # 仅当前会话有效；持久化可写入~/.bashrc或source kadd_env.sh，用echo $LD_LIBRARY_PATH验证
    cmake ..
    cmake --build .
    cd /opt/KADD/SQLi/build/demo
    ```

6. 运行demo。预期输出：打印解析后的配置项（如 DFA/ML 引擎各路径），确认配置加载正常；SQL 注入检测功能的验证见下文《构建指南》中的 kadd_sqli_demo 运行示例。

    ```bash
    ./kadd_config_demo  # 验证配置加载是否正常（输出解析后的配置项），区别于kadd_sqli_demo（验证检测功能）
    ```

## 构建指南

前置：需先完成「环境配置与编译」第1~4步（下载ONNX Runtime、cJSON、Google Test等依赖）。

### 根目录一键构建（推荐）

**适用场景**：构建所有特性（当前包含 SQLi，未来支持 PI（Prompt Injection，越狱文本检测）；当前版本不支持PI）

```bash
cd /opt/KADD
chmod +x build.sh && ./build.sh
```

**输出位置**：

- SQLi 库文件：`/opt/KADD/SQLi/build/src/`
- SQLi Demo：`/opt/KADD/SQLi/build/demo/`
- SQLi 测试：`/opt/KADD/SQLi/build/tests/`

**运行示例**（预期输出：打印各输入SQL注入概率，如[安全]/[攻击]判定）：

```bash
cd /opt/KADD/SQLi/build/demo
source ../kadd_env.sh   # 设置库搜索路径；模型密钥已在 ../config.json，demo 自动读取
./kadd_sqli_demo
```

### SQLi特性单独构建（生产部署）

1. 进入SQLi目录并执行一键构建。

    ```bash
    cd /opt/KADD/SQLi
    chmod +x build.sh && ./build.sh
    ```

以下方式任选其一：方式1一键构建（build.sh）；方式2手动构建（如需自定义，配置并编译工程）。

    ```bash
    mkdir -p /opt/KADD/SQLi/build && cd /opt/KADD/SQLi/build
    export ONNXRUNTIME_HOME=/opt/KADD/SQLi/util/onnxruntime-linux-aarch64-1.28.0
    cmake ..
    cmake --build .
    ```

### 单元测试构建（GCC编译）

1. 配置并编译单元测试工程。

    ```bash
    cd /opt/KADD/SQLi
    mkdir -p build_ut && cd build_ut
    export ONNXRUNTIME_HOME=/opt/KADD/SQLi/util/onnxruntime-linux-aarch64-1.28.0
    cmake -DENABLE_CODE_COVERAGE=ON ..
    cmake --build .
    ```

2. 运行测试。

    ```bash
    ctest --verbose
    ```

3. 生成单元测试覆盖率报告。报告生成在构建目录的 `coverage_html/` 下，用浏览器打开其中的 `index.html` 查看。

    ```bash
    make coverage  # 依赖lcov与genhtml（需预先安装lcov）
    ```

### Fuzz测试构建（Clang + libFuzzer）

需Clang、LibFuzzer及llvm-profdata/llvm-cov工具链。Clang/LLVM官方获取：[Clang 官网](https://clang.llvm.org) / [LLVM 官网](https://llvm.org)（LibFuzzer随Clang提供）。

#### 一键构建（长稳吞吐，推荐）

1. 按后端分别构建Fuzz测试工程。产物按后端分目录存放，两套可同时存在、互不覆盖；共用一个目录切换`SVE`会复用CMake缓存，既拖慢构建又容易跑错后端。

    ```bash
    cd /opt/KADD/SQLi
    ./build.sh fuzz            # SVE后端  → build_fuzz_sve/tests/kadd_fuzzer
    SVE=OFF ./build.sh fuzz    # SVE取值ON/OFF（默认ON），对应CMake -DENABLE_ARM_SVE；OFF→ONNX后端
    ```

2. 加载运行环境并运行Fuzz测试。

    ```bash
    cd /opt/KADD/SQLi/build_fuzz_sve/tests    # ONNX后端换成build_fuzz_onnx/tests
    source ../kadd_env.sh                     # 仅库搜索路径；模型密钥在 config.json，程序自动读取
    ./kadd_fuzzer -max_total_time=90          # 交互式验证建议加KADD_FUZZ_KEEP_STDOUT=1
    ```

    ![](../../public_sys-resources/icon-note.gif) **说明：**

    - Fuzzer初始化完成后默认把stdout/stderr重定向到`/dev/null`，3000万次长稳运行不产生刷屏日志。进度写入同目录的单行状态文件`kadd_fuzz_stat_<pid>.txt`（每10秒或每4096次迭代覆盖写，`-runs`跑满时写最终值）。状态文件各字段含义：
      - `pid`：进程ID；`iter`：迭代次数；`up_s`：运行时长（秒）；`init_s`：初始化耗时
      - `win_exec_s`/`all_exec_s`：不含初始化/含初始化的吞吐；`eq_ok`：等频模式标志
      - `api_calls`：接口调用总数；`api`：21个等频接口独立计数；`api_min`：单接口最小调用次数
    - `api_min>=30000000`即长稳达标（单接口口径）：`tools/fuzz_longrun.sh`会设置`KADD_FUZZ_EQUAL_RANDOM=1`，在完整随机fuzz之上每次迭代对21个可长跑开放接口各做1次真实随机调用（有效句柄+随机输入）；`win_exec_s`是不含初始化的稳态吞吐，libFuzzer的`stat::average_exec_per_sec`分母含初始化，不能用来判断快慢。
    - 需要日志时设置`KADD_FUZZ_KEEP_STDOUT=1`，复现`-artifact_prefix`目录下的崩溃样本同样用它（崩溃输入落盘不受静音影响）；`KADD_FUZZ_QUIET_STATS=1`连状态文件也不写；`KADD_FUZZ_STAT_FILE=<路径>`可指定状态文件位置，多路并行时给每路一个独立路径。
    - 21个可长跑接口的等频随机长稳请使用下方`tools/fuzz_longrun.sh`，不要手工用普通fuzz模式替代。

#### 长稳脚本构建（带覆盖率运行计数留存）

若要求长稳报告可点开函数查看每个开放接口的运行次数（约3000万次量级），使用`tools/fuzz_longrun.sh`一键完成。

- **并行与跑满策略**：默认32实例并行，按`-runs`跑满（含15%余量，不设时限），覆盖率插桩构建；结束后自动合并各实例profraw并生成HTML。
- **等频随机机制**：脚本自动设置`KADD_FUZZ_EQUAL_RANDOM=1`（等频随机长稳模式，取值0/1，脚本默认设为1）；selector、heavy与fault-inject等随机fuzz路径全部保留，另叠加21个可长跑开放接口（predict/batch/detect/tokenize/feature_dim类）的等频真实随机调用层。
- **豁免接口**：17个load/create/free生命周期接口因文件I/O、模型解析、ONNX会话创建或释放语义不适合千万次长跑而明确豁免，并在报告中单列原因。
- **覆盖率门槛**：每个C文件函数100%、行≥80%，未达标即报错退出。

```bash
cd /opt/KADD/SQLi
./tools/fuzz_longrun.sh            # SVE后端 → build_longrun_sve/
./tools/fuzz_longrun.sh onnx       # ONNX后端 → build_longrun_onnx/
```

| 产物 | 内容 |
|------|------|
| build_longrun_*/fuzz_report.txt | 长稳报告（21个等频接口独立调用次数、豁免接口清单、崩溃样本数、每实例状态） |
| build_longrun_*/lr.profdata | 各实例profraw合并后的覆盖率数据（含运行次数） |
| build_longrun_*/lr_coverage.txt | 覆盖率汇总文本 |
| build_longrun_*/lr_cov_html/index.html | 覆盖率HTML，点开函数所在行可见每个开放接口约3000万次运行计数 |
| build_longrun_*/longrun_*.tar.gz | 以上产物打包，便于回传留档 |

可用环境变量调整规模，例如`N=8 API_CALLS=1000000 ./tools/fuzz_longrun.sh`：

| 变量 | 含义 | 取值 | 默认值 |
|------|------|------|--------|
| N | 并行实例数 | 正整数 | 32 |
| API_CALLS | 单个等频接口目标调用次数 | 正整数 | 30000000（3000万） |

插桩构建比纯吞吐版（`./build.sh fuzz`）慢约10%~30%，但运行计数可留档。

#### 手工构建（覆盖率插桩）

1. 配置并编译Fuzz测试工程。

    ```bash
    cd /opt/KADD/SQLi
    mkdir -p build_fuzz && cd build_fuzz
    export ONNXRUNTIME_HOME=/opt/KADD/SQLi/util/onnxruntime-linux-aarch64-1.28.0
    cmake -DCMAKE_CXX_COMPILER=clang++ -DCMAKE_C_COMPILER=clang \
          -DENABLE_CODE_COVERAGE=ON ..
    cmake --build .
    ```

2. 运行Fuzz测试并生成覆盖率数据。

    - **运行时长**：测试时长上限为3小时（-runs=1000 跑满即提前结束）。
    - **AddressSanitizer策略**：Fuzz构建默认不叠加AddressSanitizer（长稳吞吐优先），无需`-detect_leaks=0`；若按`tests/CMakeLists.txt`注释手工改回`-fsanitize=fuzzer,address`排查内存问题，因ONNX Runtime存在已知泄漏，需再加`-detect_leaks=0`。
    - **语料目录告警**：不建议传语料库目录——`assets/fuzz_corpus/*.txt`首字节均为`#`(35)，会把分层selector聚集到35，使公共API、内部API、自由输入约84.8/12.1/3.1的比重失效。

    ```bash
    cd /opt/KADD/SQLi/build_fuzz/tests
    ./kadd_fuzzer -runs=1000 -max_total_time=10800 > /dev/null 2>&1  # -runs=1000为每次执行迭代数；-max_total_time=10800秒=3小时
    ```

3. 合并覆盖率数据。

    ```bash
    cd /opt/KADD/SQLi/build_fuzz/tests
    llvm-profdata merge -sparse default.profraw -o kadd.profdata
    ```

4. 查看覆盖率报告。

    ```bash
    llvm-cov report ./kadd_fuzzer -instr-profile=kadd.profdata \
        -ignore-filename-regex="tests/.*|include/.*|util/.*|cjson*"
    ```

5. 生成HTML格式覆盖率报告。

    ```bash
    llvm-cov show ./kadd_fuzzer -instr-profile=kadd.profdata \
        -format=html -o coverage_html \
        -ignore-filename-regex="tests/.*|include/.*|util/.*|cjson*"
    ```

### 编译选项速查表

| 选项 | 默认值 | 说明 | 使用场景 |
|------|--------|------|---------|
| -DCMAKE_BUILD_TYPE=Release | 空（未设置） | 发布构建（-O3 优化） | 生产部署 |
| -DKADD_OPTIMIZE=ON | ON | 额外优化选项（启用-O2与_FORTIFY_SOURCE=2，独立于CMAKE_BUILD_TYPE） | 性能测试 |
| -DENABLE_ARM_SVE=ON | ON | ARM SVE 加速（默认开启） | ARM 平台 |
| -DKADD_SVE_VECTOR_BITS=256 | 256 | 固定SVE向量位宽（128/256/512，空=自适应）；需与-DENABLE_ARM_SVE=ON配合，详见下文 | ARM SVE平台/覆盖率分析 |
| -DENABLE_CODE_COVERAGE=ON | OFF | 代码覆盖率 | 覆盖率分析 |
| -DBUILD_TESTS=ON | ON | 构建测试程序 | 测试构建 |
| -DCMAKE_CXX_COMPILER=clang++ | auto | 指定编译器 | Fuzz/覆盖 |
| -DCMAKE_C_COMPILER=clang | auto | 指定编译器 | Fuzz/覆盖 |

**关于`-DKADD_SVE_VECTOR_BITS`**：固定256时启用SVE256专用路径，并把不可达的VLA回退从编译中排除，使覆盖率报告中不出现其0%函数；须与`-DENABLE_ARM_SVE=ON`配合使用（SVE关闭时该选项无效）。

## 修订记录

| 文档版本 | 发布日期 | 修改说明 |
| -------- | -------- | -------- |
| 01 | 2026-12-30 | 第一次正式发布。 |
