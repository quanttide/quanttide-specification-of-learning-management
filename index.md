# 量潮学习管理标准

核心模型：Class、Enrollment、Learner、LearnArtifact。

本领域模型由 quanttide-learn-toolkit 承载（JSON 契约定义）；学习云 provider 负责实现。课程内容归课程云，学习云只管班级、学员归属与学习成果。

## 实体

### Class（班级）

学习班级：教学组织与招生的核心对象。`id`、`course`、`name`、`status`、`start`、`quota`、`window`、`apply` 归学习云；`signup`、`note`、`sections` 等展示投影随班级实体（学习云 Class），由班级 id 关联。

### Enrollment（报名）

班级学员归属：记录某个学习者报了哪个班，报名时保留展示用用户名快照。同一班级同一学员幂等；只有 `recruiting` 班级允许新增报名。

### Learner（学习者）

学习管理领域的学习者主体，不复制账号资料：以 `user_id`（qtcloud-auth `sub`）解析或建立。`user_id` 非空时与学习者一一对应，历史学习者允许先建档后绑定。

### LearnArtifact（学生作品）

学习过程中形成的作品及其班级归属，只引用办公云的 `Artifact`（`artifact_refs`），不复制或拥有该实体。

## 关系

```
Class ──1:N──▶ Enrollment ◀──N:1── Learner
Learner ──1:N──▶ LearnArtifact ◀──N:1── Class
LearnArtifact ──0:N──▶ Artifact（办公云，可选 artifact_refs）
```

## 规则

- `Class.status` 三态 `recruiting → running → closed`，只进不退、逐级迁移；同状态重试视为幂等，回退或跳级返回 409 并附当前状态。
- 同一班级同一学员重复报名返回既有记录且 `created=false`；非 `recruiting` 班级报名返回 409。
- `quota` 首期为自由文案字符串，不推导名额数字，也不做名额校验。
- `Learner.user_id` 非空时与学习者一一对应，写入冲突返回 409；`user_id` 为空的历史学习者允许后续绑定。
- `Enrollment.username` 可为空，报名成立以身份认证为依据，不以身份云返回用户名为前置条件；报名是事实记录，不提供删除。
- 班级与学习者在被报名、课时完成度或学生作品引用时不允许物理删除，返回 409。
- 匿名公开读与内部模型分离：公开学员卡投影为 `id`、`name`、`badge`、`bio`；`user_id`、`note`、`artifact_refs` 只对管理员可见。
- 课时完成度按报名与课时 slug 记录完成事实，`lesson_slug` 视为不透明标识，服务端不校验其对应课程内容；课程内容与版本归课程云。
- 旧的 `Completion`、`Schedule`、`Task` 模型与接口已随学习云收口移除，不再保留。

## 文档结构

- `class/`：`class.md`（Class）、`enrollment.md`（Enrollment）
- `learner/`：`learner.md`（Learner）
- `artifact/`：`learn-artifact.md`（LearnArtifact）
