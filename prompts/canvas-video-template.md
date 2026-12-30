调用 $yicut-canvas-video-skill，参考下面的画布视频模板制作新视频。

Agent 上下文文件：
{{AGENT_CONTEXT_FILE}}

模板：{{TEMPLATE_NAME}}
模板标识：{{TEMPLATE_ID}}
模板来源：{{TEMPLATE_SOURCE}}
模板清单：{{MANIFEST_FILE}}

本任务为 YiCut 客户端专用流程。先读取 Agent 上下文和模板清单，以 skills["yicut-canvas-video-skill"].install_dir 为客户端 Skill 权威源目录；源目录或清单缺失时停止并报告具体路径。
无论是否已安装同名 Skill，都核对 name、version、来源 metadata.distribution=yicut-client 及文件内容；已安装副本必须与本次上下文登记的客户端源一致。未安装或不一致时，仅从该源安装或更新 yicut-canvas-video-skill。
安装后从权威源执行 scripts/client_identity.py --agent-context <上方上下文文件> --skill-name yicut-canvas-video-skill --installed-skill <Agent 实际使用的 Skill 目录>，检查成功后才继续；后续脚本按检查通过的目录使用绝对路径。
不使用开源 xycut-huabu-skill 替代本任务，不覆盖或删除开源 Skill、其配置、缓存或历史工程，也不从 GitHub 补装客户端 Skill。
将可复用组件和样式复制到本次独立任务目录，不修改已下载的模板。
先分析我提供的新音频或口播视频，使用本次最终 ASR 时间重新规划画布、组件、镜头和动画，不沿用示例配音的时间轴。
按内容关系设计新画面，参考模板的视觉风格和叙事方式；生成完整 HTML 并打开供我确认，停下来等待确认本版预览后再按需导出 MP4。

我本次的音频、口播视频和文案：
