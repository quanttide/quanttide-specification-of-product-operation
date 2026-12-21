# CHANGELOG

所有显著变更都将记录在此文件中。

格式基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.0.0/)。

版本遵循语义化版本规范：0.0.x（探索期）→ 0.x.y（验证期）→ x.y.z（正式期）

---

## [Unreleased]

## [0.1.4] - 2026-12-21

### 变更

- 重写 users/map.md「用户故事地图」：补纵向优先级、交付切片边界、展示规则、数据约束与规格边界，并加 ASCII 布局演示

## [0.1.3] - 2026-12-21

### 新增

- 新增 users/map.md「用户故事地图」：已建档用户故事按用户旅程位置组织成图，属性为 id、journeys、placements 与审计四键

## [0.1.2] - 2026-12-20

### 新增

- 新增 users/relation.md「FeedbackToStory」：反馈与用户故事的多对多关联记录，属性为 id、feedback_id、story_id 与审计四键

### 变更

- 反馈与用户故事文档迁入 users/；配对方式由同名配对改为 FeedbackToStory 关联记录

## [0.1.1] - 2026-12-20

### 变更

- 用户故事与反馈均增加审计属性：created_by、updated_by（用户 UUID），created_at、updated_at（ISO 8601 日期时间，带时区偏移）

## [0.1.0] - 2026-12-20

### 新增

- 仓库初始化：README、index、myst 配置与许可
- 新增 stories/index.md「用户故事」：定义（加工品、三段齐、验收可判、事实可回查）与属性（id、name、label、story.who/what/why、criteria.given/when/then）
- 新增 feedbacks/index.md「反馈」：定义（原话、不设加工属性、同名配对）与属性（id、content）

### 变更

- 用户故事示例精修：`what`/`why` 收为单一能力与收益，验收判到新课本身并给出断层判定口径，`label` 由「体系诊断」改为「衔接诊断」
