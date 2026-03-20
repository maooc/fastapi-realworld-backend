# 代码审查发现

## 问题 1：限流中间件使用进程内存，多 worker 场景失效（高危）

**位置**：[middlewares.py:13-44](file:///Users/wen/workspace/字节项目/dogfood/dogfood-2-725-fastapi-realworld-backend/02-glm/fastapi-realworld-backend/conduit/api/middlewares.py#L13-L44)

**级别**：高危

**依据**：
```python
self.request_counts: dict[str, tuple[int, datetime]] = {}
```

计数器存储在进程内存。多 worker 时每个进程独立计数，实际阈值 = 配置阈值 × worker 数。

**影响**：
- 4 worker 时实际限流 400 次/分钟
- 重启后计数器清零
- 字典只增不减，长期运行内存泄漏

---

## 问题 2：slug 查询条件设计存在歧义匹配风险（中危）

**位置**：[article.py:56-58](file:///Users/wen/workspace/字节项目/dogfood/dogfood-2-725-fastapi-realworld-backend/02-glm/fastapi-realworld-backend/conduit/infrastructure/repositories/article.py#L56-L58)

**级别**：中危

**依据**：
```python
slug_unique_part = get_slug_unique_part(slug=slug)
query = select(Article).where(
    Article.slug == slug or Article.slug.contains(slug_unique_part)
)
```

条件逻辑：先精确匹配完整 slug，失败则用 unique_code 做 LIKE 模糊匹配。

**问题**：
- `token_urlsafe(6)` 生成约 8 字符，碰撞概率低但非零
- 如果两篇文章的 unique_code 相同，模糊匹配会返回第一条而非用户期望的文章
- `session.scalar()` 只返回一条，无法发现歧义

**影响**：极端情况下用户访问文章 A，实际返回文章 B。

**修复方向**：移除模糊匹配逻辑，只用精确匹配；或确保 unique_code 唯一性约束。

---

## 问题 3：收藏操作检查与写入分离，高并发时用户体验差（低危）

**位置**：[article.py:168-178](file:///Users/wen/workspace/字节项目/dogfood/dogfood-2-725-fastapi-realworld-backend/02-glm/fastapi-realworld-backend/conduit/services/article.py#L168-L178)

**级别**：低危

**依据**：
```python
if article.favorited:
    raise ArticleAlreadyFavoritedException()
await self._favorite_repo.create(...)
```

检查与写入分离，并发请求可能同时通过检查，第二次 INSERT 违反主键约束。

**影响**：用户看到 500 错误而非业务异常。数据库约束保护了数据一致性。

**修复方向**：捕获主键冲突异常转换为业务异常。

---

## 问题 4：双重 DI 系统导致维护混乱（低危）

**位置**：[container.py](file:///Users/wen/workspace/字节项目/dogfood/dogfood-2-725-fastapi-realworld-backend/02-glm/fastapi-realworld-backend/conduit/core/container.py) 与 [providers.py](file:///Users/wen/workspace/字节项目/dogfood/dogfood-2-725-fastapi-realworld-backend/02-glm/fastapi-realworld-backend/conduit/core/providers.py)

**级别**：低危

**依据**：`container.py` 定义完整容器，`providers.py` 用 `@lru_cache` 重新实现。路由层用 `providers.py`，`container.py` 只有 `get_db_session()` 在用。

**影响**：维护时需改两处，新人易混淆。

---

## 问题 5：接口定义使用 Any 类型，类型检查形同虚设（低危）

**位置**：[interfaces/services/article.py:16](file:///Users/wen/workspace/字节项目/dogfood/dogfood-2-725-fastapi-realworld-backend/02-glm/fastapi-realworld-backend/conduit/interfaces/services/article.py#L16)

**级别**：低危

**依据**：
```python
async def create_new_article(self, session: Any, ...) -> ArticleDTO: ...
```

`session` 参数类型为 `Any`，实现用 `AsyncSession`。

**影响**：类型检查器无法发现接口与实现不匹配。

---

## 问题 6（推测）：部分外键无级联删除，未来功能扩展时可能出问题（低危）

**位置**：[models.py:34-40](file:///Users/wen/workspace/字节项目/dogfood/dogfood-2-725-fastapi-realworld-backend/02-glm/fastapi-realworld-backend/conduit/infrastructure/models.py#L34-L40)、[models.py:61-66](file:///Users/wen/workspace/字节项目/dogfood/dogfood-2-725-fastapi-realworld-backend/02-glm/fastapi-realworld-backend/conduit/infrastructure/models.py#L61-L66)

**级别**：低危

**依据**：
- `Follower` 表两个外键无 `ondelete`
- `ArticleTag.tag_id` 无 `ondelete`

对比 `ArticleTag.article_id`、`Favorite.article_id`、`Comment.article_id` 都配置了 `ondelete="CASCADE"`。

**推测**：当前 API 无删除用户、删除标签功能，问题不会触发。但若未来添加此类功能，会产生数据孤儿或外键约束错误。

---

## 总结

| 级别 | 数量 | 关键问题 |
|------|------|----------|
| 高危 | 1 | 限流多 worker 失效 |
| 中危 | 1 | slug 查询歧义匹配 |
| 低危 | 4 | 收藏竞争、DI 混乱、类型缺失、级联缺失（推测） |

优先处理问题 1 和问题 2。
