# AIMYSHOP Skill

**一个能把跨境独立站跑完的 Agent Skill，不只是写文案。**

[![version](https://img.shields.io/badge/version-6.0.0-orange)](changelog/v6-release.md)
[![license](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
[![node](https://img.shields.io/badge/node-%3E%3D18-brightgreen)](INSTALL.md)
[![apis](https://img.shields.io/badge/%E5%B7%B2%E5%BB%BA%E6%A1%A3%20API-709-informational)](docs/api-index.md)
[![modules](https://img.shields.io/badge/%E5%90%8E%E5%8F%B0%E6%A8%A1%E5%9D%97-99-informational)](docs/capabilities.json)

**[English](README.md)** · 简体中文

![AIMYSHOP Skill](assets/banner.jpg)

---

## 为什么会有这个仓库

大多数「电商 AI Agent」停在文案层：帮你写标题、写描述，然后甩给你一份待办清单。
难事从来不是那几段字，而是之后——500 个 SKU × 5 种语言、主题装修、结构化数据、`llms.txt`、
物流税费规则、订单查询，以及一个「模型猜错路径就真敢删」的后台。

这个 Skill 反过来做：

| 通用 Agent 的通病 | 这里的做法 |
| --- | --- |
| 自造 API 路径，404 或只写一半 | **709 个已建档接口 / 99 个模块**，只能经文档路由 `api-doc.js` 取用；索引里没有的接口调不到 |
| 把 20MB 说明书塞进上下文 | **三层文档**：`SKILL.md` → 功能 `index.md` → 细节文件，按需加载 |
| 凭猜测删除 / 发布 / 重置 | **二段式确认**：首次调用返回 `NEED_CONFIRM`，需 10 分钟内一次性 challenge，绑定会话 + 店铺 + 请求体 |
| 没看过页面就说「已完成」 | 装修走**真实浏览器验收**：PC / 平板 / 手机，真 Chrome 真加载，无头截图不算数 |
| Token 落进 Shell 历史和日志 | 凭据只走 **stdin / 受限文件 / 环境变量**，禁止作为命令行参数 |

---

## 在线 Demo

这是用本 Skill 建起来、并且一直在维护的真实店铺：**<https://5172bbaa85.aimyshop.com/>**
——15 个面料商品、4 个专辑，英文站、USD 结算、半米起售。

有三处值得点开看，因为它就是这个仓库的意义：

- **`/llms.txt`** 和 **`/capi/geo/product/info?handle=…`** ——机器可读层。AI 读的是 JSON，不是爬 HTML。
- **首页 head** —— 一个 `<h1>`、真实存在的 `<title>` 与 description，以及 `WebSite` + `SearchAction` 结构化数据。
- **商品页** —— 生成的 GEO 字段：摘要、核心特征、FAQ、检索词，每一条都能追回该商品自己的原文。

| 桌面端 | 手机端 |
| --- | --- |
| ![Demo 店铺桌面端](assets/demo/desktop.jpg) | ![Demo 店铺手机端](assets/demo/mobile.jpg) |

![带 GEO 数据的商品页](assets/demo/product.jpg)

仓库里不含后台地址、不含 Token——这个 demo 是公开只读的。

---

## 一句话能交给它什么

下面每一行，都是对 Claude Code、Codex 或任何支持 `SKILL.md` 的宿主说的一句话：

- 「绑定这家店，然后列出卖得最好的 30 个商品和它们现在的 SEO 标题。」
- 「导入这份 500 行 XLSX，先告诉我会新增什么，等我确认再执行。」
- 「把这个家具店首页重做一版，做完在电脑、平板、手机上都验一遍。」
- 「这 40 个商品描述重写，参数要真实，加 FAQ，不要空话。」
- 「给所有商品、专辑、页面、博客做一次 GEO 评分，然后修最低的 20 个。」
- 「用真实商品图生成这套专辑图，再压成 WebP。」
- 「给 DE / FR / UK 配好分区物流，并核对结账金额。」

---

## 安装（60 秒）

```bash
# Claude Code
git clone https://github.com/muxza/aimyshop.git ~/.claude/skills/aimyshop-skill

# Codex / 其他按 SKILL.md 发现的宿主
git clone https://github.com/muxza/aimyshop.git ~/.codex/skills/aimyshop-skill

cd ~/.claude/skills/aimyshop-skill
npm ci --omit=dev          # 唯一原生依赖：@resvg/resvg-js（SVG 出图）
node scripts/base/env-check.js
```

绑定店铺——Token 走 **stdin**，不进命令行：

```bash
printf '%s' "$AIMYSHOP_TOKEN" | node scripts/base/save-config.js "https://your-store.com/apimanager666" --token-stdin
node scripts/base/preflight-check.js     # code 200 → 就绪
```

然后直接跟 Agent 说：**「这家店现在有哪些商品？」**

> **你需要一个 AIMYSHOP 店铺。** 本仓库是驱动 AIMYSHOP SaaS 后台（`/apimanager666`）的客户端，
> 服务端本身不在开源范围内。还没有店？[到 aimyshop.com 注册](https://www.aimyshop.com/)，
> 30 天免费试用、不用绑卡；然后在后台取 API Token，按上面的命令绑定即可。

---

## 覆盖范围

| 板块 | 内容 |
| --- | --- |
| 商品 | 商品、规格、属性、标签、分组、FAQ、评价、关联商品、批量导入（CSV / XLSX / ODS）、多图套图 |
| 营销 | 专辑、排序、专辑广告、拼团、秒杀、优惠券、返利、批发、B2B 询价表 |
| 前台 | 自定义页面、主题安装 / 装修 / 发布、导航、弹窗、公告、节日装扮 |
| **GEO** | 商品 / 专辑 / 页面 / 博客专辑 / 博客文章五类实体的摘要、语义分类、核心特征、FAQ、检索词与评分；`llms.txt`；公开 `/capi/geo/*` |
| 交易 | 订单、发票、备注、物流分区与规则、税费、支付、退款、客户与会员等级 |
| 基建 | 多语言多币种、SEO、sitemap、跳转、Typesense 搜索、CDN 与存储、Webhook、160+ 插件 |
| 素材 | 上传、WebP 转换、以真实商品图为参考的 AI 生图 |

全部写在仓库里：`docs/` 是 Agent 读的说明书，`scripts/` 是它真正执行的代码。

---

## 从 Shopify 过来？

AIMYSHOP 是照着 Shopify 的形状做的——同样的概念、同样的主题目录、同样的模板语言——但有一处关键不同：
**整个后台就是一套 API，Agent 真的能操作它。**

- **商品**——Shopify 导出的商品 CSV 可以直接导入（`detect-shopify-csv.js` → `import-shopify-csv.js`，
  多变体行和纯图片行会按 `handle` 归组）；也可以用 `shopify` 插件 + Admin API Token 从线上店铺拉数据
  （现在走 GraphQL，老的 REST 应用仍可用）。同步范围：商品、专辑、博客专辑、博客文章、自定义页面，
  **关联关系（商品↔专辑、专辑↔文章）一并保留**。
- **主题**——目录结构和 Shopify 一致（`layout/`、`templates/`、`sections/`、`snippets/`、`assets/`、
  `config/settings_data.json`），模板语言是 Liquid，section schema 还接受 Shopify 的别名写法
  （`image_picker`、`collection`、`page`、`link_list`）。所以一套 Shopify 主题的 section 可以搬过来重建——
  手工搬，或者交给 Agent 搬，最后用 Skill 的真实浏览器验收卡通过线。
- **唯一会踩的坑**——新架构里 `section.blocks` 是对象：要遍历 `section.block_order` 再取
  `section.blocks[key]`，不能用 Shopify 的 `{% for block in section.blocks %}`。这条已经写进主题规则，
  搬错的模板会被检查出来，而不是静默渲染成空白。
- **SEO**——旧的 URL 用跳转模块兜住，再让 GEO 流程把每个实体重新评级。

**它不是什么**：不是一键主题导入器，结账页也不允许二次开发（和 Shopify 托管结账一样）。
这是一条「搬过来、重建」的路——而这恰好是 Agent 擅长的那部分。

---

## GEO：一句话说清

AI 直接给答案的时代，**被排名**已经不等于**被引用**。
这个 Skill 把每个实体变成机器可读的事实——参数、限制、真实 FAQ、检索词——打分、修到及格，
并维护 `llms.txt` 与公开的 `/capi/geo/*` 读接口，让助手能找到、读懂、愿意引用你的店。

```text
「高品质、便携的折叠桌」                    →  广告语，AI 无法引用
「60 秒展开 · 承重 50kg · 收纳厚度 8cm」    →  事实，AI 可以直接回答
```

---

## 安全设计

- `api-call.js` 默认校验参数，所有 `danger` / `need_permit` 接口统一拦截。
- 删除、发布、清空、重置等操作返回 `NEED_CONFIRM` 并退出码 `4`；确认绑定 *会话 + 店铺绑定 + 接口 + 请求体哈希*，
  10 分钟过期、只能消费一次。
- 超时按**结果未知**处理：先回读核对，禁止盲目重放。
- 无遥测、无第三方统计、不回传任何数据。
- 运行产物只写 `<OS temp>/aimyshop-skill/sessions/<id>/`，不落进 Skill 目录。

---

## 宿主支持

| 宿主 | 状态 |
| --- | --- |
| Claude Code | ✅ `~/.claude/skills/aimyshop-skill` |
| Codex CLI | ✅ `~/.codex/skills/aimyshop-skill` |
| Cursor / 其他 `SKILL.md` 宿主 | ✅ 需显式设置 `AIMYSHOP_SESSION` |
| 无 MCP 的通用 Agent | ✅ 纯 Node CLI，输出 JSON |

原生生图与真实浏览器验收**只在宿主确实具备时启用**：Skill 会自检能力并如实报告缺项，不假装通过。

---

## 目录结构

```text
SKILL.md                 # 第一层：总入口 + 全局规则
docs/                    # 第二/三层：功能入口 + 细节文档 + API 索引
scripts/base/            # 配置、预检、运行时路径、确认、发布检查
scripts/proxy/           # api-doc.js（路由）+ api-call.js（带校验的调用）
scripts/{product,theme,geo,builder,...}/  # 各功能工作流
changelog/               # 分领域变更记录
INSTALL.md               # 运行矩阵、会话、依赖说明
```

---

## 常见问题

**后台开源吗？** 不开源。Skill 是客户端，AIMYSHOP 是托管 SaaS。
**必须装 Python 吗？** 只有图片管线（WebP + Pillow）和 XLSX 导入（pandas）需要。
**必须装浏览器吗？** 主题验收必须——这是刻意设计的。
**支持 B2B 吗？** 支持，`shop_type` 20 是一等公民，不是分支。

---

## 参与

欢迎 Issue 与 PR，尤其是宿主适配、文档翻译、GEO 评分思路。先读 `CONTRIBUTING.md`，提交前跑 `npm test`。

MIT 许可；「AIMYSHOP」商标归其所有者，许可覆盖本仓库的代码与文档。
