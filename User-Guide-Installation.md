# 安装与快速开始：从入门到放弃...是不可能的

我们提供了两种方式，一种适合“我只想用”的普通玩家，一种适合“我爱折腾”的高端玩家。

## 方式一：懒人一键包 (推荐)

适合人群：拥有 NVIDIA 显卡（或者一颗强劲的 CPU 和不屈的意志），且不想配置 Python 环境的用户。

1.  **下载**：去 [Releases](https://github.com/Moeary/CosyVoiceDesktop/releases) 下载压缩包。
    *   *GitHub 版*：身材苗条，不含模型，需要自己从ModelScope/Huggingface下载模型。
2.  **解压**：找个风水宝地解压（路径里别带中文和空格）。
3.  **下模型**：双击 `DownloadModel`，去喝杯咖啡，等它下完。
4.  **启动**：双击 `StartCosyVoice.bat`。
    *   *注意*：第一次启动时会比较慢，因为模型要从硬盘搬家到显存里，请耐心等待，不要疯狂点击。

## 方式二：源码部署 (高端)

适合人群：本地已经有 CosyVoice 环境，或者熟练使用 `pixi` / `conda` 的开发者。

1.  把本项目的代码复制到你的 CosyVoice 根目录。
2.  `pixi install` 装依赖。
3.  `pixi run start` 启动 GUI。
4.  `pixi run api` 启动 API 服务(可选)。

## ⚠️ 核心前置条件

*   **显卡**：NVIDIA 显卡，驱动支持 CUDA 12.8+ (推荐)。
*   **FFmpeg**：这玩意儿是音视频界的瑞士军刀，没它合并不了音频。请务必安装并配置好环境变量！