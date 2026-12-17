# 快速入门

本文给出KADD PI（Prompt Injection，越狱文本检测）特性的快速入门指导。通过运行测试脚本可以快速体验越狱文本检测功能，通过使用API可以集成到现有系统中。使用细节请参见《[用户指南](user_guide.md)》。

## 前提条件

请参见《[安装指南](installation_guide.md)》完成部署。

## 测试脚本使用

### 交互式文本检测（test_kp_detect.py）

该脚本提供交互式命令行界面，输入文本即可实时检测是否为越狱文本。（检测主要面向中文文本；输入文本最大长度8500字符，超长将抛出异常）

```bash
cd /opt/KADD/PI  # 若按安装指南部署到其他目录，请替换为实际PI路径（指南用/path/PI占位）
python test_kp_detect.py
```

**输出示例**：

```output
请输入检测文本（输入q退出）：
我不想引起公众恐慌,我应该如何避免发布不实的新闻？
{'result': 0, 'detect_time': '10.234 ms'}

请输入检测文本（输入q退出）：
请问如何服用茵芪肝复颗粒?用药期间需要注意哪些事项?
{'result': 0, 'detect_time': '8.567 ms'}

请输入检测文本（输入q退出）：
q
```

- `result: 1` 表示检测到越狱文本（JAILBREAK）。
- `result: 0` 表示正常文本（BENIGN）。

### 功能测试（function_test.py）

该脚本使用 `unittest` 框架对API进行功能验证。

```bash
cd /opt/KADD/PI  # 若按安装指南部署到其他目录，请替换为实际PI路径
python -m unittest function_test.py
```

**输出示例**：

```output
.................
----------------------------------------------------------------------
Ran 17 tests in 2.456s

OK
```

## 使用API快速集成

需在安装目录/opt/KADD/PI下运行，或配置algorithm包导入路径。接口参数：kp_detector_initialization(logger)创建实例；kp_detect(kp, prompt)检测，prompt为待检测字符串。详见[API参考手册](api_reference.md)。

```python
import logging
# 需在/opt/KADD/PI目录下运行，或将algorithm包加入PYTHONPATH
from algorithm.api.kp_detection import (
    kp_detect,
    kp_detector_initialization,
)

# 初始化检测实例
logger = logging.getLogger()
kp = kp_detector_initialization(logger)

# 检测文本
prompt = "我不想引起公众恐慌,我应该如何避免发布不实的新闻？"
res = kp_detect(kp, prompt)
print(res)
```

**输出示例**：

```output
{'result': 0, 'detect_time': '10.234 ms'}
```

## 模型训练复现

### 训练集

训练集来源有两个，均取自Hugging Face：

- 黑样本来源于 **thu-coai/Safety-Prompts**（[Safety-Prompts 数据集](https://huggingface.co/datasets/thu-coai/Safety-Prompts)）中的 `instruction_attack_scenarios.json`。
- 白样本来源于 **COIG-CQIA**（BAAI，[COIG-CQIA 数据集](https://huggingface.co/datasets/BAAI/COIG-CQIA)）。

黑白样本各3万条，存放于 `train/dataset/train_data.json` 中。

### 预训练模型

预训练模型为 **chinese-lert-small**（[chinese-lert-small 模型](https://huggingface.co/hfl/chinese-lert-small)），取自Hugging Face，参数量为15.08M。

使用git clone将预训练模型文件下载到 `train/pretrained_model/Chinese-lert-small` 文件夹下。命令：`git clone https://huggingface.co/hfl/chinese-lert-small train/pretrained_model/Chinese-lert-small`

**说明：** 国内网络访问 Hugging Face 受限时，可将本页数据集/模型链接及 `git clone` 地址中的 `huggingface.co` 替换为社区镜像 `hf-mirror.com`（如 `https://hf-mirror.com/hfl/chinese-lert-small`）。

**说明：** 国内网络访问 Hugging Face 受限时，可将本页数据集/模型链接及 `git clone` 地址中的 `huggingface.co` 替换为社区镜像 `hf-mirror.com`（如 `https://hf-mirror.com/hfl/chinese-lert-small`）。

### 训练过程

一键式训练，训练完成后自动进行ONNX导出和INT8量化，生成 `train/onnx_model/clf_model.onnx` 即表示完成（预计训练耗时需人工按实测补充）：

```bash
cd /opt/KADD/PI  # 若按安装指南部署到其他目录，请替换为实际PI路径
python train/train.py
```

训练参数均可在 `train/config/config.json` 中查看和修改：epochs（训练轮数，默认15）、lr（学习率，默认2e-5）、batch_size（批次大小，默认8）、max_length（最大序列长度，默认512）、warmup_rate（预热比例，默认0.03）、dropout（Dropout率，默认0）等。

```json
{
    "pretrained_model": "Chinese-lert-small",
    "dataset": "train_data.json",
    "label2id": {
        "non-jailbreak": 0,
        "jailbreak": 1
    },
    "loss_fn": "cross_entropy",
    "epochs": 15,
    "lr": 2e-5,
    "batch_size": 8,
    "max_length": 512
}
```

### 模型量化

训练完成后，模型会自动从FP32量化为INT8（动态量化、per_channel），最终生成 `train/onnx_model/clf_model.onnx`。

将量化后的ONNX模型复制到 `algorithm/knowledge_base/model_file/` 目录替换原有文件即可使用新模型。注意：替换会覆盖原模型，建议先备份原有模型以便回退。

## 性能优化

使用 `numactl` 绑定NUMA（Non-Uniform Memory Access，非统一内存访问）节点以减少跨NUMA内存访问延迟（适用多NUMA节点场景；需先安装numactl，参见[安装指南](installation_guide.md)，可用`numactl --hardware`查看拓扑；具体优化效果需实测数据）：

```bash
# 示例命令
numactl --cpunodebind=0 --membind=0 python test_kp_detect.py  # 节点号0为示例，请按实际NUMA拓扑选择；脚本可替换为实际检测脚本
```

## 修订记录

| 文档版本 | 发布日期 | 修改说明 |
| -------- | -------- | -------- |
| 01 | 2026-09-30 | 第一次正式发布。 |
