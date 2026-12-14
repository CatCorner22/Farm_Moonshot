# All-branches archive

Built **14 December 2026** (America/New_York).

The zip `Farm_Moonshot-all-branches.zip` contains every file on every local and `origin` branch tip. It is **2,100,032,732 bytes** (2.09 GB of file bytes inside; the zip is stored, not re-compressed). It is not committed here. A 2 GB file will not pass through the download folder, so the download is that same zip in 23 ordered pieces, `part-00` through `part-22`.

Join them, in order:

```bash
cat Farm_Moonshot-all-branches.zip.part-* > Farm_Moonshot-all-branches.zip
```

The joined file must match:

- Bytes: `2100032732`
- SHA-256: `626098cc4db7a98310363e922be5ae2fcc20ac883ecc24e76b63826be80ec7d6`

## What is inside

| Item | Count |
|---|---:|
| Branch tips | 34 |
| Distinct commits | 31 |
| Distinct paths | 8,829 |
| Files in the zip | 9,116 |
| Of those, older versions of a path that differs | 287 |

- `INDEX.md` and `INDEX.tsv` are at the root of the zip. The same text is in this folder as [`15-all-branches-index.md`](15-all-branches-index.md) and [`15-all-branches-index.tsv`](15-all-branches-index.tsv).
- `tree/` is one copy of every path. Where branches disagree, `tree/` keeps the version whose last edit is the newest. A later branch that only inherited an older copy does not replace a file it did not change.
- `variants/<branch>/` holds every other version. Identical files are stored once. The TSV lists every tip that has each blob.

The death certificate image and the portrait from the 26 October 2026 chat are not in any branch, so they are not in the zip. No DNA file is included.

`main` is still the 30 October 2026 pass 61 commit. Later passes were not merged. Their files are in the zip anyway.
