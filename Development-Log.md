# 开发记录

> 校园失物招领平台（CampusLostFound）开发过程中的问题与解决记录  
> 李其蔓　2024214355　班级号 13002403

## 记录格式

每条记录按「编号 / 现象 / 定位 / 处理 / 验证」书写，编号 LF-D01 起。代码位置均相对于仓库根目录。

## LF-D01　整页刷新后已登录用户被踢回登录页

- **现象**：登录后直接刷新 `/publish` 或在地址栏打开 `/mine`，页面跳到 `/auth?need=1`，此时右上角看不到用户名。
- **定位**：`web/src/router.js` 的 `beforeEach` 同步读取 `session.user`，但令牌换用户信息是异步的（`restoreSession()` 在 `App.vue` 的 `onMounted` 里才调用），守卫先执行时 `session.user` 还是 `null`。
- **处理**：守卫改为 `async`，进入判断前先 `if (!session.ready) await restoreSession()`；`restoreSession()` 增加 `if (session.ready) return` 防止重复请求。
- **验证**：登录后分别刷新 `/publish`、`/mine`、`/stats`，都停留在原页面且右上角显示昵称；退出后刷新受保护页面才跳登录页。

## LF-D02　修改启事分类后接口仍返回旧分类

- **现象**：`PUT /api/items/1` 把 `category_id` 从 1 改为 2，接口返回 200，但响应里的 `category` 仍是旧分类；`test_owner_can_edit_close_reopen` 断言失败（期望 2，得到 1）。
- **定位**：`item_service.update_item()` 只改了外键列 `item.category_id`，而该 `Item` 实例的 `category` 关系在查询时已经加载过（`selectinload`），SQLAlchemy 的身份映射不会因为外键列变化自动刷新关系对象。
- **处理**：取出新分类对象后同时赋值 `item.category = new_cat` 与 `item.category_id = new_cat.id`。
- **验证**：`pytest server/tests -q` 全部通过；详情接口返回新分类名。

## LF-D03　检索分类筛选测试返回 6 条而不是 1 条

- **现象**：`test_search_filter_and_pagination` 断言 `?category_id=1` 只有 1 条，实际返回 6 条。
- **定位**：测试辅助函数 `new_item()` 的默认 `category_id=1`，导致脚本里 5 条「雨伞」启事也落在分类 1。
- **处理**：这 5 条显式传 `category_id=5`（雨伞水杯），断言恢复为 1 条；同时验证了分类筛选确实按 `category_id` 精确匹配。
- **验证**：用例通过。

## LF-D04　发布条数上限被绕过（设计阶段提前规避）

- **风险**：`MAX_ITEMS_PER_USER` 若只写在前端表单，接口可直接被脚本刷满。
- **处理**：上限判断放在 `item_service.create_item()`：查询该用户已发布条数（含已下架），达到上限抛 `ValueError` → 400。
- **验证**：手工将环境变量 `MAX_ITEMS_PER_USER=2` 启动服务，连续发布第 3 条返回 400 与提示语。

## LF-D05　「认领中」状态再提交申请，提示语说不清原因

- **现象**：启事被通过一条申请后进入「认领中」，其他人再提交认领申请只看到「该启事当前不接受认领申请」，不知道是已有认领人还是已下架。
- **定位**：`claim_service.apply_claim()` 只判断 `status != "published"` 并给统一文案。
- **处理**：新建分支 `feature/claim-status-hints`，按 `item.status` 查 `reasons` 字典给出具体原因（已有认领人 / 已完成归还 / 已下架），并补充用例 `test_apply_claim_rejected_hint_by_status`。
- **冲突**：合并时 `main` 上同一行已改为引导文案，产生 `CONFLICT (content)`；手工解决为「有具体原因用具体原因，否则回落到引导文案」，合并提交 `3b8d501`。
- **验证**：15 个用例通过；`认领中` 与 `已完成` 两种状态下分别返回包含「已有认领人」「已完成归还」的提示。

## LF-D06　`python server/main.py` 起服务报 `ModuleNotFoundError: server`

