# Phase 1: 基础投票系统 Implementation Plan - Part 2 (Tasks 6-10)

## Task 6: 实现 Question Handler（HTTP API）

**Files:**
- Create: `backend/internal/handlers/question_handler.go`

**Interfaces:**
- Consumes: `QuestionService` from Task 4, `*gin.Engine` from main.go
- Produces:
  - GET `/api/questions?page=1&pageSize=20` - 获取问题列表
  - GET `/api/questions/:id` - 获取问题详情（包含投票统计）

**Steps:**

- [ ] **Step 1: 实现 Question Handler**

创建文件 `backend/internal/handlers/question_handler.go`：

```go
package handlers

import (
	"strconv"

	"github.com/gin-gonic/gin"
	"github.com/boringapp/backend/internal/services"
)

type QuestionHandler struct {
	service services.QuestionService
}

func NewQuestionHandler(service services.QuestionService) *QuestionHandler {
	return &QuestionHandler{service: service}
}

func (h *QuestionHandler) RegisterRoutes(r *gin.Engine) {
	questions := r.Group("/api/questions")
	{
		questions.GET("", h.GetQuestions)
		questions.GET("/:id", h.GetQuestionDetail)
	}
}

func (h *QuestionHandler) GetQuestions(c *gin.Context) {
	page := 1
	pageSize := 20

	if p := c.Query("page"); p != "" {
		if parsed, err := strconv.Atoi(p); err == nil && parsed > 0 {
			page = parsed
		}
	}

	if ps := c.Query("pageSize"); ps != "" {
		if parsed, err := strconv.Atoi(ps); err == nil && parsed > 0 && parsed <= 100 {
			pageSize = parsed
		}
	}

	questions, err := h.service.GetQuestions(c.Request.Context(), page, pageSize)
	if err != nil {
		c.JSON(500, gin.H{"error": err.Error()})
		return
	}

	c.JSON(200, gin.H{
		"data": questions,
		"page": page,
		"pageSize": pageSize,
	})
}

func (h *QuestionHandler) GetQuestionDetail(c *gin.Context) {
	idStr := c.Param("id")
	id, err := strconv.ParseInt(idStr, 10, 64)
	if err != nil {
		c.JSON(400, gin.H{"error": "invalid question id"})
		return
	}

	detail, err := h.service.GetQuestionDetail(c.Request.Context(), id)
	if err != nil {
		c.JSON(500, gin.H{"error": err.Error()})
		return
	}

	c.JSON(200, gin.H{"data": detail})
}
```

- [ ] **Step 2: Commit**

```bash
git add backend/internal/handlers/question_handler.go
git commit -m "feat: implement question HTTP handler"
```

---

## Task 7: 实现 Vote Handler（HTTP API）

**Files:**
- Create: `backend/internal/handlers/vote_handler.go`

**Interfaces:**
- Consumes: `VoteService` from Task 5
- Produces:
  - POST `/api/votes` - 提交投票 (body: {questionID, optionID, voterID})

**Steps:**

- [ ] **Step 1: 实现 Vote Handler**

创建文件 `backend/internal/handlers/vote_handler.go`：

```go
package handlers

import (
	"github.com/gin-gonic/gin"
	"github.com/boringapp/backend/internal/services"
)

type VoteHandler struct {
	service services.VoteService
}

type VoteRequest struct {
	QuestionID int64  `json:"question_id" binding:"required"`
	OptionID   string `json:"option_id" binding:"required"`
	VoterID    string `json:"voter_id" binding:"required"`
}

func NewVoteHandler(service services.VoteService) *VoteHandler {
	return &VoteHandler{service: service}
}

func (h *VoteHandler) RegisterRoutes(r *gin.Engine) {
	votes := r.Group("/api/votes")
	{
		votes.POST("", h.Vote)
	}
}

func (h *VoteHandler) Vote(c *gin.Context) {
	var req VoteRequest

	if err := c.ShouldBindJSON(&req); err != nil {
		c.JSON(400, gin.H{"error": "invalid request"})
		return
	}

	err := h.service.Vote(c.Request.Context(), req.QuestionID, req.OptionID, req.VoterID)
	if err != nil {
		c.JSON(400, gin.H{"error": err.Error()})
		return
	}

	c.JSON(200, gin.H{"message": "vote recorded successfully"})
}
```

- [ ] **Step 2: 说明**

**注意：** main.go 中的依赖注入已在 Task 1 Step 6 中完成，此步无需修改。

- [ ] **Step 3: Commit**

