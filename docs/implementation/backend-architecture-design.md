# 后端技术实现方案 - Phase 1 基础投票系统

## 1. 整体架构

```
┌─────────────────────────────────────────────┐
│           HTTP Clients (Web/Mobile)          │
└────────────────────┬────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────┐
│         NestJS BFF (API Gateway)            │
│  ├─ QuestionsController                     │
│  ├─ VotesController                         │
│  └─ axios (调用 Go 后端)                     │
└────────────────────┬────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────┐
│         Go REST API Backend (Gin)           │
│                                              │
│  ┌──────────────────────────────────────┐   │
│  │  Layer: HTTP Handlers                │   │
│  │  ├─ QuestionHandler                  │   │
│  │  └─ VoteHandler                      │   │
│  └──────────────────────────────────────┘   │
│                    ▲                        │
│  ┌──────────────────┼──────────────────┐   │
│  │ Layer: Services  │                  │   │
│  │ ├─ QuestionService                  │   │
│  │ └─ VoteService                      │   │
│  └──────────────────┼──────────────────┘   │
│                    ▲                        │
│  ┌──────────────────┼──────────────────┐   │
│  │ Layer: Repositories                 │   │
│  │ ├─ QuestionRepository               │   │
│  │ └─ VoteRepository                   │   │
│  └──────────────────┼──────────────────┘   │
│                    ▲                        │
└────────────────────┼────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────┐
│    PostgreSQL Database (Persistence)        │
│  ├─ questions table                         │
│  ├─ votes table                             │
│  └─ pgvector extension (Phase 2+)           │
└─────────────────────────────────────────────┘
```

---

## 2. 模块设计

### 2.1 数据模型层 (internal/models)

#### 核心模型
1. **Question** - 问题实体
   - 字段: ID, Title, Description, Options(JSON), CreatorID, IsAnonymous, Status, CreatedAt, UpdatedAt, ReviewNote
   - 职责: 表示一个投票问题的数据模型
   - 数据库表: `questions`

2. **Vote** - 投票记录实体
   - 字段: ID, QuestionID, OptionID, VoterID, CreatedAt
   - 职责: 记录每一次用户投票
   - 数据库表: `votes`
   - 约束: (question_id, voter_id, option_id) UNIQUE 防止重复投票

3. **VoteCount** - 投票统计 DTO
   - 字段: OptionID, Count
   - 职责: 统计每个选项的投票数
   - 用途: API 响应数据

4. **QuestionWithStats** - 问题详情 DTO
   - 字段: *Question, VoteCounts[], TotalVotes
   - 职责: 返回问题及其投票统计信息
   - 用途: API 响应和跨层通信

5. **QuestionStatus** - 问题状态枚举
   - 值: pending_review, approved, rejected, active, archived
   - 职责: 定义问题的生命周期状态

#### 关键设计决策
- ✅ Options 存储为 JSON 支持灵活的选项结构
- ✅ VoterID 允许为空以支持匿名投票
- ✅ 独立的 VoteCount DTO 用于统计查询，减少网络传输

---

### 2.2 数据访问层 - Repositories (internal/repositories)

#### QuestionRepository 接口

```go
type QuestionRepository interface {
    // 创建新问题
    Create(ctx context.Context, q *Question) error
    
    // 根据 ID 获取单个问题
    GetByID(ctx context.Context, id int64) (*Question, error)
    
    // 获取激活状态的问题列表（分页）
    GetActive(ctx context.Context, limit int, offset int) ([]*Question, error)
    
    // 更新问题信息
    Update(ctx context.Context, q *Question) error
}
```

**实现类: questionRepository**
- 依赖: gorm.DB (GORM ORM 框架)
- 职责:
  - 数据库 CRUD 操作
  - Query 构建和执行
  - 错误转化为应用层错误
  
**关键方法实现**:
- Create: INSERT 并自动获取自增 ID
- GetByID: SELECT * WHERE id = ? （单行查询）
- GetActive: SELECT * WHERE status='active' ORDER BY created_at DESC LIMIT ? OFFSET ? （分页查询）
- Update: UPDATE 整行数据

---

#### VoteRepository 接口

```go
type VoteRepository interface {
    // 创建投票记录
    Create(ctx context.Context, v *Vote) error
    
    // 获取某个问题的投票统计
    GetVoteCounts(ctx context.Context, questionID int64) ([]VoteCount, error)
    
    // 检查用户是否已投票
    GetUserVote(ctx context.Context, questionID int64, voterID string) (*Vote, error)
}
```

