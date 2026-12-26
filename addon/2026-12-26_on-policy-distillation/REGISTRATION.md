# Add-on: on-policy distillation and on-policy self-distillation

**Status: exploratory.** Written on 26 December 2026, after all results of the study were known and after its paper was
finished. Fixed and time-stamped before the first GPU run of the add-on.

## 1. What this is, and what it is not

The study compares reinforcement-learning post-training with matched supervised fine-tuning (SFT) for multi-label
classification with small language models. It registered neither of the two methods below. The author asked for them after
reading the finished paper.

The add-on stands beside the study's registration (RL-0, Part I) and changes none of it. No filed code, table, claim or
reading of the study changes, and the number of registered methods stays as it is. The two new arms belong to no family,
get no decision word and support no claim in the title or the abstract. The paper says that they were added after the
main results were known.

**Question.** One model (Qwen3-1.7B), one corpus (GoEmotions), the study's 2,016 labelled training rows: how do the two
methods score beside matched SFT, and beside the starting point that they share with it?

**Terms**
- **Warm start:** the model after 4 epochs of SFT. The arms compared here continue from it.
- **Matched SFT:** further SFT from the warm start on the same rows (4 more epochs for Qwen3-1.7B, 2 for Qwen3-4B).
- **GSPO:** the reinforcement-learning variant that the study selected for its main comparison.
- **dev-A and dev-B:** the two halves of the official validation split (2,711 and 2,715 rows). The study tuned on dev-A.
- **Claims file:** the list, frozen before the test set was opened, of every adapter that is read on it.
- **Family:** a group of comparisons that are corrected together. **Decision word:** "positive", "negative" or "no
  detectable gain".

## 2. The two methods

| | On-policy distillation (`opd`) | On-policy self-distillation (`opsd`) |
|---|---|---|
| Student | Qwen3-1.7B from the study's warm start of the same seed | the same |
| Teacher | Qwen3-4B with the study's matched-SFT adapter of the same seed (its own 4 epochs of SFT, then 2 more), frozen | a frozen copy of the student's own warm start |
| Teacher's prompt | the student's prompt | the student's prompt plus the correct answer (Section 4) |
| Loss at each sampled token, over the full vocabulary | reverse KL divergence, KL(student ‖ teacher) | forward KL divergence, KL(teacher ‖ student) |

**Why these directions.** Both are choices.
- **On-policy distillation:** the reverse direction is usual. Li et al. (arXiv 2604.13016) call it "a standard formulation",
  and Gu et al. (arXiv 2306.08543) use it. Agarwal et al. (arXiv 2306.13649) define plain on-policy distillation with the
  forward one and also try others.
- **Self-distillation:** we follow Zhao et al. (arXiv 2601.18734), who compared three divergences on one mathematics test and
  kept the forward one. Shenfeld et al. (arXiv 2601.19897) also found it better in practice. Hübotter et al. (arXiv 2601.20802)
  use the reverse one, and the Jensen-Shannon divergence in some experiments.

The two arms differ in teacher and divergence at once, so no difference between them is computed.

**The same for both arms**
- **Sampling:** one fresh answer per prompt and pass, drawn from the current student directly before the update that uses it;
  temperature 1.0, top-p 1.0, no top-k limit, at most 64 new tokens, thinking off. The divergence uses temperature 1.0.
- **Update:** 8 prompts per update; the loss is the mean over all sampled tokens of the batch. No reward, no label term and
  no SFT term.
- **Schedule:** AdamW, constant learning rate without warm-up, gradient norm at most 1.0, no weight decay, no dropout. The
  LoRA adapter of the warm start is trained further, in 32-bit floats on a base model in 16-bit floats (bfloat16), as in the
  study.
- **Length:** a main run makes 2 passes over the 2,016 rows (504 updates), a check 1 pass (252 updates). The last checkpoint
  is used; no intermediate checkpoint is scored.

The starting point, the rows, the passes, the number of updates and the schedule are those of the study's policy-gradient
arms. Those arms draw 8 answers per prompt at temperature 0.7; the new arms draw one at temperature 1.0.

## 3. Learning rate

