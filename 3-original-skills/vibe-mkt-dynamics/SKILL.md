---
name: vibe-mkt-dynamics
description: 生成「vibe marketing 一周动态」科技风格海报。当用户提到"一周动态"、"vibe MKT"、"营销周报海报"、"科技风海报"时使用。从DeepSeek分享链接抓取内容，提取8条新闻，生成9:16竖版终端风格海报，落款为"江哥的vibeMKT"。
---

# vibe-mkt-dynamics

生成「vibe marketing 一周动态」科技风格海报。

## 工作流程

### 第一步：抓取内容
使用 `extract_content_from_websites` 工具提取 DeepSeek 分享链接内容：
- task_name: `vibe_mkt`
- prompt: 提取这个对话分享的全部内容，包括所有新闻条目、数据、来源链接

### 第二步：提取新闻条目
从内容中解析出 6-8 条新闻，提取：
- 标签（如：监管、AI视频、投资、AIGC、零售媒体、数字人、硬件、广告）
- 标题（两行）
- 一句话摘要
- 来源媒体

### 第三步：生成海报
使用 `image_synthesize` 工具生成竖版海报：

```
prompt: Tech-news vertical poster, 9:16 portrait format, pitch-black background (#07090f). Top section: 'vibe marketing' in cyan-teal monospace font, subtitle '一周动态' in large white bold text, date in muted grey, thin cyan horizontal divider. Body: 6-8 dark navy news cards stacked vertically, each card has a thin left colored accent bar, numbered '01'-'08', a colored tag pill (red=监管, cyan=AI视频, orange=投资, blue=AIGC, purple=零售媒体, green=数字人, pink=硬件, yellow=广告), two-line bold headline in white and cyan, one line body text in muted grey-blue small font, source link at bottom. Bottom: ONLY the text '江哥的vibeMKT' centered in cyan, no other text. Ultra-minimal high-tech Bloomberg terminal aesthetic, no photographs.
output_file: /workspace/vibe_mkt_poster.png
aspect_ratio: 9:16
resolution: 2K
```

### 第四步：返回结果
将 CDN 链接发送给用户。

## 设计规范

| 元素 | 规范 |
|---|---|
| 标题 | `vibe marketing`（cyan, monospace） + `一周动态`（白色大字） |
| 日期格式 | `YYYY.03.15 – YYYY.03.21` |
| 背景 | #07090f 深黑 |
| 强调色 | cyan-teal #00dcc8 |
| 标签颜色 | 监管红 / AI视频青 / 投资橙 / AIGC蓝 / 零售媒体紫 / 数字人绿 / 硬件粉 / 广告黄 |
| 落款 | 仅 `江哥的vibeMKT`（cyan，居中） |
| 风格 | 深色终端风 · Bloomberg · 极简科技感 |

## 注意事项
- 新闻条数不足8条时按实际数量生成
- 来源链接在正文中标注，不放在图片上
- 生成完成后主动询问是否需要调整标题或落款
