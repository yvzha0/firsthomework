# CNN+LSTM 网络异常流量检测作业

本项目实现了两条对比模型：

- **1D-CNN + LSTM**：适合直接处理一维流量特征序列。
- **2D-CNN + LSTM**：将特征重排为二维“伪图像”后提取局部空间模式，再送入 LSTM。

支持：

- 数据集：`KDD99 10%`（通过 `sklearn.datasets.fetch_kddcup99(percent10=True)` 获取）
- 训练记录：TensorBoard（`runs/`）
- 可视化：Matplotlib 输出训练/验证 loss 和 accuracy 曲线
- 技术报告：`report/technical_report.md`

## 快速开始

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

训练 1D-CNN+LSTM：

```bash
python train.py --model_type 1d --epochs 10 --batch_size 256 --max_samples 50000
```

训练 2D-CNN+LSTM：

```bash
python train.py --model_type 2d --epochs 10 --batch_size 256 --max_samples 50000
```

查看 TensorBoard：

```bash
tensorboard --logdir runs
```

训练后将在 `artifacts/` 下生成：

- `1d_metrics.json` / `2d_metrics.json`
- `1d_curves.png` / `2d_curves.png`
- `comparison.png`

## 目录结构

- `train.py`：数据处理、训练、评估、记录与作图
- `models.py`：1D-CNN+LSTM 与 2D-CNN+LSTM 模型定义
- `report/technical_report.md`：技术报告（方法、结果、分析、结论）

