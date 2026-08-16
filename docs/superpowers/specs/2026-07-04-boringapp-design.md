# 无聊么 (BoringApp) 设计文档

**日期:** 2026-07-04  
**状态:** 设计中  
**最后更新:** 2026-07-04

---

## 一、项目概述

**应用名称:** 无聊么  
**核心功能:** 提供有趣的选择题给用户，用户投票后显示各选项的用户比例，支持用户自定义上传问题（需要审核）。

**示例问题:**
- "今天吃饼了吗？"
  - A. 刚吃过   70%
  - B. 准备吃了  20%
  - C. 我是老板正在准备画饼  10%   80%
   

- "今天辞职了吗？"
  - A. 刚辞职 
  - B. 准备辞职
  - C. 我正要辞人
- "今天上班了吗？"
  - A. 刚上班
  - B. 准备上班
  - C. 提桶跑路
- "今天加班了吗？"
  - A. 刚加班
  - B. 准备加班
  - C. 准备锁门谁都不许走
- "早饭吃的啥？"
  - A. 豆浆包子
  - B. 咖啡面包
- “今天睡了几个小时”
  - A. 6小时
  - B. 8小时
  - C. 10小时
---

## 二、需求确认

### 2.1 产品特性

| 特性 | 决定 |
|------|------|
| **跨平台** | React Native (移动) + Web (React) |
| **用户认证** | 匿名投票，可选择匿名发布问题 |
| **问题内容** | 文本 + 图片/Emoji，2-10 个选项 |
| **审核流程** | 需要审核，支持 AI Agent 审核 + 人工审核 |
| **问题排序** | 混合策略（需要易于迭代优化的架构） |
| **MVP 范围** | 核心功能 + AI 审核 + 排序推荐系统 |

### 2.2 关键约束

- **代码质量:** 后端代码层次性和结构性要优雅
- **审核架构:** 要设计好，方便支持 AI Agent 审核
- **排序系统:** 要设计灵活，方便不断迭代
- **Tech Stack:** 
  - Frontend: React (Web) + React Native (Mobile) + NestJS (BFF)
  - Backend: Go + Gin + GORM + MySQL
  - Queue: RabbitMQ (MVP 阶段)
  - Project: Monorepo (pnpm workspaces)

---

## 三、系统架构

### 3.1 总体架构图

```
┌─────────────────────────┐
│  React Native App       │
└────────────┬────────────┘
             │
┌────────────▼────────────┐
│   NestJS BFF Layer      │
│  (数据聚合、认证检查)    │
└────────────┬────────────┘
             │
┌────────────▼──────────────────────────┐
│     Go + Gin API Server               │
│  ├─ 问题管理 CRUD                     │
│  ├─ 投票处理                         │
│  ├─ 用户认证                         │
│  └─ 数据持久化 (MySQL)                │
└────────┬───────────────────┬──────────┘
         │                   │
         │              ┌────▼──────────┐
         │              │  MySQL DB    │
         │              └─────────────┘
         │
┌────────▼──────────────────┐
│  RabbitMQ Message Queue  │
│  ├─ 审核队列             │
│  ├─ 排序队列             │
│  └─ 统计队列             │
└────┬───────────┬───────────┬──────────┘
     │           │           │
┌────▼────┐ ┌───▼────┐ ┌───▼─────┐
│审核服务  │ │排序服务 │ │统计服务  │
│(AI/Manual)│ │(Ranking)│ │(Stats)   │
└──────────┘ └────────┘ └─────────┘
```

### 3.2 技术栈详细选型

**前端 (Node.js 技术栈):**
```
Web:           React 18 + TypeScript + Vite + Ant Design
Mobile:        React Native + TypeScript + React Native Paper
BFF:           NestJS + TypeScript + Express
状态管理 (Web):  Redux Toolkit
状态管理 (Mobile): Zustand
```

**后端 (Go 技术栈):**
```
API Server:    Go + Gin + GORM + MySQL
消息队列:       RabbitMQ
代码结构:       cmd/ internal/ pkg/ 分层
```

**工具链:**
```
Monorepo:      pnpm workspaces + Turborepo
代码质量:       TypeScript + ESLint + Prettier
Git hooks:     Husky + lint-staged
```

---

## 四、Monorepo 项目结构