```bash
git add backend/internal/handlers/vote_handler.go backend/cmd/api-server/main.go
git commit -m "feat: implement vote HTTP handler and register routes"
```

---

## Task 8: 创建共享类型定义

**Files:**
- Create: `packages/shared-types/src/question.ts`
- Create: `packages/shared-types/src/vote.ts`
- Create: `packages/shared-types/src/index.ts`

**Steps:**

- [ ] **Step 1: 创建 Question 类型**

创建文件 `packages/shared-types/src/question.ts`：

```typescript
export enum QuestionStatus {
  PendingReview = "pending_review",
  Approved = "approved",
  Rejected = "rejected",
  Active = "active",
  Archived = "archived",
}

export interface Option {
  id: string;
  text: string;
  image_url?: string;
}

export interface Question {
  id: number;
  title: string;
  description: string;
  options: Option[];
  creator_id: string | null;
  is_anonymous: boolean;
  status: QuestionStatus;
  created_at: string;
  updated_at: string;
  review_note: string;
}

export interface VoteCount {
  option_id: string;
  count: number;
}

export interface QuestionWithStats {
  id: number;
  title: string;
  description: string;
  options: Option[];
  creator_id: string | null;
  is_anonymous: boolean;
  status: QuestionStatus;
  created_at: string;
  updated_at: string;
  review_note: string;
  vote_counts: VoteCount[];
  total_votes: number;
}
```

- [ ] **Step 2: 创建 Vote 类型**

创建文件 `packages/shared-types/src/vote.ts`：

```typescript
export interface Vote {
  id: number;
  question_id: number;
  option_id: string;
  voter_id: string;
  created_at: string;
}

export interface VoteRequest {
  question_id: number;
  option_id: string;
  voter_id: string;
}
```

- [ ] **Step 3: 创建 index.ts 导出**

创建文件 `packages/shared-types/src/index.ts`：

```typescript
export * from "./question";
export * from "./vote";
```

- [ ] **Step 3: 创建 package.json**

创建文件 `packages/shared-types/package.json`：

```json
{
  "name": "@boringapp/shared-types",
  "version": "1.0.0",
  "description": "Shared TypeScript type definitions for boringapp",
  "main": "dist/index.js",
  "types": "dist/index.d.ts",
  "scripts": {
    "build": "tsc",
    "watch": "tsc --watch"
  },
  "devDependencies": {
    "typescript": "^5.0.0"
  }
}
```

创建文件 `packages/shared-types/tsconfig.json`：

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "ESNext",
    "lib": ["ES2020"],
    "declaration": true,
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules"]
}
```

- [ ] **Step 4: Commit**

```bash
git add packages/shared-types/src/
git commit -m "feat: create shared type definitions"
```

---

## Task 9: 实现 NestJS BFF 层

**Files:**
- Create: `apps/bff/src/questions/questions.controller.ts`
- Create: `apps/bff/src/questions/questions.service.ts`
- Create: `apps/bff/src/votes/votes.controller.ts`
- Create: `apps/bff/src/votes/votes.service.ts`
- Create: `apps/bff/src/app.module.ts`

**Steps:**

- [ ] **Step 1: 创建 Questions Service**

创建文件 `apps/bff/src/questions/questions.service.ts`：

```typescript
import { Injectable } from "@nestjs/common";
import axios from "axios";
import { QuestionWithStats } from "@boringapp/shared-types";

@Injectable()
export class QuestionsService {
  private apiBaseUrl = process.env.API_SERVER_URL || "http://localhost:8080";

  async getQuestions(
    page: number = 1,
    pageSize: number = 20
  ): Promise<QuestionWithStats[]> {
    const response = await axios.get(`${this.apiBaseUrl}/api/questions`, {
      params: { page, pageSize },
    });
    return response.data.data;
  }

  async getQuestionDetail(id: number): Promise<QuestionWithStats> {
    const response = await axios.get(`${this.apiBaseUrl}/api/questions/${id}`);
    return response.data.data;
  }
}
```

- [ ] **Step 2: 创建 Questions Controller**

创建文件 `apps/bff/src/questions/questions.controller.ts`：

```typescript
import { Controller, Get, Param, Query } from "@nestjs/common";
import { QuestionsService } from "./questions.service";

@Controller("api/questions")
export class QuestionsController {
  constructor(private readonly service: QuestionsService) {}

  @Get()
  async getQuestions(
    @Query("page") page: number = 1,
    @Query("pageSize") pageSize: number = 20
  ) {
    const data = await this.service.getQuestions(page, pageSize);
    return { data };
  }

