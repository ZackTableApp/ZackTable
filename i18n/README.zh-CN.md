<p align="center">
  <img src="../Images/Icon.png" width="104" height="104" alt="ZackTable">
</p>
<h1 align="center">ZackTable</h1>
<p align="center">
  <strong>AI writes the code. You verify the data.</strong><br>
  PostgreSQL · MySQL · SQLite<br>用 SwiftUI 和 AppKit 为 Mac 一点点打磨。
</p>
<p align="center">
  <a href="../README.md">English</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <strong>简体中文</strong> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.es.md">Español</a>
</p>
<p align="center">
  <a href="https://github.com/ZackTableApp/ZackTable/releases/download/v2027.01.02-16/ZackTable-2027.01.02-16-arm64-preview.dmg"><strong>⬇ 下载 Mac 体验版（DMG）</strong></a> ·
  <a href="https://github.com/ZackTableApp/ZackTable/releases/tag/v2027.01.02-16">更新说明和 SHA-256 校验值</a><br>
  <strong>2027.01.02 · 构建 16</strong> · Apple 芯片 · macOS 14 或更高版本<br>
  <em>体验版使用本地临时签名，尚未通过 Apple 公证。macOS 可能会拦截首次启动。</em>
</p>
<p align="center">
  <a href="https://github.com/ZackTableApp/ZackTable/discussions/categories/ideas"><strong>提个建议</strong></a> ·
  <a href="https://github.com/ZackTableApp/ZackTable/discussions/categories/q-a">问个问题</a> ·
  <a href="https://github.com/ZackTableApp/ZackTable/issues/new?template=bug_report.md">报告问题</a>
</p>

德语里，*zack!* *【tsak】* 就是「嗖的一下，搞定了！」

我是一名生活在德国的独立开发者。每次测试全绿，我总想再去数据库里看一眼。我就是为了这一眼做的 ZackTable。

> 「工单 #42 已关闭。」好，那两条备注还在吗？

我最喜欢这样调试。一个小问题，一个快捷键，核对两行数据。按 **⌘P** 跳到表，选中一行，打开检查器。有外键的话，还能顺着它找到关联记录。

![ZackTable 分屏展示一条查询和一张包含虚构订单的表](../Images/Preview.png)

<p align="center"><strong>Fast. Native. Beautiful. Private. Simple.</strong></p>

## 在你的 Mac 上试试

点「**新建连接**」，选择 PostgreSQL、MySQL 或本地 SQLite 文件。建议先用测试库。只想随手逛逛，可以选「**使用但不保存**」。

试着在 SQL 编辑器里跑一下这条查询。三个数据库都能跑，也不会创建任何表。

```sql
SELECT 42 AS ticket_id, 'closed' AS status, NULL AS assignee, '' AS note;
```

看看检查器里的最后两个字段。一个是 SQL `NULL`，另一个是空字符串。在表格里看着可能一模一样，到了代码里却可能走进两个完全不同的分支。

## 这版能做什么？

- **浏览和编辑数据。** 查看字段、键和索引，保存前核对表里的改动。MySQL 和 SQLite 默认锁定，你可以为本次会话开启表格编辑。两者的 SQL 编辑器始终只读。
- **验证改动。** 在 PostgreSQL 里，把一次查询结果固定为基准，重新运行后对比前后差异。经常要做的检查，可以用 Verify 保存下来。
- **分享一小份样本。** 在 Shield 里自己选哪些列要脱敏、怎么处理，分享前再核对一遍样本。仅靠脱敏无法保证数据完全匿名。

## Mac 上会留下什么？

查询会发往你指定的服务器，或在本机的 SQLite 文件上执行。服务器可能会记录查询。无需注册 ZackTable 账号，应用也没有接入使用分析服务。我收不到你的 SQL 或查询结果。如果你把样本发给外部助手，它的服务商可能会收到这份样本。

新建的工作区以明文保存。根据你的设置，里面可能包含连接信息、SQL 草稿、历史记录和编辑前的原始值。分享文件前，请先到「**设置 → 通用**」检查。先断开连接，再通过「**准备卸载…**」可以查看并删除应用的本地数据。导出的文件、备份和同步副本可能仍然保留。

## 一起打磨 ZackTable

我来写 Swift。你来告诉我，哪一步明明点一下就够了，现在却得点五下。😉

- 💡 [提个建议](https://github.com/ZackTableApp/ZackTable/discussions/categories/ideas) —「就为了核对一个值，我得在这两个标签页之间来回切。」
- 🙋 [问个问题](https://github.com/ZackTableApp/ZackTable/discussions/categories/q-a) — 告诉我你用的是哪种数据库，卡在哪一步。
- 🐛 [报告问题](https://github.com/ZackTableApp/ZackTable/issues/new?template=bug_report.md) — 给我一个能跑起来的小例子，比贴一整页日志更有用。
- 🛠️ [晒晒你的作品](https://github.com/ZackTableApp/ZackTable/discussions/categories/show-and-tell) — 用虚构数据分享一条你觉得写得很巧的验证查询。

用你最顺手的语言就好。ZackTable 的源码是私有的。你在这里提个想法，就能参与设计，一行 Swift 也不用写。

> 🎁 **如果我采纳了你的建议，你就可以终身免费使用 ZackTable**，和付费用户一样获得后续更新。

<details>
<summary><strong>从提出建议到免费获得 ZackTable</strong></summary>

1. 说说你试过什么，哪一步最费时间。如果已有相关讨论，直接到原帖补充例子就好。
2. 采纳建议后，我会在原帖回复你。等改动发布，我会回来写明构建版本号和体验步骤。
3. 我会在 Mac App Store 上架前确认发放方式。如果 Apple 允许将兑换码用于这项计划，我会私下把兑换码发给你。请在有效期内[完成兑换](https://support.apple.com/zh-cn/guide/app-store/fir075860b0c/mac)。无需购买、评分或撰写评论。

</details>

**这里的帖子是公开的。** 请用虚构数据举例，发图前也记得检查截图。请勿公开密码、连接字符串、客户资料、工作区文件或安全漏洞报告。

<p align="center"><strong>Code fast. Check faster. Zack! ⚡⚡</strong></p>
