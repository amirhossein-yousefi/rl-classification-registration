# Note c2: a new time limit for on-policy distillation and on-policy self-distillation

*Written on 27 December 2026, before the first run.* This note belongs to `REGISTRATION.md`, whose text is unchanged.
The time limit in Section 5, 27 December 2026, 16:20 UTC, passed without a run, because we were not given a machine
(`STATUS.md`). Section 5 allows a later limit for an arm that was started and not completed. It does not name our case: neither
arm was started. This note sets a new limit for both, and the author agreed to it.

**What changes**
- **Time limit (Section 5).** No run for version 2 (see the next point) starts after 31 January 2027, 23:00 UTC. A run that has
  started by then may end after it, but a run that breaks off after it is not started again for version 2. Wherever the
  registration speaks of the time limit, this one is meant.
- **Version of the paper (Sections 1, 3, 4, 5 and 7).** Version 1 was finished without the two arms and stays without them, even if
  it is made public later than their runs. It reports nothing on them and does not mention this plan; it names self-distillation
  only in its review of other work. What the registration says about version 1, and about what the paper reports, now holds for
  version 2. This is the first version after version 1 that is made public once both arms are complete or the new limit has
  passed, whatever its number and whatever else is new in it. If only one arm was started, version 2 says in one sentence that
  the other was not. If no run was started, there is nothing to report.
- **Missing runs (Section 5).** Runs that are missing at the new limit may be made later, with the same code, settings and rules,
  and under another limit. That limit is time-stamped before they start, in a note that says which scores are known by then. If any
  run was started by the new limit, the later runs are only for a version after version 2. If none was, the other limit takes the
  place of the new one in this whole note. This replaces the sentence of Section 5 on missing runs.
- **One statement is withdrawn (Section 9):** "none of the cited papers trains on label lists of a few tokens". It is not right, at
  least for Gu et al.: the instructions they train on (databricks-dolly-15k) also include classification tasks with short answers
  (a category of that dataset). Nothing in the plan rests on this statement. The first half of the same sentence stays.

**What does not change:** everything else. This includes the two methods and their settings, the model, the corpus and its rows, the
seeds, the rule for the learning rate, the kind of machine, the scoring on dev-B without a test read, the four differences, the
rule on looking at dev-B (now with the new limit), and what will be reported, whatever comes out (Section 7).

**Code.** Section 10 uses the name of this note for a note on corrected code, but no registered code is corrected here. The
registered files are the same, byte for byte, except `plan.json`, where only the time limit is new. The list of code files also
names newer scripts, with their tests. They start machines, give each machine its next run, move files and start the analysis.
For the learning rate they call the registered function, which is the same. A fault in this one step counts as a defect in the
code (Section 5). Any other change of these scripts is treated like a change of the scripts in the last paragraph of Section 10:
it needs no new time stamp, and the study's log notes it.

**Known when this note was written:** what Section 8 lists. There is no score of the two methods, because there was no run.

`HASHES_c2.sha256`, beside this note, lists the sha256 of this note, of the code archive with the new limit, of the list of code
files and of the list of the adapters. Only its own sha256, or a digest derived from it, was sent to the time-stamp services.
