# 快速入门

## 项目介绍

**Triton-Ascend**是适配华为Ascend处理器的Triton优化版本，用于高效进行核函数自动调优、算子编译及部署，通过兼容Triton核心语法并针对昇腾NPU特性进行深度优化，能够帮助用户在昇腾平台上快速开发和部署高性能计算任务。

本文以**Ubuntu 22.04**环境下通过软件包部署方式在线安装并运行向量加法实例为例，指导用户快速上手使用**Triton-Ascend**。如需体验更多安装方式请阅读[安装指南](./installation_guide.md)文档。

## 环境准备

**硬件要求**

支持的操作系统：linux（aarch64/x86_64）

支持的Ascend产品：Atlas A2/A3/950系列

最小硬件配置：单卡32GB内存（推荐）

**软件依赖**

确定CANN、Python和TorchNPU软件版本并安装。其中，可以参考昇腾社区官网《[CANN快速安装](https://www.hiascend.com/cann/download)》
完成驱动与固件安装。

- CANN版本：9.1.0
- Python版本：python3.11
- TorchNPU版本：2.7.1.post8

注：更多配套关系请参考[版本说明表](./release_note.md#version-compatibility-matrix)。

## 镜像快速上手（推荐）

若希望跳过宿主机 CANN/Python/TorchNPU 安装与 pip 安装步骤，可直接使用**预装 Triton-Ascend 的开箱即用镜像**：镜像已集成 CANN 9.0.0、torch_npu 2.7.1.post4 与 Triton-Ascend 3.2.1，并自动配置 CANN 环境变量，环境准备时长可从数十分钟（含编译）缩短至镜像拉取完成即可。完整镜像标签见[安装指南-开发镜像](./installation_guide.md#开发镜像)。

```bash
# 以 A3 芯片为例，拉取并启动容器（按实际芯片型号替换镜像标签）
docker run -u 0 -dit --shm-size=512g --name=triton-ascend_container \
--security-opt seccomp=unconfined \
--device=/dev/davinci0 \
--device=/dev/davinci_manager \
--device=/dev/devmm_svm \
--device=/dev/hisi_hdc \
-v /usr/local/dcmi:/usr/local/dcmi \
-v /usr/local/bin/npu-smi:/usr/local/bin/npu-smi \
-v /usr/local/sbin/npu-smi:/usr/local/sbin/npu-smi \
-v /usr/local/Ascend/driver:/usr/local/Ascend/driver \
-v /etc/ascend_install.info:/etc/ascend_install.info \
quay.io/ascend/triton:3.2.1-cann9.0.0-torch_npu2.7.1.post4-a3-ubuntu22.04-py3.11 \
/bin/bash

# 进入容器，CANN 环境变量已自动配置、Triton-Ascend 已预装，无需 pip 安装
docker exec -u root -it triton-ascend_container /bin/bash

# 容器内拉取源码仓获取样例并运行
git clone https://github.com/triton-lang/triton-ascend.git
python3 ./triton-ascend/third_party/ascend/tutorials/01-vector-add.py
```

> 💡 国内 x86 机器如需加速镜像拉取，可改用华为云 SWR 镜像 `swr.cn-southwest-2.myhuaweicloud.com/base_image/ascend-ci/triton:8.5.0-910b-ubuntu22.04-py3.11-latest`（基础环境镜像，需在容器内 `pip install triton-ascend`，已预置华为云 pip 源），详见[安装指南-开发镜像](./installation_guide.md#开发镜像)。

## 快速安装

```bash
pip install triton-ascend --extra-index-url=https://mirrors.huaweicloud.com/ascend/repos/pypi
```

## 快速开始

**运行tutorials中向量加法实例验证结果**

向量加法实例：[01-vector-add.py](../../third_party/ascend/tutorials/01-vector-add.py)
通过对比Triton算子与PyTorch原生计算的输出结果，证明昇腾NPU设备可正确调用Triton算子并保证计算精度。
> ⚠️ 下述命令需在 bash 环境下执行。若使用 POSIX sh，请将 `source` 替换为 `.`。

```bash
# 设置CANN环境变量（以root用户默认安装路径`/usr/local/Ascend`为例）
source /usr/local/Ascend/ascend-toolkit/set_env.sh
# 拉取triton-ascend源码仓及用例
git clone https://github.com/triton-lang/triton-ascend.git
# 运行tutorials实例
python3 ./triton-ascend/third_party/ascend/tutorials/01-vector-add.py
```

观察到类似的输出即说明环境配置正确。

```shell
tensor([0.8329, 1.0024, 1.3639,  ..., 1.0796, 1.0406, 1.5811], device='npu:0')
tensor([0.8329, 1.0024, 1.3639,  ..., 1.0796, 1.0406, 1.5811], device='npu:0')
The maximum difference between torch and triton is 0.0
```
