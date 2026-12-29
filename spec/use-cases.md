
# 🎬 Use cases

[Spec](README.md) / Use cases

The programs StoupyNet must keep short: each use case states what a user achieves, and the most user code it may take.
They become the reference examples of the architecture, then light tests run on GitHub Actions ([TESTING.md](../TESTING.md#two-tiers)).
IDs: `UC`.

## Format

```markdown
### <a name="uc-01"></a>UC-01 Short title
What the user achieves, from which inputs, with which outputs.
- Budget: N lines of user code.
- Relies on: links to the items it exercises.
- Sources: V. Priority: v1.
```

A line counts as a formatter leaves it on the screen at 135 columns, so a call that spreads its settings over five lines takes five.
Imports, blank lines and the body of a part the user wrote, such as a network or a loss, are not counted.
What a part has to declare before a run takes it counts, such as what a network reads ([TRN-03](features/training.md#trn-03)) or what a metric depends on ([EVA-13](features/evaluation.md#eva-13)).
A budget of one command means no program at all.
A budget of time names the machine it was taken on, its graphics card, its processor and its disk, since the time of a run follows all three.

## A first run

### <a name="uc-01"></a>UC-01 A first run
From the name of an example [dataset](glossary.md#dataset), or from a folder of images that holds one subfolder per class, the user gets a whole [run](glossary.md#run): a trained [model](glossary.md#model), its [metrics](glossary.md#metric) with their uncertainty, its figures, its explained [samples](glossary.md#sample) and its record.
- Budget: 1 line of user code.
- The same line reads the example and the user's own folder, so the first program also shows how to read one's own data.
- For a folder of the user's, the line also says what is independent in it, which an example states itself ([SPL-10](features/splitting.md#spl-10)).
- It runs the protocol of a run that sets nothing ([SPL-13](features/splitting.md#spl-13)), and states it before it trains ([SPL-14](features/splitting.md#spl-14)).
- Relies on: [DAT-01](features/data.md#dat-01), [DAT-34](features/data.md#dat-34), [SPL-10](features/splitting.md#spl-10), [TRN-01](features/training.md#trn-01), [TRN-10](features/training.md#trn-10), [TRN-14](features/training.md#trn-14), [EVA-10](features/evaluation.md#eva-10), [EVA-15](features/evaluation.md#eva-15), [EVA-16](features/evaluation.md#eva-16), [INT-04](features/interpretation.md#int-04), [TRK-02](features/tracking.md#trk-02), [TRK-07](features/tracking.md#trk-07), [XC-18](cross-cutting.md#xc-18).
- Sources: TS, V. Priority: v1.

### <a name="uc-02"></a>UC-02 A run with settings of the user's
The user changes three settings of a run, such as its [backbone](glossary.md#backbone), its number of epochs and its number of [folds](glossary.md#fold).
- Budget: 2 lines of user code, or the three settings on the command line.
- Relies on: [XC-07](cross-cutting.md#xc-07), [XC-08](cross-cutting.md#xc-08), [XC-20](cross-cutting.md#xc-20), [TRN-01](features/training.md#trn-01), [TRN-10](features/training.md#trn-10), [SPL-01](features/splitting.md#spl-01).
- Sources: TS, V. Priority: v1.

### <a name="uc-03"></a>UC-03 The defaults of a project
The user states once the folders of a project, its [experiment](glossary.md#experiment) and its test set, and every program, notebook and command of the project then reads them.
- Budget: 1 line of user code, written once for the project.
- Relies on: [XC-09](cross-cutting.md#xc-09), [SPL-06](features/splitting.md#spl-06).
- Sources: TS, HM. Priority: v1.

### <a name="uc-04"></a>UC-04 A rehearsal of any run
The user rehearses any program or command of this page in seconds, on a CPU and without downloading anything, before launching it for good.
- Budget: one word added to the program or to the command.
- Relies on: [TRN-06](features/training.md#trn-06).
- Sources: TS, L. Priority: v1.

## Data as it is

### <a name="uc-05"></a>UC-05 Labels in a table, patients kept whole
From folders of slides and a table that gives the patient and the [label](glossary.md#label) of each, the user gets a cross-validation that keeps every patient whole, a test set fixed in advance, and scores per image, per slide and per patient.
- Budget: 3 lines of user code.
- Relies on: [DAT-40](features/data.md#dat-40), [SPL-01](features/splitting.md#spl-01), [SPL-02](features/splitting.md#spl-02), [SPL-06](features/splitting.md#spl-06), [EVA-01](features/evaluation.md#eva-01), [EVA-02](features/evaluation.md#eva-02).
- Sources: TS, HM. Priority: v1.

### <a name="uc-06"></a>UC-06 Tiled slides with their annotations
From slides cut into [tiles](glossary.md#tile) and their [annotations](glossary.md#annotation), the user trains a classifier of [views](glossary.md#view) at a scale and an overlap they choose, with the classes of the annotations gathered as they say.
- Budget: 7 lines of user code.
- Relies on: [IFC-01](interfaces.md#ifc-01), [IFC-02](interfaces.md#ifc-02), [DAT-13](features/data.md#dat-13), [DAT-14](features/data.md#dat-14), [DAT-19](features/data.md#dat-19), [DAT-22](features/data.md#dat-22), [DAT-41](features/data.md#dat-41).
- Sources: TS, HM. Priority: v1.

### <a name="uc-07"></a>UC-07 A dataset from another library
The user trains on a dataset built with another library, such as an image folder of torchvision, as it is.
- Budget: 1 line of user code, which says what is independent in it.
- Relies on: [DAT-05](features/data.md#dat-05), [SPL-10](features/splitting.md#spl-10).
- Sources: TS. Priority: v1.

## Tasks

### <a name="uc-08"></a>UC-08 One label for a whole slide
From slides that each have one label and no annotation, the user trains a model that reads all the images of a slide together, and gets the map of what made each answer.
- Budget: 2 lines of user code.
- Relies on: [TRN-20](features/training.md#trn-20), [TRN-21](features/training.md#trn-21), [TRN-22](features/training.md#trn-22), [DAT-10](features/data.md#dat-10), [DAT-11](features/data.md#dat-11), [INT-01](features/interpretation.md#int-01).
- Sources: TS, HM. Priority: v1.

### <a name="uc-09"></a>UC-09 A segmentation from outlines
From images and the outlines annotated on them, the user trains a model that segments new images.
- Budget: 2 lines of user code.
- Relies on: [DAT-21](features/data.md#dat-21), [DAT-29](features/data.md#dat-29).
- Sources: TS, HM. Priority: v1.

### <a name="uc-10"></a>UC-10 Objects found, then slides graded
From the outlines of the [objects](glossary.md#object) of one kind, the user trains a model that outlines each of them, finds them on new slides in a file other tools open, and grades each slide by their number per mm².
- Budget: 3 lines of user code.
- Relies on: [TRN-23](features/training.md#trn-23), [INF-05](features/inference.md#inf-05), [INF-06](features/inference.md#inf-06), [DAT-18](features/data.md#dat-18), [EVA-23](features/evaluation.md#eva-23).
- Sources: HM. Priority: v1.

### <a name="uc-11"></a>UC-11 Data that is not an image
From a table whose rows are samples, the user names the column to predict and gets the same run as from images.
- Budget: 1 line of user code, which says what is independent among the rows.
- A column that could hold classes, grades or a value to predict stops the run until the line names the task ([DAT-44](features/data.md#dat-44)).
- The documentation says where a network stands on a table: boosted trees stay strong there with little tuning, and networks reach them with tuning and ensembles ([TabArena](https://arxiv.org/abs/2506.16791)), so nobody reads this case as advice to train a plain network there.
- Relies on: [DAT-01](features/data.md#dat-01), [DAT-44](features/data.md#dat-44), [DAT-51](features/data.md#dat-51), [DAT-52](features/data.md#dat-52), [SPL-10](features/splitting.md#spl-10), [TRN-26](features/training.md#trn-26), [TRN-27](features/training.md#trn-27), [EVA-10](features/evaluation.md#eva-10).
- Sources: V. Priority: v1.

### <a name="uc-25"></a>UC-25 A value predicted from an image
From images and a value for each, such as the number of nuclei an image shows, the user trains a model that predicts that value, and gets its errors in the unit of the value.
- Budget: 2 lines of user code.
- Relies on: [EVA-28](features/evaluation.md#eva-28), [EVA-27](features/evaluation.md#eva-27), [SPL-03](features/splitting.md#spl-03).
- Sources: V. Priority: v1.

### <a name="uc-26"></a>UC-26 A volume segmented
From volumes and their masks, the user trains a model that segments new volumes, and gets each mask written on the grid of its volume.
- Budget: 3 lines of user code, and a time of training stated for one machine.
- Relies on: [DAT-49](features/data.md#dat-49), [DAT-53](features/data.md#dat-53), [TRN-28](features/training.md#trn-28), [INF-13](features/inference.md#inf-13), [EVA-29](features/evaluation.md#eva-29).
- Sources: V, L. Priority: v1.

## Taking control

### <a name="uc-12"></a>UC-12 A network of the user's
The user trains a network they wrote in PyTorch, and gets all that a built-in one gets.
- Budget: 2 lines of user code, the network left out: one says what it reads, the other trains it.
- Relies on: [TRN-19](features/training.md#trn-19), [TRN-03](features/training.md#trn-03).
- Sources: TS, HM, V. Priority: v1.

### <a name="uc-13"></a>UC-13 A loss, a metric or an augmentation of the user's
The user gives a run a loss, a metric or a change of [augmentation](glossary.md#augmentation) they wrote as a function.
- Budget: 1 line of user code for each, the function left out, and 1 more for what a metric declares.
- Relies on: [TRN-10](features/training.md#trn-10), [EVA-13](features/evaluation.md#eva-13), [DAT-31](features/data.md#dat-31).
- Sources: TS, V. Priority: v1.

### <a name="uc-14"></a>UC-14 The libraries underneath
The user takes what StoupyNet built for a run and trains it with Lightning themselves, as [VISION.md](../VISION.md#a-few-lines-for-the-common-case-full-control-for-the-rest) promises.
- Budget: 2 lines of user code.
- From there on, what a run guarantees is the user's to keep: the folds that agree on one number of epochs ([TRN-07](features/training.md#trn-07)), the test split that no choice reads ([INV-04](invariants.md#inv-04)) and the run that goes on where it stopped ([TRN-15](features/training.md#trn-15)).
- Relies on: [TRN-37](features/training.md#trn-37).
- Sources: V. Priority: v1.

### <a name="uc-22"></a>UC-22 A training step of the user's
The user gives a run the step that turns a batch into a loss, written in plain PyTorch, and keeps the folds, the metrics, the figures and the record.
- Budget: 1 line of user code, the step left out.
- Relies on: [TRN-19](features/training.md#trn-19).
- Sources: TS, HM, V. Priority: v1.

## After a training

### <a name="uc-15"></a>UC-15 A search over settings
The user gives several values, or a range, to some settings of a run, and gets the ranked [trials](glossary.md#trial), the score to expect on new [groups](glossary.md#group) when the trials were listed in advance, and the command that trains the best one.
- Budget: 2 lines of user code, or one command.
- Relies on: [SRH-03](features/search.md#srh-03), [SRH-05](features/search.md#srh-05), [SRH-07](features/search.md#srh-07), [SRH-08](features/search.md#srh-08).
- Sources: TS, HM, L. Priority: v1.

### <a name="uc-16"></a>UC-16 New groups predicted
From the name of an experiment or of a run, the user gets its trained model back and a table of what it predicts on new groups without labels.
- Budget: 2 lines of user code, or one command.
- Relies on: [INF-03](features/inference.md#inf-03), [INF-04](features/inference.md#inf-04), [INF-09](features/inference.md#inf-09).
- Sources: TS, HM. Priority: v1.

### <a name="uc-17"></a>UC-17 Predictions scored without a run
From predictions, labels and their groups, wherever they come from, the user gets every metric, figure and interval of a final evaluation that predictions alone allow, named of unknown origin until the user says where they come from.
- Budget: 1 line of user code.
- Relies on: [EVA-14](features/evaluation.md#eva-14).
- Sources: TS, V. Priority: v1.

### <a name="uc-18"></a>UC-18 The map of a whole image
From a trained model and a whole image, the user gets the map of its scores, and its zones as outlines that other tools open.
- Budget: 1 line of user code, or one command.
- Relies on: [INF-07](features/inference.md#inf-07), [INF-08](features/inference.md#inf-08).
- Sources: TS, HM. Priority: v1.

### <a name="uc-19"></a>UC-19 A review by an expert
The user opens a page where an expert judges the objects a model found, one key each, and the verdicts become annotations for the next training.
- Budget: one command.
- Relies on: [INF-11](features/inference.md#inf-11).
- Sources: HM, V. Priority: v1.

### <a name="uc-23"></a>UC-23 Two models compared
From the names of two runs scored on the same test groups, the user gets the gap between their scores with its interval.
- Budget: 1 line of user code, or one command.
- Relies on: [EVA-15](features/evaluation.md#eva-15), [TRK-01](features/tracking.md#trk-01), [TRK-11](features/tracking.md#trk-11), [TRK-13](features/tracking.md#trk-13).
- Sources: V, L. Priority: v1.

### <a name="uc-24"></a>UC-24 A trained run scored on another cohort
From the name of a run and labelled groups it never saw, such as those of another centre, the user gets its scores at the thresholds it learned, which the new labels do not move.
- Budget: 1 line of user code, or one command.
- Relies on: [INF-03](features/inference.md#inf-03), [INF-01](features/inference.md#inf-01), [INF-02](features/inference.md#inf-02), [TRK-03](features/tracking.md#trk-03).
- Sources: HM, V. Priority: v1.

### <a name="uc-28"></a>UC-28 A trained run on another machine
From the name of a run, the user gets one file, carries it to another machine and predicts there as on the first, with nothing in it that names a person.
- Budget: one command on each machine.
- Relies on: [INF-14](features/inference.md#inf-14), [INF-03](features/inference.md#inf-03), [XC-21](cross-cutting.md#xc-21).
- Sources: V. Priority: v1.

## Runs that last

### <a name="uc-20"></a>UC-20 A run that stopped goes on
After a crash, a power cut or a stop, the user launches the same program or command again, and the run goes on from its last saved epoch, with the folds it had already trained.
- Budget: nothing to add or to change.
- Relies on: [TRN-15](features/training.md#trn-15).
- Sources: TS, HM. Priority: v1.

### <a name="uc-21"></a>UC-21 A run launched again from its record
From the name of a past run, the user launches the same run again, with its settings, its seeds and its [splits](glossary.md#split).
- Budget: one command.
- Relies on: [TRK-06](features/tracking.md#trk-06).
- Sources: TS, V. Priority: v1.

## Together

### <a name="uc-27"></a>UC-27 Several cases in one program
In one program, the user reads groups whose labels sit in a table ([UC-05](#uc-05)), trains a network of their own ([UC-12](#uc-12)) and searches some of its settings ([UC-15](#uc-15)).
- Budget: 7 lines of user code, the network left out: the sum of the three cases, never more.
- Relies on: the items of these three cases, among which [DAT-40](features/data.md#dat-40), [TRN-19](features/training.md#trn-19) and [SRH-03](features/search.md#srh-03).
- Layers that compose are what lets a user go from the short program to their own ([Howard and Gugger, 2020](https://arxiv.org/abs/2002.04688)).
- Sources: V, L. Priority: v1.