**实现类: voteRepository**
- 依赖: gorm.DB
- 职责:
  - 投票数据的 CRUD
  - 投票统计计算
  - 防重复投票检查
  
**关键方法实现**:
- Create: INSERT 投票记录 （带 UNIQUE 约束保护）
- GetVoteCounts: SELECT option_id, COUNT(*) GROUP BY option_id （聚合查询）
- GetUserVote: SELECT * WHERE question_id = ? AND voter_id = ? （检查已投票）

**关键设计决策**:
- ✅ GetVoteCounts 使用 GROUP BY 在数据库端聚合，减少应用层处理
- ✅ GetUserVote 返回 nil（不是错误）如果用户未投票，简化调用逻辑
- ✅ Create 依赖 UNIQUE 约束防止重复投票

---

### 2.3 业务逻辑层 - Services (internal/services)

#### QuestionService 接口

```go
type QuestionService interface {
    // 获取问题列表（分页）
    GetQuestions(ctx context.Context, page int, pageSize int) ([]*Question, error)
    
    // 获取问题详情（含投票统计）
    GetQuestionDetail(ctx context.Context, id int64) (*QuestionWithStats, error)
}
```

**实现类: questionService**
- 依赖: QuestionRepository, VoteRepository
- 职责:
  - 查询逻辑的编排
  - 参数验证和默认值处理
  - DTO 组装（Question + VoteCounts → QuestionWithStats）
  - 错误转化为业务错误

**关键方法实现**:
- GetQuestions:
  1. 验证分页参数（page >= 1, pageSize 1-100）
  2. 计算数据库 offset
  3. 调用 Repository.GetActive() 获取数据
  4. 返回问题列表

- GetQuestionDetail:
  1. 调用 Repository.GetByID() 获取问题
  2. 调用 VoteRepository.GetVoteCounts() 获取投票统计
  3. 计算总投票数
  4. 组装 QuestionWithStats 返回

**关键设计决策**:
- ✅ 分页参数有合理的默认值和范围检查
- ✅ Service 不涉及 HTTP 细节，纯业务逻辑
- ✅ 两个 Repository 的调用独立，便于测试

---

#### VoteService 接口

```go
type VoteService interface {
    // 提交投票
    Vote(ctx context.Context, questionID int64, optionID string, voterID string) error
}
```

**实现类: voteService**
- 依赖: VoteRepository, QuestionRepository
- 职责:
  - 投票前的验证逻辑
  - 业务规则检查
  - 防重复投票
  - 错误处理

**关键方法实现 - Vote()**:
1. 验证问题存在: Repository.GetByID()
2. 验证问题激活: question.Status == StatusActive
3. 检查重复投票: Repository.GetUserVote()
4. 创建投票: Repository.Create()
5. 错误处理: 返回明确的业务错误信息

**关键设计决策**:
- ✅ 三层验证: 问题存在 → 问题激活 → 未重复投票
- ✅ 依赖 Repository 层的 UNIQUE 约束作为最后防线
- ✅ 所有错误有明确的业务含义

---

### 2.4 HTTP 处理层 - Handlers (internal/handlers)

#### QuestionHandler

**职责**: 处理问题相关的 HTTP 请求
- 路由注册: `/api/questions` (GET), `/api/questions/:id` (GET)
- 参数解析和验证
- 调用 Service 层
- 响应格式化

**依赖**: QuestionService

**端点 1: GET /api/questions**
```
查询参数:
  - page (默认 1)
  - pageSize (默认 20, 最大 100)

流程:
  1. 解析查询参数
  2. 调用 Service.GetQuestions()
  3. 返回 { data: [...questions], page, pageSize }

错误处理:
  - 参数无效 → 400
  - 服务异常 → 500
```

**端点 2: GET /api/questions/:id**
```
路径参数:
  - id: 问题 ID

流程:
  1. 解析 ID
  2. 调用 Service.GetQuestionDetail()
  3. 返回 { data: QuestionWithStats }

错误处理:
  - ID 无效 → 400
  - 问题不存在 → 404/500（取决于业务）
  - 服务异常 → 500
```

---

#### VoteHandler

**职责**: 处理投票相关的 HTTP 请求
- 路由注册: `/api/votes` (POST)
- 请求体验证
- 调用 Service 层
- 错误响应

**依赖**: VoteService

