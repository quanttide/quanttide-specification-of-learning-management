# 量潮学习管理标准

核心模型：Class、Enrollment、Learner、LearnArtifact。

本领域模型由 quanttide-learn-toolkit 承载（JSON 契约定义）；学习云 provider 负责实现。课程内容归课程云，学习云只管班级、学员归属与学习成果。

## 实体

### Class（班级）

学习班级：教学组织与招生的核心对象。`id`、`course`、`name`、`status`、`start`、`quota`、`window`、`apply` 归学习云；`signup`、`note`、`sections` 等展示投影留在 qtclass，由班级 id 关联。

### Enrollment（报名）

班级学员归属：记录某个学习者报了哪个班，报名时保留展示用用户名快照。同一班级同一学员幂等；只有 `recruiting` 班级允许新增报名。

### Learner（学习者）

学习管理领域的学习者主体，不复制账号资料：以 `user_id`（qtcloud-auth `sub`）解析或建立。

### LearnArtifact（学生作品）

学习过程中形成的作品及其班级归属，只引用办公云的 `Artifact`（`artifact_ref`），不复制或拥有该实体。

## 关系

```
Class ──1:N──▶ Enrollment ◀──N:1── Learner
Learner ──1:N──▶ LearnArtifact ◀──N:1── Class
LearnArtifact ──0:N──▶ Artifact（办公云，可选 artifact_ref）
```

## 规则

- `Class.status` 三态 `recruiting → running → closed`，只进不退、逐级迁移；同状态重试视为幂等，回退或跳级返回 409 并附当前状态。
- 同一班级同一学员重复报名返回既有记录且 `created=false`；非 `recruiting` 班级报名返回 409。
- `quota` 首期为自由文案字符串，不推导名额数字，也不做名额校验。
- 旧 `Completion` × `Schedule` + `Task` 模型冻结，新实现不得引用；待旧接口下线后移除。

## 文档结构

- `class/`：`class.md`（Class）、`enrollment.md`（Enrollment）
- `learner/`：`learner.md`（Learner）；`completion.md` 冻结
- `artifact/`：`learn-artifact.md`（LearnArtifact）
- `schedule/`：`schedule.md`、`task.md` 冻结
