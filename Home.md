# 文档

个人技术笔记。页面放在 [junhey/junhey](https://github.com/junhey/junhey) 的 Wiki 里，用 Git 管理。

## 目录

- [[Breeze-TTS-2]]：Breeze TTS 2 的本地部署和用法

## 怎么继续往这里写

Wiki 功能已经打开。第一页建好之后，内容在独立仓库：

```bash
gh repo clone junhey/junhey.wiki
cd junhey.wiki
```

规则：

- 一个 Markdown 文件是一页。`Home.md` 是首页，文件名就是页面标题。
- 侧栏是 `_Sidebar.md`，页脚是 `_Footer.md`。
- 页与页用 `[[页面名]]` 互链。
- 只有默认分支（Wiki 一般是 `master`）上的提交会显示出来。
- `gh` 没有创建 Wiki 页的子命令，也没有对应的 REST / GraphQL。第一页必须在网页上保存一次，之后用 `git clone` / `git push` 维护。`gh repo clone junhey/junhey.wiki` 走的就是这个仓库。

不要把模型权重、虚拟环境、密钥放进 Wiki。
