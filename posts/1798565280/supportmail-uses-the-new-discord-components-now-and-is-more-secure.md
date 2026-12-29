---
title: SupportMail uses the new discord components now and is more secure
date: 2026-12-29T18:28:00+01:00
summary: SupportMail now uses collapsibles, overflow menus and allows filtering of file attachments
project: supportmail
image: null
draft: false
updated: ''
---

### Ticket forms

- You can now limit upload fields to images, videos, audio or your own extensions, like `.pdf`. Only the file extension is checked, so still be careful with files from people you don't know.
- Form answers in new tickets can be expanded and collapsed. If an answer is too long for the first message, the bot posts it in full below.
- The audit log no longer shows who opened an anonymous ticket. Older log entries stay as they are. (A bug I missed and I'm sorry)

### Reports

- Timeout, Kick, Ban and the other actions are now in the **⋯** menu. The dropdown on older reports still works.
- Report cards now link PDFs and other files that aren't images or videos. Staff couldn't see those on the card before.
- The report limits you set are finally used. Until now, every server was stuck on the defaults (1 open report per user, 5 created by a user, 20 per server) because of a typo. If you ever changed yours, check that the numbers still make sense.

### Dashboard

- Buttons, inputs and menus are bigger, mostly on desktop. I like it more this way.
- The category list shows which categories are enabled, and warns you if there is only one to choose from.
- I fixed two security issues: a crafted URL could get around the login and server access checks, and a category name could run code in a confirmation dialog (very specific, but eh). There are no records of these vulnerabilities being known or used.

[There are more small fixes in the full changelog.](https://docs.supportmail.dev/changelogs/2026#29122026)
