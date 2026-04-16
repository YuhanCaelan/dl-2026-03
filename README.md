# dl-2026-03

## 题目名称

YOLO训练初步：环境搭建与数据集处理

## 这是一道什么题

这道题主要考查：

- GitHub 深度学习项目源码阅读能力
- 检测数据集标注格式理解
- XML 标注到 YOLO txt 标注的转换
- YOLO 数据集 yaml 文件编写
- 从源码配置训练环境
- 禁用预训练权重后的从零训练能力
- 训练日志、指标曲线、错误样本分析能力

本题不允许只调用别人封装好的二进制命令或直接套用预训练 `.pt` 权重。你必须从 GitHub 拉取 YOLO 源码，在本地配置环境，完成数据格式转换，并使用自定义 yaml 文件按设备条件完成训练。

## 固定数据集与模型要求

数据集固定为东北大学钢材表面缺陷数据集 [NEU-DET](http://faculty.neu.edu.cn/songkechen/zh_CN/zhym/263269/list/index.htm)，必须使用带 XML 标注的版本。不得使用别人已经转换好的 YOLO 版本。

模型固定为 YOLO 系列，建议使用 Ultralytics YOLOv5 或 YOLOv8 的 GitHub 源码仓库之一。

硬性限制：

- 必须从 GitHub `git clone` YOLO 源码仓库
- 不得使用 `conda install ultralytics`、`pip install ultralytics` 后直接当黑盒命令完成
- 不得使用官方或第三方预训练 `.pt` 权重作为初始化
- 必须指定自写数据集 yaml 文件进行训练
- 有英伟达 GPU 时必须训练 100 epoch；没有英伟达 GPU 时允许 CPU 训练 30 epoch

## 你的任务

### 1. 获取 XML 版本 NEU-DET 并完成数据核验，15 分

请提交 `data_source.md`，说明：

- 图片数量、XML 标签数量、类别名称
- 是否存在图片无 XML、XML 无图片、类别拼写不一致等问题
- 原始数据目录结构截图或树状结构

评分：

- 图片、XML、类别统计准确，5 分
- 能发现并记录原始数据异常，5 分
- 原始目录证据充分，5 分

### 2. 将 XML 标注转换为 YOLO 格式，25 分

请编写 `convert_xml_to_yolo.py`，完成：

- 解析 Pascal VOC XML 中的 `filename`、`size`、`object`、`bndbox`
- 将 `xmin ymin xmax ymax` 转换为 YOLO 的 `class x_center y_center width height`
- 坐标必须归一化到 0-1
- 自动生成 `images/train`、`images/val`、`images/test`
- 自动生成 `labels/train`、`labels/val`、`labels/test`
- 对越界框、空标注、类别未知、宽高为 0 的框进行处理并记录日志
- 固定随机种子划分数据集

评分：

- XML 解析正确，5 分
- YOLO 坐标转换正确，7 分
- train / val / test 目录结构标准，4 分
- 异常标注处理合理，4 分
- 转换日志完整，5 分

### 3. 从 GitHub 源码配置 YOLO 训练环境，20 分

要求：

- 从 GitHub 克隆 YOLO 源码仓库
- 阅读并记录训练入口，例如 `train.py` 或对应训练命令
- 使用 conda 自行配置训练环境
- 不得通过 Anaconda 直接安装封装好的二进制 YOLO 包完成训练
- 编写自己的数据集 yaml 文件，例如 `neu_det.yaml`
- yaml 中必须包含 train、val、test 路径、类别数量、类别名
- 提交 `env_report.md`，记录安装命令、版本、报错与修复

评分：

- YOLO 源码获取方式规范，4 分
- 环境配置过程真实完整，5 分
- 训练入口理解正确，3 分
- `neu_det.yaml` 内容正确，8 分

### 4. 禁用预训练权重并按设备条件训练，25 分

要求：

- 从零训练，不得指定任何预训练 `.pt` 权重
- 训练命令中必须明确指定 `--data neu_det.yaml`或使用脚本指定数据集描述脚本
- 有英伟达 GPU 时训练 100 epoch；没有英伟达 GPU 时 CPU 训练 30 epoch
- 保存完整训练日志
- 保存训练曲线、混淆矩阵、PR 曲线或 mAP 曲线
- 至少保存 10 张预测可视化结果
- 记录 batch size、img size、学习率、优化器、设备、训练总耗时

评分：

- 严格从零训练，5 分
- 设备条件对应训练轮次证据完整，5 分
- 训练命令与 yaml 对应正确，4 分
- 指标曲线和可视化结果完整，5 分
- 超参数与耗时记录清楚，3 分
- 能说明未使用预训练权重的影响，3 分

### 5. 提交详细训练报告与失败分析，15 分

请提交 `training_report.md`，必须包含：

- 数据转换流程图
- 类别分布表
- 每类 AP 或至少每类预测效果分析
- 错误检测样本分析，例如漏检、误检、定位偏移、小目标失败
- 与“使用预训练权重可能会怎样”进行讨论，但不得实际把预训练结果作为主结果

评分：

- 报告结构完整，3 分
- 数据转换与训练过程可复现，3 分
- 每类效果分析具体，3 分
- 错误样本分析有图有解释，3 分
- 能提出下一轮改进计划，3 分