- **现象**：按习惯直接执行 `python server/main.py`，报找不到 `server` 包。
- **定位**：`server/main.py` 用 `from server.app import create_app`，直接运行脚本时 `sys.path` 只加入 `server/` 目录，项目根不在路径里。
- **处理**：统一用模块方式运行：开发 `python -m server.main`，生产 `uvicorn server.main:app --host 0.0.0.0 --port 8002`；README 与部署说明都按这两种写法给出。
- **验证**：两种方式都能从项目根目录启动，`/api/docs` 与首页均可访问。

## LF-D07　前端 token 放哪里：Cookie 还是 localStorage

- **取舍**：前两个课程系统分别用了 Cookie 会话；本项目改为 `Authorization: Bearer`，令牌由前端写入 `localStorage`，理由是后端是纯 JSON API，无状态令牌便于和 uvicorn / 静态资源分离部署，也避免跨端口 Cookie 的 `SameSite` 问题。
- **处理**：`api.js` 的 `request()` 统一附带 `Authorization` 头；`ui.js` 负责写入 / 清除 / 恢复；退出登录接口只返回 `{ok: true}`，客户端丢弃本地令牌即可。
- **验证**：登录后进入「我的发布」可看到数据；删掉 `localStorage` 里的 `lf_token` 后刷新，页面提示需要登录。

## LF-D08　uvicorn 多 worker 时会话与 SQLite 的并发

- **现象**：`--workers 2` 时按启动顺序初始化数据库，首次访问偶发 `no such table`（在同事机器上遇到过）。
- **处理**：`create_app()` 里 `Base.metadata.create_all(engine)` 是幂等的，但为了稳妥，部署说明要求**先执行一次 `python -m server.seed` 初始化数据和表结构，再启动 uvicorn**；SQLite 打开 `check_same_thread=False`，生产环境如需更高并发可通过 `DATABASE_URL` 切换 PostgreSQL。
- **验证**：删除 `lostfound.db` 后按部署顺序执行，首访正常。

## LF-D09　前端构建依赖 Node 18+

- **现象**：服务器（Ubuntu 22.04）自带 Node 12，`npm run build` 报 `SyntaxError: Unexpected reserved word`（Vite 6 的 ESM 语法在旧 Node 上无法解析）。
- **处理**：按 NodeSource 安装 Node 20 后再构建；apt 安装冲突时先卸载 `libnode-dev`。部署说明里把「先装 Node 20 → 再 `npm ci && npm run build`」写成了固定步骤。
- **验证**：Node 20 下 `npm run build` 生成 `web/dist`，FastAPI 托管正常。

## LF-D10　SPA 路由刷新返回 404 / 接口 404 的区分

- **处理**：`create_app()` 在 `/api` 路由之后注册捕获全部路径的 `GET /{full_path:path}`：`api/` 开头抛 404 `接口不存在`；其余路径若命中 `web/dist` 下的真实文件就返回文件，否则返回 `index.html`；当 `web/dist/index.html` 不存在时返回 503 与「前端尚未构建」提示，避免把构建问题误判为路由问题。
- **验证**：`curl /api/nothing` 返回 404 JSON；`curl /item/3` 返回 index.html；未构建前端时首页返回 503 提示。

## LF-D11　测试数据库隔离

- **做法**：`server/tests/conftest.py` 用 `tmp_path` 为每个用例生成独立 SQLite 文件与独立的 `create_app(Settings(database_url=...))` 实例，并预置 6 个分类与管理员账号；用例之间不共享连接与数据。
- **验证**：单独运行某个用例与整组运行结果一致；执行 15 个用例总耗时约 6 秒。

## LF-D12　表单里日期与空字符串的处理

- **现象**：`happened_at` 不填时，前端传 `""` 会触发 Pydantic `date` 校验失败（400）。
- **处理**：前端提交前把空日期转成 `null`；后端 `happened_at` 字段为 `Optional[date]`，序列化时 `None` 输出 `null`，页面显示「未填写」。
- **验证**：新建启事不选日期可成功发布，详情页发生日期显示「未填写」。
