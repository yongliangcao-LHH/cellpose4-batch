# cellpose4-batch
A Simple Batch Processing Script for Cellpose 4

🧠 简介（Introduction）

本项目提供一个 基于 Cellpose 4（默认 SAM 模型） 的批处理分割脚本，用于一次性处理大量 HE、免疫染色、荧光、活体成像等显微图像。
该脚本自动完成：

加载 SAM/Cyto 模型

批量读取文件夹中的图像

自动使用 Cellpose 进行分割

可视化显示结果

输出 _masks.tif 掩码文件

特别适用于 脑片 HE 染色细胞计数、组织分析、病理高分图像 等场景

脚本兼容 GPU / CPU，并支持 Windows + Anaconda + Jupyter Notebook。

📦 环境（Environment）

建议使用：

Python 3.10+

Cellpose 4.x（含 SAM 模型）

PyTorch（CUDA 可选）

Jupyter Notebook / VSCode

创建环境推荐：

conda create -n cellpose python=3.10 -y
conda activate cellpose

pip install torch torchvision --index-url https://download.pytorch.org/whl/cu121   # GPU 版（示例）
pip install 'cellpose[gui]'
pip install natsort matplotlib

📁 使用方法（Usage）
1. 修改配置

在脚本开头设置你的图像路径：

dir = Path("G:/CYL/HE")   # 你的图像目录
image_ext = ".tif"        # 图像格式

2. 运行脚本（Jupyter / Python）

Jupyter Notebook 中直接运行所有 cells 即可。

或保存为 .py：

python batch_cellpose4.py



📤 输出（Output）

脚本会自动生成：

image1_masks.tif
image2_masks.tif
...


每个掩码文件包含：

每个细胞/对象一个独立的 label

可直接用于 ImageJ/FIJI → “Analyze Particles”

可用于 ROIs 转换（如 LabelToRois）

⚠ 注意事项（Notes）

HE 超大图像最好使用 GPU（4090 可大幅加速）

Cellpose 4 SAM 模型对无染色的结构也有良好效果

如果 GPU 爆显存，可将 batch_size=32 调低

如需配合 ImageJ 统计特定区域，可使用 ROI Manager 或 LabelToRois
