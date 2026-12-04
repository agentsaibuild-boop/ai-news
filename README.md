# 📰 The AI Brief

A **daily**, auto-generated newsletter about artificial intelligence. Every morning
it researches the last day's biggest AI stories, writes a new issue into this folder,
publishes it to **GitHub**, and **emails** it to you.

## Latest issues

- [December 4, 2026 — Issue No. 28](2026-12-04-ai-news.md)
- [September 4, 2026 — Issue No. 27](2026-09-04-ai-news.md)
- [September 3, 2026 — Issue No. 26](2026-09-03-ai-news.md)
- [September 2, 2026 — Issue No. 25](2026-09-02-ai-news.md)
- [August 26, 2026 — Issue No. 24](2026-08-26-ai-news.md)
- [August 25, 2026 — Issue No. 23](2026-08-25-ai-news.md)
- [August 20, 2026 — Issue No. 22](2026-08-20-ai-news.md)
- [August 19, 2026 — Issue No. 21](2026-08-19-ai-news.md)
- [August 18, 2026 — Issue No. 20](2026-08-18-ai-news.md)
- [August 12, 2026 — Issue No. 19](2026-08-12-ai-news.md)
- [August 11, 2026 — Issue No. 18](2026-08-11-ai-news.md)
- [August 10, 2026 — Issue No. 17](2026-08-10-ai-news.md)
- [August 5, 2026 — Issue No. 16](2026-08-05-ai-news.md)
- [August 4, 2026 — Issue No. 15](2026-08-04-ai-news.md)
- [August 3, 2026 — Issue No. 14](2026-08-03-ai-news.md)
- [July 29, 2026 — Issue No. 13](2026-07-29-ai-news.md)
- [July 28, 2026 — Issue No. 12](2026-07-28-ai-news.md)
- [July 27, 2026 — Issue No. 11](2026-07-27-ai-news.md)
- [July 23, 2026 — Issue No. 10](2026-07-23-ai-news.md)
- [July 22, 2026 — Issue No. 9](2026-07-22-ai-news.md)
- [July 21, 2026 — Issue No. 8](2026-07-21-ai-news.md)
- [July 20, 2026 — Issue No. 7](2026-07-20-ai-news.md)
- [July 15, 2026 — Issue No. 6](2026-07-15-ai-news.md)
- [July 14, 2026 — Issue No. 5](2026-07-14-ai-news.md)
- [July 13, 2026 — Issue No. 4](2026-07-13-ai-news.md)
- [July 8, 2026 — Issue No. 3](2026-07-08-ai-news.md)
- [July 7, 2026 — Issue No. 2](2026-07-07-ai-news.md)
- [July 6, 2026 — Issue No. 1](2026-07-06-ai-news.md)

## How it works

Every **day at ~08:05** a Windows Scheduled Task (`Update AI News Daily`) runs
Claude Code headlessly. Claude searches the web, writes `YYYY-MM-DD-ai-news.md`,
and updates the list above. The same script then pushes to GitHub and emails the issue.

| | |
|---|---|
| **Script** | [`_automation/update-ai-news.ps1`](_automation/update-ai-news.ps1) |
| **Prompt / format** | [`_automation/update-prompt.md`](_automation/update-prompt.md) |
| **Private settings** | `_automation/config.local.json` (git-ignored — holds your credentials) |
| **Logs** | `_automation/logs/` |

## Email & GitHub

Controlled by `_automation/config.local.json` (git-ignored, so your password and
token are never uploaded):

- **Email** — sent via Gmail SMTP using a Gmail *App Password*.
- **GitHub** — pushed using your GitHub username + a Personal Access Token.

## Managing the schedule (PowerShell)

```powershell
schtasks /Run    /TN "Update AI News Daily"            # run now
schtasks /Query  /TN "Update AI News Daily" /V /FO LIST # status / last result
schtasks /Change /TN "Update AI News Daily" /ST 07:30   # change time
schtasks /Change /TN "Update AI News Daily" /DISABLE    # pause
schtasks /Change /TN "Update AI News Daily" /ENABLE     # resume
schtasks /Delete /TN "Update AI News Daily" /F          # remove
```

---

*Content is AI-generated from live web searches. Fast-moving figures (pricing,
benchmarks, funding) are as reported that day — verify before relying on them.*
