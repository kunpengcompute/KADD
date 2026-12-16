# 常见问题解答

本文档收集了KADD引擎使用过程中的常见问题和解决方案。

## 安装问题

### 运行时提示找不到库文件

**问题**

```output
error while loading shared libraries: libkadd_sqli_engine.so: cannot open shared object file
```

**回答**

使用临时解决方案（`LD_LIBRARY_PATH` 用于指定动态链接库的搜索路径；设置后可用`echo $LD_LIBRARY_PATH`确认取值，重新运行程序确认库加载成功）：

```bash
export LD_LIBRARY_PATH=/opt/KADD/SQLi/build/src:$LD_LIBRARY_PATH
```

使用永久解决方案，将环境变量添加到 `~/.bashrc`。此方式不推荐（全局生效可能影响其他程序，多版本库路径易冲突）；临时方案仅当前终端生效、适合调试，永久方案适合固定部署：

```bash
echo 'export LD_LIBRARY_PATH=/opt/KADD/SQLi/build/src:$LD_LIBRARY_PATH' >> ~/.bashrc
source ~/.bashrc
```

## 使用问题

### 如何设置检测阈值

**问题**

如何调整SQL注入检测的敏感度？

**回答**

阈值含义如下（检测阈值在调用方代码中设定，修改判定分支的概率阈值即可调整敏感度，引擎本身不提供阈值配置项）：

1. 概率大于等于 `0.5f` 时，按标准阈值判定为SQL注入（阈值取值范围[0,1]，在调用方代码中设定，可按业务调整；引擎无阈值配置项）。
2. 概率大于等于 `0.3f` 且小于 `0.5f` 时，在严格模式下判定为疑似SQL注入（严格模式指调用方采用更低阈值0.3f的更严格判定分支，需自行在代码中启用）。
3. 其他输入判定为安全输入。
4. 检测返回非 `KADD_SUCCESS`（含输入超过300字符）时，`probability` 为 `1.0`，必须按最高风险处理（fail-closed），不得放行。

```c
/* 前置：engine已由kadd_sqli_engine_create_from_file创建，input为待检测字符串；完整示例需含头文件与main入口 */
float probability = 0.0f;
int ret = kadd_sqli_detect(engine, input, &probability);

int alert_level = 0;

if (ret != KADD_SUCCESS) {
    /* 检测失败（含超长输入）：probability 已置 1.0，按最高风险处理（fail-closed），不得放行 */
    alert_level = 2;
} else if (probability >= 0.5f) {
    alert_level = 2;  /* 2=SQL注入，1=疑似，0=安全 */
} else if (probability >= 0.3f) {
    alert_level = 1;
} else {
    alert_level = 0;
}
```

### 引擎实例可以跨线程使用吗

**问题**

多个线程能否共享同一个引擎实例？

**回答**

不可以。引擎实例**不是线程安全的**。

每个线程按以下顺序使用引擎（创建/检测后检查返回值==KADD_SUCCESS确认成功）：

1. 创建独立的引擎实例（需预先准备好config.json配置文件及模型文件，参见安装指南）。
2. 使用引擎执行检测。
3. 线程结束时清理资源。

```c
/* 完整示例需包含 #include "kadd_sqli_engine.h" 与 #include "kadd_errors.h"，并置于main函数内 */
kadd_sqli_engine_t *engine = NULL;
if (kadd_sqli_engine_create_from_file(&engine, "config.json") != KADD_SUCCESS) { return -1; }  /* 检查返回值，防创建失败后空指针 */

const char *input = "id=1";
float probability = 0.0f;
if (kadd_sqli_detect(engine, input, &probability) != KADD_SUCCESS) {
    /* 检测失败：按最高风险处理（fail-closed），不得放行 */
}

kadd_sqli_engine_free(&engine);
```

### 如何选择ML模式或DL模式

**问题**

`config.json` 中 `engine_mode` 设为 `ml` 和 `dl` 有什么区别？

**回答**

| 对比项 | ML模式 | DL模式 |
|--------|--------|--------|
| 模型类型 | 随机森林（Random Forest） | 卷积神经网络（TextCNN） |
| 输入特征 | 28维手工特征（滑窗统计） | 300维Token ID序列 |
| 适用场景 | 低延迟、资源受限环境 | 追求更高检测准确率（DL/ML准确率对比需补充实测数据，仓库暂无） |

**配置切换**：将 `config.json`（位于SQLi/config.json）中的 `engine_mode` 字段设置为 `ml` 或 `dl`（缺省默认`ml`）：

```json
{
  "engine_mode": "ml"
}
```

无需重新编译，下次创建引擎时生效（创建时日志会打印engine_mode取值，可据此确认新模式已生效）。

**模型加载策略**：两种模式均采用相同策略。SVE（ARM可扩展矢量扩展）可用时优先加载原生二进制格式（`.krf` / `.kcn`），失败则自动回退到ONNX Runtime加载`.onnx`格式。（ONNX Runtime官方获取：[ONNX Runtime 官网](https://onnxruntime.ai)）

### SVE加速如何工作

**问题**

编译时启用了 `-DENABLE_ARM_SVE=ON`，但运行时提示SVE不可用。

**回答**

KADD的ML和DL引擎均采用**自动回退**策略：

1. 编译时通过 `-DENABLE_ARM_SVE=ON`（默认开启）启用SVE编译路径。
2. 运行时检测SVE可用性（通过 `kadd_sve.h` 中的宏判断；用户可用`lscpu`查看Flags是否含sve确认CPU支持）。
3. SVE可用时，加载原生二进制模型（`.krf` / `.kcn`，由配套训练工具生成，参见快速入门），利用SVE指令加速。
4. SVE不可用时，自动回退到ONNX Runtime加载`.onnx`模型（ONNX Runtime配套版本与获取方式参见安装指南，当前配套1.28.0；官方 [ONNX Runtime 官网](https://onnxruntime.ai)）。

## 修订记录

| 文档版本 | 发布日期 | 修改说明 |
| -------- | -------- | -------- |
| 01 | 2026-12-30 | 第一次正式发布。 |
