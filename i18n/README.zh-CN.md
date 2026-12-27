<p align="center">
  <img src="../Images/Icon.png" width="104" height="104" alt="ZackTable">
</p>
<h1 align="center">ZackTable</h1>
<p align="center">
  <strong>AI writes the code. You verify the data.</strong><br>
  为 AI 编程时代打造的 Mac 原生数据库客户端。
</p>
<p align="center">
  <a href="../README.md">English</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <strong>简体中文</strong> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.es.md">Español</a>
</p>
<p align="center">
  <a href="https://github.com/ZackTableApp/ZackTable/releases/download/v2026.12.27-13/ZackTable-2026.12.27-13-arm64-preview.dmg"><strong>⬇ 下载 Mac 体验版（DMG）</strong></a> ·
  <a href="https://github.com/ZackTableApp/ZackTable/releases/tag/v2026.12.27-13">更新说明和 SHA-256 校验值</a><br>
  <strong>2026.12.27 · 构建 13</strong> · Apple 芯片 · macOS 14 或更高版本<br>
  <em>体验版使用本地临时签名，尚未通过 Apple 公证。macOS 可能会拦截首次启动。</em>
</p>
<p align="center">
  <a href="https://github.com/ZackTableApp/ZackTable/discussions/categories/ideas"><strong>提个建议</strong></a> ·
  <a href="https://github.com/ZackTableApp/ZackTable/discussions/categories/q-a">问个问题</a> ·
  <a href="https://github.com/ZackTableApp/ZackTable/issues/new?template=bug_report.md">报告问题</a>
</p>

德语里，*zack!* *【tsak】* 就是「嗖的一下，搞定了！」

AI 编程助手说工单已经关了。真的关了吗？按下 **⌘P**，敲几个字母，*zack!* 表找到了。看一眼状态，再查查关联的备注。原来的两条还在吗？

**ZackTable** 是一款用 SwiftUI 和 AppKit 开发的轻量 Mac 原生数据库客户端。点**新建连接**，选一个图标就能开始。选 **PostgreSQL** 可以查询数据、核对修改，选 **MySQL** 可以只读浏览服务器上的数据，选 **SQLite** 可以只读打开本地文件。也可以输入 `pg` 再按回车。界面支持简体中文、英语、德语和西班牙语。

- ⌨️ **那一列到底叫 `created_at` 还是 `created_on`？** 写 SQL 时，编辑器会根据你的数据库提示表名和列名。想对比两次查询的结果？新开一个标签页，上一条 SQL 还在原处。
- 🔒 **连接前，先看清目标。** 点击图标只会打开连接表单或文件选择器。点「连接」后才会访问服务器。无需 ZackTable 账号，应用不收集使用统计。
- ✏️ **修改 PostgreSQL 数据。** 在有主键的表里双击可编辑的单元格，按 **⌘S** 核对并确认改动。远程数据库默认锁定。
- 🧹 **Mac 上保存什么，由你决定。** 试用时可以选择「使用但不保存」。如需保存 PostgreSQL 工作区，可以自选文件夹。卸载前打开「设置 → 准备卸载…」，核对并删除选中的工作区和偏好设置。

![ZackTable 分屏视图：左侧是两张表的关联查询和结果，右侧是 orders 表，均为示例数据](../Images/Preview.png)

<p align="center"><strong>Fast. Native. Beautiful. Private. Simple.</strong></p>

## 我为什么做 ZackTable

每次把数据库交给一款新工具，我最在意的就是两件事。我的查询发给了谁？关掉应用后，Mac 上还留着什么？我想做一款让你能自己核对这些事情的工具。

**查询发给了谁？** PostgreSQL 和 MySQL 的查询会发给你选择的服务器，服务器可能会记录 SQL。SQLite 查询在你的 Mac 上运行。ZackTable 不会把查询或结果发给我。

**Mac 上保存了什么？** MySQL 和 SQLite 只保留临时会话。如果你选择保存 PostgreSQL 工作区，连接信息、主动开启的 SQL 历史和修改前后的值可能以明文保存在文件中。密码框里的内容和查询结果表不会写入工作区。分享文件前可以到设置里的「本地数据」检查。清除本机记录后，备份或同步副本可能仍然存在。

**试试看。** 在测试库运行 `SELECT 6 * 7`，你会看到 `42`。如果你在已保存的 PostgreSQL 工作区中打开了历史记录，就能在里面找到这条查询。请注意，MySQL 和 SQLite 导出的 CSV 和 JSON 包含未经脱敏的原始值。

## 一起打磨 ZackTable

💡 **你的第一次贡献，可能就一句话。**

我是一名生活在德国的开发者。我的 AI 编程助手会写 Swift，可我从没听它抱怨过「就查个数据，非得点五下吗？」要是你也这么想，咱们就有得聊了。😉

我最喜欢开源社区的地方，就是每天用工具的人也能一起设计它。ZackTable 的源码虽然是私有的，讨论却向每个人开放。像下面这样一句话，就是一份贡献。

> 「我在订单里点一下 `customer_id`，能不能直接跳到这位客户的记录？」

用你最顺手的语言[来聊聊你的想法](https://github.com/ZackTableApp/ZackTable/discussions/categories/ideas)。不用写代码，也不用提交 Pull Request。

> 🎁 **如果我采纳了你的建议，你就可以终身免费使用 ZackTable**，和付费用户一样获得后续更新。

如果 Apple 允许将兑换码用于这项计划，等 ZackTable 在 Mac App Store 上架后，我会私下把兑换码发给你。具体发放方式会在上架前确认。

<details>
<summary><strong>从提出建议到免费获得 ZackTable</strong></summary>

1. **说说哪里不顺手。** 你当时想做什么？哪一步耽误了时间？你希望怎么改？如果已经有人提过，直接在原帖里补充你的例子就好。
2. **在原帖里看进展。** 采纳建议后，我会回复你，告诉你我打算怎么改。等改动发布，我会回来写明版本号和体验步骤。
3. **领取完整版。** 如果收到兑换码，请在有效期内[到 Mac App Store 兑换](https://support.apple.com/zh-cn/guide/app-store/fir075860b0c/mac)。无需购买、评分或撰写评论。

</details>

**这里的帖子是公开的。** 请用虚构数据举例，发图前也记得检查截图。请勿公开密码、连接字符串、客户资料或工作区文件。

<p align="center"><strong>Code fast. Check faster. Zack! ⚡</strong></p>
