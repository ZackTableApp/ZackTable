<p align="center">
  <img src="Images/Icon.png" width="104" height="104" alt="ZackTable">
</p>
<h1 align="center">ZackTable</h1>
<p align="center">
  <strong>AI writes the code. You verify the data.</strong><br>
  A native Mac database client for the AI coding era.
</p>
<p align="center">
  <strong>English</strong> ·
  <a href="i18n/README.de.md">Deutsch</a> ·
  <a href="i18n/README.zh-CN.md">简体中文</a> ·
  <a href="i18n/README.fr.md">Français</a> ·
  <a href="i18n/README.es.md">Español</a>
</p>
<p align="center">
  <a href="https://github.com/ZackTableApp/ZackTable/releases/download/v2026.12.27-13/ZackTable-2026.12.27-13-arm64-preview.dmg"><strong>⬇ Download the Mac preview (.dmg)</strong></a> ·
  <a href="https://github.com/ZackTableApp/ZackTable/releases/tag/v2026.12.27-13">Release notes and SHA-256</a><br>
  <strong>2026.12.27 · Build 13</strong> · Apple silicon · macOS 14 or later<br>
  <em>This test build uses an ad hoc signature and has no Apple notarization. macOS may block it on first launch.</em>
</p>
<p align="center">
  <a href="https://github.com/ZackTableApp/ZackTable/discussions/categories/ideas"><strong>Share an idea</strong></a> ·
  <a href="https://github.com/ZackTableApp/ZackTable/discussions/categories/q-a">Ask a question</a> ·
  <a href="https://github.com/ZackTableApp/ZackTable/issues/new?template=bug_report.md">Report a bug</a>
</p>

In German, *zack!* *【tsak】* means “just like that!”

Your coding assistant says the ticket is closed. Is it? Press **⌘P**, type a few letters, and *zack!* There’s your table. Check the status, then look up the notes. Are both still there?

**ZackTable** is a lightweight Mac database client built with SwiftUI and AppKit. Start with **New Connection** and pick an icon. Choose **PostgreSQL** to query and review edits, **MySQL** to browse a server read-only, or **SQLite** to open a local file read-only. You can also type `pg` and press Return. The app speaks English, German, Simplified Chinese and Spanish.

- ⌨️ **Was it `created_at` or `created_on`?** The SQL editor suggests tables and columns from your database as you type. Open another tab to compare results without losing your first query.
- 🔒 **Check before connecting.** Choosing an icon opens the settings or a file picker. Server connections start when you click **Connect**. There’s no ZackTable account or analytics service.
- ✏️ **Edit a PostgreSQL row.** Double-click an editable cell in a table with a primary key. Press **⌘S** to review and confirm your changes. Remote databases start locked.
- 🧹 **Your Mac, your rules.** Choose **Use Without Saving** to keep new query history in memory, or pick a folder for your workspace. Before uninstalling, open **Settings → Prepare for Uninstall…** to review and remove selected workspaces and preferences.

![ZackTable in split view: a query joining two tables with its results on the left, the orders table on the right, all with sample data](Images/Preview.png)

<p align="center"><strong>Fast. Native. Beautiful. Private. Simple.</strong></p>

## Why I built ZackTable

I wanted to know where my queries went and what a database app left on my Mac. I built ZackTable so you can check both.

**Where do my queries go?** PostgreSQL and MySQL queries go to the server you choose. It may keep its own logs. SQLite queries run on your Mac. ZackTable sends me neither your queries nor your results.

**What stays on my Mac?** MySQL and SQLite sessions are temporary. A saved PostgreSQL workspace can contain connection details, SQL history if enabled, and a change log with old and new values in plain text. The password field and result grids stay out of the workspace. Check **Settings → Local Data** before sharing a file. Backups and synced copies can outlast local history.

**Try it.** Run `SELECT 6 * 7` on a test database. You should see `42`. If you enable PostgreSQL history in a saved workspace, look for the query there. Exported CSV and JSON files from MySQL and SQLite contain unmasked values.

## Let’s build ZackTable together

💡 **Your first contribution could be one sentence.**

I’m a developer living in Germany. My AI coding assistant can write Swift, but it’s never sighed and said, “Do I really have to click that five times?” You probably have. 😉

What I love about open source is that anyone can help shape the tools they use. ZackTable’s source code is private, but the conversation is open.

> “Could I click `customer_id` on an order and jump straight to that customer?”

[Share your idea](https://github.com/ZackTableApp/ZackTable/discussions/categories/ideas) in any language. No code or pull request needed.

> 🎁 **If I adopt your idea, you’ll get free lifetime access to ZackTable**, including the same updates as paying customers.

If Apple allows promo codes for this program, I’ll send yours privately when ZackTable launches on the Mac App Store. I’ll confirm the delivery method before launch.

<details>
<summary><strong>From your first suggestion to your free copy</strong></summary>

1. **Tell me what slowed you down.** What were you trying to do? How would you like it to work? If someone has already suggested it, add your example to their thread.
2. **Follow the idea.** If I adopt it, I’ll reply in the thread with what I plan to change. When it ships, I’ll come back with the version number and steps to try it.
3. **Get the full app.** If you receive a code, [redeem it in the Mac App Store](https://support.apple.com/guide/app-store/redeem-a-gift-card-or-download-code-fir075860b0c/mac) before it expires. No purchase, rating or review is required.

</details>

**Keep private data out of public posts.** Use fictional examples and check screenshots before sharing them. Leave out passwords, connection strings, customer data and workspace files.

<p align="center"><strong>Code fast. Check faster. Zack! ⚡</strong></p>
