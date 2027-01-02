<p align="center">
  <img src="Images/Icon.png" width="104" height="104" alt="ZackTable">
</p>
<h1 align="center">ZackTable</h1>
<p align="center">
  <strong>AI writes the code. You verify the data.</strong><br>
  PostgreSQL · MySQL · SQLite<br>Handmade for Mac with SwiftUI and AppKit.
</p>
<p align="center">
  <strong>English</strong> ·
  <a href="i18n/README.de.md">Deutsch</a> ·
  <a href="i18n/README.zh-CN.md">简体中文</a> ·
  <a href="i18n/README.fr.md">Français</a> ·
  <a href="i18n/README.es.md">Español</a>
</p>
<p align="center">
  <a href="https://github.com/ZackTableApp/ZackTable/releases/download/v2027.01.02-16/ZackTable-2027.01.02-16-arm64-preview.dmg"><strong>⬇ Download the Mac preview (.dmg)</strong></a> ·
  <a href="https://github.com/ZackTableApp/ZackTable/releases/tag/v2027.01.02-16">Release notes and SHA-256</a><br>
  <strong>2027.01.02 · Build 16</strong> · Apple silicon · macOS 14 or later<br>
  <em>This test build uses an ad hoc signature and has no Apple notarization. macOS may block it on first launch.</em>
</p>
<p align="center">
  <a href="https://github.com/ZackTableApp/ZackTable/discussions/categories/ideas"><strong>Share an idea</strong></a> ·
  <a href="https://github.com/ZackTableApp/ZackTable/discussions/categories/q-a">Ask a question</a> ·
  <a href="https://github.com/ZackTableApp/ZackTable/issues/new?template=bug_report.md">Report a bug</a>
</p>

In German, *zack!* *【tsak】* means “just like that!”

I’m an indie developer living in Germany. I built ZackTable for the minute after the tests go green, when I still want to check one thing in the database.

> “Ticket #42 is closed.” Great. Did we keep both notes?

That’s my favorite kind of debugging. One tiny question, one shortcut, two rows to check. Press **⌘P** to jump to a table, select a row and open the inspector. If there’s a foreign key, follow it to the related record.

![ZackTable in split view with a query and a table of sample orders](Images/Preview.png)

<p align="center"><strong>Fast. Native. Beautiful. Private. Simple.</strong></p>

## Try it on your Mac

Open **New Connection** and pick PostgreSQL, MySQL or a local SQLite file. Start with a test database. Pick **Use Without Saving** if you just want to look around.

Here’s a little test for the SQL editor. It runs on all three engines without creating a table.

```sql
SELECT 42 AS ticket_id, 'closed' AS status, NULL AS assignee, '' AS note;
```

Look at the last two fields in the inspector. One is SQL `NULL`. The other is empty text. Those two can look identical in a grid and mean very different things to your code.

## What’s in this preview?

- **Browse and edit.** Inspect columns, keys and indexes. Review table changes before saving. MySQL and SQLite start locked. You can enable table editing for the session. Their SQL editors remain read-only.
- **Check a change.** On PostgreSQL, pin a baseline, rerun a query and compare the results. Save a recurring check with Verify.
- **Share a smaller example.** With Shield, choose the columns and masking rules yourself. Review the sample before sharing. Masking alone can’t guarantee anonymity.

## What stays on my Mac?

Queries go to the server you choose, or to your local SQLite file. A server may keep logs. There’s no ZackTable account or analytics service. I don’t receive your SQL or results. If you send a sample to an external assistant, its provider can receive that sample.

New workspaces are saved without encryption. They can include connection details, SQL drafts, history and previous values from edits, depending on your settings. Review **Settings → General** before sharing a file. Disconnect first, then use **Prepare for Uninstall…** to review and remove local app data. Exports, backups and synced copies can outlive it.

## Let’s build ZackTable together

I write the Swift. You know which five clicks should have been one. 😉

- 💡 [Pitch an idea](https://github.com/ZackTableApp/ZackTable/discussions/categories/ideas) — “I keep switching between these two tabs just to check one value.”
- 🙋 [Ask a question](https://github.com/ZackTableApp/ZackTable/discussions/categories/q-a) — Tell me the database engine and where you got stuck.
- 🐛 [Report a bug](https://github.com/ZackTableApp/ZackTable/issues/new?template=bug_report.md) — A tiny example I can run beats a page of logs.
- 🛠️ [Show what you built](https://github.com/ZackTableApp/ZackTable/discussions/categories/show-and-tell) — Share a clever verification query using made-up data.

Any language is welcome. The app’s source is private. You can shape it right here without writing a line of Swift.

> 🎁 **If I adopt your idea, you’ll get free lifetime access to ZackTable**, including the same updates as paying customers.

<details>
<summary><strong>How the idea program works</strong></summary>

1. Describe what you tried and where it slowed you down. If a thread exists, add your example there.
2. If I adopt the idea, I’ll reply in the thread. When it ships, I’ll post the build number and how to try it.
3. I’ll confirm delivery before the Mac App Store launch. If Apple allows promo codes for this program, I’ll send yours privately. [Redeem it](https://support.apple.com/guide/app-store/redeem-a-gift-card-or-download-code-fir075860b0c/mac) before it expires. No purchase, rating or review is required.

</details>

**Posts are public.** Use fictional examples and check screenshots before sharing. Leave out passwords, connection strings, customer data, workspace files and security reports.

<p align="center"><strong>Code fast. Check faster. Zack! ⚡⚡</strong></p>
