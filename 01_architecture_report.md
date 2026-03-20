# 架构分析报告

## 一、分层结构

```
conduit/
├── api/           # 表现层：路由、请求/响应模型、中间件
├── services/      # 业务层：领域逻辑编排
├── infrastructure/# 基础设施层：Repository 实现、ORM 模型、数据库迁移
├── interfaces/    # 抽象层：Repository 和 Service 接口定义
├── dtos/          # 数据传输对象：domain（业务DTO）+ records（持久层DTO）
└── core/          # 横切关注点：配置、安全、异常、依赖注入
```

名义六层，实际四层在运作。

---

## 二、核心模块职责

| 模块 | 名义职责 | 实际职责 |
|------|----------|----------|
| `api/routes/` | HTTP 入口、参数校验、响应组装 | 符合预期 |
| `services/` | 业务逻辑编排 | 包含部分查询逻辑，边界模糊 |
| `infrastructure/repositories/` | 数据持久化 | 包含复杂 SQL 构造 |
| `interfaces/` | 契约定义 | 存在但约束力弱 |
| `dtos/domain/` | 业务层数据结构 | 符合预期 |
| `dtos/records/` | 持久层数据结构 | 混入业务状态字段 |
| `core/container.py` | DI 容器 | **大部分未使用** |
| `core/providers.py` | DI 工厂函数 | **实际在用** |

---

## 三、关键调用链

### 3.1 用户登录
```
POST /api/users/login
  → authentication.login_user()
    → UserAuthService.sign_in_user()
      → UserService.get_user_by_email()
        → UserRepository.get_by_email()
      → AuthTokenService.generate_jwt_token()
```
边界清晰。

### 3.2 创建文章
```
POST /api/articles
  → article.create_article()
    → ArticleService.create_new_article()
      → ArticleRepository.add()
      → ProfileService.get_profile_by_user_id()
      → ArticleTagRepository.add_many()
```
Service 层横向依赖 ProfileService。

### 3.3 获取文章列表
```
GET /api/articles?tag=xxx
  → article.get_global_article_feed()
    → ArticleService.get_articles_by_filters()
      → ArticleRepository.list_by_filters()
```
Repository 包含多表 JOIN、子查询、聚合函数。

---

## 四、边界问题

### 4.1 双重 DI 系统

`container.py` 定义完整容器，`providers.py` 用 `@lru_cache` 另起炉灶。路由层注入的是 `providers.py` 函数，`container.py` 只有 `get_db_session()` 在用。

### 4.2 Service 横向依赖

```
ArticleService → ProfileService → UserService
CommentService → ProfileService → UserService
```

### 4.3 Repository 职责外溢

`list_by_filters()` 包含 5 表 JOIN、2 个 EXISTS 子查询、COUNT 子查询、string_agg 聚合。

### 4.4 DTO 层级混乱

`ArticleFeedRecordDTO` 包含 `author_following`、`favorited` 等业务状态，不应出现在 records 层。

---

## 五、总结

三处边界虚化：DI 双轨制、Service 横向耦合、Repository 职责过重。不影响功能，增加维护成本。
