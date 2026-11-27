# OPTEX track record

Every published OPTEX position, one file per day, exactly as it appeared on [optexmodel.com](https://optexmodel.com).
Each file is committed when it is published, and is never edited afterwards. The commit history is the timestamp.

| Folder | Model | Published |
|---|---|---|
| `data/archive/` | OPTEX Market Timing Model (QQQ) | at the US close, for that day's close |
| `allweather/data/archive/` | OPTEX All-Weather stock portfolio | after the US close, for the next day's open |

`index.json` in each folder lists every day.

**How to check a day.** Open the file's history (the "History" button on GitHub). The first commit shows when it was published.
Market Timing files should be committed at or just after 16:00 New York time (13:00 on early-close days), All-Weather files before the next morning's open.

**Notes**
- **Corrections.** The Market Timing model is re-run overnight on final data. If that changes a published position, the change is a separate, labelled commit ("correction"). The original stays in the history.
- **All-Weather, before 2 November 2026.** Files dated 1 June to 29 October 2026 were rebuilt after the fact when the site launched. They carry `"reconstructed": true` and have no publish time. Only files without that flag were published live.

For information only. Not investment advice.
