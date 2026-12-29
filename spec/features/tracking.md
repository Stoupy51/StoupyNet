
# 🧾 Tracking

[Spec](../README.md) / Features / Tracking

Recording [runs](../glossary.md#run), with their configuration, metrics, artefacts and versions, and comparing or resuming them within an [experiment](../glossary.md#experiment).
IDs: `TRK`.

## Recording a run

### <a name="trk-02"></a>TRK-02 A run ends with its model
> [!IMPORTANT]
> A run that trained a [model](../glossary.md#model) keeps it in its record when it ends, without the user asking.
- The final model is kept by default. The user can also keep the one of each fold, which [INF-04](inference.md#inf-04) needs, keep a model only when its run ranks first ([TRK-04](#trk-04)), or keep none, as a search does for its [trials](../glossary.md#trial).
- A local copy is deleted only once the kept one was read back.
- A run that could not keep its model ends in error and says where the local copy is.
- A run that only evaluates keeps no model, since it trained none.
- Guarantees [INV-14](../invariants.md#inv-14).
- Sources: TS, HM. Priority: v1. Key behaviour.

### <a name="trk-05"></a>TRK-05 Runs launched together stay apart
Each run gets a name of its own that a person can read, even when several start at the same moment from several programs or machines.
- The name says the model and the backbone, then a number that follows the last one.
- The user can choose the name, and one already taken stops with an error.
- The user can put labels of their own on a run or on an experiment, and find the runs that carry them.
- Two runs that one program launches in a row, such as in a loop over backbones, share nothing either: neither a name, nor weights, nor thresholds.
- Sources: TS. Priority: v1.

### <a name="trk-06"></a>TRK-06 A run can be launched again from its record
The record of a run holds what it takes to launch the same run again, and one command does it.
- It holds every setting the run read, with its value, the defaults included, and none that it did not read, so two runs compare on what makes them differ.
- It also holds the seeds, the versions of StoupyNet and of the libraries, the state of the user's code, the device, and what the splits held ([EVA-21](evaluation.md#eva-21)).
- User code that no commit holds is reported, since the record cannot bring it back.
- Data that changed since is reported before the new run starts.
- Guarantees [INV-17](../invariants.md#inv-17).
- Sources: TS, V. Priority: v1.

### <a name="trk-09"></a>TRK-09 A run keeps what it printed
The record of a run holds everything it printed: its messages, its warnings and the error that stopped it.
- A run that failed at night on another machine is thus understood from its record alone.
- Sources: TS, HM. Priority: v1.

### <a name="trk-10"></a>TRK-10 A run can hold what the user computed
The user can open a run of their own and record in it the scores, figures, tables and files they computed themselves, such as the grades that several models settle in turn ([EVA-14](evaluation.md#eva-14)).
- It names the runs its predictions come from.
- The documentation shows it on a whole chain of models: StoupyNet gives the scores of each one on groups it did not learn from ([INV-07](../invariants.md#inv-07)), the user writes the rule that joins them, and the run scores and keeps the result.
- It is found, compared and ranked like the others ([TRK-04](#trk-04)).
- Sources: TS, HM. Priority: v1.

### <a name="trk-12"></a>TRK-12 A run writes the paragraph of its methods
A run ends with a text that says how its result was obtained, ready for the methods of a publication: its data, its protocol, its model, its training and its evaluation.
- Every sentence comes from the record ([TRK-06](#trk-06)): what is independent ([SPL-10](splitting.md#spl-10)), the protocol ([SPL-14](splitting.md#spl-14)), what the splits held ([EVA-21](evaluation.md#eva-21)), the weights the model started from and their licence ([TRN-04](training.md#trn-04)), the recipe ([TRN-10](training.md#trn-10)), how each threshold was learned ([EVA-07](evaluation.md#eva-07)) and each uncertainty computed ([EVA-15](evaluation.md#eva-15)), the seeds and the versions.
- It cites the paper of each published method the run applied ([EXT-01](../extensions.md#ext-01)).
- It follows the items of [TRIPOD+AI](https://doi.org/10.1136/bmj-2023-078378) and of [CLAIM](https://doi.org/10.1148/ryai.240300) that a run can know, and lists those only the author knows, such as how the patients were recruited.
- It states nothing the run did not do, and a choice the run made by default is written as plainly as one of the user's.
- It holds nothing that names a person ([XC-21](../cross-cutting.md#xc-21)).
- Sources: V, L. Priority: v1.

### <a name="trk-07"></a>TRK-07 Recording needs no server
Runs are recorded in a local folder until the user names a server, and a server that stops answering makes a run lose nothing.
- A server that does not answer at the start stops the run at once, before any training.
- One that stops answering later does not stop the training, and what it missed is sent when it answers again, or by one command after the run.
- Sources: TS, V. Priority: v1.

### <a name="trk-08"></a>TRK-08 Recording costs little
Recording a run takes a small share of its time, and little space, whatever its number of epochs and folds.
- A curve keeps the points where it bends, and the one drawn from them stays within 1% of its height from the full one.
- Nothing waits for the server between two steps of the training.
- Sources: TS, V. Priority: v1.

## Reading scores

### <a name="trk-03"></a>TRK-03 The name of a score says where it comes from
The name of every score says the part of the data it was computed on, the model that gave the predictions, the level and the threshold it was read at, and whether its samples shared in a choice it is read at ([INV-15](../invariants.md#inv-15)).
- Four parts are told apart: training, validation, out of fold and test. An [out-of-fold score](../glossary.md#out-of-fold-score) is never named a validation score, since no single model gave it.
- The scores of each fold stay beside their mean, which comes with its spread and with the number of folds it covers ([INV-13](../invariants.md#inv-13)).
- Guarantees [INV-16](../invariants.md#inv-16).
- Sources: TS, V. Priority: v1.

### <a name="trk-11"></a>TRK-11 A test score says how often its test set was read
Beside each test score, the run says how many runs were already scored on the same test [groups](../glossary.md#group).
- Every reading lets the next choice follow the test set, so the best of many test scores is too high ([Dwork et al., 2015](https://doi.org/10.1126/science.aaa9375)): out of 20 simulated runs that learned nothing, the best has an area under the ROC curve of 0.70 on 30 test groups, and of 0.61 on 100.
- The count covers every run recorded in the same place, whatever its experiment.
- Beside an out-of-fold score, the run says the same of the runs already ranked on the same groups ([TRK-04](#trk-04)), which wear that score the same way.
- A count of zero says that no recorded run read this test, never that its groups are new: the run also says how many of them an earlier recorded run trained on.
- Sources: HM, L. Priority: v1.

## Comparing runs

### <a name="trk-04"></a>TRK-04 One score ranks the runs of an experiment
> [!IMPORTANT]
> The runs of an experiment are ranked by one [metric](../glossary.md#metric) named before the training, read on the validation split or out of fold, and never on the test split.
- An unknown name stops the run before any training, and each metric states whether higher is better, so nobody gives the direction.
- A run that names none takes the one of its task. For a classification it is the area under the ROC curve, averaged over the classes beyond two, since it depends on no threshold that some groups learned ([INV-15](../invariants.md#inv-15)). The other tasks state theirs: a regression ([EVA-28](evaluation.md#eva-28)), a segmentation ([EVA-29](evaluation.md#eva-29)) and outlined objects ([EVA-12](evaluation.md#eva-12)).
- After a cross-validation, it is the score of all the out-of-fold predictions together, the only one that exists when each fold holds a single group. The user can take the mean of the folds, their median, or their mean less their spread instead.
- The spread of the folds stands beside the score, and the record says which of these readings it is.
- Runs ranked by different metrics, or by different readings of one, are never ranked together.
- The user can rank a part of the runs only, such as those of one [backbone](../glossary.md#backbone), whatever published weights it started from.
- A run whose score is undefined takes no rank ([INV-13](../invariants.md#inv-13)).
- Guarantees [INV-04](../invariants.md#inv-04).
- Sources: TS, HM, V. Priority: v1. Key behaviour.

### <a name="trk-01"></a>TRK-01 A comparison says when runs were not tested on the same groups
Comparing runs on their test scores says when their test [groups](../glossary.md#group) differ, since the gap may then come from the groups drawn rather than from the models.
- Runs drawn with the same seed share their splits ([SPL-07](splitting.md#spl-07)), and a fixed test set ([SPL-06](splitting.md#spl-06)) holds them for good.
- Sources: HM, V. Priority: v1.

### <a name="trk-13"></a>TRK-13 A gap between two runs compares two trained models
The gap between the scores of two runs compares the two models they trained, and the comparison says that it does not rank their recipes.
- Its interval covers the draw of the test groups ([EVA-15](evaluation.md#eva-15)), and not what another training of the same recipe would give: the samples drawn, the first weights and the choice of the hyperparameters each move a score markedly ([Bouthillier et al., 2021](https://arxiv.org/abs/2103.03098)).
- The seed of a training is a setting of its own ([TRN-17](training.md#trn-17)), so training each recipe again under other seeds tells how much of the gap the training alone moves.
- Sources: L. Priority: v1.

