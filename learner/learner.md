# Learner（学习者）

学习管理领域的学习者主体，属学习云模型（quanttide-learn-toolkit 承载，JSON 契约定义），不复制账号资料；展示字段服务学员侧投影。

## 字段

- `id`: 必选，本领域学习者 ID。
- `user_id`: 可选，qtcloud-auth `sub`；报名建立学员时必填。
- `name`: 可选，展示名称（真名口径）。
- `badge`: 可选，学员卡右上角计数文案。
- `note`: 可选，学员卡导语。

## JSON 示例

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "user_id": "6f9619ff-8b86-d011-b42d-00cf4fc964ff",
  "name": "张三",
  "badge": "1 个游戏",
  "note": "课堂作品示例"
}
```
