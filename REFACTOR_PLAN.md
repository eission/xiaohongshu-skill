# XiaohongshuSkills 优化重构计划

## 项目现状

- 7 个 Python 文件，核心 `cdp_publish.py` 约 4600 行
- 功能完整：发布（图文/视频）、搜索、评论、点赞、收藏、数据采集、多账号管理
- 2k star，需求真实，但代码质量有提升空间
- 已有 `docs/code-review-2026-03-07.md` 列出 9 个问题，大部分未修

## 现有文件结构

```
scripts/
├── cdp_publish.py        # 4600行，承担所有核心功能 + CLI
├── publish_pipeline.py   # 630行，发布流水线
├── chrome_launcher.py    # 334行，Chrome 生命周期管理
├── feed_explorer.py      # 764行，搜索/详情提取
├── image_downloader.py   # 201行，图片/视频下载
├── account_manager.py    # 310行，多账号管理
└── run_lock.py           # 125行，单实例锁
```

## 优化分三批执行

### 第一批：修 Bug 和安全问题（不改结构）

1. **账号名路径穿越** — `account_manager.py` 的 `add_account` 未校验 `../` 等危险字符
2. **内容填充 HTML 注入** — `_fill_comment_content` 中 `innerHTML` 未转义（评论回复场景）
3. **配置文件损坏静默回退** — `_load_accounts()` 解析失败应 warning 而非静默
4. **图片部分下载失败不中断** — `download_all` 跳过失败图片继续，应至少 warning 告知数量

### 第二批：可靠性增强（不改结构）

5. **CDP 超时保护** — `_send` 已有超时，但 `ws.recv` 在网络捕获循环中缺少全局超时保护
6. **`_like_note` / `_collect_note` 使用旧模式** — 与新的 `_set_note_toggle_state` 重复，应统一
7. **`publish_video` 中 `time.sleep(2)` 硬编码** — 应改用 `self._sleep()` 保持一致
8. **`_set_schedule_post_time` 中 `== None`** — 应改为 `is None`
9. **DOM selector 集中管理** — `SELECTORS` dict 已存在但不完整，评论/互动相关 selector 散落在各方法中

### 第三批：结构重构

将 `cdp_publish.py` 拆分为：

```
scripts/
├── cdp_client.py         # CDP 连接管理、_send/_evaluate/connect/disconnect
├── login_cache.py        # 登录缓存读写逻辑
├── publisher.py          # 发布相关（图文/视频/定时）
├── searcher.py           # 搜索、Feed 获取、推荐词
├── interactor.py         # 评论、点赞、收藏、通知
├── analytics.py          # 数据采集（content-data）、用户画像
├── selectors.py          # 所有 DOM selector 集中定义
├── cli.py                # CLI 入口，组装各模块
├── chrome_launcher.py    # 不变
├── feed_explorer.py      # 不变
├── image_downloader.py   # 不变
├── account_manager.py    # 修 bug 后不变
├── publish_pipeline.py   # 不变（已经是独立流水线）
└── run_lock.py           # 不变
```

拆分原则：
- 每个模块 200-400 行，最多不超过 800 行
- 保持所有现有 CLI 命令和 API 完全兼容
- `from cdp_publish import XiaohongshuPublisher, CDPError` 继续可用（通过 re-export）

## 不做的事

- 不加测试框架（项目定位是 skill/工具，不是库）
- 不改 `requirements.txt`（依赖确实只有 requests + websockets）
- 不改 SKILL.md / README.md / AGENTS.md（那是项目作者的文档）
- 不加 logging 模块（项目用 print 是有意为之，配合 CLI 输出解析）

## 当前进度

- [x] 代码全量阅读完成
- [x] 优化计划制定
- [ ] 第一批：修 Bug 和安全问题
- [ ] 第二批：可靠性增强
- [ ] 第三批：结构重构
