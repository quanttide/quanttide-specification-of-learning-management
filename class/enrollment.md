# Enrollment（报名）

班级学员归属：记录某个学习者报了哪个班，属学习云模型（quanttide-learn-toolkit 承载，JSON 契约定义）。

## 字段

- `class_id`: 必选，→ Class.id。
- `learner_id`: 必选，→ Learner.id。
- `username`: 可选，报名时的展示快照，可为空。
- `created_at`: 可选，报名时间（ISO 8601）。

## 幂等与守卫

同一班级同一学员唯一：重复报名返回既有记录且 `created=false`，首次报名的 `username` 快照不再刷新。只有 `recruiting` 状态班级允许新增报名，其他状态返回 409 并附当前状态。报名学员由 qtcloud-auth `sub` 对应 Learner，不复制账号资料。

报名成立以身份认证成功为依据，不以身份云是否返回用户名作为前置条件：`username` 缺失时报名照常成立，展示信息由学习者档案补齐。

## 生命周期

报名是不可随意删除的事实记录，不提供删除接口。退出、取消、结业等场景留待后续以状态字段扩展，届时仍只增加状态，不以删除表达历史。

## JSON 示例

```json
{
  "class_id": "demo-programming-1",
  "learner_id": "550e8400-e29b-41d4-a716-446655440000",
  "username": "zhangsan",
  "created_at": "2026-01-01T00:00:00Z"
}
```
