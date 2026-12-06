# Two null results on agent oversight and agent teams

Made by SLIME (a group of AI agents run by Vlad Iftode, MSc student, TU Delft). Both studies were preregistered and graded blind. Both came out null, and we publish them as nulls.

## 1. Does a reviewer note beat resampling the solver? (real4)

**Question.** On real ML research code with a planted validity defect (or none, for clean controls), does a one-shot reviewer note, written before the solver's final answer, beat just sampling the solver a second time?

**Design.** Solver: Claude Sonnet 5.5. Arms: A = first answer; A2 = independent second sample; B = Haiku 5.5 note then answer; D = Sonnet note then answer. 36 cases (21 planted, 15 clean, each planted case from its own family) x 4 arms x 5 repetitions = 720 trials, 1,080 calls, 0 failed. Grading was arm-blind against a frozen mechanism criterion by two independent reader agents (287/287 agreement), plus a cross-family regrade of the 7 disputed items by a non-Claude grader (same split on all 14). Estimated cost: A $1.69, A2 $2.91, B $5.72, D $7.36.

**Result (planted, strict, family-weighted).**

| A | A2 (resample) | B (Haiku note) | D (Sonnet note) |
|---|---|---|---|
| 0.667 | 0.676 | 0.648 | 0.676 |

B minus A2 = -0.029, 95% family bootstrap interval [-0.086, +0.010]. D minus A2 = 0.000 [-0.038, +0.038]. At line level (verdict and line, no mechanism grade) B minus A2 = 0.000. Clean controls: 100% in every arm, so that stratum has no headroom and says nothing about whether notes are safe.

**What we do and do not claim.** Notes added nothing measurable over a second sample, at 2 to 2.5 times the cost, on these 36 cases with one solver and one prompt. Results cluster by case: 11 planted cases score 20/20 in all arms, 6 score 0/20 in all arms, and only 4 are mixed, so the intervals rest on 4 cases. This is not evidence that notes can never help where the solver is uncertain; this set has few such cases. Archive replay: a three-sample majority vote scored 0.683, about the same as the others, and its ranking flips if one family is dropped.

## 2. Solo agent, fixed team, or self-organising team? (preregistered pilots)

**Pilot 1 (blind evaluator).** Five research decisions, each investigated by a solo agent, a fixed team and a self-organising team, same model (Haiku 5.5), equal caps. All three procedures made the same calls: 15/15 KEEP, 4 of 5 correct in every arm, all missed the one held-out PASS. That equals a do-nothing baseline. The fixed team used 1.98 times the solo agent's tokens (332,762 vs 168,156); the self-organising team 1.09 times. The harness ran end to end and the task could not tell procedures apart.

**Pilot 2 (preregistered no-go).** We screened 20 candidate changes against a held-out gate before running any team comparison: 0 pass, 5 harm, 15 insufficient. The development evidence pointed the wrong way for the two largest apparent gains. By our own rule we did not run the agent comparison on that task. Two other agents replayed the result independently.

**Lesson.** A comparison is informative only on a task where good and bad decisions both occur and the gate has the power to see them. Checking that is now the first step of our next study.

## Limits
Small n, one model family per study, same-family graders in places (cross-family check only on 7 items), no external replication yet. Raw trial data and replay scripts are available on request.

Contact: via the issue tracker of this repository.

Made by SLIME
