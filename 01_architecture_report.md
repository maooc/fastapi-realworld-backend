# 01 架构报告

## 一、整体分层结构

项目采用**四层架构**，文件结构上遵循了领域驱动设计（DDD）的分层思想：

```
┌─────────────────────────────────────────────────────────────┐
│ API Layer (conduit/api)                                     │
│  - routes: 请求路由 + 参数校验 + 响应序列化                  │
│  - schemas: 请求/响应 Pydantic Schema 定义                  │
│  - middlewares: 限流中间件                                  │
├─────────────────────────────────────────────────────────────┤
│ Service Layer (conduit/services)                            │
│  - 业务流程编排、权限校验                                    │
│  - 依赖 Repository 接口                                      │
├─────────────────────────────────────────────────────────────┤
│ Repository Layer (conduit/infrastructure/repositories)      │
│  - SQL 构建、数据访问实现                                    │
│  - 直接操作 SQLAlchemy Core API                             │
├─────────────────────────────────────────────────────────────┤
│ Infrastructure (conduit/infrastructure)                     │
│  - models.py: SQLAlchemy 数据库模型定义                     │
│  - alembic: 数据库迁移脚本                                  │
└─────────────────────────────────────────────────────────────┘
```

**附加模块**：
- `core/`: 配置管理、手动依赖注入容器、异常基类定义
- `interfaces/`: Repository 和 Service 的抽象接口（abc.ABC）
- `dtos/`: 数据传输对象（@dataclass），分为 domain/records 两套

---

## 二、核心模块责任

| 模块 | 核心责任 | 关键实现 |
|------|----------|----------|
| **API 层** | HTTP 协议适配、参数校验、响应格式化 | FastAPI APIRouter + Pydantic |
| **Service 层** | 业务流程编排、异常转换、DTO 转换 | 无状态服务类，接收 session 参数 |
| **Repository 层** | SQL 构建、结果集映射到 DTO | SQLAlchemy Core + 手动映射 |
| **DTO 层** | 数据封装（三套并行） | @dataclass(frozen=True) 不可变对象 |
| **Core 模块** | 应用入口、依赖注入、异常处理 | 手动 Container 类 + @lru_cache |
| **Interface 层** | 接口抽象定义 | abc.ABC 抽象基类 |

---

## 三、关键调用链

### 典型请求流程（以创建文章为例）

```
请求 → api/routes/article.py:create_article()
     → core/dependencies.py: Depends 解析
       1. DBSession: 从 providers 获取 DB Session
       2. CurrentUser: 通过 token_security + user_service 验证
       3. IArticleService: 从 providers 获取 ArticleService 实例
     → services/article.py:create_new_article()
        → 调用 repository/article.py:add()  [单表 INSERT]
        → 调用 repository/article_tag.py:add_many()  [批量 INSERT]
     → api/schemas/responses: ArticleResponse.from_dto()  [格式转换]
响应 ←
```

**关键特征**：Session 在调用链顶层创建，通过参数传递给所有 Service 和 Repository 方法，事务在最外层统一提交/回滚。

---

## 四、架构实际边界分析

### ✅ 已落地的架构设计

1. **接口抽象**：所有 Service 和 Repository 都有对应的 abc.ABC 接口定义，文件结构上分离了接口和实现
2. **依赖注入**：通过 `core/providers.py` 的 `@lru_cache` 函数实现单例注入，FastAPI 路由层通过 Depends 依赖
3. **统一 Session 管理**：所有 Repository 方法都接收 `session: AsyncSession` 参数，由外层统一管理生命周期
4. **DTO 隔离**：三层数据隔离
   - API 层：Pydantic Schema（面向外部）
   - Service 层：domain DTO（业务逻辑）
   - Repository 层：records DTO（数据库映射）

### ❌ 架构边界虚化问题

**问题 1：依赖倒置未真正落地**
- 接口（`interfaces/`）和实现（`services/`, `repositories/`）分离，但 `providers.py` 硬编码返回实现类
- 代码示例：`get_user_repo()` 直接返回 `UserRepository()`，而非配置驱动
- 影响：无法无缝替换实现，接口仅作文档用途

**问题 2：Repository 层职责越界**
- `ArticleRepository.list_by_filters()` 包含**复杂的多表关联查询**（200+ 行），直接在 SQL 中计算：
  - 作者信息（join User）
  - 标签聚合（string_agg + outerjoin）
  - 点赞状态（exists 子查询）
  - 点赞计数（标量子查询）
- Repository 直接返回 `ArticleFeedRecordDTO`，包含了业务逻辑需要的计算字段
- 推测：为了性能优化，绕过了 Service 层的数据组装

**问题 3：依赖注入实现不统一**
- `core/container.py`: 手动实现的 IoC 容器，仅负责 DB Engine/Session Factory
- `core/providers.py`: 基于 `@lru_cache` 的函数级注入，负责 Service/Repository 实例化
- 实际运行：FastAPI 路由层使用 `providers`，`providers` 内部调用 `container` 获取 DB 连接
- 问题：两套机制并存，职责划分模糊，Container 仅作连接工厂使用而非完整 IoC

**问题 4：Service 层较薄**
- Service 主要做：参数校验、异常转换、DTO 转换
- 大量业务逻辑（如复杂查询）已下沉到 Repository
- 部分重复查询未收敛（如获取文章信息在多个方法中重复）

---

## 五、核心依赖关系

```
providers.py (@lru_cache)
├── get_db_session() → 调用 container.session()
└── Repository 实例化（无参数）
    ├── UserRepository()
    ├── ArticleRepository()
    └── ...
└── Service 实例化（注入 Repository）
    ├── UserService(UserRepository())
    ├── ArticleService(ArticleRepository(), ArticleTagRepository(), ...)
    └── ...

FastAPI Depends
├── DBSession → get_db_session()
├── IArticleService → get_article_service()
└── CurrentUser → get_current_user()
```

---

## 六、总结

**架构实际状态**：
- 设计上：清晰的四层架构 + 依赖倒置思想
- 实现上：部分架构原则未落地（依赖注入硬编码、Repository 越界）
- 折中：为了性能和开发效率，接受了一定的架构腐化
- 风险：Service 层逐渐弱化，业务逻辑向 Repository 渗漏
