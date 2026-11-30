# Repository Layout and Release Plan / 目录规划与发布内容

[English overview](../README.md) | [中文说明](../README_zh-CN.md)

## Available Now / 当前内容

```text
JLAT/
├── README.md                  # English project overview
├── README_zh-CN.md            # 中文项目说明
├── .gitignore                 # Excludes local caches, datasets and model files
└── docs/
    └── REPOSITORY_LAYOUT.md   # This release plan / 本目录规划
```

Only the files above are published at this stage. The implementation and model weights are not yet available in this repository.

当前仅发布以上介绍与规划文件，仓库尚未提供实现代码或模型权重。

## Planned Code Release / 拟公开的代码结构

The structure below describes the planned release, not files currently available for download. Entry points and exact filenames will be documented with the released implementation.

下面是正式代码发布时的目录规划，不代表这些文件已经可以下载；具体入口与文件名以正式发布版本为准。

```text
JLAT/
├── README.md / README_zh-CN.md # Overview and quick start / 介绍与快速开始
├── LICENSE                    # License accompanying the code release / 代码许可证
├── THIRD_PARTY.md              # Third-party dependencies and attribution / 第三方说明
├── environment.yml            # Python environment / Python 环境
├── jlat/                      # Auxiliary learning and runnable module entry points
│   ├── auxiliary.py           # Shared adapter and auxiliary objectives / 辅助模块
│   ├── geometry.py            # Transform-derived targets / 几何目标
│   ├── train.py               # Training / 训练
│   └── evaluate.py            # Native retrieval evaluation / 原检索评测
├── configs/                   # Dataset-specific configurations / 数据集配置
├── docs/                      # Setup, data preparation and reproduction instructions
└── examples/                  # Framework attachment example / 接入示例
```

Dataset images, local caches and training logs will remain outside the source repository. Paper links, supported configurations, usage commands and reproduction instructions will accompany the code release.

数据集图像、本地缓存与训练日志不放入源码仓库。论文链接、支持的配置、使用命令和复现说明将在正式代码发布时补齐。
