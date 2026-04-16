# 验收清单

- [ ] 下载的是 XML 标注版本 NEU-DET 或同源 XML 版本。
- [ ] 提交了 `data_source.md`。
- [ ] 提交了 `convert_xml_to_yolo.py`。
- [ ] YOLO 标签坐标归一化正确。
- [ ] 生成了 `images/train`、`images/val`、`images/test`。
- [ ] 生成了 `labels/train`、`labels/val`、`labels/test`。
- [ ] 固定随机种子划分数据集，并记录异常标注处理日志。
- [ ] 从 GitHub 克隆 YOLO 源码。
- [ ] 没有使用 `pip install ultralytics` 或 `conda install ultralytics` 作为黑盒训练入口。
- [ ] 提交了 `neu_det.yaml`。
- [ ] 提交了 `env_report.md`，记录安装命令、版本、报错与修复。
- [ ] 未使用任何预训练 `.pt` 权重。
- [ ] 完成设备条件对应的训练轮次。
- [ ] 至少保存 10 张预测可视化结果。
- [ ] 提交了 `training_report.md` 和训练可视化结果。
