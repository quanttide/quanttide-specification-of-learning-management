# LearnArtifact（学生作品）

学习过程中形成的作品及其班级归属，属学习云模型（quanttide-learn-toolkit 承载，JSON 契约定义）。

## 字段

- `id`: 必选，作品标识。
- `learner_id`: 必选，→ Learner.id。
- `class_id`: 必选，→ Class.id。
- `class_name`: 可选，作品所属班级展示名（如“AI编程班”）。
- `title`: 必选，作品名。
- `note`: 必选，一句话说明。
- `state`: 必选，状态文案（已完成 / 进行中 / 已同步 / 已收录 / 已封版 / 配套材料）。
- `url`: 必选，作品地址。
- `action`: 可选，链接文案（如“打开作品 →”）。
- `artifact_refs`: 可选，办公云 `Artifact.id` 列表。

`artifact_refs` 记录一个学习成果关联的办公产物，写入时去重并按给定顺序保存，空列表等价于无关联。该字段原为单值 `artifact_ref`，存量数据迁移为一元列表后废弃单值字段。

## 与办公云的关系

LearnArtifact 属于学习领域，只引用办公领域的 Artifact，不拥有或复制 Artifact 实体；一个学习成果可关联 0 到多个办公产物，例如文档、代码仓库与演示材料。

若将来需要区分产物角色，`artifact_refs` 的元素升级为含 `ref` 与 `role` 的对象，并保留字符串简写作兼容，不在本期引入。

`artifact_refs` 只对管理员可见，匿名公开读不下发办公云实体引用。

## JSON 示例

```json
{
  "id": "artifact-chuanchuan",
  "learner_id": "550e8400-e29b-41d4-a716-446655440000",
  "class_id": "demo-programming-1",
  "class_name": "AI编程班",
  "title": "滁州夜市 · 串串摊（复刻版）",
  "note": "照官方版复刻上线：7 天经营、定价备货、三段街、周目奖励、吉祥物收集。",
  "state": "已完成",
  "url": "https://example.com/works/chuanchuan",
  "action": "打开作品 →",
  "artifact_refs": ["artifact-office-1", "artifact-office-2"]
}
```