```
boringapp/
├── apps/
│   ├── web/                    # Web 前端 (React)
│   │   ├── src/
│   │   ├── package.json
│   │   └── vite.config.ts
│   │
│   ├── mobile/                 # React Native 移动版
│   │   ├── src/
│   │   ├── package.json
│   │   └── metro.config.js
│   │
│   └── bff/                    # NestJS BFF 层
│       ├── src/
│       │   ├── controllers/
│       │   ├── services/
│       │   ├── guards/
│       │   └── interceptors/
│       ├── package.json
│       └── tsconfig.json
│
├── packages/
│   ├── ui-components/          # 共享的 UI 组件库
│   ├── shared-types/           # 共享的 TypeScript 类型定义
│   ├── api-client/             # 前端调用 BFF 的客户端
│   └── utils/                  # 工具函数
│
├── backend/                    # Go 后端服务
│   ├── cmd/
│   │   ├── api-server/         # 主 API 服务
│   │   ├── review-service/     # 审核服务
│   │   ├── ranking-service/    # 排序服务
│   │   └── stats-service/      # 统计服务
│   ├── internal/
│   │   ├── models/
│   │   ├── handlers/
│   │   ├── services/
│   │   ├── repositories/
│   │   └── middleware/
│   ├── pkg/
│   │   ├── config/
│   │   ├── logger/
│   │   └── utils/
│   ├── go.mod
│   ├── Dockerfile
│   └── docker-compose.yml
│
├── docs/
│   ├── superpowers/
│   │   └── specs/              # 设计文档
│   └── api/                    # API 文档
│
├── pnpm-workspace.yaml         # Monorepo 配置
├── turbo.json                  # Turborepo 任务编排
└── package.json
```

---

## 五、核心数据模型

### 5.1 问题 (Question)

```sql
CREATE TABLE questions (
  id BIGINT PRIMARY KEY,
  title VARCHAR(500) NOT NULL,
  description TEXT,
  options JSON NOT NULL,  -- [{id, text, image_url}, ...]
  creator_id VARCHAR(100),  -- NULL if anonymous
  is_anonymous BOOLEAN,
  status ENUM('pending_review', 'approved', 'rejected', 'active', 'archived'),
  created_at TIMESTAMP,
  updated_at TIMESTAMP,
  review_note TEXT  -- 审核意见
);
```

### 5.2 投票 (Vote)

```sql
CREATE TABLE votes (
  id BIGINT PRIMARY KEY,
  question_id BIGINT NOT NULL,
  option_id VARCHAR(100) NOT NULL,
  voter_id VARCHAR(100),  -- NULL if anonymous
  created_at TIMESTAMP,
  UNIQUE KEY (question_id, voter_id, option_id)
);
```

### 5.3 审核队列 (Review Task)

```sql
CREATE TABLE review_tasks (
  id BIGINT PRIMARY KEY,
  question_id BIGINT NOT NULL,
  reviewer_type ENUM('ai', 'manual'),
  status ENUM('pending', 'processing', 'approved', 'rejected'),
  result TEXT,
  created_at TIMESTAMP,
  updated_at TIMESTAMP
);
```

---

## 六、数据流

### 6.1 用户投票流程

```
1. 用户在 App 中看到问题
2. 用户选择一个选项
3. BFF 接收投票请求 → 调用 API Server
4. API Server 记录投票 → MySQL 存储
5. API Server 返回当前统计数据
6. BFF 聚合数据返回给前端
7. 前端显示各选项的比例
```

### 6.2 用户上传问题流程

```
1. 用户在 App 中上传问题（可选择匿名）
2. BFF 接收请求 → 调用 API Server
3. API Server 创建问题（status=pending_review）
4. API Server 向 RabbitMQ 发送审核任务
5. 审核服务消费队列
   ├─ AI Agent 审核（检查内容合规性）
   └─ 如果 AI 有疑虑 → 转到人工审核
6. 审核完成 → 更新 question status
7. 问题状态变为 'active' → 可以出现在问卷列表
```

### 6.3 排序流程

```
1. 定时任务（每 5 分钟）触发
2. 排序服务从 RabbitMQ 消费排序任务
3. 从 MySQL 查询所有 active 问题的投票数据
4. 根据混合算法计算排序分数
   ├─ 新问题：时间权重高
   ├─ 热门问题：投票人数权重高
   ├─ 长尾问题：随机展示权重
5. 排序结果写入 MySQL cache 表
6. API Server 从 cache 表读取排序结果返回给 BFF
```

---

## 七、审核系统架构（重点）

审核系统采用**插件式架构**，支持灵活扩展：

### 7.1 审核服务架构

```go
// 审核接口定义
type ReviewStrategy interface {
  Review(ctx context.Context, question *Question) (*ReviewResult, error)
}

// AI 审核实现
type AIReviewer struct {
  client AIClient  // 可以是 OpenAI、Claude 等
}

// 人工审核实现
type ManualReviewer struct {
  // 分配给审核员
}

// 审核管道
type ReviewPipeline struct {
  strategies []ReviewStrategy
}
```

### 7.2 审核流程

