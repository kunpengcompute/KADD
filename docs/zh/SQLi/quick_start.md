# 快速入门

KADD提供SQL注入检测的demo示例，以及DFA（确定性有限自动机）表生成与模型训练的配套工具，可快速体验SQL注入检测。使用细节请参见《[用户指南](user_guide.md)》。

## 前提条件

请参见《[安装指南](installation_guide.md)》完成安装。

## Demo程序使用

KADD提供了6个demo程序，分别展示各个引擎的使用方法。

### 运行demo程序

运行前需设置库搜索路径。原生 `.krf`/`.kcn` 模型强制 HMAC-SHA256 认证：密钥已由 `build.sh` 写入 `build/config.json`，程序加载配置时自动读取，demo 无需手动注入；生产部署须用自有密钥（`openssl rand -hex 32`）重签模型。

推荐直接 source `build.sh` 生成的环境文件（仅设置库搜索路径，密钥从 config.json 自动读取）：

```bash
source /opt/KADD/SQLi/build/kadd_env.sh
```

如需手动配置或覆盖密钥，可单独 export（库路径 + 密钥，密钥优先级高于 config.json）：

```bash
export LD_LIBRARY_PATH=/opt/KADD/SQLi/build/src:/opt/KADD/SQLi/util/onnxruntime-linux-aarch64-1.28.0/lib:$LD_LIBRARY_PATH
export KADD_MODEL_HMAC_KEY=***   # 64 位十六进制；生产请用自有密钥
```

![说明图标](../../public_sys-resources/icon-note.gif) **说明：**

