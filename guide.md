---
layout: default
title: 写笔记指南
permalink: /guide/
nav_order: 3
---
# 写笔记指南

## 新增一篇笔记

1. 在 GitHub 仓库中点击 **Add file → Create new file**，输入文件名，例如 `notes/prompt.md`。
2. 在文件开头加入下面的内容，再用 Markdown 写正文：

   ```yaml
   ---
   layout: default
   title: Prompt 笔记
   ---
   ```

3. 点击 **Commit changes** 保存。
4. 提交后，笔记会自动出现在侧边栏。可在文件头部添加 `nav_order: 4` 控制排序；也可以在 `index.md` 中添加链接，例如 `[Prompt 笔记](/notes/prompt.html)`。
5. 等待 GitHub Pages 部署完成，刷新网站即可看到更新。

> 这是公开仓库，不要提交密码、密钥、个人隐私或其他不适合公开的内容。

