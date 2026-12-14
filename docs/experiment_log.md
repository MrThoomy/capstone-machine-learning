# Experiment log for later edits and training pairs

Justyn Liversage ([@MrThoomy](https://github.com/MrThoomy), Git author `Thoomy`) · November–December 2026

When two programs pass the same initial tests, does the one an editor finds
easier to change keep its advantage on a different request? On the team's
original training tasks, the two change sequences agreed on a winner in
**58%** of comparisons where neither sequence tied. I investigated when
an editing advantage was consistent enough to use as a training example.
[Team diagnostics](../harness/results/diagnostics.md#2-do-winners-stay-winners)

## November 5 · Measuring how far an editor gets

I built a matched evaluator that takes one writer answer per task and seed.
It reports how often the first version works, how many changes the editor
completes before its first failure, and which edits break earlier behavior.
It averages results within each task family so that repeated edits on one
task don't outweigh results on another. [Evaluation guide](../harness/docs/evaluation.md)

## November 12–13 · Finding correct starting programs

The 14B and 8B local writers each passed the initial tests in eight of
18 matched attempts, with only four successes in common. I tried two ways
to get more passing programs, each on a different set of six task families.
[Writer results][sourcing]

- Selecting among local drafts using public tests raised the number that
  passed the full suite from 8 of 24 to 11 of 24.
- All 24 programs from GPT-6.1-Sol passed, compared with 8 of 24 from
  Qwen3-8B. The models also submitted code differently, so this comparison
  measures the two workflows as a whole.

On two new tasks, I grouped the passing programs by how they stored,
validated and updated data. All four Repair Queue solutions used the same
lookup and update logic, leaving only one group. Reward Wallet had two.
I selected one program from each group, and the editor tied on both
requests, with one success in three attempts per program on each request.
[Selection rules][neutral] · [Results][edits]

## November 13 · Checking whether a preference holds up

In a separate six-family editing study, all 24 starting programs passed
their initial tests. **No family qualified for a training pair.** The editor
completed every change on both Ring Buffer programs. The early lead on
Recipe Box fell short in confirmation. In the other four families, the
editor ran out of budget on some first-round attempts, leaving the
comparison incomplete. [Saved outcomes][six]

Two follow-ups illustrate why I withheld labels. I gave Qwen3-8B three
attempts at each two-change sequence per program, matching seeds across
programs. Each cell counts completed changes out of six planned. If the
first change failed, the editor never attempted the second.

| Task and change sequence | First implementation | Second implementation |
| --- | ---: | ---: |
| Stock Portfolio · sectors, then profit | Stored balances 2/6 | Trade ledger 3/6 |
| Stock Portfolio · undo, then sectors | Stored balances 6/6 | Trade ledger 2/6 |
| Feature Flags · groups, then kill switch | One record per flag 4/6 | Separate maps 6/6 |
| Feature Flags · audit, then groups | One record per flag 3/6 | Separate maps 6/6 |

The Stock Portfolio winner switched when the sequence changed. On Feature
Flags, separate maps led on both sequences. I checked whether that lead
would hold under every possible outcome for drafts saved at the budget
limit. In one of six scenarios, the designs tied on the second sequence.
[Trial records][replication]

I then compared two hand-written Wallet designs. One computed balances
from a ledger and the other stored them alongside each member's history.
Only one edit initially passed the tests for revising a transaction.
An extra check showed that it raised `TypeError` for a malformed ID where
the contract required `ValueError`. I recorded that finding separately
from the original score. With clearer error rules, a public example and
stronger tests, both designs passed all four fresh revision attempts.
[Wallet experiment and verifier](wallet_pair_pilot/README.md)

## November 19 · Auditing saved collections

The team's history runs sampled 16 answers per task and edited up to eight
distinct passing programs. A ninth correct answer could therefore have no
editing score. I built a collection workbench that tracks those cases,
links failures to the saved code and compares training checkpoints. I
validated it with synthetic records and a Docker run using mock model
responses. [Workbench guide][guide] · [Validation record][checks]

## December 8 · Training on the preferred programs alone

Could the writer benefit simply by imitating the program that won each
pair? I used supervised fine-tuning (SFT) to train Qwen2.5-Coder-7B on
the winners from the team's [83 history-suite pairs](../harness/data/history-v1/hist2_dpo.jsonl)
(29 distinct programs). In this single-seed run,
**14 of 32** generated programs passed the initial tests, down from
**21 of 32** for the base writer. Among selected passing programs, the
14B editor's mean number of consecutive changes rose from 0.00 to 0.67
on Bike Docks and fell from 0.19 to 0.13 on Canal Locks. The entire gain
came from Bike Docks, where initial passes fell from nine to three out of
16. The team separately evaluated the approach across the full held-out
set. [Two-task run](../harness/results/hist2_winner_sft.md) · [Team comparison](../harness/results/hist2_eval.md#sft-on-the-editors-chosen-programs)

## Branches and commits

| Branch | Contents | History |
| --- | --- | --- |
| [`jtsno/research-evidence`][research] | Separate branch with protocols, trial records and runnable checks. The controlled Wallet summary is also on `main`. | [Research commits][research-commits] |
| [`jtsno/results-workbench-20261119`][workbench] | Separate branch with collection reporting, failure review, tests and a walkthrough. | [Workbench commits][workbench-commits] |
| `jtsno/final-report-and-validation` | Winner-only training results, evaluation guidance, test compatibility and a report draft. Merged into `main`. | [PR #9](https://github.com/Riya-T/capstone-machine-learning/pull/9/commits) |

The [matched evaluator][evaluation-commits] and [Wallet pilot][wallet-commits]
are also on `main`. To check the research tables, run
`python docs/capstone_research/verify.py` from the root of the research
branch. On `main`, run `python docs/wallet_pair_pilot/verify.py`.

[research]: https://github.com/Riya-T/capstone-machine-learning/tree/b920cf5fede127c707089b6d488b35ac82ed5242/docs/capstone_research
[sourcing]: https://github.com/Riya-T/capstone-machine-learning/blob/b920cf5fede127c707089b6d488b35ac82ed5242/docs/capstone_research/candidate-sourcing.md
[neutral]: https://github.com/Riya-T/capstone-machine-learning/blob/b920cf5fede127c707089b6d488b35ac82ed5242/docs/capstone_research/protocols/neutral-collection.md
[edits]: https://github.com/Riya-T/capstone-machine-learning/blob/b920cf5fede127c707089b6d488b35ac82ed5242/docs/capstone_research/editing.md
[six]: https://github.com/Riya-T/capstone-machine-learning/blob/b920cf5fede127c707089b6d488b35ac82ed5242/docs/capstone_research/data/six-family-edits.json
[replication]: https://github.com/Riya-T/capstone-machine-learning/blob/b920cf5fede127c707089b6d488b35ac82ed5242/docs/capstone_research/data/replication.json
[workbench]: https://github.com/Riya-T/capstone-machine-learning/tree/7f1a4209adae6794eb212bdf90d1abc77bd210da/harness/src/harness/workbench
[guide]: https://github.com/Riya-T/capstone-machine-learning/blob/7f1a4209adae6794eb212bdf90d1abc77bd210da/harness/docs/collection-workbench.md
[checks]: https://github.com/Riya-T/capstone-machine-learning/blob/7f1a4209adae6794eb212bdf90d1abc77bd210da/docs/collection_workbench_20261119/doublecheck.md
[research-commits]: https://github.com/Riya-T/capstone-machine-learning/compare/f5ea7eda38af87ce01f9e0e79400bb3f78718f1a...b920cf5fede127c707089b6d488b35ac82ed5242
[workbench-commits]: https://github.com/Riya-T/capstone-machine-learning/compare/ebed08262e7299ba31c3893319f1fc12a15b0665...7f1a4209adae6794eb212bdf90d1abc77bd210da
[evaluation-commits]: https://github.com/Riya-T/capstone-machine-learning/compare/6edc355730a300987bfd97e08190c85939821a08...f388825146172e0d53ec78f1c583d37dd483ccd5
[wallet-commits]: https://github.com/Riya-T/capstone-machine-learning/compare/46f21837906f8b3f9a111a28a165976ed02d8b5d...f5ea7eda38af87ce01f9e0e79400bb3f78718f1a
