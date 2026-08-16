# 无聊么 (BoringApp) 技术设计文档

**日期:** 2026-07-04  
**状态:** 设计中  
**最后更新:** 2026-07-24

---

## 一、系统架构

### 1.1 总体架构图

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

### 1.2 技术栈选型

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

## 二、Monorepo 项目结构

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

## 三、核心数据模型

### 3.1 问题 (Question)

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

### 3.2 投票 (Vote)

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

### 3.3 审核队列 (Review Task)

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

## 四、数据流

### 4.1 用户投票流程

```
1. 用户在 App 中看到问题
2. 用户选择一个选项
3. BFF 接收投票请求 → 调用 API Server
4. API Server 记录投票 → MySQL 存储
5. API Server 返回当前统计数据
6. BFF 聚合数据返回给前端
7. 前端显示各选项的比例
```

### 4.2 用户上传问题流程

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

### 4.3 排序流程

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

## 五、审核系统架构

审核系统采用**插件式架构**，支持灵活扩展：

### 5.1 审核服务架构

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

### 5.2 审核流程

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

### 5.3 AI 审核检查项

- 内容是否过于敏感
- 选项是否有重复
- 问题是否完整
- 图片是否包含违规内容（可选）

---

## 六、排序系统架构

排序系统采用**参数化设计**，支持快速迭代算法：

### 6.1 排序算法接口

```go
type RankingStrategy interface {
  CalculateScore(question *Question, votes map[string]int64) float64
}

type MixedRanking struct {
  strategies map[string]RankingStrategy
  weights    map[string]float64  // 可配置的权重
}
```

### 6.2 排序因子

| 因子 | 权重 | 说明 |
|------|------|------|
| 时间因子 | 0.2 | 新问题优先展示 |
| 热度因子 | 0.5 | 投票人数/参与度高 |
| 随机因子 | 0.3 | 长尾问题也有机会 |

**权重配置可在 MySQL 中动态调整**，无需重新部署服务。

### 6.3 排序算法伪代码

```
score = 0
score += 0.2 * timeScore(question.created_at)
score += 0.5 * popularityScore(votes_count)
score += 0.3 * randomScore()
return score
```

---

## 七、错误处理策略

### 7.1 API Server 错误

- 4xx: 请求错误（参数验证、权限）
- 5xx: 服务器错误（数据库连接、内部异常）

### 7.2 审核服务错误

- AI 调用失败 → 重试 + 转人工审核
- 队列消息处理失败 → 死信队列 + 告警

### 7.3 排序服务错误

- 数据查询失败 → 使用上次的排序结果
- 算法计算异常 → 降级为时间排序

---

## 八、测试策略

### 8.1 单元测试

- 审核策略测试 (AI/Manual)
- 排序算法测试
- 数据模型验证

### 8.2 集成测试

- 投票流程测试
- 问题上传 → 审核 → 发布 完整流程
- 排序系统端到端测试

### 8.3 性能测试

- 并发投票处理
- 审核队列吞吐量
- 排序算法耗时

---

## 九、架构设计决策

### 决策 1: 为什么用 RabbitMQ 而不是 Redis?
- **理由**: 审核任务不能丢失，用户上传的问题很重要
- **方案**: RabbitMQ 提供持久化和可靠性保证
- **升级**: 后续如果需要高速缓存，可以加 Redis

### 决策 2: MVP 阶段不使用 Redis
- **理由**: 用户量还小，数据库查询足够快
- **排序结果缓存**: 用 MySQL 缓存表代替 Redis
- **升级时机**: 待审核问题堆积超过 100 个，或日活超过 10000 时
- **架构预留**: 现在设计好缓存层接口，后续升级到 Redis 时只改存储层

### 决策 3: 数据库和 MQ 的职责分工
- **数据库**: 长期存储业务数据（问题、投票、审核结果）
- **MQ**: 传递异步任务指令（审核队列、排序队列、统计队列）
- **流程**:
  1. 用户上传 → API 存入数据库（status=pending_review）
  2. 同时发送任务到 RabbitMQ
  3. 审核服务从 MQ 消费任务 → 查询数据库 → 更新数据库状态
  4. MQ 中的任务完成后删除
  5. 用户查询时从数据库读取最新状态

### 决策 4: 为什么用 Monorepo?
- 前后端类型共享更方便
- 部署和版本管理更统一
- 工具链统一提高开发效率

### 决策 5: 为什么要优化审核和排序架构?
- 这两个模块是核心差异点，需要频繁迭代
- 插件式架构支持 A/B 测试不同算法
- 用户体验直接依赖这两块

---

## 十、文件注释规范

本项目遵循全局编码规范，所有业务逻辑文件必须在顶部包含标准注释。详见 `CLAUDE.md`。

---

**设计文档版本:** 1.0 (技术设计文档)  
**状态:** 技术方案确认中  
**最后编辑:** 2026-07-24
