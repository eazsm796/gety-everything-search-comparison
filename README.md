# Gety vs Everything: What Gety Costs, What Free Everything Can't Do, and Which One Matches How You Search (Full Pricing Table)

Everything is free and finds files by name faster than anything else on Windows. Gety searches inside those files as well, and its Free plan costs $0 with no expiry, while Pro runs $8/month, $6/month billed yearly, or $169 once. Whether that's worth paying for depends on one thing: do you ever need to find a sentence instead of a filename? Below are Gety's actual plans, what Everything hands you for nothing, and the situations where paying would be a waste of money.

> **Most people should start on Gety Free.** It's a permanent plan, not a trial, and it already covers instant file search, full-disk indexing, semantic search, and OCR for PDFs and images. Upgrade to Pro only when you keep hitting the monthly search or AI cap. If you already know you'll search all day, the $169 lifetime option beats the $72/year plan after roughly two years and four months.
> 👉 [See Gety's current plans and what each one includes](https://gety.ai/pricing?via=li-wen)

## Gety's plans and prices

Gety sells one product in three payment shapes, plus a free tier. All paid options carry the same feature set and future updates; the only difference is how you pay.

| Plan | What you get | Price | Billing | Get it |
| --- | --- | --- | --- | --- |
| **Free** | Instant file search, full-disk indexing, semantic search, PDF and image OCR, advanced filters, smart ranking, AI integration with a monthly cap | $0 | Free forever | [Start on the Free plan](https://gety.ai/pricing?via=li-wen) |
| **Pro, monthly** | Everything in Free plus unlimited file search, unlimited AI integration, unlimited connectors (beta) | $8/month | Recurring monthly | [See the monthly Pro option](https://gety.ai/pricing?via=li-wen) |
| **Pro, yearly** | Same features as monthly Pro | $6/month, billed yearly as $72 (25% below monthly) | Recurring yearly | [Buy Pro with yearly billing](https://app.gety.ai/buy?plan=gety-pro-yearly&via=li-wen) |
| **Pro, lifetime** | Same features, one payment, no renewal | $169 | One-time | [Check the lifetime Pro price](https://gety.ai/pricing?via=li-wen) |

Three details the pricing page states that are easy to miss. A licence covers up to three personal devices at once, and you can swap devices whenever you like; the licence follows your account, not the operating system, so a Windows desktop, a MacBook, and a Linux box all count against the same three. Refunds run seven days and apply only to a first purchase by a new user. Renewals, plan changes such as moving from subscription to lifetime, and anyone who previously held an active licence are excluded.

The Free plan does have a monthly ceiling on file search and AI integration. Gety doesn't publish the number on the pricing page, and its API documentation only shows that hitting the limit returns a quota error. If you're close to the line, the honest move is to run Free for a couple of weeks and watch whether you get blocked.

## What Everything gives you for $0

Everything indexes file and folder names, and it does that better than any paid alternative. The whole product ships free, including the installer, the portable ZIP, and the Lite build, in 32-bit, 64-bit, and ARM versions. The developer asks for donations and nothing else.

The numbers come from the vendor's own documentation: roughly 250,000 files on a fresh Windows 11 install index in about 5 seconds, using around 35 MB of RAM and under 14 MB of disk. At a million files, expect about 100 MB of RAM. On NTFS volumes the index stays current through the USN Journal, so changes made while Everything was closed get picked up on the next start.

Two version notes before you download. The current stable release is **1.4.1.1032**, and **1.5.0.1418b** is a preview build. Take the stable branch unless you specifically want to test new features. Second, the Lite build strips out the HTTP and ETP/FTP servers along with IPC, which also removes the ES command-line tool and the SDK. Filename lookup doesn't need any of that, but scripting does.

Where it stops:

- **Contents aren't indexed.** There's a `content:` function that reads inside files at search time, and it's slow because nothing is pre-built.
- **FAT volumes and network shares aren't automatic.** They have to be added manually as folder indexes, and results from them can go stale.
- **The built-in web server is plain HTTP.** Turn it on and every indexed file is shared unencrypted across the network. Users also report that on a shared PC, every account can see every filename on the drive.

Everything is Windows only, XP through Windows 11. If you're still on Windows 10, note that Microsoft's support ended on 14 October 2025; no search tool changes that.

## What Gety adds for the money

Gety's pitch is that the thing you half-remember about a document is usually a phrase, not a filename. Everything agrees with that premise implicitly by not solving it.

Content search works across PDFs, Office files, Markdown, and images via OCR, and on Windows the PDF text extraction no longer depends on a third-party plugin like Foxit. Open a preview and press `Ctrl + F` (`Cmd + F` on macOS) to jump between matches without launching the original application. Matching defaults to the whole phrase; switch off exact matching to search word by word. Results show the full file path, and an index status view lists any files Gety couldn't read along with the reason, which saves you from wondering why a folder is invisible.

Version 0.8.0 added two features that matter more than they sound. **Workspaces** let you save a frequently used search scope, say one folder tree for contracts and another for source code, and switch between them in one click instead of retyping filters. **Server Edition** installs on a NAS or an always-on machine and lets any phone or computer on the same network search, preview, and download its files from a browser. Connect Claude, Cursor, or another AI app to that server and you can ask a plain question. Gety's own example in the release notes is "Where are last year's contracts on the NAS?"

Connectors, available since 0.7.0, install and update from inside the app. The official list covers Google Chrome, Claude Code, Codex, Feishu, Linear, and Notion, and you can also install from a GitHub repository or npm package with a chosen version. Before anything installs, Gety lists the permissions it wants; broad ones like running other programs or reading your entire user folder require a second confirmation. There's also a local REST API on port 31226 for scripts and custom agent integrations, with parameters for folder scoping, semantic versus exact matching, and time filters.

The platform story is broader than Everything's: Windows, macOS, and Linux all get builds. On macOS the default index includes local iCloud Drive files and app iCloud document folders, which is where a lot of Mac users actually keep things.

Gety's documentation says its AI features send only the relevant snippets from your search results to the model rather than uploading whole files, and the pricing page advertises the app as local and private. Treat that as the vendor's description of the design, and read the current docs yourself if your files are sensitive.

## Side by side

|  | Gety | Everything |
| --- | --- | --- |
| **What's indexed** | File names plus contents: PDF, Office, Markdown, image OCR, semantic search | File and folder names only |
| **Platforms** | Windows, macOS, Linux | Windows only, XP to 11 |
| **Index speed and RAM** | Not published by the vendor | Vendor figures: ~5s and ~35 MB for 250,000 files; ~100 MB for 1,000,000 |
| **NAS and network** | Server Edition runs on a NAS or always-on PC, searched from a browser or AI app | Network shares and FAT volumes added manually as folder indexes; users report stale results |
| **AI and scripting** | Connectors for Claude, Cursor, Codex and others, plus a local REST API | ES command-line tool and SDK over IPC; no AI layer |
| **Price** | Free tier; Pro $8/month, $6/month yearly, $169 lifetime | Free; business use of Everything Server needs a site licence |

## Where Gety is the wrong buy

If your searches are almost always "where did I put `invoice_2024_q3.pdf`", Everything answers that for nothing and with published performance numbers Gety doesn't match with its own. Paying $8 a month for content search you never use is the most common way to waste money here.

Gety's index speed and memory footprint aren't published, so anyone claiming it's faster or lighter than Everything on a million-file drive is guessing. What is documented is the feature set, and that's what you're buying.

Three devices is a real constraint for a household or a small team. Extra seats require emailing the vendor, and there's no published team plan.

Server Edition doesn't appear as a separate line item on the pricing page; the only paid tier shown is Pro. If you're planning a NAS deployment, confirm with Gety before purchase whether your Pro licence covers it and what the machine requirements are.

The refund window is seven days from a first purchase. If you're unsure about Pro, run the Free plan first and keep the paid trial for when you've already hit the monthly cap twice.

## A quick word on Listary

Listary keeps coming up in the same conversations, and it solves a different problem. Pro is $19.95 as a one-time payment for up to three of your own computers, with a commercial licence, dark theme, custom filters and actions, and network drive indexing. Version 6 is 64-bit Windows only. It searches names, paths, and formats inside Explorer and in Open/Save dialogs, which is genuinely useful if you live in those windows. It does not search inside documents; the same team builds Gety for exactly that job. Plenty of people run Listary for jumping around and Gety for finding text.

## Picking one

Only ever search by filename, on Windows, and like free things → Everything, and skip this decision entirely.

Need to find a phrase inside PDFs, contracts, scanned invoices, or meeting notes → Gety Free covers it at $0, and you'll know within a fortnight whether the monthly cap bites. 👉 [Start with Gety Free and see how far the monthly limit goes](https://gety.ai/pricing?via=li-wen)

Search all day, or want Claude or Cursor to query your own files → Pro. Monthly at $8 if you're testing, yearly at $72 if you're keeping it, $169 lifetime if you expect to still be using it in 2028. 👉 [Compare the monthly, yearly, and lifetime Pro prices](https://gety.ai/pricing?via=li-wen)

Files live on a NAS or a desktop that never sleeps, and you want them searchable from a phone or an AI chat → check that Server Edition is covered by your licence before you pay for anything. 👉 [Check the Pro plan details before you buy](https://app.gety.ai/buy?plan=gety-pro-yearly&via=li-wen)

Two things to confirm at checkout: that the card you use is tied to a first purchase if you may want the seven-day refund, and that the device count fits how many machines you actually search from. Everything else on the pricing page is stated plainly enough to decide from.
