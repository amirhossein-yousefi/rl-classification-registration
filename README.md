# Registration and timestamp repository: RL post-training for multi-label classification

This repository holds hash commitments (sha256) of the study's dated design, decision and registration documents,
committed before the corresponding experiments run unless an entry says otherwise. The date in a name is the day on
which an entry was drafted; the commit and the timestamps show when it was filed. The documents themselves stay in the
study's private ledger until release. It contains no data and no predictions.

Each registration adds one hash block under `rlp/hashes/` and one tag `rlp-<entry>-<date>`. One list was replaced on the day
it was filed, because its form was wrong. It is kept under `rlp/replaced/`, with a note that says why.

`addon/` holds the registration text of two exploratory methods (on-policy distillation and on-policy self-distillation) that were
added on 26 December 2026, after all results of the study were known, with its hash lists and timestamps. Its tags begin with
`addon-` and keep the date of the folder. No run was made before the first time limit. `NOTE_c2.md`, written on 27 December 2026,
set a new one, and all runs were made on 28 December 2026; `STATUS.md` in the same folder gives the details.
