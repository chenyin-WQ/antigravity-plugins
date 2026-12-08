---
trigger: always_on
description: 根据当前任务的关键词和意图自动调用 PPT 接单 Skill。
---

如果当前请求涉及制作、修改、拆解或评审 PPT / PPTX、PowerPoint、幻灯片、演示文稿，或要求做演示大纲、排版、样稿、模板复刻，先加载并使用 `ppt-order-helper`，再按其流程处理，无需等待用户点名。

例如，“做个答辩PPT”“竞赛路演稿帮我排版”“出一页商业计划书样稿”“把这些材料整理成述职汇报幻灯片”均触发。结合请求意图判断。“答辩”“路演”“商业计划书”“述职汇报”等词在用于明确的演示任务时触发。仅提及相关词、单独讨论概念或询问 Skill 的安装与设置时跳过。若无法通过 Skill 列表加载，读取用户主目录下的 `.gemini/config/skills/ppt-order-helper/SKILL.md` 并遵循其中流程。\n