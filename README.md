

# Discover Industry Sources

> 输入一个行业，发现、验证并分级它最值得长期关注的信息源。

`discover-industry-sources` 是一个面向 Codex 的行业信息源侦察 Skill。它把 Product Hunt、GitHub Trending、Hacker News 等网站抽象成不同的“信息角色”，再为目标行业寻找对应来源，并补齐官方机构、行业数据与专业媒体。

它的目标不是生成一份很长的网站收藏夹，而是建立一套可以持续监控、制作早报和开展行业研究的信息源系统。

## 能做什么

- 输入任意行业或细分领域，生成经过验证的信息源地图
- 寻找行业里的新品发现、从业者讨论、采用趋势和聚合入口
- 补充监管机构、行业协会、官方数据库和原始研究
- 检查来源归属、更新频率、访问限制、RSS、API 和邮件订阅
- 分开评估“对用户有用”和“证据权威”，避免把热度当成可信度
- 输出每日、每周和每月的监控建议
- 在需要自动化时生成结构化 YAML

## 它如何理解 Product Hunt、GitHub Trending 和 Hacker News

| 熟悉的例子 | 对应的信息角色 | 在其他行业中寻找什么 |
|---|---|---|
| Product Hunt | 新产品发现 | 新品牌、新服务、新设备和新品发布平台 |
| GitHub Trending | 建设与采用信号 | 专利、采购、岗位、销量、目录或开放数据 |
| Hacker News | 从业者讨论 | 专业社区、论坛、协会讨论和早期弱信号 |
| AIHot | 聚合入口 | 行业新闻聚合、精选简报和监控面板 |

在此基础上，Skill 还会主动加入官方来源、验证数据和专业解读，避免结果只由二手媒体和聚合站组成。

## 安装

将仓库克隆到 Codex 的 Skills 目录：

```bash
git clone https://github.com/Yeadon8888/discover-industry-sources.git \
  ~/.codex/skills/discover-industry-sources
```

重新启动 Codex 或开启一个新任务，让 Skill 被重新发现。

也可以把整个仓库复制到其他兼容 Agent Skills 的工具所使用的 Skills 目录中。

## 使用方法

直接在请求中点名 Skill，并给出行业：

```text
使用 $discover-industry-sources，帮我寻找咖啡行业里类似
Product Hunt、GitHub Trending、Hacker News 和行业聚合站的信息源。
```

你还可以补充地区、用途和关注方向：

```text
使用 $discover-industry-sources，为中国新能源汽车行业建立信息源地图。
我主要关心政策、电池供应链、新车型和月度销量，希望以后能做每日早报。
```

如果没有提供这些偏好，Skill 会默认：

- 使用中文输出
- 同时覆盖全球与用户所在地区
- 推荐 8–12 个经过验证的来源
- 平衡新闻、数据、官方信息和从业者讨论

## 输出内容

一次完整结果通常包含：

1. 行业信息生态的一句话判断
2. 可以立即使用的 5–8 个核心来源
3. 按信息角色组织的完整来源地图
4. 每个来源的用途、频率、访问方式、自动化能力和局限
5. 每日、每周与每月监控建议
6. 尚未覆盖的缺口与研究置信度

当用户需要自动化时，还会生成类似下面的结构：

```yaml
industry: "coffee"
region: "global"
language: ["zh", "en"]
sources:
  - name: "Example source"
    url: "https://example.com"
    primary_role: "primary-authority"
    tier: "Core"
    automation:
      grade: "A"
      rss: "https://example.com/feed.xml"
      api: null
      email: true
    verified_at: "YYYY-MM-DD"
```

Skill 不会猜测 RSS 或 API 地址；只有实际打开并验证后才会写入。

## 评估方法

每个来源使用两个独立维度评估：

- **实用性（0–100）**：相关度、信噪比、时效性、独特性和可访问性
- **权威性（0–100）**：信息距离、所有权与方法透明度、可追溯性、独立验证和版本记录

自动化能力另行标记：

- `A`：具有 API、RSS、Webhook 或稳定邮件源
- `B`：网页或 Newsletter 稳定，可进行轻量监控
- `C`：需要手动访问、登录或页面结构不稳定

社区讨论可以很有用，但不会因此被误标为权威来源；官方材料可以很权威，也不代表它一定及时或全面。

## 项目结构

```text
discover-industry-sources/
├── SKILL.md
├── README.md
├── agents/
│   └── openai.yaml
└── references/
    ├── scoring-and-output.md
    └── source-taxonomy.md
```

## 适用场景

- 行业研究与竞品监控
- 创业机会和新品追踪
- 媒体选题与内容策划
- 每日早报或定期简报
- 新行业入门与知识地图建设
- 为 RSS、邮件或自动化 Agent 建立来源清单

对于医疗、法律、投资、安全等高风险领域，Skill 会优先要求原始和官方来源。生成的摘要只用于研究导航，不能替代专业意见。

## Contributing

欢迎通过 [Issues](https://github.com/Yeadon8888/discover-industry-sources/issues) 提交行业案例、来源分类建议或问题，也欢迎发起 Pull Request。
