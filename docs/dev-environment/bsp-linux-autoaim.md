---
id: dev-environment-linux-autoaim
title: bsp-linux-autoaim
slug: /dev-environment/bsp-linux-autoaim
sidebar_position: 4
---

# bsp-linux-autoaim

`bsp-linux-autoaim` 是实车 Linux 自瞄工程。

## 基本流程

```bash
git submodule update --init --recursive
pip install xrobot==1.0.1
xrobot setup
apt-get update
apt-get install -y --no-install-recommends libgpiod-dev
```

`xrobot==1.0.1` 与 `Modules/modules.yaml` 的 `xrobot:` 一致。`xrobot setup` 按 `xrobot.lock` 中的提交检出 `Modules/`、检查所有配置并生成 `User/xrobot_main.hpp`。HailoRT 或 OpenVINO 不在 CMake 默认搜索路径时，设置 `HailoRT_DIR`、`OpenVINO_DIR` 或 `CMAKE_PREFIX_PATH`。

## 构建

常用运行配置：

| 运行配置 | 用途 |
| --- | --- |
| `User/xrobot.yaml` | 默认配置，完整自瞄链路 |
| `User/RunConfig/scnu_orin_nx.yaml` | Orin NX 自瞄配置 |
| `User/RunConfig/scnu_xavier_nx.yaml` | Xavier NX 自瞄配置 |
| `User/RunConfig/sentry.yaml` | 哨兵配置 |

```bash
xrobot gen -c User/RunConfig/<name>.yaml
cmake --preset debug
cmake --build --preset debug --target rm_auto_aim
```

`xrobot gen -c` 选择配置，之后运行的 `xrobot gen` 和 `xrobot setup` 沿用这次选择。各配置 `constexprs` 段的常量生成到 `User/xrobot_main.hpp` 的 `AutoAimRunConfig` 命名空间。配置修改后 `User/xrobot_main.hpp` 过期，构建停止并提示运行 `xrobot gen -c <配置>`。CMake 预设有 `debug`、`relWithDebInfo` 和 `release`，产物为 `build/<预设>/rm_auto_aim`。

## 本地硬件运行补充

1. Hik SDK 已安装并能被动态链接器找到。
2. 构建时能找到所选配置需要的推理库。`User/xrobot.yaml` 使用 HailoRT，`sentry.yaml` 使用 OpenVINO，Orin NX 和 Xavier NX 配置使用 TensorRT。
3. 按所选运行配置核对相机、串口和 topic 名称。
4. 手眼外参填在所选配置的 `ArmorTracker` 模块中，字段为 `mount_rotation_wxyz` 和 `mount_translation`。
