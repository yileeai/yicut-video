请调用易出片素材处理 Skill（xycut-sucai-skill），继续整理当前素材库中未完成的素材。

```json
{
  "agent_context_file": "{{AGENT_CONTEXT_FILE}}",
  "db_path": "{{DB_PATH}}",
  "library_id": "{{LIBRARY_ID}}",
  "library_name": "{{LIBRARY_NAME}}"
}
```

具体批次读取、素材理解、成品保存、写入数据库和更新索引规则按 Skill 内部说明执行。
如果自动更新索引失败，请提醒我回到易出片素材库页面点击「刷新」，再点击「更多 → 生成/更新索引」。
