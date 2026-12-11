
---
title: PetaLinux 编译缺少 zstd 的解决方法
date: 2026-12-11 14:00:00
categories:
  - PetaLinux
tags:
  - Zynq7020
  - Linux
  - zstd
  - Bug记录
---

## 1. 开发环境

- 主控芯片：Xilinx Zynq7020
- 开发平台：Ubuntu
- 开发工具：PetaLinux

## 2. 问题现象

执行系统构建脚本：

```bash
./script/make_system.sh
```

提示错误：

```text
错误：缺少 zstd，请安装宿主机 zstd
```

## 3. 原因分析

宿主机未安装 zstd 压缩工具。

## 4. 解决方法

执行以下命令：

```bash
sudo apt update
sudo apt install zstd
```

检查安装结果：

```bash
zstd --version
```

## 5. 验证结果

重新执行系统构建脚本，确认是否恢复正常。

## 6. 经验总结

建议在工程构建脚本中增加宿主机依赖检查，
避免因开发环境不一致导致构建失败。
