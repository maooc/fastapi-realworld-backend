# 代码审查结论

## 问题清单（按严重程度排序）

### P0 - 严重

#### 1. Slug 查询布尔表达式解析错误
**位置**：`conduit/infrastructure/repositories/article.py:44-51` (`get_by_slug_or_none`, `get_by_slug`)

**问题代码**：
```python
query = select(Article).where(
    Article.slug == slug or Article.slug.contains(slug_unique_part)
)
```

**真实执行结果**：
- Python 的 `or` 运算符先求值左侧 `Article.slug == slug`，返回 SQLAlchemy 的 `BinaryExpression` 对象（真值恒为 True）
- 右侧 `Article.slug.contains(slug_unique_part)` 永不执行
- 实际生成的 SQL 仅包含 `WHERE article.slug = <slug>`，完全等效于精确匹配

**依据**：Python `or` 短路求值规则，非 SQL `OR` 语法。

**影响**：
- 功能上：仅支持精确匹配，slug 后半段变化后无法查询（如标题修改后）
- 性能上：虽能使用索引，但业务意图（通过唯一后缀查找）未实现

---

#### 2. 收藏操作返回的计数为快照值
**位置**：`conduit/services/article.py:166-182` (`add_article_into_favorites` / `remove_article_from_favorites`)

**问题**：
```python
article = await self.get_article_by_slug(...)  # 获取当前计数
...
return ArticleDTO.with_updated_fields(
    dto=article,
    updated_fields=dict(favorites_count=article.favorites_count + 1)  # 内存 +1
)
```

**依据**：
- `get_article_by_slug()` → `_get_article_info()` → `FavoriteRepo.count()` 获取的是查询时刻的实时计数
- 返回给客户端的是 `count + 1` 的内存计算值，非数据库实际值
- 并发场景下：A、B 同时收藏，均读取 count=5，各自返回 6，实际应为 7

**影响**：高并发下收藏计数显示错误，但数据库实际数据正确（仅返回值的瞬时不一致）。

---

### P1 - 高

#### 3. 限流中间件内存存储无法集群部署
**位置**：`conduit/api/middlewares.py:12-44` (`RateLimitingMiddleware`)

**问题**：
```python
self.request_counts: dict[str, tuple[int, datetime]] = {}  # 进程内字典
```

**依据**：多实例部署时各进程独立计数，限流失效；重启后数据丢失。

**影响**：生产环境限流形同虚设，单 IP 可绕过限制攻击各实例。

---

#### 4. 文章删除外键级联已验证
**位置**：`conduit/infrastructure/models.py`

**核实结果**：
- `ArticleTag.article_id`: `ondelete="CASCADE"` ✓
- `Favorite.article_id`: `ondelete="CASCADE"` ✓
- `Comment.article_id`: `ondelete="CASCADE"` ✓

**结论**：文章删除会级联清理关联数据，无孤儿记录风险。此条问题不成立。

---

### P2 - 中

#### 5. Service 层循环依赖隐患
**位置**：`conduit/core/container.py:108-118`

**问题**：
```python
def article_service(self) -> IArticleService:
    return ArticleService(
        profile_service=self.profile_service(),  # ArticleService 依赖 ProfileService
    )

def profile_service(self) -> IProfileService:
    return ProfileService(
        user_service=self.user_service(),  # ProfileService 依赖 UserService
    )
```

**依据**：当前虽未形成循环，但 `ArticleService` → `ProfileService` → `UserService` 的依赖链使 Service 层呈网状。若后续 `UserService` 需引用 `ArticleService`（如查询用户文章数），将产生循环依赖。

**影响**：架构扩展性受限，新增需求易触发重构。

---

#### 6. 评论删除冗余查询
**位置**：`conduit/services/comment.py:62-70` (`delete_article_comment`)

**问题**：
```python
async def delete_article_comment(...):
    await self._article_repo.get_by_slug(session=session, slug=slug)  # 仅校验存在
    comment = await self._comment_repo.get(session=session, comment_id=comment_id)
```

**依据**：文章存在性校验结果未用于后续逻辑，评论删除仅依赖 `comment_id`。

**影响**：每次删除评论多一次无意义查询。

---

### P3 - 低

#### 7. 双 DI 机制并存
**位置**：`conduit/core/container.py` + `conduit/core/providers.py`

**问题**：`Container` 手动组装与 `providers.py` 的 `@lru_cache` 工厂函数并存，部分 Repository 在 Container 中为非静态方法，在 providers 中为单例。

**依据**：`Container.user_repository()` 每次 new 实例，`providers.get_user_repo()` 返回单例。

**影响**：生命周期不一致，可能导致资源管理混乱（推测目前未触发问题因 Repository 无状态）。

---

#### 8. 异常类命名拼写错误
**位置**：`conduit/core/exceptions.py:136`

**问题**：`ProfileNotFollowedFollowedException` 重复单词。

**影响**：代码可读性，无功能影响。

---

## 审查统计

| 级别 | 数量 | 类型分布 |
|------|------|----------|
| P0 | 2 | 查询逻辑错误、并发数据一致性 |
| P1 | 1 | 架构可扩展性（限流） |
| P2 | 2 | 架构设计、性能 |
| P3 | 2 | 代码质量 |

**建议优先处理**：P0-1（slug 查询逻辑错误，功能缺陷）、P0-2（收藏计数并发显示问题）。