- 仓库自带模型用**公开开发密钥**签名（由公开短语派生、非机密），仅供构建/测试/功能体验。
- 未注入密钥时，原生模型会被拒绝加载并在stderr打印ERROR，随后回退ONNX（丢失SVE（ARM可扩展矢量扩展指令集）加速）；若`config.json`只配置了原生模型，或程序直接调用`kadd_rf_model_load()`/`kadd_cnn_model_load()`，则加载失败。
- 生产部署必须用自有密钥重新签名模型（见下文[模型训练](#模型训练)的签名步骤），并通过KMS或受限权限的env文件注入`KADD_MODEL_HMAC_KEY`。

#### SQL注入检测：kadd_sqli_demo

完整的SQL注入检测流程演示，支持ML（随机森林）和DL（CNN）两种推理模式。

```bash
cd /opt/KADD/SQLi/build/demo
./kadd_sqli_demo
```

##### 预期输出

```output
=== KADD SQL 注入检测引擎示例 ===

[1] 创建引擎...
✅ 引擎创建成功

[2] 检测测试:

输入: id=1' OR '1'='1
概率: 98.54% 🔴 危险

输入: id=123
概率: 0.02% ✅ 安全

输入: admin'--
概率: 97.86% 🔴 危险

输入: name=john
概率: 0.01% ✅ 安全

[3] 清理资源...
✅ 完成
```

上述概率数值为示例，实际输出取决于所加载的模型。

#### DFA分词引擎：kadd_dfa_demo

将字符串分词为Token索引序列。

```bash
cd /opt/KADD/SQLi/build/demo
./kadd_dfa_demo
```

##### 预期输出

```output
输入: SELECT * FROM users WHERE id = 1

分词结果 (8 个 Token):
  [1] Token 索引: 7
  [2] Token 索引: 11
  [3] Token 索引: 8
  ...
```

#### ML推理引擎：kadd_ml_demo

使用ML模型推理。SVE可用时优先加载原生RF二进制格式，失败则回退ONNX Runtime。（SVE可用性可用`lscpu`查看Flags是否含sve确认）

```bash
cd /opt/KADD/SQLi/build/demo
./kadd_ml_demo
```

##### 预期输出

```output
输入特征: [0.10 0.10 0.10 0.10 0.10 ...]
注入概率: 8.45%
推理成功
```

#### 特征提取引擎：kadd_feature_demo

Token ID序列转换为特征向量。

```bash
cd /opt/KADD/SQLi/build/demo
./kadd_feature_demo
```

##### 预期输出

```output
Token 序列 (7 个):
  [1] Token ID: 7
  [2] Token ID: 11
  ...

特征向量 (28 维):
[12 8 15 20 11 ...]
特征提取成功
```

#### 统一推理引擎：kadd_inference_demo

使用ONNX Runtime进行模型推理，支持RF和CNN两种模型类型。

```bash
cd /opt/KADD/SQLi/build/demo
./kadd_inference_demo
```

##### 预期输出

```output
加载模型: assets/model/model_tokens_rf.onnx
输入特征: [0.10 0.10 0.10 0.10 0.10 ...]
注入概率: 8.45%
推理成功
```

#### 配置加载器：kadd_config_demo

从JSON文件加载配置。

```bash
cd /opt/KADD/SQLi/build/demo
./kadd_config_demo
```

##### 预期输出

```output
引擎模式: ml
DFA 表路径:
  transition_table: assets/data/transition_table.bin
  output_table: assets/data/output_table.bin
  eod_table: assets/data/eod_table.bin

模型路径:
  model_rf (native): assets/model/model_tokens_rf.krf
  model_rf (ONNX):   assets/model/model_tokens_rf.onnx
  model_cnn (native): assets/model/model_tokens_dl_cnn.kcn
  model_cnn (ONNX):   assets/model/model_tokens_dl_cnn.onnx
```

## DFA表编译

使用DFA编译器将SQL模式规则编译为DFA状态表。仅在需要修改SQL模式规则时执行。profile_sqli_fixed.txt为SQL模式规则文件（每行一条SQL注入模式）；自定义规则文件按相同格式编写（每行一条SQL注入模式）。

```bash
cd /opt/KADD/SQLi/tools/dfa_compile
python dfa_compiler.py profile_sqli_fixed.txt
```

### 预期输出

```output
================================================================================
DFA 编译器
================================================================================

[1/5] 加载 DFA 文件...
      加载了 8023 个状态

[2/5] 解析转移规则...

[3/5] 解析特殊指令...
      展开了 39941 处特殊指令，新增 1641 个 synthetic state，2 个普通终止态

[4/5] 构建转移表...

[5/5] 保存编译结果...
      转移表: /opt/KADD/SQLi/assets/data/transition_table.bin
      输出表: /opt/KADD/SQLi/assets/data/output_table.bin
      EOD表 : /opt/KADD/SQLi/assets/data/eod_table.bin

================================================================================
编译完成！
  状态数量: 10100
  转移表大小: 10100 x 256
  输出目录: /opt/KADD/SQLi/assets/data

生成的文件:
  - transition_table.bin    二进制转移表
  - output_table.bin        边界输出表
  - eod_table.bin           EOD 输出表
================================================================================
```

**输出文件**：

- `transition_table.bin` - DFA状态转移表
- `output_table.bin` - DFA输出表
- `eod_table.bin` - DFA结束检测表（EOD表）

编译器已将表文件直接写入/opt/KADD/SQLi/assets/data/（见上方预期输出），通常无需手动复制；如需更新其他位置的DFA表再执行复制替换。

## 模型训练

KADD使用 `model_train.py` 统一训练脚本，支持两种模型类型：

| 模型类型 | 参数值 | 输入特征 | 输出文件 | 说明 |
|---------|--------|---------|---------|------|
| 随机森林 | rf | 28维特征向量 | .onnx + .krf | SVE优先加载原生格式 |
| TextCNN | dl_cnn | 300维Token序列（固定长度300，不足以填充ID 28补齐） | .onnx + .kcn | SVE优先加载原生格式 |

### 前提条件

#### 安装Python依赖

需Python 3.x；依赖安装命令如下（与model_train.py文件头说明一致；仓库未锁定各依赖的具体版本，请使用相互兼容的稳定版本）：

```bash
pip install torch onnx "onnxruntime>=1.28.0" pandas numpy scikit-learn skl2onnx
```

#### 准备C动态库（DFA分词与特征提取）

```bash
cp /opt/KADD/SQLi/build/src/libkadd_dfa_engine.so /opt/KADD/SQLi/tools/model_train/
cp /opt/KADD/SQLi/build/src/libkadd_feature_engine.so /opt/KADD/SQLi/tools/model_train/
```

### 训练随机森林模型（RF）

最常用的模型类型，适用于低延迟场景。

以下方式任选其一（非依次执行）：

1. 使用默认配置和内置数据路径训练模型。

    ```bash
    cd /opt/KADD/SQLi/tools/model_train
    python model_train.py --model-type rf
    ```

2. 指定自定义数据文件训练模型（可选，与方式1任选其一）。

    ```bash
    python model_train.py --model-type rf \
        --data /path/to/your/training_data.csv \
        --data-format csv
    ```

3. 指定模型输出路径训练模型。

    ```bash
    python model_train.py --model-type rf \
        --model-output /opt/KADD/SQLi/assets/model/model_tokens_rf.onnx
    ```

4. 不使用 `config.json` 默认路径时，指定DFA表路径训练模型。

    ```bash
    python model_train.py --model-type rf \
        --transition /opt/KADD/SQLi/assets/data/transition_table.bin \
        --output-table /opt/KADD/SQLi/assets/data/output_table.bin \
        --eod /opt/KADD/SQLi/assets/data/eod_table.bin
    ```

5. 为新生成的原生模型签名（必需）。

    训练产出的`.krf`**未签名**，加载器会直接拒绝（fail-closed），必须用`rf_sign.py`追加HMAC-SHA256尾部：

    ```bash
    export KADD_MODEL_HMAC_KEY=$(openssl rand -hex 32)   # 生产环境自行生成并妥善保管
    cd /opt/KADD/SQLi/tools/rf_sign
    python rf_sign.py --in-place /opt/KADD/SQLi/assets/model/model_tokens_rf.krf
    python rf_sign.py --verify /opt/KADD/SQLi/assets/model/model_tokens_rf.krf
    ```

    > **注意**
    >
    > 签名密钥必须与运行期的`KADD_MODEL_HMAC_KEY`一致，更换密钥后需重新签名；ONNX格式（`.onnx`）不参与HMAC认证，无需签名。更换密钥后还需同步更新运行环境的KADD_MODEL_HMAC_KEY（export 新密钥，或更新 config.json 的 model_hmac_key）。

#### 预期输出

- `model_tokens_rf.onnx` - ONNX格式模型（回退使用）
- `model_tokens_rf.krf` - 原生二进制格式（SVE可用时优先加载，**须按步骤5签名后才能被加载**）
- 准确率、分类报告、混淆矩阵等评估指标

```output
Model type: rf
Data format: csv
Data file: train_data/train_data.csv
Model output: /opt/KADD/SQLi/assets/model/model_tokens_rf.onnx
Transition: /opt/KADD/SQLi/assets/data/transition_table.bin
Output table: /opt/KADD/SQLi/assets/data/output_table.bin
EOD: /opt/KADD/SQLi/assets/data/eod_table.bin

Loading data...
  Total samples: 44074
  Tokenized: 44074 (100.0%)
  Failed: 0
  Label distribution: {0: 23012, 1: 21062}

Splitting data...
  Train: 35259, Test: 8815

Training Random Forest...
  n_estimators: 10
  max_depth: 8

Train Accuracy: 0.9847
Test Accuracy: 0.9623

Classification Report (Test):
              precision    recall  f1-score   support

           0       0.96      0.96      0.96      4596
           1       0.96      0.96      0.96      4219

    accuracy                           0.96      8815
   macro avg       0.96      0.96      0.96      8815
weighted avg       0.96      0.96      0.96      8815

Confusion Matrix:
[[4418  178]
 [ 154 4065]]

Exporting KADD-RF format...
  model_tokens_rf.krf: 12345 bytes
  Parity check: PASS (100/100 samples match)

Training completed!
```

### 训练TextCNN模型（DL_CNN）

适用于追求更高检测准确率的场景。

以下方式任选其一：

- 使用默认配置训练模型。

    ```bash
    cd /opt/KADD/SQLi/tools/model_train
    python model_train.py --model-type dl_cnn
    ```

- 指定训练轮数（可选，与方式1任选其一）。

    ```bash
    python model_train.py --model-type dl_cnn --epochs 30
    ```

- 指定训练数据和模型输出。

    ```bash
    python model_train.py --model-type dl_cnn \
        --data /path/to/training_data.csv \
        --model-output /opt/KADD/SQLi/assets/model/model_tokens_dl_cnn.onnx
    ```

- 为新生成的原生模型签名（必需）。

    训练产出的`.kcn`**未签名**，加载器会直接拒绝（fail-closed）：

    ```bash
    export KADD_MODEL_HMAC_KEY=$(openssl rand -hex 32)   # 需与运行环境保持一致
    cd /opt/KADD/SQLi/tools/rf_sign
    python rf_sign.py --in-place /opt/KADD/SQLi/assets/model/model_tokens_dl_cnn.kcn
    python rf_sign.py --verify /opt/KADD/SQLi/assets/model/model_tokens_dl_cnn.kcn
    ```

#### 预期输出

- `model_tokens_dl_cnn.onnx` - ONNX格式模型
- `model_tokens_dl_cnn.kcn` - 原生二进制格式（SVE可用时优先加载，**须按步骤4签名后才能被加载**）

```output
Model type: dl_cnn
Data format: csv

Loading data...
  Total samples: 44074
  Tokenized: 44074 (100.0%)

Training TextCNN...
  Epochs: 20
  Batch size: 256
  Learning rate: 0.001

Epoch 1/20, Loss: 0.4523, Train Acc: 0.7891
Epoch 2/20, Loss: 0.3210, Train Acc: 0.8612
...
Epoch 20/20, Loss: 0.1234, Train Acc: 0.9567

Test Accuracy: 0.9712
Test F1 Score: 0.9708

Exporting KADD-CNN format...
  model_tokens_dl_cnn.kcn: 234567 bytes
  Parity check: PASS (100/100 samples match)

Training completed!
```

### 数据格式

训练脚本支持两种数据格式：

**1. Raw CSV格式（推荐）**

包含 `Query` 和 `Label` 两列，脚本自动调用C库进行DFA分词和特征提取。

```csv
Query,Label
"SELECT * FROM users WHERE id=1",0
"id=1' OR '1'='1",1
"admin'--",1
"hello world",0
```

**2. JSON格式**

预分词的结构化数据，适用于已分词的大规模数据集。

```json
[
  {"tokens": [7, 11, 8, 12, 8], "label": 0},
  {"tokens": [3, 15, 22, 7, 11], "label": 1}
]
```

### 完整参数列表

```bash
python model_train.py --help
```

| 参数 | 默认值 | 说明 |
|------|--------|------|
| --model-type | rf | 模型类型：rf、dl_cnn |
| --data | 内置CSV | 训练数据路径 |
| --data-format | csv | 数据格式：csv（原始CSV）或 json（预分词） |
| --config | ../../config.json | 配置文件路径 |
| --model-output | 从config读取 | 模型输出路径 |
| --transition | 从config读取 | DFA状态转移表路径 |
| --output-table | 从config读取 | DFA输出表路径 |
| --eod | 从config读取 | DFA EOD表路径 |
| --dfa-so | 自动检测（从LD_LIBRARY_PATH及默认库路径查找libkadd_dfa_engine.so，失败时用--dfa-so手动指定） | DFA动态库路径 |
| --feature-so | 自动检测（从LD_LIBRARY_PATH及默认库路径查找libkadd_feature_engine.so，失败时用--feature-so手动指定） | Feature动态库路径 |
| --epochs | 20 | 训练轮数（仅DL模型，须为正整数，脚本未做上限校验） |

### 生成基准测试数据集

如需创建独立测试集用于后端性能对比，可使用辅助脚本生成KADD基准数据集（.kds二进制格式）。RF脚本使用预计算特征向量，无需C动态库与PyTorch（依赖numpy、pandas、scikit-learn）；CNN脚本需DFA动态库分词，另需numpy、pandas、scikit-learn、onnx，无需PyTorch。

1. 生成RF基准测试数据集。该数据集使用预计算的特征向量文件 `train_data/training_vectors.csv`（仓库不附带，需先生成：在 `train_data` 目录下用CMake构建 `csv_to_vector_tool`，在其构建目录执行 `./csv_to_vector_tool ../train_data.csv ../training_vectors.csv`）。

    ```bash
    cd /opt/KADD/SQLi/tools/model_train
    python prepare_rf_benchmark.py --model ./bench_out/model_tokens_rf.bench.krf --test-data ./bench_out/model_tokens_rf.test.kds
    ```

    **注意**：该脚本会同时训练一个小型基准RF模型（默认10棵树、最大深度8）并写出模型文件。不指定 `--model`/`--test-data` 时，默认输出到 `SQLi/assets/model/` 下的 `model_tokens_rf.krf` 与 `model_tokens_rf.test.kds`，会覆盖仓库自带的生产模型，请务必显式指定输出路径。

2. 生成CNN基准测试数据集。该数据集需要DFA库进行分词（可按前提条件中“准备C动态库”步骤将 `libkadd_dfa_engine.so` 复制到当前目录）。脚本参数均为必填，示例如下（划分参数与model_train.py默认值一致：`--test-size 0.2 --split-seed 42`；若所用ONNX模型训练时的数据或划分参数不同，生成的数据集仅可用于后端一致性与性能对比，不能作为独立准确率验证集）：

    ```bash
    python prepare_cnn_benchmark.py \
      --data train_data/train_data.csv \
      --dfa-lib ./libkadd_dfa_engine.so \
      --transition ../../assets/data/transition_table.bin \
      --output-table ../../assets/data/output_table.bin \
      --eod ../../assets/data/eod_table.bin \
      --onnx-model ../../assets/model/model_tokens_dl_cnn.onnx \
      --native-model ./bench_out/model_tokens_dl_cnn.bench.kcn \
      --test-data ./bench_out/model_tokens_dl_cnn.test.kds \
      --test-size 0.2 --split-seed 42
    ```

## 修订记录

| 文档版本 | 发布日期 | 修改说明 |
| -------- | -------- | -------- |
| 01 | 2026-12-30 | 第一次正式发布。 |