For each arm by itself, at seed 0 with one pass:
1. Three checks: 5e-5, 1e-4 and 2e-4. A check is scored on dev-A only.
2. A check has *diverged* if its Macro-F1 on dev-A is more than 0.05 below the warm start's, or if its mean number of
   predicted labels lies outside 0.5 to 4.0 (the study's guard). A check that breaks off because its loss or its gradient is
   no longer a finite number has diverged too.
3. The rate with the highest dev-A Macro-F1 among the checks that did not diverge is used; exact ties go to the smaller rate.
4. If that is 5e-5 or 2e-4, one more check is run (2.5e-5 or 4e-4), and rule 3 is applied again to all four.
5. If every check diverges, the arm has ended without a main run. Version 1 of the paper then reports the scores of its
   checks, without a difference.

No check is reused as a main run.

## 4. How the self-distillation teacher sees the correct answer

The correct answer is appended to the user message in the study's own answer format. Three wordings are fixed, in this
order (printed here without their line breaks):

1. "Here is a reference solution: {answer} After understanding the reference solution, please try to solve this problem using
   your own approach below:" (the teacher prompt in Figure 2 of Zhao et al., without its last line "Answer:")
2. "This is an example for a response to the question: {answer} Now answer with a response of your own." (that of Shenfeld et
   al., without its request for a thinking process)
3. "The correct answer for this text is: {answer} Now give your own answer in the required format."

Before training, the frozen teacher answers the first 256 *training* rows with each wording, greedily. The first wording
with which it names exactly the correct label set on at least 90 % of these rows is used. If none reaches 90 %, the one with
the highest share is used (ties: the first). The rule runs at the start of every `opsd` run and uses training rows only. The
wording can differ between seeds. Every run records the shares and the wording, and the paper reports them.

## 5. Runs

Two arms, seeds 0, 1 and 2, on NVIDIA RTX PRO 6000 machines, one run at a time on each: three or four checks and three main
runs per arm, 12 to 14 runs in all. The names are `X1-<arm>-qwen3-1.7b-goemo-s<seed>` and, for a check, `-lr<rate>` behind it.

- **Complete.** A run is complete when its training, its scoring on development rows and its packing have ended and the
  package is stored on our side with the right sha256. A damaged download is fetched again.
- **First run as test of the code.** The code was tested on a CPU with very small models. The first check of each arm is its
  first run with the real models.
- **A defect in the code** is a fault that stops a run with an error, or a fault that a test shows: the test fails with the old
  code and passes with the new one. It stops every arm that uses the faulty part. The code is corrected, and a dated note with
  the new hash is time-stamped before the next run. The note says which scores were known by then. Every run that used the
  faulty part is repeated from its start, and scores that it had already given are reported beside the new ones. All runs of
  an arm that count are made with the same code.
- **An out-of-memory error:** the run is repeated from its start with the same seed, once.
- **A lost machine:** the unfinished run starts again from its beginning, with the same seed, on a new machine. Runs that are
  stored on our side are kept and not repeated, and the rule of Section 3 uses their scores. The same holds for the outcome of
  a check that broke off.
- **Any other failure** stops the arm until its cause is found. If the cause lies outside the code (network, disk, machine),
  the run is repeated from its start. A failed packing does not stop the arm: the run stays on the machine and is packed when
  the cause is found.
- **A main run with a loss or a gradient that is no longer a finite number** is reported as failed and not
  repeated. The arm ends there, without its differences.
- **No run is repeated because of its score,** and no setting of Sections 2 to 4 changes after the first run.
- **No dev-B score is looked at** before both arms are complete or the time limit has passed.
- **Time limit:** no run for version 1 of the paper starts after 27 December 2026, 16:20 UTC. A run that had started by then may
  end after it. An arm enters version 1 with its differences only if all three of its main runs are complete. If only one arm
  is complete, its two differences are computed in the same way. If an arm was started and is not complete, version 1 says so
  in one sentence, and its table gives the arm's learning-rate checks and the scores of its complete main runs, without a
  difference. The missing runs of such an arm may be made later, for version 2, with the same code, settings and rules; the
  new time limit is time-stamped before they start. An arm is never left out because of its score.

## 6. Scoring: the development half dev-B, and no test read

The study's registration says: "An adapter missing from the claims file is never read. Arms not complete at the freeze are
dev-only" (§I-12.5). The new adapters were not on that list, so **they are not read on the test set.** All comparisons use
dev-B, with the study's own evaluation: greedy decoding, at most 64 new tokens, settings sha256
`54f2add9cff2a120eb55a0d0612a676b12efe8a6dab360c887681d418ed39353`.

**dev-B is not a fresh split.** The study's text counts about 110 looks at it before the study began. The study then used it
at seed 0 to choose its GRPO variant (GSPO) and the length of matched SFT, and 236 of its stored runs were scored on it. The
add-on chooses nothing on it. Matched SFT and GSPO are shown at the seeds 1 to 3, which had no part in those choices. The rows
were the same, however, so the scores of these two arms can still be slightly too high.

**Shown beside the new arms,** from the study's stored dev-B answers: the warm start (seeds 0–2), matched SFT (seeds 1–3),
GSPO (seeds 1–3) and the teacher of `opd` (seeds 0–2). Before the first run, the analysis script has to reproduce the stored
scores of these twelve runs from the correct labels.

**Four differences in Macro-F1,** the mean of the F1 scores of all labels that are correct for at least one row of dev-B:

| Difference | Seeds | Kind |
|---|---|---|
| `opd` − matched SFT | 0–2 and 1–3 | unpaired |
| `opsd` − matched SFT | 0–2 and 1–3 | unpaired |
| `opd` − warm start | 0–2 | paired by seed |
| `opsd` − warm start | 0–2 | paired by seed |

Each gets the study's bootstrap (50,000 draws over seeds, rows and labels, random seed 20261104, 95 % percentile interval), the
share of its variance that comes from the seeds, and a 95 % t-interval over the seeds. There is no correction for multiple
comparisons and no decision. The study's rule for a share above one half holds here too: the row is marked "seed-dominated".

## 7. What will be reported, whatever comes out

- In the main text, one short paragraph; in an appendix, one table with the score of every seed, the differences of every
  complete arm with both intervals and the seed share, the learning-rate checks, the chosen rates, and the shares of
  Section 4. A figure may show the same numbers.
- Every run that was started, with its outcome.
- The sentence that the two methods were added after the main results were known, and why they have no test score.

## 8. Known before the first run

- **The teacher of `opd` leads by little.** On the test set, Qwen3-4B after matched SFT has a Macro-F1 of 0.449, against 0.433
  for Qwen3-1.7B after matched SFT and 0.431 for the warm start. The lead over the 1.7B model, 0.016, is below the study's
  smallest effect of interest (0.02).
- **On dev-B, where the add-on is scored, it leads matched SFT by 0.003 and lies below the warm start.** The stored means are
  0.440 for the teacher, 0.437 for Qwen3-1.7B after matched SFT and 0.447 for the warm start (GSPO: 0.417). A student that
  copied the teacher perfectly would end below its own starting point.
- **The teacher of `opd` was trained on the same 2,016 rows.** Such a teacher may have little to add on them.
- **Three seeds decide little.** In the study's main comparison the seeds carried most of the variance.
- All results of the study, on the development and test sets.

## 9. Limits

- **Not matched in passes with matched SFT.** That arm makes 4 further epochs, the new arms 2. The number of updates is the
  same (504).
- **Not matched in compute.** `opd` also needs the training of a larger teacher, and both arms run a teacher beside the
  student.
- **One recipe each.** Only the learning rate is checked. The published recipes differ in many details. Li et al. and Zhao et
  al. work with long mathematical reasoning, and none of the cited papers trains on label lists of a few tokens.
- **One direction each.** Gu et al. write that the forward direction works well for text classification. The add-on does not
  test it for `opd`.
- **Weak form of self-distillation.** The teacher sees only the correct labels, not a worked explanation. Where it copies them,
  and as long as the student's sampled answer is right so far, it predicts the next token of the correct answer. The arm is
  then close to SFT on the correct labels. It differs from it after the student's own mistakes and where the teacher is
  unsure.
- One model and one corpus.

## 10. What is fixed by hash

`HASHES.sha256`, beside this file, lists the sha256 of this text, of the code archive that runs on the machines, of the list
of all code files of the add-on (the analysis script included) and of the list of the adapters used: six files, three warm
starts that both arms use and three teachers. The code archive holds the package, the plan with the warm start's dev-A score,
and the table of the teachers. The study's own code is used unchanged. What runs on the machines, the metric and the bootstrap are
in its code-manifest version 16 (sha256 `070769abd6d20969b841df76c2cc8c6d2ee7887836f401a0ae3ddce9eaec2eb2`). The analysis script
also loads the study's analysis tools, which the study filed on 22 December 2026 (`rlp/hashes/2026-12-22_rlp-RL-A13.sha256` in
this repository). The code itself and the two lists are not part of this repository. Only the sha256 of `HASHES.sha256`, or a
digest derived from it, was sent to the time-stamp services. A corrected version of the code gets a note, a hash list and
time stamps of its own (`NOTE_c2.md`, `HASHES_c2.sha256`, and so on).

The scripts that only start machines and move files are in the list too. They compute nothing, so they may be corrected without
a new time stamp; the study's log notes such a change. A change of the analysis script after a dev-B score of the add-on is
known would be reported as a deviation.
