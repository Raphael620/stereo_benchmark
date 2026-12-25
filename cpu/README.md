# DECXIN 双目深度 CPU 对照

打开 [交互对比页](index.html)，切换时间和两侧模型，拖动分割线对照同一像素。输出文件包含对应的 float32 米制 Z 深度、RGB 伪彩 PNG、校正后的双目输入、逐帧耗时和质量指标。颜色使用 0.16–4 m 固定对数 Turbo 色标，红近紫远，黑色为无效值。浮点输出保留范围外的有效值。

## 采集和计时

- 数据来自 decxin-calibrator/captures/20261224 的六组，使用 20261224-211516-179560 的标定参数进行左右极线校正，原始 1920 × 1080 等比缩到 960 × 540。有效焦距 552.442 px，基线 65.966 mm。视差模型按 Z = 36.44262 / d 换算米值，d 为缩放后图像的水平视差，d ≤ 0 置为 NaN。
- Intel Core Ultra 7 155H，Windows，Python 3.12.14，CPU FP32，单个进程、8 个计算线程、batch 1。每个模型单独进程依次执行，预热第一组一次后按时间顺序各跑一次，平均 FPS 等于 1000 除以平均毫秒数。只计模型调用和输出读取，不计加载、预处理、存图。不同运行库的优化也会影响耗时，这组短测试只代表当前实现。
- LAS2-S、LAS2-H 和 RT-MonSter++ 使用 PyTorch CPU，最大视差配置 192 px，RT 使用 4 步。Zero_shot.pth 见 MonSter-plusplus/README.md 的 RT-MonSter++ mix_all。ESS 使用本地 portable/ess_standard.onnx 完整版。两版 FFS 使用 weights 目录的 4 步 ONNX。三者用 ONNX Runtime CPU。ESS 采用 RGB / 127.5 − 1，FFS 采用 ImageNet 标准化，保留未按置信度过滤的预测。以上各模型上下各复制边界 18 行到 960 × 576。
- XLens 使用本地 ViT-S、完整 safetensors 和 pinhole 光线，右相机中心为左系 +B。按项目方法在右、下补齐至 966 × 546。直接取第一视角 depth_metric，未做尺度拟合。官方 build_ray_map 会将位移按平均基线归一化，模型自行估计绝对尺度。所有结果均裁回相同有效区域。

## 无真值的质量检查

从两幅校正图独立提取 SIFT，双向最近邻均通过 0.72 比率检验，垂直偏差 < 1 px，水平视差在 (1,400) px 内，按左图坐标取整去重。对预测深度双线性采样，按标定投回视差。within_2px 是绝对视差误差不超过 2 像素的匹配点占比，缺失按未命中。median_px 是有效点的绝对视差误差中位数。depth_ratio 是预测深度与匹配推算深度之比的中位数，rel_pct 是绝对相对差的中位百分比。aligned_rel_pct 额外去掉每幅图的中位尺度偏差，仅辅助判断相对结构。所有质量汇总按图等权。匹配在无纹理、遮挡或重复图案处不可靠，不能视为真实测距精度。


SceneFields 双目分支采用相同 CPU 与线程设置，单独批次补测。scene-run 保存该批次三种模型的计时和指标，LAS2 的深度与主表逐像素一致。retest 保存第三轮复测。
