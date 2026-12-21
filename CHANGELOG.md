# Changelog

## [Unreleased]

### Added

- Class 新增展示投影字段 `signup` / `note` / `sections`（原 qtclass 侧车归位学习云 Class）；同步 JSON 示例与归属边界
- 新增 Class、Enrollment、LearnArtifact 实体定义，写明 Class 字段归属、状态迁移与报名幂等口径
- Learner 收拢为学习云学习者主体：`user_id` 对齐 qtcloud-auth `sub`；补充展示字段 `name`、`badge`、`note`
- LearnArtifact 补充 `class_name` 展示名，服务作品合集按班级展示

### Changed

- 领域模型从 Learner × Completion + Schedule + Task 切换为 Class、Enrollment、Learner、LearnArtifact

### Removed

- 移除旧的 `Completion`、`Schedule`、`Task` 模型与文档（学习云旧接口已下线）

## [0.1.0] - 2026-08-31

### Added

- 领域模型拆分为两层文档：`learner/`（标准实体：Learner × Completion，JSON 契约）、`schedule/`（核心领域模型：Schedule + Task，设计完成未落码）
- `learner/` 按实体分解为 `learner.md`（Learner）与 `completion.md`（Completion）
- `schedule/` 按实体分解为 `schedule.md`（Schedule）与 `task.md`（Task）
- `index.md` 统一到新口径：Completion 引用 Task（替代课程域 Criterion），补齐 Schedule/Task 实体与文档结构说明

## [0.0.2]

### Changed

- 重构：将 `User` 实体重命名为 `Learner`，更准确地反映学习者主体
- 为 `Learner` 实体添加 `user_id` 字段，预留关联 auth 领域的用户 ID
- 更新 `Completion` 实体的外键引用为 `learner_id`

## [0.0.1]

### Added

- 核心领域模型定义（User、Criterion、Completion）
- 实体关系说明
