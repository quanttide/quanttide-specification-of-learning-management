# Class（班级）

学习班级：教学组织与招生的核心对象，属学习云模型（quanttide-learn-toolkit 承载，JSON 契约定义）。

## 字段

- `id`: 必选，班级标识（与 qtclass 侧车班级 id 一致）。
- `course`: 必选，→ 课程云 Course.id。
- `name`: 必选，班级名称。
- `status`: 必选，`recruiting` / `running` / `closed`。
- `start`: 可选，开班日期或说明（自由文案，空串清空）。
- `quota`: 可选，招生限额（自由文案，如“免费 3~5 名”）。
- `window`: 可选，报名窗口（自由文案）。
- `apply`: 可选，报名条件（自由文案）。
- `created_at`: 可选，创建时间（ISO 8601）。
- `updated_at`: 可选，更新时间（ISO 8601）。

## 归属边界

`signup`、`note`、`sections` 等面向页面展示的投影留在 qtclass 侧车，由班级 id 关联，不在 Class 中重复存储。课程内容不进入学习云，`course` 只引用课程云的课程标识。

## 状态迁移

`recruiting → running → closed` 只进不退、逐级迁移。同状态重试视为幂等；回退或跳级返回 409，并附当前状态。状态由服务端守卫，不依赖客户端自觉。

## JSON 示例

```json
{
  "id": "demo-programming-1",
  "course": "demo-code",
  "name": "首期",
  "status": "recruiting",
  "start": "2026-03-01",
  "quota": "免费 3~5 名",
  "window": "每月 1 日起开放",
  "apply": "按第 1 课交成品：一份示例成品",
  "created_at": "2026-01-01T00:00:00Z",
  "updated_at": "2026-01-01T00:00:00Z"
}
```
