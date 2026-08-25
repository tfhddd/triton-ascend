# Quick Start

## Project Introduction

**Triton-Ascend** is an optimized version of Triton adapted for Huawei Ascend processors. It is used for efficient automatic kernel tuning, operator compilation, and deployment. By remaining compatible with Triton's core syntax while being deeply optimized for Ascend NPU features, it helps users quickly develop and deploy high-performance computing tasks on the Ascend platform.

This document uses the online installation and running of the vector addition example via the software package deployment method in an **Ubuntu 22.04** environment as an example, guiding users to quickly get started with **Triton-Ascend**. For more installation methods, please refer to the [Installation Guide](./installation_guide.md).

## Environment Preparation

**Hardware Requirements**

Supported operating systems: Linux (aarch64/x86_64)

Supported Ascend products: Atlas A2/A3/950 series

Minimum hardware configuration: 32 GB memory per card (recommended)

**Software Dependencies**

Determine and install the CANN, Python, and TorchNPU software versions. For the driver and firmware installation, you can refer to [CANN Quick Installation](https://www.hiascend.com/cann/download) on the Ascend community official website.

- CANN version: 9.1.0
- Python version: python3.11
- TorchNPU version: 2.7.1.post8

Note: For more compatibility relationships, please refer to the [Version Description Table](./release_note.md#version-compatibility-matrix).

## Quick Start with Image (Recommended)

To skip host CANN/Python/TorchNPU installation and the pip install step, you can directly use the **pre-built Triton-Ascend turnkey image**. The image already integrates CANN 9.0.0, torch_npu 2.7.1.post4, and Triton-Ascend 3.2.1, with CANN environment variables configured automatically — reducing environment preparation time from tens of minutes (including compilation) down to the time it takes to pull the image. For the full list of image tags, see [Installation Guide - Development Images](./installation_guide.md#development-images).

```bash
# Taking the A3 chip as an example, pull and start the container (replace the tag with your actual chip model)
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

# Enter the container; CANN env is auto-configured and Triton-Ascend is pre-installed, no pip install needed
docker exec -u root -it triton-ascend_container /bin/bash

# Inside the container, clone the repo to get the example and run it
git clone https://github.com/triton-lang/triton-ascend.git
python3 ./triton-ascend/third_party/ascend/tutorials/01-vector-add.py
```

> 💡 For faster image pulls on x86 machines in China, use the Huawei Cloud SWR mirror `swr.cn-southwest-2.myhuaweicloud.com/base_image/ascend-ci/triton:8.5.0-910b-ubuntu22.04-py3.11-latest` instead (a base image; run `pip install triton-ascend` inside, with the Huawei Cloud pip source pre-configured). See [Installation Guide - Development Images](./installation_guide.md#development-images) for details.

## Quick Installation

```bash
pip install triton-ascend --extra-index-url=https://mirrors.huaweicloud.com/ascend/repos/pypi
```

## Quick Start

**Run the vector addition example in tutorials to verify the results**

Vector addition example: [01-vector-add.py](../../third_party/ascend/tutorials/01-vector-add.py)
By comparing the output of the Triton kernel with that of native PyTorch computation, it proves that the Ascend NPU device can correctly call the Triton kernel and ensure computational accuracy.

> ⚠️ The following commands must be run in a bash environment. If using POSIX sh, replace `source` with `.`.

```bash
# Set CANN environment variables (taking the root user's default installation path `/usr/local/Ascend` as an example)
source /usr/local/Ascend/ascend-toolkit/set_env.sh
# Clone the triton-ascend source repository and examples
git clone https://github.com/triton-lang/triton-ascend.git
# Run the tutorials example
python3 ./triton-ascend/third_party/ascend/tutorials/01-vector-add.py
```

If you observe similar output, the environment is configured correctly.

```shell
tensor([0.8329, 1.0024, 1.3639,  ..., 1.0796, 1.0406, 1.5811], device='npu:0')
tensor([0.8329, 1.0024, 1.3639,  ..., 1.0796, 1.0406, 1.5811], device='npu:0')
The maximum difference between torch and triton is 0.0
```
