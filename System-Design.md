# 系统设计说明

> 校园失物招领平台（CampusLostFound）  
> 李其蔓　2024214355　班级号 13002403　重庆邮电大学 软件工程学院  
> 软件工程 实验三 & 四

## 1 系统简介

校园失物招领平台面向校园内「物品遗失与归还」场景。任意登录用户都可以发布一条启事：要么是**寻物启事**（自己丢了东西），要么是**招领启事**（自己捡到了东西）。其他用户可以检索浏览、在启事下留言补充线索，或对「展示中」的启事提交**认领申请**；启事发布者审批通过后与申请人线下交接物品，交接完成点击「确认归还完成」后启事闭环。

系统共有三类使用者：

- **访客**：无需登录即可检索、筛选、分页浏览启事并查看详情；可注册、登录。
- **普通用户（Member）**：除访客能力外，可发布启事、编辑与上下架自己的启事、提交认领申请、留言线索，并对自己启事的认领申请执行通过 / 驳回 / 确认归还完成。
- **管理员（Admin）**：维护分类、查看统计概览，并可管理任意启事与认领申请。

## 2 技术选型

| 层次 | 选型 | 说明 |
| --- | --- | --- |
| 前端 | Vue 3（组合式 API）+ Vite 6 + Vue Router 4 | 单页应用，请求统一封装 `fetch`，令牌存 `localStorage` |
| 后端 | FastAPI 0.115 + Pydantic v2 | 路由按业务拆分，业务规则收在 `services/` 层 |
| 数据访问 | SQLAlchemy 2.0 ORM | 声明式模型，User 采用单表继承 |
| 数据库 | SQLite（文件 `lostfound.db`） | 可通过 `DATABASE_URL` 切换其他数据库 |
| 认证 | PBKDF2 口令散列 + HMAC-SHA256 签名令牌 | 无状态，放在 `Authorization: Bearer <token>` 头 |
| 部署 | uvicorn + systemd，单端口 8002 | 后端托管前端构建产物 `web/dist`，非 `/api` 路径回退 `index.html` |
| 测试 | pytest + FastAPI TestClient | 每个用例一份独立临时 SQLite 库 |

## 3 UML 图的使用

三张设计图由 `docs/design/render_uml.py` 以 SVG 绘制，再用浏览器按 2 倍分辨率导出 PNG。

### 3.1 用例图

- 参与者 3 个：访客、普通用户、管理员；普通用户与访客之间画了泛化（空心三角指向访客）。
- 用例 13 个：检索与筛选启事、查看启事详情、注册 / 登录、发布启事、提交认领申请、补充线索留言、审批认领申请、确认归还完成、校验发布内容（分类 / 条数上限）、校验启事状态、管理分类、查看统计概览、管理全部启事（下架 / 删除）。
- `«include»` 3 处：发布启事→校验发布内容、提交认领申请→校验启事状态、审批认领申请→校验启事状态。
- `«extend»` 1 处：确认归还完成 → 审批认领申请（通过之后才可能发生的可选步骤）。

### 3.2 类图

- `User` 为抽象父类（`«abstract»`），`Member`（普通用户）与 `Admin`（管理员）继承它，代码中用 SQLAlchemy 单表继承实现，以 `role` 列区分（`polymorphic_on`）。
- `Category` 1 — 0..* `Item`；`User` 1 — 0..* `Item`（发布 / 拥有）。
- `User` 与 `Item` 通过 `Claim`（认领申请）形成多对多关联：`Item` 1 — 0..* `Claim`，`User` 1 — 0..* `Claim`。
- `User` 与 `Item` 通过 `Clue`（线索留言）形成另一组多对多关联。
- `Claim` 与 `Clue` 随 `Item` 删除而级联删除。

### 3.3 状态图

状态图描述启事（Item）对象的生命周期：

| 迁移 | 触发事件 | 约束 |
| --- | --- | --- |
| 初始 → 展示中 | 发布启事 | 标题、分类合法，每人不超过 50 条 |
| 展示中 → 认领中 | 通过认领申请 | 存在待处理申请且启事仍为展示中 |
| 认领中 → 已完成 | 确认归还完成 | 申请状态为已通过 |
| 展示中 → 已下架 / 已下架 → 展示中 | 下架 / 重新上架 | 仅发布者或管理员 |
| 展示中或已下架 → 已删除 | 删除启事 | 没有已通过 / 已完成的认领记录 |

完成或删除后均为终态；「已完成」不允许再修改或删除。

## 4 数据模型

| 表 | 主要字段 |
| --- | --- |
| `users` | id、username（唯一）、password_hash、nickname、phone、role（member / admin）、created_at |
| `categories` | id、name（唯一）、sort_order |
| `items` | id、type（lost / found）、title、description、location、happened_at、status、category_id、owner_id、created_at、updated_at |
| `claims` | id、item_id、applicant_id、note、status（pending / approved / rejected / completed）、created_at、decided_at |
| `clues` | id、item_id、author_id、content、created_at |

## 5 接口与安全设计

- 认证：`POST /api/auth/register`、`/login` 返回 `{token, user}`；其余接口通过 `Authorization: Bearer <token>` 识别用户。令牌载荷为 `userId:role:expiresAt`，用 HMAC-SHA256 签名，有效期默认 168 小时。
- 口令：PBKDF2-HMAC-SHA256，10 万次以上迭代，随机盐与摘要一起存为 `pbkdf2$<salt>$<hex>`。
- 权限：需要登录的接口用 `current_user` 依赖（401）；管理员专属用 `admin_required`（403）；资源归属校验放在服务层，越权抛 `PermissionError`，路由层统一翻译为 403。
- 错误统一：HTTP 异常处理器把 `HTTPException.detail` 包装为 `{"error": ..., "details": []}`；Pydantic 校验错误返回 400 并给出字段明细。

## 6 前端结构

- `src/api.js`：`request()` 统一加 `Authorization` 头与 JSON 编解码，失败抛 `ApiError`（含 status 与 details）。
- `src/ui.js`：`session`（当前用户）、`toasts`（轻提示）、`restoreSession()`（页面刷新时用本地令牌换回用户信息）。
- `src/router.js`：路由守卫在进入需要登录的页面前 `await restoreSession()`，避免整页刷新时把已登录用户误判为未登录。
- 视图：`HomeView`（首页 + 检索 + 分页）、`DetailView`（详情 + 认领 + 线索 + 发布者操作）、`AuthView`（登录 / 注册切换）、`PublishView`（发布 / 编辑共用）、`MineView`（我的发布 / 我的认领）、`StatsView`（统计概览，仅管理员）、`NotFoundView`。

## 7 作者与版本

- 作者：李其蔓　学号 2024214355　班级号 13002403
- 仓库：CampusLostFound-dev（Git 提交者统一为 `李其蔓 <2024214355@stu.cqupt.edu.cn>`）
