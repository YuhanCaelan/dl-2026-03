# 学生 README 模板

## 基本信息

- 姓名：
- YOLO 源码仓库：
- 数据集来源：
- 训练设备：

## 数据转换

```bash
python convert_xml_to_yolo.py
```

- 原始图片数量：
- 原始 XML 数量：
- 转换后训练集 / 验证集 / 测试集数量：

## 训练命令

请贴出完整训练命令，必须包含 `--data neu_det.yaml`，并满足 GPU 训练 100 epoch 或 CPU 训练 30 epoch。

## 训练结果

- 训练总耗时：
- batch size：
- img size：
- 最终 mAP：
- 训练曲线路径：
- 预测可视化路径：

## 错误样本分析

请说明漏检、误检、定位偏移、小目标失败等情况。

## 源码与环境自检

- YOLO 源码获取方式：
- 是否使用 `pip install ultralytics` 或 `conda install ultralytics` 作为黑盒训练入口：
- 是否使用预训练 `.pt` 权重：
- `env_report.md` 路径：
- `neu_det.yaml` 路径：
