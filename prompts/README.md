# 通用提示词模板（易出片 YiCut）

本目录仅收录易出片客户端点击「复制提示词」时生成的**通用文案模板**（使用 `{{占位符}}` 表示运行时注入的参数），**不包含**任何第三方模板包、媒体素材或个人路径。

| 文件 | 适用页面 / 场景 | 对应客户端函数 |
| --- | --- | --- |
| [canvas-video-template.md](./canvas-video-template.md) | 画布视频 · 复制提示词 | `z_` |
| [canvas-save-template.md](./canvas-save-template.md) | 画布视频 · 本地模板保存提示词 | `O_` |
| [hot-template-single.md](./hot-template-single.md) | 爆款模板 · 单个模板复制提示词 | `dS` |
| [hot-template-batch.md](./hot-template-batch.md) | 爆款模板 · 批量生成复制提示词 | `fS` |
| [video-template.md](./video-template.md) | AI 视频模板 · 复制提示词 | `mS` |
| [material-library-organize.md](./material-library-organize.md) | 素材库 · 开始/继续整理素材 | `q1` / `K` |
| [material-library-use.md](./material-library-use.md) | 素材库 · 在剪辑任务中使用指定素材库 | `$1` |
| [material-library-ffmpeg.md](./material-library-ffmpeg.md) | 素材库 · FFmpeg 组件安装完成后继续处理 | `Ao` |

## 使用说明

- 客户端在离线状态下仍保留完整提示词正文，同时在复制内容末尾附带对应 GitHub 文档链接。
- 画布视频与视频模板 Skill 已统一对齐为 `yicut-canvas-video-skill`、`yicut-video-template-skill` 与 `metadata.distribution=yicut-client`，与易出片客户端生成的 `agent-context.json` 及 `scripts/client_identity.py` 一致。
- 涉及外部开源项目名称（如 `xycut-huabu-skill`）或仍沿用原 ID 的内置 Skill（如 `$xycut-hot-template-skill`、`xycut-sucai-skill`）保持原名以确保兼容。
