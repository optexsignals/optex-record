# OPTEX track record

Every published OPTEX position, one file per day. Each file is committed when the position is published on
[optexmodel.com](https://optexmodel.com), and the commit history is the timestamp.

From January 2027 each file holds the date, the QQQ price and the net exposure as a percentage of the account
(All-Weather files: the dates, the stocks held, the Nasdaq-100 futures hedge and the net exposure).

| Folder | Model | Published |
|---|---|---|
| `data/archive/` | OPTEX Market Timing Model (QQQ) | at the US close, for that day's close |
| `allweather/data/archive/` | OPTEX All-Weather stock portfolio | after the US close, for the next day's open |

**How to check a day.** Open the file's history (the "History" button on GitHub). The first commit shows when it was published.
Market Timing files should be committed at or just after 16:00 New York time (13:00 on early-close days), All-Weather files before the next morning's open.

**Notes**
- **Corrections.** The Market Timing model is re-run overnight on final data. If that changes a published position, the change is a separate, labelled commit ("correction"). The original stays in the history, and the file shows both figures.
- **All-Weather, before 2 November 2026.** Files dated 1 June to 29 October 2026 were rebuilt after the fact when the site launched. They carry `"reconstructed": true` and have no publish time. Only files without that flag were published live.

## OPTEX Enhanced (subscriber model): commit now, reveal after a month

OPTEX Enhanced positions go to paying subscribers only, so they cannot be published on the day. Instead, every run
(the close, the 16:16 recheck and the midnight check) publishes a **fingerprint** of the record subscribers hold:

- `enhanced/commitments/<date>.<run>.json`: the SHA-256 hash of that day's record, committed at the time of the run.
  The record contains a random 64-character secret (`salt`), so the hash gives nothing away.
- `enhanced/reveals/<date>.<run>.json`: the full record, secret included, added about one month later (when the
  one-month-behind site at [optexmodel.com/enhanced](https://optexmodel.com/enhanced/) reaches that date).

**How to check a day.** Hash the revealed record in canonical form (keys sorted, no spaces, UTF-8) and compare it to the
commitment. The commitment's first commit shows when it was published, so the record existed then and was not changed
after the fact. In Python:

```python
import hashlib, json
rec = json.load(open("enhanced/reveals/2026-12-14.close.json"))
com = json.load(open("enhanced/commitments/2026-12-14.close.json"))
h = hashlib.sha256(json.dumps(rec, sort_keys=True, separators=(",", ":"), ensure_ascii=False).encode()).hexdigest()
print(h == com["sha256"])
```


For information only. Not investment advice.
