# Public copy provenance

These copies retain repository, release and CI identities, model identifiers, relative and elapsed measurements, and technical conclusions. The operators hold the source originals, raw logs, archives, private links and exact local execution receipts.

- Replaced account-scoped ChatGPT Library links with named restricted references. The link labels identify the evidence without exposing account-scoped file identifiers.
- Replaced historical process IDs with consistent aliases in the Markdown and CSV, including the embedded inventory. The CSV's original `pid` column now contains aliases. Removed exact local-device wall-clock times while retaining dates, separately labelled UTC profiler windows and elapsed durations. Diagnostic conclusions and run joins are unchanged.
- The public replay excerpt omits host name, absolute and scratch paths, and raw command output. It retains replay pins, digest results, the first failure, the matching final tree, and source findings.
- Retained historical document statements as dated evidence. Start with the current checkpoint for superseding results. No raw logs, raw device dumps, guest images, authentication data or signing material are included.

The original column hashes complete original files. The public column hashes the exact documents in this directory. Inventory-row SHA-256 fields identify the historical archive members described by the inventory, independently of both document hashes. The original replay checkpoint hash refers to the restricted local receipt. The proposal and README were authored for these records.

| File | Original file SHA-256 | Public copy SHA-256 |
| --- | --- | --- |
| [Henge-Full-Context-for-Chat.md](Henge-Full-Context-for-Chat.md) | `a57fb2f8ebeb76e41e8b935072e0b6c519c65767ed510bf58965e5754db8018a` | `7765d0075e136b50d06a724f8e014f3f074fbd912f1d52e9a2936b9433d7f764` |
| [Henge-Continue-in-Chat.md](Henge-Continue-in-Chat.md) | `c8baa1ee9a1f3cb568b961de73a4714f989528cb31133d74f4c30c04cdfcebe8` | `b6dae78afbc55e86376b94b9cd569343699ba29fd9cc63b4a4517b755e36361a` |
| [Henge-Technical-Evidence.md](Henge-Technical-Evidence.md) | `81de75b43bd932b2085af0fa863e221055b28518b79e2d6a9c2e19acb8df05d6` | `ed28fc0d7dad7f2f0c4a7feb2a42470c0eb365a7f4d0b4f378ac1b527c3bcb4f` |
| [Henge-Log-Inventory.csv](Henge-Log-Inventory.csv) | `7ff339ad7f09119d7d5fe9d79a03cebb986a77ad2dedb8b24b5f754576658f51` | `ec08d4fc7dfe0d5d1773faf08616eeaaf52e6d651d937c3b46ffe7fc3ae838f0` |
| [checkpoints/2026-11-30-build-129-source-replay.md](checkpoints/2026-11-30-build-129-source-replay.md) | `76f66b9ad492cdd5ee4ea14c9a48f598836c924829308ec01b86bfcaec248b2b` | `c2639af6bcf48637025f1aa756bd8fdad757884a20f2a934134e0755d63f1bb9` |
| [diagnostic-interval-proposal.md](diagnostic-interval-proposal.md) | New public document | `6e0cf4b7c4a608b27ef4d525267bd8d285bc078d730e2ee44683c59f732da0cf` |
| [README.md](README.md) | New public document | `7ca51c476499a675f73f777e584143ebe6796d085b4d1a2a41e3f3dd8e7e536b` |

Use `shasum -a 256 -c SHA256SUMS` from this directory. The checksum manifest covers the seven content files. Git records the manifest and this provenance note.
