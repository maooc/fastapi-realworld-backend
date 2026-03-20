# 02 审查结论

## 问题总览

共发现 **7 个问题**，其中：
- 严重问题：2 个
- 一般问题：3 个
- 建议优化：2 个

---

## 问题明细（按严重程度排序）

### 🚨 问题 1：Article Slug 查询条件逻辑错误

**位置**：`conduit/infrastructure/repositories/article.py:55-57, 63-65`

**级别**：严重（业务正确性）

**依据**：
```python
query = select(Article).where(
    Article.slug == slug or Article.slug.contains(slug_unique_part)
)
```
- **代码行为确认**：代码使用 Python `or` 关键字，而非 SQLAlchemy `or_()` 函数
- **实际执行逻辑**：Python `or` 是短路求值运算符，左边 `Article.slug == slug` 返回 SQLAlchemy `BinaryExpression` 对象
- 在 Python 布尔上下文求值中，`BinaryExpression` 对象为 truthy（非 None/非 False）
- 因此，**第二个条件 `Article.slug.contains(slug_unique_part)` 永远不会传递到 SQL 生成阶段**
- 验证：导入语句 `from sqlalchemy import delete, exists, func, insert, select, true, update` 中确实没有导入 `or_`

**代码验证结论**：实际生成的 SQL **仅包含精确匹配条件**，无模糊匹配

**影响**：
- 设计意图中的"通过 slug 唯一码模糊匹配"功能完全失效
- 该设计意图用于 slug 变更场景（如标题更新时保留原唯一码后缀），目前变更场景使用精确匹配可正常工作
- 风险：若后续启用基于唯一码的查询逻辑，现有代码无法支持

---

### 🚨 问题 2：速率限制中间件存在内存泄漏与分布式部署失效

**位置**：`conduit/api/middlewares.py:11-45`

**级别**：严重（可用性 + 安全性）

**依据**：
```python
class RateLimitingMiddleware(BaseHTTPMiddleware):
    rate_limit_duration = timedelta(minutes=1)
    rate_limit_requests = 100
    
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self.request_counts: dict[str, tuple[int, datetime]] = {}  # 内存存储，无过期清理
```
- 进程内字典存储 IP 访问计数，字典条目永不删除
- 多进程/多实例部署时，每个实例独立计数

**影响**：
- 内存随时间持续增长（每个新 IP 新增一条记录）
- 分布式部署下，真实限流值 = 实例数 × 单实例限制（严重低估）
- 滚动发布时计数重置，攻击者可利用时间窗口绕过

---

### ⚠️ 问题 3：Article 多表 Join 存在数据重复风险

**位置**：`conduit/infrastructure/repositories/article.py:204-236`

**级别**：一般（数据一致性）

**依据**：
```python
# list_by_filters 方法中的 Join 序列
.outerjoin(User, Article.author_id == User.id)
.outerjoin(ArticleTag, Article.id == ArticleTag.article_id)
.outerjoin(FavoriteAlias, FavoriteAlias.article_id == Article.id)  # Favorite 的别名
.outerjoin(Tag, Tag.id == ArticleTag.tag_id)
...
# 当存在 favorited 过滤条件时
if favorited is not None:
    favorited_user_id = select(User.id).where(User.username == favorited).scalar_subquery()
    query = query.where(FavoriteAlias.user_id == favorited_user_id)
```
- **场景分析**：
  - 当 `favorited=None`（无过滤）：`FavoriteAlias` 左连接无过滤条件，理论上可能产生笛卡尔积
  - 当 `favorited=username`（有过滤）：过滤后每篇文章对应该用户 0 或 1 条收藏记录，无数据膨胀
- **代码检查**：`string_agg(Tag.tag, ", ")` 未使用 `DISTINCT`，若 join 产生重复行，标签会重复
- **group_by 字段**：仅按文章和用户字段分组，未包含收藏记录 ID

