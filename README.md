# chill-foss-proofs

The receipts behind [chill-foss](https://github.com/JustBeanie/chill-foss). Pages change and posts get deleted, so every flag on the list has a saved copy here.

## What's in each folder

`proofs/<project>/<label>-<n>/` holds one piece of evidence:

| File | What it is |
|---|---|
| `excerpt.md` | The passage that supports the label, the source link, the fetch time, and the Wayback Machine snapshot |
| `card.png` | An evidence card: the quoted passage, highlighted, with the source and page hash |
| `page.png` | A screenshot of the source page as it looked when captured |
| `meta.json` | The source URL, HTTP status, fetch time, SHA-256 of the fetched source, and the Wayback snapshot URL |

Evidence cards and excerpts focus on the cited project policy or funding record. Personal contact details are removed from excerpts and card images. Page screenshots are optional and are left out when they include personal contact details or fail to show the cited material. Source pages and Wayback snapshots may retain their original content.

The SHA-256 lets anyone check that a source hasn't changed since we captured it: fetch the `fetched_from` URL in `meta.json` and compare the hash.

## Where it comes from

Everything here was captured by [`tools/capture_proofs.py`](https://github.com/JustBeanie/chill-foss/blob/main/tools/capture_proofs.py) in the chill-foss repo. Flags are captured first, since they need it most.

## Copyright

Excerpts and screenshots are short extracts of public pages, kept as a record for commentary and verification. They belong to their original authors and projects. The full original pages live at their source links and in the Wayback Machine. The folder structure, metadata, and evidence cards are CC0.

If you maintain a project here and something is wrong or out of date, open an issue on [chill-foss](https://github.com/JustBeanie/chill-foss) with a link to the current source.