  @Get(":id")
  async getQuestionDetail(@Param("id") id: number) {
    const data = await this.service.getQuestionDetail(id);
    return { data };
  }
}
```

- [ ] **Step 3: 创建 Votes Service**

创建文件 `apps/bff/src/votes/votes.service.ts`：

```typescript
import { Injectable } from "@nestjs/common";
import axios from "axios";
import { VoteRequest } from "@boringapp/shared-types";

@Injectable()
export class VotesService {
  private apiBaseUrl = process.env.API_SERVER_URL || "http://localhost:8080";

  async vote(voteRequest: VoteRequest): Promise<void> {
    await axios.post(`${this.apiBaseUrl}/api/votes`, voteRequest);
  }
}
```

- [ ] **Step 4: 创建 Votes Controller**

创建文件 `apps/bff/src/votes/votes.controller.ts`：

```typescript
import { Body, Controller, Post } from "@nestjs/common";
import { VotesService } from "./votes.service";
import { VoteRequest } from "@boringapp/shared-types";

@Controller("api/votes")
export class VotesController {
  constructor(private readonly service: VotesService) {}

  @Post()
  async vote(@Body() voteRequest: VoteRequest) {
    await this.service.vote(voteRequest);
    return { message: "vote recorded successfully" };
  }
}
```

- [ ] **Step 5: 创建 App Module**

创建文件 `apps/bff/src/app.module.ts`：

```typescript
import { Module } from "@nestjs/common";
import { QuestionsController } from "./questions/questions.controller";
import { QuestionsService } from "./questions/questions.service";
import { VotesController } from "./votes/votes.controller";
import { VotesService } from "./votes/votes.service";

@Module({
  imports: [],
  controllers: [QuestionsController, VotesController],
  providers: [QuestionsService, VotesService],
})
export class AppModule {}
```

- [ ] **Step 6: Commit**

```bash
git add apps/bff/src/
git commit -m "feat: implement NestJS BFF layer"
```

---

## Task 10: 实现 React Web 前端

**Files:**
- Create: `apps/web/src/pages/Home.tsx`
- Create: `apps/web/src/components/QuestionCard.tsx`
- Create: `apps/web/src/components/VoteOption.tsx`
- Create: `apps/web/src/services/api.ts`

**Steps:**

- [ ] **Step 1: 创建 API 服务**

创建文件 `apps/web/src/services/api.ts`：

```typescript
import axios from "axios";
import { QuestionWithStats, VoteRequest } from "@boringapp/shared-types";
import { v4 as uuidv4 } from "uuid";

const api = axios.create({
  baseURL: process.env.REACT_APP_API_URL || "http://localhost:3001/api",
});

// 从 localStorage 获取或生成 voter_id
function getVoterID(): string {
  let voterID = localStorage.getItem("voter_id");
  if (!voterID) {
    voterID = uuidv4();
    localStorage.setItem("voter_id", voterID);
  }
  return voterID;
}

export const apiClient = {
  getQuestions: async (page: number = 1, pageSize: number = 20) => {
    const response = await api.get("/questions", { params: { page, pageSize } });
    return response.data.data;
  },

  getQuestionDetail: async (id: number): Promise<QuestionWithStats> => {
    const response = await api.get(`/questions/${id}`);
    return response.data.data;
  },

  vote: async (questionID: number, optionID: string) => {
    const voteRequest: VoteRequest = {
      question_id: questionID,
      option_id: optionID,
      voter_id: getVoterID(),
    };
    await api.post("/votes", voteRequest);
  },
};
```

- [ ] **Step 2: 创建 Vote Option 组件**

创建文件 `apps/web/src/components/VoteOption.tsx`：

```typescript
import React from "react";
import { Option, VoteCount } from "@boringapp/shared-types";

interface VoteOptionProps {
  option: Option;
  questionID: number;
  voteCount: number;
  totalVotes: number;
  onVote: (optionID: string) => void;
  loading: boolean;
}

