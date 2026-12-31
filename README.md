<img src="./assets/counter.svg" width="100%" alt="Lastpage 蟹黄堡店开张了。小螃蟹在柜台招手，芝麻汉堡上插着一面代码小旗。">

<p align="center">欢迎光临！我是 <strong>shijinkun</strong>。这里有我做的学习工具，也有我给开源项目修过的小问题。</p>

### <img src="./assets/menu.svg" width="28" height="28" align="absmiddle" alt=""> 招牌菜单

**[芽迹 Trace](https://github.com/shijinkun/Trace-Learning)**　小组讨论结束后，从大家授权的发言中找出没讲清的问题，再对照笔记复习。

**[CiteDock](https://github.com/shijinkun/citedock)**　一个本地论文待读箱。收藏键连按两次，同一个 DOI 也只收一篇。

**[你到底想干啥？](https://github.com/shijinkun/what-are-you-trying-to-do-skill)**　每次只追问一个关键问题，帮你把「帮我分析一下」说成有明确目标和完成标准的请求。

### <img src="./assets/ticket.svg" width="28" height="28" align="absmiddle" alt=""> 取餐小票 · 已采纳的修复

**MiniSkydive**　[#314](https://github.com/MiG-NJU/MiniSkydive/pull/314) 将音频统一转换为 16 kHz，避免 faster-whisper 误判时长。[#315](https://github.com/MiG-NJU/MiniSkydive/pull/315) 修复了 Windows 上切换模型时其他设置被重置的问题。

**[Freefall v0.6.0](https://github.com/walidboulanouar/freefall/releases/tag/v0.6.0)**　语音服务不可用时，优先选择支持目标语言的本地模型。追问 Guide 时，保留上次长回答的最后一步和控件名称。我是[发布提交的共同作者](https://github.com/walidboulanouar/freefall/commit/fa158a33c32015ba89e0bc81e23e38678ca09824)。

**[ChemPy #262](https://github.com/bjodah/chempy/pull/262)**　化学式里的 `theta-Al2O3(s)` 现在能正确显示为 θ-Al₂O₃(s)，`beta` 和 `zeta` 也一起修好了。

**[pyexcel #363](https://github.com/pyexcel/pyexcel/pull/363)**　逐行读取表格时，哪怕两列都叫「单价」，两列数据也都能保留。

**[pyexcel-io #147](https://github.com/pyexcel/pyexcel-io/pull/147)**　读取多表 CSV 或 TSV 时，分隔行加了引号也能正确分表。

### <img src="./assets/bell.svg" width="28" height="28" align="absmiddle" alt=""> 出餐进度 · PR 状态

截至 2026 年 12 月 31 日，共 [10 条公开 PR](https://github.com/search?q=author%3Ashijinkun+is%3Apr+is%3Apublic&type=pullrequests)，其中 [5 条已合并](https://github.com/search?q=author%3Ashijinkun+is%3Apr+is%3Apublic+is%3Amerged&type=pullrequests)，[5 条仍开放](https://github.com/search?q=author%3Ashijinkun+is%3Apr+is%3Apublic+is%3Aopen&type=pullrequests)。

<details>
<summary><strong>查看 5 条开放的 PR</strong>　2 条修复已发布，1 条等待审阅，2 条等待批准运行测试</summary>

#### 修复已发布，原 PR 仍开放

Freefall 已将两项改动移植到主分支，并在 [v0.6.0 的贡献者名单](https://github.com/walidboulanouar/freefall/blob/fa158a33c32015ba89e0bc81e23e38678ca09824/docs/release-notes/v0.6.0.md#L69)中列出我的账号。两条原 PR 与当前主分支有冲突。

- [Freefall #3645](https://github.com/walidboulanouar/freefall/pull/3645)　按语言选择备用语音模型。
- [Freefall #3646](https://github.com/walidboulanouar/freefall/pull/3646)　保留 Guide 追问所需的上下文。

#### 检查通过，等待审阅

- [chrono #756](https://github.com/wanasit/chrono/pull/756)　正确解析「今晚 20:30」等已经使用 24 小时制的中文时间。

#### 等待上游批准运行测试

- [OpenSkydive #780](https://github.com/Anil-matcha/open-skydive/pull/780)　为 Windows 和 Linux 任务窗口加入简体和繁体中文。已有一位社区审阅者赞同。
- [unyt #728](https://github.com/yt-project/unyt/pull/728)　修复仅横坐标带单位时梯形积分报错的问题。已通过 pre-commit 检查。

</details>

<p align="center"><a href="https://github.com/shijinkun?tab=repositories&amp;type=source">更多项目</a>　·　<a href="https://github.com/search?q=author%3Ashijinkun+is%3Apr+is%3Apublic&amp;type=pullrequests&amp;s=updated&amp;o=desc">查看最新 PR 动态</a></p>

<img src="./assets/paper.svg" width="100%" alt="">
