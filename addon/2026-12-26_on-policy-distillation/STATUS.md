# Status on 28 December 2026: all runs of the two methods are made

*Written on 28 December 2026, after the last run and after the analysis; the scores of the two methods were known by then. The registration text and
`NOTE_c2.md`, beside this note, are unchanged.*

- **The machine.** On 28 December 2026 we were given one NVIDIA RTX PRO 6000 machine, from 13:36 UTC on. The first run started at 13:41 UTC, the last one ended at 14:53 UTC.
  That is after the time stamps of `NOTE_c2.md` (27 December 2026) and within its time limit.
- **The runs.** Every run that was started is complete, each at its first attempt: four learning-rate checks and three main runs of each method.
- **No test read was made**, and no score of the two methods on dev-B was looked at before both were complete. The analysis script was then run once.
- **The results** will be in version 2 of the paper, whatever they are. They are exploratory. This repository holds no scores of the two methods.

The status of 27 December 2026, before the first run, follows unchanged.

# Status on 27 December 2026: no run was made before the first time limit

*Written on 27 December 2026, after the time limit of Section 5 had passed. The registration text beside this note is unchanged.*

- **No run was started.** Section 5 allows no run for version 1 of the paper to start after 27 December 2026, 16:20 UTC. The runs need
  NVIDIA RTX PRO 6000 machines. We asked for one until shortly before that time and were not given any.
- **There is no score** of either method, on any split. Version 1 of the paper reports nothing on them and does
  not mention this plan; it names self-distillation only in its review of other work.
- **What comes next.** The two methods are planned for a later version of the paper. Before their first run, a new registration, or a new time
  limit for this one, gets its own hash list and time stamps in this repository. `NOTE_c2.md`, beside this note, sets the new time limit.
- **A sentence to correct.** Section 9 says that "none of the cited papers trains on label lists of a few tokens". This is not right for
  Gu et al.: one of their training sets (databricks-dolly-15k) also holds classification tasks with short answers. It changes nothing in the plan.
