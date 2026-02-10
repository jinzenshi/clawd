# MEMORY.md - 长期记忆与技术积累

## 📅 2026年2月9日 - 飞书API集成重要突破

### 🎯 核心成就
1. **成功集成飞书日历API**
   - 掌握了查询用户日历列表的方法
   - 实现了日历事件创建功能
   - 支持设置提前提醒时间
   - 获取了有效的calendar_id：feishu.cn_7sHfh4V8xFwOFxaoIR8w8g@group.calendar.feishu.cn

2. **成功集成飞书文档API**
   - 掌握了向现有文档添加内容的方法
   - 理解了文档块结构（block_type）
   - 实现了文本块、标题块、分隔线等内容的添加
   - 文档ID可作为父块ID使用

### 🔧 技术细节

#### 飞书日历API关键点
- **获取日历列表：** `GET /calendar/v4/calendars`
- **创建日历事件：** `POST /calendar/v4/calendars/{calendar_id}/events`
- **必要参数：**
  - summary: 事件标题
  - start_time/end_time: 包含timestamp和timezone
  - reminders: 提醒设置数组

#### 飞书文档API关键点
- **添加内容到文档：** `POST /docx/v1/documents/{document_id}/blocks/{parent_block_id}/children`
- **常用block_type：**
  - 2: 文本块
  - 3: 一级标题
  - 4: 二级标题
  - 7: 无序列表
  - 8: 有序列表
  - 9: 待办事项
  - 13: 分隔线

### 📁 创建的脚本文件
1. `set_feishu_calendar_event.py` - 日历事件创建
2. `get_feishu_calendars.py` - 日历列表查询
3. `simple_add_to_doc.py` - 文档内容添加
4. `update_feishu_doc_content.py` - 文档内容更新（更复杂版本）

### 💡 经验教训
1. **API权限：** 飞书API需要正确的应用权限配置
2. **参数格式：** timestamp需要字符串格式，timezone需要正确设置
3. **错误处理：** API错误信息相对明确，便于调试
4. **知识库集成：** 知识库页面实际上是文档，可通过文档API操作

### 🚀 未来应用方向
1. **自动化任务管理：** 结合日历和文档创建完整的工作流
2. **定期提醒系统：** 开发定时检查日历事件的脚本
3. **知识库维护：** 批量管理知识库内容
4. **团队协作工具：** 集成飞书更多功能（待办、审批、会议等）

---
*最后更新：2026年2月9日*
*记录者：Clawdbot AI助手*