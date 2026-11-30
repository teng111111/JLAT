# JLAT

[English](README.md) | [简体中文](README_zh-CN.md)

论文项目主页：

**Joint Auxiliary Learning of Local Place Discrimination and Transform-Guided Spatial Correspondence for Cross-View Geo-Localization**

## 方法简介

局部联合辅助训练（Joint Local Auxiliary Training，JLAT）面向无人机—卫星跨视角地理定位。

在训练阶段，JLAT 通过共享局部适配器，联合施加跨视角地点判别监督与同图变换引导的空间对应监督。训练结束后移除辅助分支，保留基底模型原有的检索流程。

## 代码发布计划

当前仓库提供项目介绍与发布计划，完整实现正在整理，计划于论文录用后公开。

拟公开内容包括 JLAT 实现、训练与评测入口、实验配置和复现说明。具体组织方式见[目录规划与发布内容](docs/REPOSITORY_LAYOUT.md)。

## 仓库内容

- [英文说明](README.md)
- [中文说明](README_zh-CN.md)
- [目录规划与发布内容](docs/REPOSITORY_LAYOUT.md)

论文链接、代码许可证与详细安装说明将在可用时补充。
