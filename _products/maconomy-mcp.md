---
title: "Maconomy MCP"
description: Connects Claude to Deltek Maconomy. Ask about jobs, time sheets, invoices or any other part of your system in plain language, and let Claude do the clicking, read-only unless you allow changes.
date: 2026-12-09T09:00:00+10:00
# No `published`: the page is built and in the sitemap, but not listed on /products/ or /pro/.
weight: 9
tier: free
---

**Your AI assistant, working in Maconomy.** Maconomy MCP connects Claude to Deltek Maconomy. Ask in plain language; Claude finds the records, reads them and, if you allow it, makes the change, using the same data and the same rules as the Maconomy client.

## What you can do with it

- **Get answers without building a report.** "Which of my jobs had no time registered last month?" "What is still open on customer 1001's invoices?" Claude finds the right place in Maconomy, reads the data and explains what it found.
- **Look things up in seconds.** A job's budget and tasks, an employee's details, the lines of an expense sheet: ask for them by name or number instead of clicking through windows.
- **Hand over the routine entries.** Fill in this week's time sheet, add lines to an expense sheet, update a job's description: say what you want, check what Claude proposes, confirm once, and it does the rest.
- **Run the actions you would run yourself.** Submit, approve, print a record as a PDF, import a file. Whatever Maconomy offers on a record, Claude can run it when you ask.
- **Reach every part of your system.** Standard or customised, Claude works with the whole of Maconomy, not a fixed list of screens. It reads the fields and actions from your system itself.

## Safe by default

- **Read-only until you say otherwise.** Changes stay off until you switch them on in the settings, and a session you sign into on the sign-in page stays read-only unless you tick "Allow changes". Until then the server itself refuses every change; it doesn't rely on the assistant behaving.
- **You confirm before anything changes.** By default Claude tells you exactly what it is going to change and waits for your yes. Maconomy's own warnings ("Budgets exist. Delete anyway?") always stop the change until you accept them.
- **Your rights, nothing more.** Claude works as the user who signed in, with that user's Maconomy permissions. Give it a user with only the rights the work needs.
- **Your password stays safe.** Sign in through your browser, or keep the password in Claude Desktop's settings, which store it in Windows Credential Manager or the macOS Keychain, never in a file.
- **Every call can be logged.** Turn on the audit log to keep a record of what was asked and done.

## Made to fit your installation

- **Tell Claude how you work.** A short instructions file says what Claude should know about your setup: which containers hold what, rules your users follow, or, on a test system, that it may make changes without asking.
- **Files in and out.** Pick a folder, and Claude can save printed PDFs and long results there, and import files you put there.

## Get started

You need Deltek Maconomy with the Containers REST API, a Maconomy user for Claude, and Claude Desktop on Windows or macOS. Nothing else to install: no Java, no server-side component.

1. Download `maconomymcp-<version>.mcpb` from the [latest release](https://github.com/biclever/maconomymcp/releases/latest).
2. In Claude Desktop go to Settings → Desktop app → Extensions → Advanced settings → Install extension, and choose the file.
3. Ask Claude about Maconomy. A sign-in page opens in your browser the first time.

The [manual on GitHub](https://github.com/biclever/maconomymcp#readme) covers the settings and other MCP clients, such as Claude Code.

Try it on a test system first. Maconomy MCP is not affiliated with Deltek; Deltek and Maconomy are trademarks of Deltek, Inc.
