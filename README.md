# image-compressor-toolbox（已归档，停止维护）

> **本项目已停止维护并归档，请前往新项目：**  
> ## 👉 <https://github.com/XyNull/flash-image-compressor>

<p align="left">
  <img src="https://raw.githubusercontent.com/XyNull/flash-image-compressor/main/assets/app_icon.png" width="96" alt="flash-image-compressor icon" />
</p>

新项目 **flash-image-compressor** 使用 **Rust + egui** 重写（本仓库为 Python / PySide6 旧版）：

- 单文件免 Python 环境，启动更快、界面更流畅；
- 功能延续并扩展：图片批量压缩（子目录 / 覆盖原图）、动图转 MP4 (H.265)、视频合并转码 AV1（`av1_qsv` 等硬件加速）；
- 针对局域网 SMB 远程路径做了专门优化（并行扫描与探测、大块读取、本地产物校验后再写回）；
- 配置与日志统一放在 `~/.config/flash-image-compressor/` 下，exe 放在任意位置均共用同一份配置，首次启动会自动迁移旧配置。

## 历史资料存档

- 旧版完整说明文档（归档前最后一次提交）：<https://github.com/XyNull/image-compressor-toolbox/blob/85bf6220057098bef6c977de5011195e429bdf65/README.md>
- 本仓库代码仅作历史存档保留，不再接受 Issue 与 PR。
