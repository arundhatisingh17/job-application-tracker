# Job Application Tracker — Make.com

A [Make.com](https://make.com) scenario that watches Gmail for job-application
confirmations and appends them to a Google Sheet, tagging coding assessments
automatically.

Gmail search → 3× regex parsers → Google Sheets row → Gmail label

| Column | Source |
|---|---|
| Company Name | regex on subject + sender display name, with fallbacks |
| Role | regex on subject + body, falls back to the raw subject |
| Date Applied | email `internalDate`, formatted `YYYY-MM-DD` |
| Application Stage | `Coding Assessment` if an assessment platform is detected, else `Applied` |
| Email ID | Gmail message ID (used for dedup and for linking back) |

## Setup

1. **Create the sheet.** Headers in row 1: `Company Name`, `Role`,
   `Date Applied`, `Application Stage`, `Email ID`, `Links to Email`.
2. **Create a Gmail label** named `tracked`. This is the dedup mechanism — see below.
3. **Import `blueprint.json`** in Make: scenario editor → `⋯` → *Import Blueprint*.
4. **Reconnect.** The blueprint ships with `__IMTCONN__: 0`; open each module and
   select your own Gmail / Google connections. Point the Sheets module at your
   spreadsheet.
5. **Set the Gmail filter.** Module 2 → *Filter type* → **Gmail filter**, then paste
   the query below into **Query**.
6. **Add the labeling module** after the Sheets module: Gmail → *Update Email
   Labels*, Email ID `{{2.id}}`, action `Add label`, label `tracked` — **selected
   from the dropdown**, not typed.
7. Optionally put this in cell **F2** for clickable links back to each email:

   ```
   =ARRAYFORMULA(IF(E2:E="","",HYPERLINK("https://mail.google.com/mail/u/0/#all/"&E2:E,"open email")))
   ```

### Gmail query

```
(("thank you for applying" OR "thanks for applying" OR "application received" OR "we received your application" OR "received your application") OR subject:(assessment OR challenge OR "online test" OR invited OR invitation) OR from:(hackerrank.com OR codesignal.com OR codility.com OR karat.io OR hirevue.com OR coderbyte.com OR woven.teams)) -label:tracked
```

## How dedup works

Two halves that only work together:

- The query ends in `-label:tracked` — skip anything already processed.
- The labeling module stamps `tracked` on each email **after** its row is written.

The Gmail label *is* the state store, which is why nothing else has to remember
anything.

Three ways this breaks:

- **Labeling module missing or misconfigured.** The query filters on a label
  nothing applies, so it excludes nothing and every run re-adds everything.
- **Label typed instead of selected.** The Gmail API wants the label *ID*; free
  text returns `[400] Invalid label: tracked`.
- **Any module errors mid-route.** Execution stops there, so the labeling step
  never runs and those emails silently come back next run. If you see a red error
  badge, fix it before the next scheduled run.

Test it by running twice. The second run must process **0** emails.

## Query broad, detector narrow

Two different jobs, and they want opposite tuning:

- **Module 2's query** decides what gets *fetched*. Be generous — a missed email
  never appears at all. Over-tightening this is what made assessment invites with
  non-standard subjects disappear.
- **Module 9's pattern** decides what gets stage `Coding Assessment`. Be strict —
  platform names only, or every email mentioning "invited" gets misfiled.

## Accuracy

Measured over 50 rows:

| Field | Correct | Failure mode |
|---|---|---|
| Company Name | ~60% | ATS vendor name instead of the employer (`SonyWorkday`, `CodeSignal`, `Hirevue`); some blanks |
| Role | ~36% → better after fixes | Falls back to the raw subject line when no pattern matches |
| Application Stage | reliable | Only fires on known assessment platforms |

The vendor-name failures are the regex ceiling. Nothing in
`From: Workday Notification <no-reply@myworkday.com>` tells a pattern-matcher the
employer is Sony — that needs a model.

## Optional: LLM extraction

Replace modules 5 and 6 with a single **Anthropic Claude → Create a Message**:

- Model `claude-haiku-4-5`, max tokens `300`
- System prompt:

  > Extract job application details. Respond with JSON only:
  > `{"company":"...","role":"...","stage":"Applied"|"Coding Assessment"|"Interview"|"Rejected","is_application":true|false}`.
  > company = the employer hiring, never the ATS vendor (Workday, Greenhouse,
  > Lever, HireVue, Workable, iCIMS, SmartRecruiters). role = the job title, or
  > null if not stated. is_application = false for newsletters, courses, product
  > signups, or marketing.

- User message: `Subject: {{2.subject}}\nFrom: {{2.fromName}} <{{2.fromEmail}}>\n\n{{2.fullTextBody}}`

Follow with **Tools → Parse JSON** and a filter on `is_application = true`.
Roughly $0.002 per email.

## Notes

`blueprint.json` has connection IDs zeroed and the spreadsheet ID replaced with a
placeholder — you must set your own on import.