**端点: POST /api/votes**
```
请求体:
{
  "question_id": 123,
  "option_id": "opt_1",
  "voter_id": "voter_uuid"
}

流程:
  1. 解析 JSON 请求体
  2. 验证必填字段
  3. 调用 Service.Vote()
  4. 返回 { message: "vote recorded successfully" }

错误处理:
  - 请求体无效 → 400
  - 问题不存在 → 400/404
  - 用户已投票 → 400
  - 问题不激活 → 400
  - 服务异常 → 500
```

---

### 2.5 配置层 - Config (internal/config)

#### DatabaseConfig (database.go)

**职责**: 初始化数据库连接
- 从环境变量读取 DB_DSN
- 创建 GORM DB 实例
- 处理连接失败

**函数**:
```go
func InitDatabase() (*gorm.DB, error)
```

**关键点**:
- ✅ 支持环境变量配置
- ✅ 有合理的默认值
- ✅ 连接失败返回有意义的错误

---

### 2.6 主程序 - Main (cmd/api-server/main.go)

**职责**: 应用程序启动和初始化
- 初始化数据库连接
- 依赖注入（DI）
- Gin 引擎配置
- 路由注册
- 启动服务器

**依赖注入顺序**:
```
1. 初始化 DB
   ↓
2. 创建 Repositories (依赖 DB)
   ↓
3. 创建 Services (依赖 Repositories)
   ↓
4. 创建 Handlers (依赖 Services)
   ↓
5. 注册路由到 Gin
   ↓
6. 启动服务器
```

**关键中间件**:
- CORS 中间件: 支持跨域请求
- 错误处理中间件: 全局错误处理（可选，Phase 1 在 Handler 中处理）

---

## 3. 数据流示例

### 场景 1: 用户获取问题列表

```
HTTP GET /api/questions?page=1&pageSize=20
    ↓
QuestionHandler.GetQuestions()
    │
    ├─ 解析参数: page=1, pageSize=20
    │
    ├─ 调用 QuestionService.GetQuestions(ctx, 1, 20)
    │   │
    │   ├─ 验证参数
    │   │
    │   ├─ 调用 QuestionRepository.GetActive(ctx, 20, 0)
    │   │   │
    │   │   └─ SQL: SELECT * FROM questions 
    │   │         WHERE status='active' 
    │   │         ORDER BY created_at DESC 
    │   │         LIMIT 20 OFFSET 0
    │   │   └─ 返回 []*Question
    │   │
    │   └─ 返回 []*Question
    │
    ├─ 构造响应
    │
    └─ HTTP 200 
       {
         "data": [...],
         "page": 1,
         "pageSize": 20
       }
```

---

### 场景 2: 用户投票

```
HTTP POST /api/votes
{ "question_id": 123, "option_id": "opt_1", "voter_id": "uuid" }
    ↓
VoteHandler.Vote()
    │
    ├─ 解析请求体: req
    │
    ├─ 调用 VoteService.Vote(ctx, 123, "opt_1", "uuid")
    │   │
    │   ├─ 调用 QuestionRepository.GetByID(ctx, 123)
    │   │   └─ SQL: SELECT * FROM questions WHERE id=123
    │   │   └─ 返回 *Question
    │   │
    │   ├─ 检查 question.Status == "active"
    │   │   ❌ 如果不激活 → 返回错误
    │   │
    │   ├─ 调用 VoteRepository.GetUserVote(ctx, 123, "uuid")
    │   │   └─ SQL: SELECT * FROM votes 
    │   │         WHERE question_id=123 AND voter_id="uuid"
    │   │   └─ 返回 *Vote 或 nil
    │   │
    │   ├─ 如果已投票 → 返回错误
    │   │
    │   ├─ 调用 VoteRepository.Create(ctx, &Vote{...})
    │   │   └─ SQL: INSERT INTO votes (...)
    │   │   └─ UNIQUE 约束保护: (question_id, voter_id, option_id)
    │   │   └─ 成功返回
    │   │
    │   └─ 返回 nil（成功）
    │
    └─ HTTP 200 { "message": "vote recorded successfully" }
```

---

### 场景 3: 用户获取问题详情（含投票统计）