**影响**：
- 无 `favorited` 参数时，若一篇文章有 N 个标签且被 M 人收藏，理论上可能产生 N×M 中间行，导致标签重复
- 有 `favorited` 参数时，该 join 设计安全
- 实际风险：由于标签 join 通常是少量标签（N 小），且 favorites 关联通常在 group_by 后聚合，**实际触发概率较低**

---

### ⚠️ 问题 4：部分 Repository 使用 @staticmethod 导致注入方式不一致

**位置**：`conduit/core/container.py:72-74, 88-90`

**级别**：一般（设计一致性）

**依据**：
```python
@staticmethod
def follower_repository() -> IFollowerRepository:
    return FollowerRepository()

@staticmethod
def favorite_repository() -> IFavoriteRepository:
    return FavoriteRepository()
```
- `FollowerRepository` 和 `FavoriteRepository` 通过 `@staticmethod` 创建，其他 Repository 为实例方法
- **实际风险排查**：所有 Repository 方法均接收 `session: AsyncSession` 参数，方法本身无状态，两种创建方式无行为差异

**影响**：
- 代码风格不一致，增加理解成本
- 实际功能无影响，不破坏事务或一致性

---

### ⚠️ 问题 5：Service 接口类型定义不严谨，依赖抽象不彻底

**位置**：`conduit/interfaces/services/article.py:16-63`

**级别**：一般（可维护性）

**依据**：
```python
class IArticleService(abc.ABC):
    @abc.abstractmethod
    async def create_new_article(
        self, session: Any, author_id: int, article_to_create: CreateArticleDTO
    ) -> ArticleDTO: ...
```
- 接口中 `session` 参数类型为 `Any`
- 实现层实际依赖 `sqlalchemy.ext.asyncio.AsyncSession` 的具体 API

**影响**：
- 接口无实际类型约束
- 无法无缝替换数据访问层实现
- 单元测试需依赖真实数据库（无法通过接口 Mock Session 行为）

---

### 💡 问题 6：两套依赖注入并存

**位置**：`core/container.py` vs `core/providers.py`

**级别**：建议（维护性）

**依据**：
- `container.py`: `Container` 类，管理 DB Engine 和 Session Factory
- `providers.py`: 模块级 `@lru_cache` 函数，实例化 Service/Repository
- **实际依赖关系**：`providers.get_db_session()` 内部调用 `container.session()`，DB 连接共享

**影响**：
- Service/Repository 实例为单例（`@lru_cache` 保证）
- Container 仅作 DB 连接工厂使用
- 两套命名空间增加理解成本

---

### 💡 问题 7：异常类设计不一致

**位置**：`core/exceptions.py:12-51`

**级别**：建议（可维护性）

**依据**：
```python
class BaseInternalException(Exception):
    _status_code = 0  # 类属性默认值
    _message = ""
    
    def __init__(self, status_code: int | None = None, message: str | None = None, ...):
        self.status_code = status_code  # 实例属性，可能覆盖类语义
```
- 异常类同时使用类属性（`_status_code`）和实例属性（`status_code`）
- 两种触发方式并存：`raise UserNotFoundException()`（依赖类属性）和 `raise XxxException(status_code=..., message=...)`（动态传入）

**影响**：
- 使用方式不统一
- 调试需同时检查类定义和抛出点

---

## 总结

### 必须立即修复
1. **Slug 查询逻辑** → 将 Python `or` 改为 SQLAlchemy `or_()`，需补充导入
2. **限流中间件内存泄漏** → 增加 IP 记录过期清理逻辑（如定期清理或 LRU 淘汰）

### 需要架构层面关注
1. **Article Join 查询优化** → `string_agg` 增加 `DISTINCT`（如 `func.string_agg(func.distinct(Tag.tag), ", ")`）
2. **接口抽象质量** → 如需单元测试能力，需重新设计抽象边界（当前抽象仅隔离实现类，未真正解耦依赖）
3. **依赖注入统一** → 考虑移除冗余的 Container 类，或统一到 Container 管理
