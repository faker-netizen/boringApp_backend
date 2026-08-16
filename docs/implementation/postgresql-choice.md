# PostgreSQL 作为数据库选型 - 设计决策

## 为什么选择 PostgreSQL 而不是 MySQL

### 📊 对比分析

| 特性 | PostgreSQL | MySQL | Phase 1 重要性 |
|------|-----------|-------|-------------|
| JSONB 原生支持 | ✅ 高效索引 | ❌ JSON 索引较弱 | ⭐⭐ |
| pgvector 扩展 | ✅ 可用 | ❌ 需第三方 | ⭐⭐⭐ |
| UUID 原生类型 | ✅ 有 | ❌ 无 | ⭐⭐ |
| 高级数据类型 | ✅ 丰富 | ❌ 有限 | ⭐ |
| 检查约束 | ✅ CHECK | ⭐ 有限 | ⭐ |
| 并发控制 | ✅ MVCC | ⭐ 行锁 | ⭐ |
| 生态工具 | ✅ 丰富 | ⭐ 较少 | ⭐ |

### 🎯 Phase 1 优势

#### 1. **更好的 JSON 支持**
```sql
-- PostgreSQL JSONB 更高效
SELECT * FROM questions 
WHERE options @> '{"id":"opt_1"}'  -- 使用 GiST/GIN 索引

-- MySQL JSON 支持较弱
SELECT * FROM questions 
WHERE JSON_CONTAINS(options, '{"id":"opt_1"}')
```

#### 2. **预留向量搜索能力（Phase 2+）**
```sql
-- Phase 2 可直接启用
CREATE EXTENSION pgvector;

ALTER TABLE questions ADD COLUMN embedding vector(1536);
CREATE INDEX ON questions USING ivfflat (embedding vector_cosine_ops);

-- 向量相似度搜索
SELECT * FROM questions 
WHERE embedding <-> embedding_vector LIMIT 10;
```

#### 3. **更好的数据完整性**
```go
// PostgreSQL CHECK 约束更灵活
status VARCHAR(50) CHECK (status IN ('pending_review', 'approved', ...))

// MySQL ENUM 不灵活，修改需要表重建
status ENUM('pending_review', 'approved', ...)
```

#### 4. **UUID 原生支持（Phase 2+）**
```sql
-- Phase 2 切换到分布式 ID 时
CREATE EXTENSION "uuid-ossp";

CREATE TABLE questions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  ...
);
```

---

## Phase 1 中的使用

### 数据类型选择

#### 1. Questions 表
```sql
CREATE TABLE questions (
  id BIGSERIAL PRIMARY KEY,           -- 自增 ID
  title VARCHAR(500) NOT NULL,        -- 标题
  description TEXT,                   -- 描述
  options JSONB NOT NULL,             -- 选项（JSON）
  creator_id VARCHAR(100),            -- 创建者 ID
  is_anonymous BOOLEAN DEFAULT false, -- 是否匿名
  status VARCHAR(50) DEFAULT 'pending_review',  -- 状态
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  review_note TEXT,
  
  -- 约束
  CHECK (status IN ('pending_review', 'approved', 'rejected', 'active', 'archived'))
);
```

**JSONB 存储选项示例**:
```json
{
  "options": [
    {"id": "opt_1", "text": "选项 A", "image_url": "..."},
    {"id": "opt_2", "text": "选项 B", "image_url": "..."}
  ]
}
```

#### 2. Votes 表
```sql
CREATE TABLE votes (
  id BIGSERIAL PRIMARY KEY,
  question_id BIGINT NOT NULL REFERENCES questions(id) ON DELETE CASCADE,
  option_id VARCHAR(100) NOT NULL,
  voter_id VARCHAR(100),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  
  UNIQUE(question_id, voter_id, option_id)
);
```

### 索引设计

```sql
-- 优化 GET /api/questions 查询
CREATE INDEX idx_questions_status_created ON questions(status, created_at DESC);

-- 优化投票统计
CREATE INDEX idx_votes_question_created ON votes(question_id, created_at);

-- 优化用户查询
CREATE INDEX idx_votes_voter ON votes(voter_id);
```