```
HTTP GET /api/questions/123
    ↓
QuestionHandler.GetQuestionDetail()
    │
    ├─ 解析 ID: 123
    │
    ├─ 调用 QuestionService.GetQuestionDetail(ctx, 123)
    │   │
    │   ├─ 调用 QuestionRepository.GetByID(ctx, 123)
    │   │   └─ SQL: SELECT * FROM questions WHERE id=123
    │   │   └─ 返回 *Question
    │   │
    │   ├─ 调用 VoteRepository.GetVoteCounts(ctx, 123)
    │   │   └─ SQL: SELECT option_id, COUNT(*) as count 
    │   │         FROM votes 
    │   │         WHERE question_id=123 
    │   │         GROUP BY option_id
    │   │   └─ 返回 []VoteCount
    │   │
    │   ├─ 计算总投票数: sum(voteCounts[].count)
    │   │
    │   ├─ 组装 QuestionWithStats{
    │   │     Question: *question,
    │   │     VoteCounts: []VoteCount,
    │   │     TotalVotes: int64
    │   │   }
    │   │
    │   └─ 返回 *QuestionWithStats
    │
    └─ HTTP 200 
       {
         "data": {
           "id": 123,
           "title": "...",
           "options": [...],
           "vote_counts": [
             {"option_id": "opt_1", "count": 10},
             {"option_id": "opt_2", "count": 8}
           ],
           "total_votes": 18
         }
       }
```

---

## 4. 类和接口汇总

### 模型层 (internal/models/)
| 文件 | 类型 | 名称 | 职责 |
|------|------|------|------|
| question.go | struct | Question | 问题实体 |
| question.go | struct | Option | 选项结构 |
| question.go | const | QuestionStatus | 问题状态枚举 |
| question.go | struct | QuestionWithStats | 问题 + 统计 DTO |
| vote.go | struct | Vote | 投票实体 |
| vote.go | struct | VoteCount | 投票统计 DTO |

### Repository 层 (internal/repositories/)
| 文件 | 类型 | 名称 | 职责 |
|------|------|------|------|
| question_repo.go | interface | QuestionRepository | 问题数据访问接口 |
| question_repo.go | struct | questionRepository | 问题数据访问实现 |
| vote_repo.go | interface | VoteRepository | 投票数据访问接口 |
| vote_repo.go | struct | voteRepository | 投票数据访问实现 |

### Service 层 (internal/services/)
| 文件 | 类型 | 名称 | 职责 |
|------|------|------|------|
| question_service.go | interface | QuestionService | 问题业务逻辑接口 |
| question_service.go | struct | questionService | 问题业务逻辑实现 |
| vote_service.go | interface | VoteService | 投票业务逻辑接口 |
| vote_service.go | struct | voteService | 投票业务逻辑实现 |

### Handler 层 (internal/handlers/)
| 文件 | 类型 | 名称 | 职责 |
|------|------|------|------|
| question_handler.go | struct | QuestionHandler | 问题 HTTP 处理 |
| vote_handler.go | struct | VoteHandler | 投票 HTTP 处理 |
| vote_handler.go | struct | VoteRequest | 投票请求 DTO |

### Config 层 (internal/config/)
| 文件 | 类型 | 名称 | 职责 |
|------|------|------|------|
| database.go | func | InitDatabase() | 数据库初始化 |

---

## 5. 关键设计原则

### ✅ 分层架构
- **Models**: 纯数据结构，无业务逻辑
- **Repositories**: 数据访问，SQL 操作
- **Services**: 业务逻辑编排，验证
- **Handlers**: HTTP 请求处理，参数解析

### ✅ 接口驱动设计
- Repository 和 Service 都定义接口
- 便于单元测试（可 mock）
- 降低模块间耦合

### ✅ 错误处理
- 所有 error 都用 fmt.Errorf wrap with context
- 不吞掉任何 error
- Service 返回业务错误，Handler 转化为 HTTP 错误

### ✅ 依赖注入
- main.go 中手动构建依赖树
- 避免全局变量和 init()
- 便于测试和替换实现

### ✅ 数据库设计
- UNIQUE 约束防止重复投票
- 外键约束保证数据一致性
- JSON 字段存储选项信息

---

## 6. 实现顺序建议

按依赖关系从底向上：
1. **Models** (Task 1) - 定义所有数据结构
2. **Repositories** (Task 2-3) - 实现数据访问
3. **Services** (Task 4-5) - 实现业务逻辑
4. **Handlers** (Task 6-7) - 实现 HTTP 接口
5. **Main** (Task 1 Step 6) - 依赖注入和启动
6. **Tests** (Task 11) - 集成测试

这样每一层的实现都有清晰的依赖，便于独立开发和测试。

