# cmoclaw

> 为CMO群体打造的OpenClaw技能仓库 | OpenNeo AI 出品

本仓库收集整理了适合CMO（首席营销官）群体使用的OpenClaw技能，涵盖营销自动化、内容创作、数据分析等多个维度。

---

## 📁 仓库结构

```
cmoclaw/
├── 1-hard-skills/          # 硬技能 - 让OpenClaw更好用
├── 2-soft-skills/         # 第三方Skills（版权归档）
└── 3-original-skills/    # 原创Skills（OpenNeo AI开发）
```

---

## 1️⃣ 1-hard-skills（硬技能）

让OpenClaw平台本身更好用的技能，不直接面向CMO业务，但能提升使用体验。

| 技能名称 | 功能描述 |
|---------|---------|
| ai-ppt-generate | 百度AI PPT生成 |
| auto-updater-gateway | 自动更新Gateway |
| clawddocs | Clawdbot文档处理 |
| find-skills | 技能发现与推荐 |
| github-integration | GitHub集成管理 |
| humanizer | AI文本人性化 |
| mineru | PDF文档解析 |
| nano-banana-pro | Gemini图片生成 |
| ontology | 知识图谱管理 |
| pdf | PDF处理 |
| powerpoint-pptx | PPTX创建编辑 |
| ppt | 乔布斯风PPT生成 |
| proactive-agent | 主动Agent |
| skill-creator | 技能创建器 |
| summarize | 内容摘要 |
| tavily | AI搜索 |
| tiangong-wps-ppt-automation | WPS PPT自动化 |

---

## 2️⃣ 2-soft-skills（第三方Skills — 版权归档）

来自社区第三方开发者制作的CMO相关技能，本仓库做备份存档，遵循各技能原有开源协议。

### 大型技能库（3个）

| 库名称 | 原作者 | 技能数 | 协议 | 星标 |
|--------|--------|--------|------|------|
| marketingskills-core | Corey Haines | 33个 | MIT | ⭐14,700 |
| claude-skills-comprehensive | Alireza Rezvani | 7大Pod+32CLI | MIT | ⭐5,200 |
| classic-marketing-methods | wondela | 42个 | MIT | — |

#### marketingskills-core 包含
SEO审计·AI SEO·GEO优化·文案撰写·文案编辑·内容策略·社交内容·邮件序列·冷邮件·Drip邮件·A/B测试·落地页CRO·注册CRO·表单CRO·弹窗CRO·Lead Magnet·付费广告·广告创意·竞品对比页·定价策略·上市策略·PMM上下文·营销创意·消费者心理·RevOps·免费工具策略·销售赋能·推荐裂变·用户激活·付费墙升级

#### claude-skills-comprehensive 包含
内容×8·SEO×5·CRO×6·渠道×6·增长×4·情报×4·销售×2

#### classic-marketing-methods 包含
蓝海战略·跨越鸿沟·情价比崛起·Obviously Awesome·StoryBrand·Cialdini影响力·影响力心理学·$100M Offers·精益创业·Jobs-to-be-Done·病毒传播·设计冲刺

### 独立技能（9个）

| 技能名称 | 功能描述 |
|---------|---------|
| brand | 品牌定位与架构·品牌声音·危机公关 |
| content | 内容策略·内容支柱·内容日历 |
| demand | 需求生成·全漏斗框架·MQL→SQL |
| operations | 营销运营·MarTech栈·CRM |
| cmo-openclaw-setup | CMO专属OpenClaw配置 |
| cmo-weekly | CMO周五周刊 |
| daily-hot-push | 热点每日推送 |
| larry | TikTok自动化营销 |
| marketing | 社交媒体自动化 |
| marketing-skills | 23个营销模块 |
| rss-ai-reader | RSS AI阅读器 |
| stock-analysis | 股票分析 |
| tushare-finance | 金融数据获取 |

---

## 3️⃣ 3-original-skills（原创Skills — OpenNeo AI开发）

**© OpenNeo AI 版权所有。未经授权，禁止商用或二次开发。**

| 技能名称 | 功能描述 |
|---------|---------|
| ogilvy-marketing-expert | 奥美营销专家（360度品牌管家/蝴蝶模型/大创意） |
| new-media-marketing-expert | 新媒体营销专家（小红书/抖音/快手/B站） |
| user-research | 用户调研·Persona对话模拟器（10大消费者画像） |
| vibe-mkt-dynamics | vibe marketing一周动态海报生成器（DeepSeek链接→科技风9:16海报） |

---

## 🔐 知识产权声明

### 硬技能（1-hard-skills）
- **来源**：社区开源项目
- **版权**：归各技能原作者所有
- **声明**：本仓库仅作为备份存档，遵循各技能原有的开源协议

### 第三方Skills（2-soft-skills）
- **来源**：第三方开发者，详见各目录SKILL.md
- **版权**：归各技能原作者所有，遵循其开源协议（MIT等）
- **声明**：本仓库仅做备份存档，方便CMO Club成员下载使用，不改变原有版权归属

### 原创Skills（3-original-skills）
- **开发者**：OpenNeo AI
- **版权**：© OpenNeo AI 版权所有
- **声明**：未经授权，禁止商用或二次开发

---

## 🚀 快速开始

### 安装单个技能

```bash
# 复制技能目录到 OpenClaw skills 目录
cp -r <技能目录> ~/.openclaw/skills/
```

### 查看所有可用技能

```bash
openclaw skills check
```

---

## 📞 联系我们

- **OpenNeo AI**
- **GitHub**：github.com/OpenNeo-AI/cmoclaw/
- **公众号**：江哥的vibeMKT

---

## 📝 更新日志

- **2026-03-21**：新增 marketingskills-core（Corey Haines，33技能）、claude-skills（Alireza Rezvani，7大Pod）、classic-marketing-methods（wondela，42方法论）；新增 brand/content/demand/operations 四个独立技能；新增 user-research 原创技能
- **2026-03-16**：初始化仓库，创建三大分类

---

*本仓库供CMO Club成员及OpenNeo AI用户学习交流使用*
