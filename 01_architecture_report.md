# 架构审查报告

## 1. 分层结构概览

```
API Layer (Routes + Schemas)
    ↓ 依赖注入
Service Layer (Business Logic)
    ↓ 接口调用
Repository Layer (Data Access)
    ↓ SQLAlchemy
Database (PostgreSQL)
```

表面上是标准四层架构，实际边界存在多处虚设。

## 2. 各层职责与真实边界

### 2.1 API Layer (`conduit/api/`)

**职责定位**：HTTP 协议适配、请求校验、响应序列化

**实际承担**：
- 路由分发 (`router.py`)
- Pydantic Schema 定义 (`schemas/`)
- 依赖注入组装 (`dependencies.py`)

**边界虚设点**：
- `dependencies.py` 中直接实例化 Service 类而非通过抽象接口，导致 API 层与具体实现耦合
- `JWTToken` / `CurrentUser` 等依赖直接暴露在路由层，鉴权逻辑分散

### 2.2 Service Layer (`conduit/services/`)

**职责定位**：业务逻辑编排、事务协调、跨聚合操作

**核心服务**：
| 服务 | 职责 | 依赖 |
|------|------|------|
| `ArticleService` | 文章 CRUD、收藏、Feed 查询 | ArticleRepo, ArticleTagRepo, FavoriteRepo, ProfileService |
| `ProfileService` | 关注/取关、Profile 查询 | UserService, FollowerRepo |
| `UserAuthService` | 注册/登录 | UserService, AuthTokenService |
| `CommentService` | 评论 CRUD | ArticleRepo, CommentRepo, ProfileService |

**关键调用链**：
```
创建文章: Route → ArticleService.create_new_article()
    → ArticleRepo.add() [生成 slug]
    → ArticleTagRepo.add_many() [关联标签]
    → ProfileService.get_profile_by_user_id() [组装作者信息]
```

**边界虚设点**：
- `ArticleService` 直接依赖 `ProfileService`（跨聚合调用），形成服务间网状依赖
- `ArticleService._get_article_info()` 单次查询触发 3 次 Repo 调用（标签、收藏数、是否收藏），N+1 风险
- `ProfileService` 被 `ArticleService` 和 `CommentService` 同时依赖，成为热点耦合点

### 2.3 Repository Layer (`conduit/infrastructure/repositories/`)

**职责定位**：数据持久化、查询构造

**实现特点**：
- 纯 SQLAlchemy 实现，无 ORM 关系映射（`lazy="raise"` 强制显式加载）
- 返回 DTO 而非 Model，隔离领域与持久化

**边界虚设点**：
- `ArticleRepository.list_by_filters()` 单次查询包含 4 个 JOIN + 3 个子查询 + `string_agg`，复杂度极高
- `count_by_filters()` 与 `list_by_filters()` 的过滤逻辑重复实现，维护风险
- `get_by_slug()` 使用 `or` 连接 `==` 与 `contains()` 条件，实际执行结果依赖 SQLAlchemy 的布尔表达式解析

### 2.4 DTO 分层 (`conduit/dtos/`)

**设计意图**：隔离各层数据结构

**实际混乱**：
- `domain/` 与 `records/` 边界模糊，部分 DTO 字段重复
- `ArticleFeedRecordDTO` 包含 16 个字段，既承载数据又承载展示逻辑（`author_username` 等）

## 3. 依赖注入机制

**实现方式**：
- `Container` 类（`core/container.py`）手动组装依赖
- `providers.py` 提供 FastAPI Depends 兼容的工厂函数
- 单例通过 `@lru_cache` 和静态方法混合实现，一致性存疑

**问题**：
- `Container` 与 `providers.py` 并存，存在两套 DI 逻辑
- `Container.session()` 与 `context_session()` 实现差异（后者有 commit，前者 yield 后 commit）

## 4. 关键调用链深度分析

### 4.1 文章 Feed 查询

```
GET /articles
→ ArticleService.get_articles_by_filters()
    → ArticleRepo.list_by_filters()      [复杂 JOIN 查询]
    → ArticleRepo.count_by_filters()     [独立 COUNT 查询，逻辑重复]
    → _to_article_dto_from_feed_record() [内存转换]
```

**性能隐患**：列表查询与计数查询的过滤条件实现分散，易出现不一致。

### 4.2 收藏操作

```
POST /articles/{slug}/favorite
→ ArticleService.add_article_into_favorites()
    → get_article_by_slug()              [查文章 → _get_article_info() → FavoriteRepo.count() 实时计数]
    → FavoriteRepo.exists()              [查是否已收藏]
    → FavoriteRepo.create()              [插入]
    → with_updated_fields()              [内存 +1 返回]
```

**数据来源**：`get_article_by_slug()` 内部调用 `_get_article_info()`，后者从 `FavoriteRepo.count()` 获取实时计数。返回的 `ArticleDTO.favorites_count` 是查询时刻的准确值。

### 4.3 评论删除权限校验

```
DELETE /articles/{slug}/comments/{id}
→ CommentService.delete_article_comment()
    → ArticleRepo.get_by_slug()          [仅校验文章存在，结果未使用]
    → CommentRepo.get()                  [查评论]
    → 校验 author_id == current_user.id
    → CommentRepo.delete()
```

**冗余**：文章存在性校验与评论删除无实际关联，却产生一次多余查询。

## 5. 架构债务总结

| 问题 | 位置 | 影响 |
|------|------|------|
| Service 间网状依赖 | `ArticleService` → `ProfileService` | 循环依赖风险、单点修改扩散 |
| Repository 查询复杂度过高 | `ArticleRepository.list_by_filters()` | 性能隐患、难以优化 |
| 计数与列表逻辑分离 | `count_by_filters` / `list_by_filters` | 数据不一致风险 |
| DTO 边界模糊 | `dtos/domain/` vs `dtos/records/` | 维护成本 |
| 双 DI 机制并存 | `Container` + `providers.py` | 认知负担 |