---

## Go ORM 配置变更

### GORM 驱动切换

#### 之前（MySQL）
```go
import "gorm.io/driver/mysql"

db, err := gorm.Open(mysql.Open(dsn), &gorm.Config{})
```

#### 现在（PostgreSQL）
```go
import "gorm.io/driver/postgres"

db, err := gorm.Open(postgres.Open(dsn), &gorm.Config{})
```

### DSN 格式变更

#### 之前（MySQL）
```
root:password@tcp(localhost:3306)/boringapp?charset=utf8mb4&parseTime=True&loc=Local
```

#### 现在（PostgreSQL）
```
host=localhost user=postgres password=password dbname=boringapp port=5432 sslmode=disable
```

### 环境变量配置
```bash
# .env
DB_DSN=host=localhost user=postgres password=mypassword dbname=boringapp port=5432 sslmode=disable

# 或者分段配置
DB_HOST=localhost
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD=password
DB_NAME=boringapp
```

---

## 本地开发环境设置

### 使用 Docker Compose（推荐）

创建 `docker-compose.yml`：
```yaml
version: '3.8'

services:
  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: password
      POSTGRES_DB: boringapp
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./backend/migrations/001_init_schema.sql:/docker-entrypoint-initdb.d/01-init.sql
    
  postgres-test:
    image: postgres:15-alpine
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: password
      POSTGRES_DB: boringapp_test
    ports:
      - "5433:5432"

volumes:
  postgres_data:
```

启动：
```bash
docker-compose up -d
```

### 或者本地安装

```bash
# macOS
brew install postgresql

# Ubuntu
sudo apt-get install postgresql postgresql-contrib

# 启动服务
postgres -D /usr/local/var/postgres

# 创建数据库
createdb boringapp
createdb boringapp_test

# 导入初始化脚本
psql boringapp < backend/migrations/001_init_schema.sql
psql boringapp_test < backend/migrations/001_init_schema.sql
```

---

## Go 依赖更新

### go.mod 变更

```go
require (
    gorm.io/driver/postgres v1.5.4  // 新增：PostgreSQL 驱动
    gorm.io/gorm v1.25.4
    gorm.io/datatypes v1.2.0         // JSONB 支持
)
```

### 安装依赖
```bash
cd backend
go get gorm.io/driver/postgres@latest
go mod tidy
```

---

## 数据迁移（如果从 MySQL 切换）

### 迁移脚本（Phase 1 不需要，仅作参考）

```bash
# Step 1: 从 MySQL 导出
mysqldump -u root -p boringapp questions votes > dump.sql

# Step 2: 手动调整 SQL 语法差异
# - AUTO_INCREMENT -> BIGSERIAL
# - ENUM -> VARCHAR with CHECK
# - JSON -> JSONB

# Step 3: 导入到 PostgreSQL
psql boringapp < adjusted-dump.sql
```

---

## 性能考虑

### JSONB vs TEXT JSON

| 操作 | JSONB | TEXT JSON |
|------|-------|-----------|
| 存储大小 | ✅ 更小 | ❌ 更大 |
| 查询速度 | ✅ 快 | ❌ 慢 |
| 索引支持 | ✅ GiST/GIN | ⭐ 仅全文搜索 |
| 修改性能 | ⭐ 较慢 | ✅ 快 |

**Phase 1 建议**: 使用 JSONB，因为大多数是读操作。

---

## 总结

✅ **选择 PostgreSQL 的原因**：
1. 原生 JSONB 支持更高效
2. pgvector 预留能力（Phase 2+ 向量搜索）
3. 更丰富的数据类型和约束
4. 生态更成熟（pg_trgm, uuid-ossp, ltree 等）

✅ **Phase 1 影响**：
- 修改 GORM 驱动
- 修改 SQL 语法（BIGSERIAL vs AUTO_INCREMENT）
- 修改 DSN 连接字符串
- 依赖版本更新

✅ **向前兼容**：
- 代码层面无需改动（都是 GORM 操作）
- 只是迁移脚本和配置变更