export const VoteOption: React.FC<VoteOptionProps> = ({
  option,
  questionID,
  voteCount,
  totalVotes,
  onVote,
  loading,
}) => {
  const percentage = totalVotes > 0 ? (voteCount / totalVotes) * 100 : 0;

  return (
    <div style={{ marginBottom: "12px" }}>
      <button
        onClick={() => onVote(option.id)}
        disabled={loading}
        style={{
          width: "100%",
          padding: "12px",
          textAlign: "left",
          border: "1px solid #ddd",
          borderRadius: "4px",
          cursor: loading ? "not-allowed" : "pointer",
          opacity: loading ? 0.6 : 1,
        }}
      >
        <div>{option.text}</div>
        <div
          style={{
            marginTop: "8px",
            width: "100%",
            height: "8px",
            backgroundColor: "#eee",
            borderRadius: "4px",
            overflow: "hidden",
          }}
        >
          <div
            style={{
              height: "100%",
              width: `${percentage}%`,
              backgroundColor: "#2196F3",
              transition: "width 0.3s",
            }}
          />
        </div>
        <div style={{ marginTop: "4px", fontSize: "12px", color: "#666" }}>
          {voteCount} votes ({percentage.toFixed(1)}%)
        </div>
      </button>
    </div>
  );
};
```

- [ ] **Step 3: 创建 Question Card 组件**

创建文件 `apps/web/src/components/QuestionCard.tsx`：

```typescript
import React, { useState } from "react";
import { QuestionWithStats } from "@boringapp/shared-types";
import { VoteOption } from "./VoteOption";
import { apiClient } from "../services/api";

interface QuestionCardProps {
  question: QuestionWithStats;
  onVoted?: () => void;
}

export const QuestionCard: React.FC<QuestionCardProps> = ({
  question,
  onVoted,
}) => {
  const [loading, setLoading] = useState(false);

  const voteCountMap = new Map(
    question.vote_counts.map((vc) => [vc.option_id, vc.count])
  );

  const handleVote = async (optionID: string) => {
    setLoading(true);
    try {
      await apiClient.vote(question.id, optionID);
      onVoted?.();
    } catch (error) {
      console.error("Vote failed:", error);
    } finally {
      setLoading(false);
    }
  };

  return (
    <div
      style={{
        border: "1px solid #ddd",
        borderRadius: "8px",
        padding: "16px",
        marginBottom: "16px",
        boxShadow: "0 2px 4px rgba(0,0,0,0.1)",
      }}
    >
      <h2 style={{ margin: "0 0 8px 0" }}>{question.title}</h2>
      {question.description && (
        <p style={{ margin: "0 0 16px 0", color: "#666" }}>
          {question.description}
        </p>
      )}

      <div>
        {question.options.map((option) => (
          <VoteOption
            key={option.id}
            option={option}
            questionID={question.id}
            voteCount={voteCountMap.get(option.id) || 0}
            totalVotes={question.total_votes}
            onVote={handleVote}
            loading={loading}
          />
        ))}
      </div>

      <div style={{ marginTop: "12px", fontSize: "12px", color: "#999" }}>
        Total votes: {question.total_votes}
      </div>
    </div>
  );
};
```

- [ ] **Step 4: 创建首页**

创建文件 `apps/web/src/pages/Home.tsx`：

```typescript
import React, { useEffect, useState } from "react";
import { QuestionWithStats } from "@boringapp/shared-types";
import { QuestionCard } from "../components/QuestionCard";
import { apiClient } from "../services/api";

export const Home: React.FC = () => {
  const [questions, setQuestions] = useState<QuestionWithStats[]>([]);
  const [loading, setLoading] = useState(true);
  const [page, setPage] = useState(1);

  const loadQuestions = async () => {
    setLoading(true);
    try {
      const data = await apiClient.getQuestions(page, 20);
      setQuestions(data);
    } catch (error) {
      console.error("Failed to load questions:", error);
    } finally {
      setLoading(false);
    }
  };

  useEffect(() => {
    loadQuestions();
  }, [page]);

  return (
    <div style={{ maxWidth: "600px", margin: "0 auto", padding: "16px" }}>
      <h1>无聊么</h1>

      {loading ? (
        <div>Loading...</div>
      ) : questions.length === 0 ? (
        <div>No questions available</div>
      ) : (
        <>
          {questions.map((q) => (
            <QuestionCard
              key={q.id}
              question={q}
              onVoted={loadQuestions}
            />
          ))}

          <div style={{ textAlign: "center", marginTop: "20px" }}>
            <button onClick={() => setPage(p => p - 1)} disabled={page === 1}>
              Previous
            </button>
            <span style={{ margin: "0 16px" }}>Page {page}</span>
            <button onClick={() => setPage(p => p + 1)}>
              Next
            </button>
          </div>
        </>
      )}
    </div>
  );
};
```

- [ ] **Step 5: Commit**

```bash
git add apps/web/src/
git commit -m "feat: implement React Web frontend for basic voting"
```

---

## Task 11: 集成测试

**Files:**
- Create: `backend/tests/integration_test.go`

**Steps:**

- [ ] **Step 1: 编写集成测试**

创建文件 `backend/tests/integration_test.go`：

```go
package tests

