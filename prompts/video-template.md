调用 $yicut-video-template-skill，使用易出片 YiCut 的视频模板生成剪映视频草稿。

Agent 上下文文件：
{{AGENT_CONTEXT_FILE}}

任务：视频模板
模板：{{TEMPLATE_NAME}}
模板标识：{{TEMPLATE_SLUG}}
模板参数：{{TEMPLATE_CONFIG_FILE}}
{{LIBRARY_LINE}}

请根据我接下来提供的视频、音频、SRT 字幕文件，或者文案，适配这个模板生成剪映草稿。
请先读取 Agent 上下文文件，并优先使用上方模板参数；如果路径不存在，再根据模板名称从 Agent 上下文中查找。
本任务为 YiCut 客户端专用流程，以 skills["yicut-video-template-skill"].install_dir 为客户端 Skill 权威源目录；源目录或清单缺失时停止并报告具体路径。
无论是否已安装同名 Skill，都核对 name、version、来源 metadata.distribution=yicut-client 及文件内容；已安装副本必须与本次上下文登记的客户端源一致。未安装或不一致时，仅从该源安装或更新 yicut-video-template-skill。
安装后从权威源执行 scripts/client_identity.py --agent-context <上方上下文文件> --skill-name yicut-video-template-skill --installed-skill <Agent 实际使用的 Skill 目录>，检查成功后才继续；后续脚本按检查通过的目录使用绝对路径。
不使用开源 xycut-huabu-skill 替代本任务，不覆盖或删除开源 Skill、其配置、缓存或历史工程，也不从 GitHub 补装客户端 Skill。

我的视频、音频、SRT 字幕文件，或者要处理的文案：