```
新问题提交
    ↓
AI 审核 (第一道)
    ├─ 通过 → 直接发布 ✓
    ├─ 明确违规 → 拒绝 ✗
    └─ 有疑虑 → 人工审核
          ↓
      人工审核员处理
          ├─ 通过 → 发布 ✓
          └─ 拒绝 → 退回 ✗
```

### 7.3 AI 审核检查项

- 内容是否过于敏感
- 选项是否有重复
- 问题是否完整
- 图片是否包含违规内容（可选）

---

## 八、排序系统架构（重点）

排序系统采用**参数化设计**，支持快速迭代算法：

### 8.1 排序算法接口

```go
type RankingStrategy interface {
  CalculateScore(question *Question, votes map[string]int64) float64
}

type MixedRanking struct {
  strategies map[string]RankingStrategy
  weights    map[string]float64  // 可配置的权重
}
```

### 8.2 排序因子

| 因子 | 权重 | 说明 |
|------|------|------|
| 时间因子 | 0.2 | 新问题优先展示 |
| 热度因子 | 0.5 | 投票人数/参与度高 |
| 随机因子 | 0.3 | 长尾问题也有机会 |

**权重配置可在 MySQL 中动态调整**，无需重新部署服务。

### 8.3 排序算法伪代码

```
score = 0
score += 0.2 * timeScore(question.created_at)
score += 0.5 * popularityScore(votes_count)
score += 0.3 * randomScore()
return score
```

---

## 九、错误处理策略

### 9.1 API Server 错误

- 4xx: 请求错误（参数验证、权限）
- 5xx: 服务器错误（数据库连接、内部异常）

### 9.2 审核服务错误

- AI 调用失败 → 重试 + 转人工审核
- 队列消息处理失败 → 死信队列 + 告警

### 9.3 排序服务错误

- 数据查询失败 → 使用上次的排序结果
- 算法计算异常 → 降级为时间排序

---

## 十、测试策略

### 10.1 单元测试

- 审核策略测试 (AI/Manual)
- 排序算法测试
- 数据模型验证

### 10.2 集成测试

- 投票流程测试
- 问题上传 → 审核 → 发布 完整流程
- 排序系统端到端测试

### 10.3 性能测试

- 并发投票处理
- 审核队列吞吐量
- 排序算法耗时

---

## 十一、MVP 交付物

### Phase 1: 基础投票系统 (Week 1-2)
- [ ] Web 和 Mobile 基础 UI
- [ ] API Server 问题和投票 API
- [ ] 匿名投票和比例显示

### Phase 2: 问题上传和审核 (Week 3-4)
- [ ] 用户上传问题 API
- [ ] RabbitMQ 集成
- [ ] AI 审核服务（初版）
- [ ] 人工审核后台

### Phase 3: 排序推荐系统 (Week 5)
- [ ] 排序服务和算法
- [ ] 热榜排序
- [ ] 权重配置管理

### Phase 4: 测试和优化 (Week 6)
- [ ] 单元测试覆盖
- [ ] 集成测试
- [ ] 性能优化

---

## 十二、设计决策

### 决策 1: 为什么用 RabbitMQ 而不是 Redis?
- 审核任务不能丢失，用户上传的问题很重要
- RabbitMQ 提供持久化和可靠性保证
- 后续如果需要高速缓存，可以加 Redis

### 决策 4: MVP 阶段不使用 Redis
- **理由**：用户量还小，数据库查询足够快
- **排序结果缓存**：用 MySQL 缓存表代替 Redis
- **升级时机**：待审核问题堆积超过 100 个，或日活超过 10000 时
- **架构预留**：现在设计好缓存层接口，后续升级到 Redis 时只改存储层

### 决策 5: 数据库和 MQ 的职责分工
- **数据库**：长期存储业务数据（问题、投票、审核结果）
- **MQ**：传递异步任务指令（审核队列、排序队列、统计队列）
- **流程**：
  1. 用户上传 → API 存入数据库（status=pending_review）
  2. 同时发送任务到 RabbitMQ
  3. 审核服务从 MQ 消费任务 → 查询数据库 → 更新数据库状态
  4. MQ 中的任务完成后删除
  5. 用户查询时从数据库读取最新状态

### 决策 2: 为什么用 Monorepo?
- 前后端类型共享更方便
- 部署和版本管理更统一
- 工具链统一提高开发效率

### 决策 3: 为什么要优化审核和排序架构?
- 这两个模块是核心差异点，需要频繁迭代
- 插件式架构支持 A/B 测试不同算法
- 用户体验直接依赖这两块

---

## 十三、下一步

- [ ] 用户确认设计
- [ ] 调用 writing-plans 技能制定实现计划
- [ ] 开始开发

---

**设计文档版本:** 1.0  
**状态:** 待用户审核  
**最后编辑:** 2026-07-04