import (
	"bytes"
	"context"
	"encoding/json"
	"fmt"
	"net/http"
	"net/http/httptest"
	"os"
	"testing"

	"github.com/gin-gonic/gin"
	"github.com/boringapp/backend/internal/config"
	"github.com/boringapp/backend/internal/handlers"
	"github.com/boringapp/backend/internal/models"
	"github.com/boringapp/backend/internal/repositories"
	"github.com/boringapp/backend/internal/services"
	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"
	"gorm.io/datatypes"
	"gorm.io/gorm"
)

func setupTestDB(t *testing.T) *gorm.DB {
	dsn := os.Getenv("TEST_DB_DSN")
	if dsn == "" {
		dsn = "root:password@tcp(localhost:3306)/boringapp_test?charset=utf8mb4&parseTime=True&loc=Local"
	}

	db, err := config.InitDatabase()
	require.NoError(t, err, "failed to setup test database")

	// 清空表
	db.Exec("DELETE FROM votes")
	db.Exec("DELETE FROM questions")

	return db
}

func TestVotingFlow(t *testing.T) {
	db := setupTestDB(t)

	// ==================== 依赖注入 ====================
	questionRepo := repositories.NewQuestionRepository(db)
	voteRepo := repositories.NewVoteRepository(db)
	questionService := services.NewQuestionService(questionRepo, voteRepo)
	voteService := services.NewVoteService(voteRepo, questionRepo)

	questionHandler := handlers.NewQuestionHandler(questionService)
	voteHandler := handlers.NewVoteHandler(voteService)

	// 创建测试用的 Gin 引擎
	r := gin.Default()
	questionHandler.RegisterRoutes(r)
	voteHandler.RegisterRoutes(r)
	// ==================== 依赖注入 END ====================

	// Step 1: 插入测试数据
	question := &models.Question{
		Title:       "哪个选项最好？",
		Description: "选择你最喜欢的选项",
		Options:     datatypes.JSONSlice(`[{"id":"opt_1","text":"选项 A"},{"id":"opt_2","text":"选项 B"},{"id":"opt_3","text":"选项 C"}]`),
		Status:      models.StatusActive,
		IsAnonymous: true,
	}
	err := questionRepo.Create(context.Background(), question)
	require.NoError(t, err, "failed to create test question")
	require.NotZero(t, question.ID)

	// Step 2: 测试获取问题列表
	w := httptest.NewRecorder()
	req := httptest.NewRequest("GET", "/api/questions?page=1&pageSize=20", nil)
	r.ServeHTTP(w, req)

	assert.Equal(t, 200, w.Code, "should return 200 for questions list")
	var questionListResp map[string]interface{}
	err = json.Unmarshal(w.Body.Bytes(), &questionListResp)
	require.NoError(t, err)
	assert.NotNil(t, questionListResp["data"], "response should contain data field")

	// Step 3: 测试投票
	voteRequest := map[string]interface{}{
		"question_id": question.ID,
		"option_id":   "opt_1",
		"voter_id":    "voter_123",
	}
	voteJSON, _ := json.Marshal(voteRequest)

	w = httptest.NewRecorder()
	req = httptest.NewRequest("POST", "/api/votes", bytes.NewBuffer(voteJSON))
	req.Header.Set("Content-Type", "application/json")
	r.ServeHTTP(w, req)

	assert.Equal(t, 200, w.Code, "should return 200 for vote")
	var voteResp map[string]interface{}
	err = json.Unmarshal(w.Body.Bytes(), &voteResp)
	require.NoError(t, err)
	assert.Equal(t, "vote recorded successfully", voteResp["message"])

	// Step 4: 测试重复投票失败
	w = httptest.NewRecorder()
	req = httptest.NewRequest("POST", "/api/votes", bytes.NewBuffer(voteJSON))
	req.Header.Set("Content-Type", "application/json")
	r.ServeHTTP(w, req)

	assert.Equal(t, 400, w.Code, "should return 400 for duplicate vote")
	var errorResp map[string]interface{}
	err = json.Unmarshal(w.Body.Bytes(), &errorResp)
	require.NoError(t, err)
	assert.Contains(t, errorResp["error"].(string), "already voted", "should contain meaningful error message")

	// Step 5: 测试获取问题详情（包含投票统计）
	w = httptest.NewRecorder()
	req = httptest.NewRequest("GET", fmt.Sprintf("/api/questions/%d", question.ID), nil)
	r.ServeHTTP(w, req)

	assert.Equal(t, 200, w.Code, "should return 200 for question detail")
	var detailResp map[string]interface{}
	err = json.Unmarshal(w.Body.Bytes(), &detailResp)
	require.NoError(t, err)
	detail := detailResp["data"].(map[string]interface{})
	assert.Equal(t, float64(1), detail["total_votes"], "should have 1 total vote")
	assert.NotNil(t, detail["vote_counts"], "should include vote counts")
}

