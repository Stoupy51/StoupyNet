
# 🎛️ Hyperparameter search

[Spec](../README.md) / Features / Search

Searching hyperparameters: search spaces, samplers, stopping weak [trials](../glossary.md#trial) early, and searches that resume.
IDs: `SRH`.

## Launching a search

### <a name="srh-03"></a>SRH-03 Any setting is searched by giving its values
A search takes the settings of a [run](../glossary.md#run) as they are, and tries several values of those the user gives a list or a range, in Python and from the command line alike ([XC-08](../cross-cutting.md#xc-08)).
- It tries every combination of a few values, or a given number of trials drawn where the previous ones scored best.
- Drawn trials find as good a [model](../glossary.md#model) in far fewer trainings when few settings matter, which is the usual case ([Bergstra and Bengio, 2012](https://www.jmlr.org/papers/v13/bergstra12a.html)).
- The scale a range is drawn on belongs to the setting, such as a logarithmic one for a learning rate, and never depends on its bounds. The user can choose the other.
- A space that no run can use, such as a wrong name, a value out of range or a list too short to search, stops the search before its first trial ([XC-07](../cross-cutting.md#xc-07)).
- From the same seed ([TRN-17](training.md#trn-17)), one program draws the same trials in the same order.
- [Backbones](../glossary.md#backbone) that each need their own ranges take one search each, launched by a loop, and are compared at their own best with the same number of trials.
- Sources: TS, HM, L. Priority: v1.

### <a name="srh-04"></a>SRH-04 A trial does only what ranks it
A trial trains its folds, or once when the user has a validation split, reads the score that ranks it ([TRK-04](tracking.md#trk-04)), and stops there.
- It trains no final model, draws no figure, keeps no weights, and never reads the test split.
- The metric says whether higher is better, so a search on an error keeps the lowest one.
- Its record holds its settings, its scores and the predictions of its folds, which [SRH-07](#srh-07) needs.
- A combination that the search already scored is not trained again, and trials that read the same images share what was computed once ([DAT-35](data.md#dat-35)).
- Guarantees [INV-04](../invariants.md#inv-04).
- Sources: TS. Priority: v1.

### <a name="srh-05"></a>SRH-05 Weak trials stop early
> [!IMPORTANT]
> A trial stops after a fold when it scores below the best finished one in 99 % of the random draws of the groups both have scored, and leaves its time to the next ones.
- A gap that another draw of the groups could reverse stops nothing, so the search stays fair ([Tsamardinos et al., 2018](https://doi.org/10.1007/s10994-018-5714-4)). On 600 simulated searches whose trials learned nothing, the corrected score of the best one ([SRH-07](#srh-07)) stays at 0.50, while the usual rule, which stops a trial below the median of the others, raises it to 0.52.
- On 600 more whose trials differ, the one kept is worth the same as when none stops, for one fold saved out of six.
- The trial kept is scored on all its folds, and the report says how many others stopped, and after which fold ([SRH-08](#srh-08)).
- The comparison uses the metric that ranks the search, or a cheaper one that the report names.
- A stopped trial takes no rank, but its settings and its first scores stay in the search, which learns from them.
- The user chooses how many folds a trial trains before it can be stopped, how sure the comparison must be, or that none stops. A number of folds that lets none be stopped is reported ([XC-07](../cross-cutting.md#xc-07)).
- Sources: TS, L ([Li et al., 2018](https://jmlr.org/papers/v18/16-558.html)). Priority: v1. Key behaviour.

### <a name="srh-06"></a>SRH-06 A search survives a failure and a stop
A trial that fails does not end the search, and a search that was stopped goes on where it was, by the same command.
- The record of a failed trial holds its error, such as a batch too large for the memory, and the next trial starts. Several failures in a row stop the search, since their cause is then likely shared.
- The search goes on only when what it does not vary is unchanged: the groups of its folds, the other settings and the user's code. Otherwise it stops and names what differs, because scores measured under two conditions do not compare.
- Programs that share a search, on one machine or several, share its number of trials too.
- Guarantees [INV-09](../invariants.md#inv-09).
- Sources: TS, HM. Priority: v1.

## Reading a search

### <a name="srh-07"></a>SRH-07 The best of many trials is not worth its score
A search gives, beside the score of its best trial, the score expected on new groups, corrected for the number of trials it was picked from.
- The more trials there are and the fewer groups, the luckier the best one is: among 25 simulated trials on about fifty groups, it shows an area under the ROC curve of 0.82, and is worth 0.72 on new groups.
- The correction trains nothing: it resamples the groups, picks the best trial on those drawn, and scores it on those left out ([Tsamardinos et al., 2018](https://doi.org/10.1007/s10994-018-5714-4)). On the same simulated trials, it gives 0.72.
- It holds for trials listed in advance. When trials are drawn where the previous ones scored best ([SRH-03](#srh-03)), the groups left out already steered which trials exist, so the search names the corrected score a selection score, and promises nothing on new groups.
- Without it, the score of the best trial is marked as optimistic.
- Guarantees [INV-15](../invariants.md#inv-15).
- Sources: HM, L. Priority: v1.

### <a name="srh-08"></a>SRH-08 One report tells what a search found
While a search goes on and when it ends, one report ranks its trials, shows which settings changed the score, and gives the command that trains the best one as a full run.
- A best value that lies on the edge of its range is reported, since a better one may lie beyond.
- The gap between the first trials is shown beside the uncertainty of a score ([EVA-15](evaluation.md#eva-15)), so nobody reads a tie as a winner.
- It gives the time left for all the trials, as [TRN-18](training.md#trn-18) does for a run.
- Sources: TS, HM. Priority: v1.

## Quick comparisons

### <a name="srh-01"></a>SRH-01 Settings compared on frozen features
Before any full training, the user compares preparations, augmentations, scales or [backbones](../glossary.md#backbone) in minutes, by training a small classifier on the features that a frozen backbone gives under each.
- Its folds keep each [group](../glossary.md#group) whole ([SPL-02](splitting.md#spl-02)), and every gap comes with its interval, drawn by resampling the groups.
- The test split is never read ([INV-04](../invariants.md#inv-04)).
- It suits a model whose backbone stays frozen: once the backbone trains too, the ranking can change ([He et al., 2021](https://arxiv.org/abs/2111.06377)), and the comparison says so.
- Sources: HM, L. Priority: planned.

### <a name="srh-02"></a>SRH-02 Settings that only read the outputs are tuned without training
A setting that only turns the outputs of a trained [model](../glossary.md#model) into its answer, such as the smallest [object](../glossary.md#object) kept or the confidence it needs, is compared over many values on outputs computed once.
- The outputs are those of the folds, each group read by the model that did not see it ([INF-04](inference.md#inf-04)), so no value costs a training.
- The score of the value kept is marked as optimistic, since the groups that chose it also score it ([INV-15](../invariants.md#inv-15)).
- Guarantees [INV-15](../invariants.md#inv-15).
- Sources: HM. Priority: v1.

### <a name="srh-09"></a>SRH-09 A learning rate and a batch size found before training
A short trial before the training picks its learning rate ([Smith, 2017](https://arxiv.org/abs/1506.01186)), or the largest batch the memory holds.
- Out of the scope, since the default recipe gives a rate for each way a model trains ([TRN-10](training.md#trn-10)), a search compares rates on the score that ranks ([SRH-03](#srh-03)), and a batch larger than the memory already trains ([TRN-12](training.md#trn-12)).
- A batch size found on each machine would make one command train another model on another machine ([TRN-17](training.md#trn-17)).
- Sources: L. Priority: out.

