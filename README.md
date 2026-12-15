# Bouncy Apple Guide

极简单页趋势站：**Bouncy Apple / Apple Fork Trend**（苹果弹弹叉子趋势）解释 + TikTok 视频，Adsterra 变现。域名：`codelinkweb.me`

## 文件

- `index.html` — 主页面（全部内容 + Popunder + Smartlink CTA）
- `omg_skirrr.png` — 视频未加载时的海报图（秒开，不白屏）
- `privacy.html` — 隐私页（Adsterra 审核需要，页面底部一行小字链接）
- `robots.txt` / `sitemap.xml` — SEO 收录用
- `README.md` — 本文件（仅仓库说明，不随网站发布到访客面前）

零依赖、零构建、纯静态。托管：GitHub Pages（`main` 分支 root）。

## Adsterra 配置（已完成 2/3）

| 广告位 | 状态 | 位置 |
|---|---|---|
| Popunder | ✅ 已装（`abscloud.org`） | `</head>` 前 |
| Smartlink CTA | ✅ 已装（`araplhn.org`） | 底部固定大按钮 |
| Social Bar | ❌ 已按要求移除 | — |

Popunder 触发靠 Adsterra 自带频控，**没有**加任何自定义立即弹出逻辑。

## 页面结构（狠心版，4 元素）

1. 红色热条（10.1M views · Schools are banning it，吸顶）
2. 悬念大标题 + 30 词解释
3. TikTok 视频：海报图秒出 → 播放器加载完淡出 → **3 条视频定时轮播**（播完自动下一个）
4. 底部固定 CTA（Smartlink）+ 分享按钮

## 视频轮播说明（已知限制）

TikTok embed 是跨域 iframe，**不提供"播放结束"事件**，无法精确检测播完。
方案：按视频时长定时切换（`index.html` 中 `VIDS` 数组的 `dur`，单位毫秒）：

- `7709297616672132365` @theletterw2 — 30000ms
- `7715141729199951118` @jetta_maek — 20000ms
- `7715590134317518110` 学校禁令片段 — 20000ms

某条切早/切晚 → 改对应 `dur` 数字即可。

## 内容事实（都有真实来源）

| 数据 | 来源 |
|---|---|
| 首个教程 @theletterw2，11月17日 | Know Your Meme |
| @jetta_maek 6 天 10.1M 播放 | Know Your Meme |
| Emmaus High School (PA) 收走叉子 — 唯一确认禁令 | The Stinger 校报 2026-12-09 |

## 上线后

1. GitHub Pages + 自定义域名 `codelinkweb.me`（A 记录指向 185.199.108-111.153）
2. Google Search Console 提交 `sitemap.xml` + 请求索引
3. Bing Webmaster（从 GSC 导入）— Bing 收录快，ChatGPT/Copilot 搜索也用它
4. 推广限 1 小时：Reddit（先看版规）、TikTok 评论区（不直发链接，引流到 bio）

**不买量**：Adsterra 禁 bot/激励流量，假量封号清零。