func TestDuplicateVoteProtection(t *testing.T) {
	db := setupTestDB(t)

	voteRepo := repositories.NewVoteRepository(db)
	questionRepo := repositories.NewQuestionRepository(db)
	voteService := services.NewVoteService(voteRepo, questionRepo)

	// 创建问题
	question := &models.Question{
		Title:   "Test",
		Options: datatypes.JSONSlice(`[{"id":"opt_1","text":"Option 1"}]`),
		Status:  models.StatusActive,
	}
	questionRepo.Create(context.Background(), question)

	// 第一次投票应该成功
	err := voteService.Vote(context.Background(), question.ID, "opt_1", "voter_1")
	assert.NoError(t, err, "first vote should succeed")

	// 第二次投票应该失败
	err = voteService.Vote(context.Background(), question.ID, "opt_1", "voter_1")
	assert.Error(t, err, "duplicate vote should fail")
	assert.Contains(t, err.Error(), "already voted", "error message should be clear")
}
```

- [ ] **Step 2: 运行集成测试**

```bash
cd backend
go test -v ./tests/...
```

预期输出：所有测试通过

- [ ] **Step 3: Commit**

```bash
git add backend/tests/integration_test.go
git commit -m "feat: add integration tests for voting flow"
```

---

## 检查点 1：第一个可运行版本

**执行到 Task 7 后**（完成 Handler 层），应该能：

1. ✅ Go 后端启动：`cd backend && go run cmd/api-server/main.go`
2. ✅ 三个 API 端点工作：
   ```bash
   # 健康检查
   curl http://localhost:8080/health
   
   # 获取问题列表（初始为空）
   curl http://localhost:8080/api/questions?page=1&pageSize=20
   
   # 手动插入测试数据后测试投票
   curl -X POST http://localhost:8080/api/votes \
     -H "Content-Type: application/json" \
     -d '{"question_id":1,"option_id":"opt_1","voter_id":"voter_123"}'
   ```

**如果失败，检查清单：**
- [ ] go.mod 依赖已下载：`go mod download`
- [ ] MySQL 已启动且能连接
- [ ] 数据库表已创建（执行 migrations/001_init_schema.sql）

---

## 验收标准

✅ **Phase 1 完成标志：**

1. Go 后端可以启动：`go run cmd/api-server/main.go`
2. 三个 API 端点工作正常：
   - `GET /api/questions` - 返回问题列表
   - `GET /api/questions/:id` - 返回问题详情和投票统计
   - `POST /api/votes` - 接受投票
3. NestJS BFF 可以启动：`npm run start:bff`
4. React Web 前端可以运行：`npm run dev:web`
5. 集成测试全部通过
6. 所有代码文件的顶部有规范的注释（参见全局编码规范）

---

## 后续执行选项

**选项 1: 子代理驱动 (Subagent-Driven)**
- 推荐使用 `superpowers:subagent-driven-development`
- 每个任务由独立的子代理执行
- 任务之间有审查检查点
- 快速迭代

**选项 2: 内联执行 (Inline Execution)**
- 使用 `superpowers:executing-plans`
- 在当前会话中执行任务
- 批量执行，检查点审查

**建议：选择选项 1 (子代理驱动)** - 适合 11 个独立任务的并行处理。

---

## Commit 检查清单

每个 Task 的 Commit 前，检查以下事项：

- [ ] 所有文件顶部有规范的注释（参见全局编码规范）
- [ ] 错误处理符合标准（所有 error 都 wrap with context）
- [ ] API 响应格式符合标准（data/error 字段）
- [ ] 单元测试或集成测试已编写并通过
- [ ] 代码通过 Go fmt/TypeScript strict mode 检查
- [ ] Commit 消息清晰，格式为：`feat: description` 或 `fix: description`
