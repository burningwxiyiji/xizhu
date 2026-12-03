# 发布与更新博文

网站使用 GitHub Pages 自动发布。无需维护新的账号或后台。

## 最方便：直接在 GitHub 写

1. 打开仓库 https://github.com/burningwxiyiji/xizhu ，进入 `_posts` 文件夹。
2. 点击 **Add file → Create new file**，命名为 `YYYY-MM-DD-english-slug.md`，例如 `2026-12-03-ai-and-agency.md`。日期用实际发布日期，文件名使用简短英文。
3. 复制下面的模板并填写标题、简介和正文。提交到 `master` 后，GitHub Pages 会自动构建发布。
4. 在 Actions 中确认构建成功，再打开网站 Writing 查看。列表和首页最新文章自动更新，RSS 也会更新。

```markdown
---
title: "AI 与个体能动性：一个尚未解决的问题"
description: "在这里用一句话概括文章的问题。"
kind: "Research note"
lang: zh-CN
status: "探索性笔记，观点仍在发展中。"
---

从具体观察或研究问题开始。

## 一个问题

正文。使用 [来源名称](https://example.com) 标注引文来源。

## 尚待解释的部分

区分观察、推测和证据。
```

## 草稿与发布控制

- 尚未公开的文章放在 `_drafts`，可复制 `writing-template.md`。草稿不会显示在网站或 RSS 中，但这个 GitHub 仓库是公开的，因此不要在仓库草稿里放不准备公开的信息。
- 发布时把文件移到 `_posts/YYYY-MM-DD-slug.md`，移除 `published: false` 或改成 `published: true`。
- 也可以在 `_posts` 中保留 `published: false`，暂时不展示。
- 请使用当天或过去的日期。未来日期不会显示；仅等待日期到来不会自动触发构建，需要届时再提交一次修改。
- 默认文章地址为 `/writing/english-slug/`。首次发布后尽量不改文件名，避免旧链接失效。

## 字段与更新

- `title`：文章标题。
- `description`：列表摘要，用一句话概括。
- `kind`：建议用 `Research note`、`Reading notes`、`Methods` 或 `Essay`。
- `lang`：英文用 `en`，中文用 `zh-CN`。
- `status`：可选；用于标明探索性、初稿等状态，成熟文章可删除。
- `modified: 2026-12-10`：有实质更新时加上或修改，文章顶部显示更新时间；保留原始发布日期。
- `permalink: /writing/custom-slug/`：可选，自定义稳定网址。

## 图片与附件

将图片放入 `images/writing/`，使用 `![图片说明]({{ '/images/writing/filename.png' | relative_url }})`。
附件放入 `files/`，使用 `[下载附件]({{ '/files/filename.pdf' | relative_url }})`。

## 内容建议

每篇围绕一个问题。适度个人化可以保留，但要清楚区分事实、引述与自己的推测。参考文献不必追求统一学术格式，至少让读者能找到原文。网站不要求固定更新频率。
