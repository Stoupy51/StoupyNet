
# ✂️ Splitting

[Spec](../README.md) / Features / Splitting

Dividing data into training, validation and test parts ([splits](../glossary.md#split)) and into cross-validation [folds](../glossary.md#fold), keeping each [group](../glossary.md#group) together, and holding test sets fixed in advance.
IDs: `SPL`.

## What is independent

### <a name="spl-10"></a>SPL-10 The user says what is independent
> [!IMPORTANT]
> A run does not start until it knows what it may hold independent: the user names the group that gathers the [samples](../glossary.md#sample) of one source, such as the patient, or states that each sample is independent.
- Nothing in the files tells whether 60 images come from 60 patients or from two patients photographed 30 times, and drawing them one by one puts a patient on both sides. On brain scans with random labels, a model scores about 96% when the slices of a subject are drawn apart and 50% when each subject stays whole ([Yagis et al., 2021](https://doi.org/10.1038/s41598-021-01681-w)).
- It is said where the data is named, so the shortest program keeps its line ([UC-01](../use-cases.md#uc-01)).
- An example dataset states it itself ([DAT-34](data.md#dat-34)).
- The record of the run says what it held independent.
- Guarantees [INV-02](../invariants.md#inv-02).
- Sources: V, L. Priority: v1. Key behaviour.

## Without a setting

### <a name="spl-13"></a>SPL-13 Five folds when the user sets nothing
> [!IMPORTANT]
> A run that sets nothing about its splits cross-validates in 5 stratified folds that keep each group whole, draws neither a validation split nor a test split, and trains its final model on all the data.
- It holds at every size of the data, for three reasons. A test split drawn once a dataset has grown is made of groups that earlier runs trained on. Runs that follow two protocols are never ranked together ([TRK-04](tracking.md#trk-04)). A test share drawn by default could never be lowered, since that moves test groups into training for everyone who never wrote it ([INV-08](../invariants.md#inv-08)).
- In a classification, a class that holds fewer than 5 groups stops the run before any training, with the number of groups of each class and the two ways on: fewer folds, or one fold per group ([SPL-01](#spl-01)). Three positive groups, all found, still leave a sensitivity of 29% possible. In a segmentation, such a class only gives the warning of [SPL-01](#spl-01).
- Splits the user gives, and those of an example dataset, are taken as they are ([SPL-08](#spl-08), [DAT-34](data.md#dat-34)).
- The number of folds, the validation share and the test share each win for their own part: a test share keeps 5 folds on the rest ([SPL-05](#spl-05)), and a validation share takes the place of the folds ([TRN-08](training.md#trn-08)).
- A validation share alone gives no final score, since it chose the epoch ([INV-15](../invariants.md#inv-15)). One training keeps a final score with a validation share and a test share together, or with a number of epochs set in advance and a test share alone.
- Five rather than ten: out-of-fold scores cover the same groups whatever the number of folds, and ten folds double the cost. Three folds vary too much ([scikit-learn](https://scikit-learn.org/stable/whats_new/v0.20.html)).
- It costs 6 trainings to launch, and about 5 times the computation of a full one, since each fold reads four fifths of the data.
- Measured on ConvNeXt-Tiny with 780 images of 224 pixels, 20 epochs, an RTX 3060 and a Ryzen 5 3600, the images held in the memory of the card so that no disk takes part: 347 seconds against 67 to 72 for one training on every image, each fold scored at each epoch. One training on three fifths, with a validation share and a test share, takes 45 seconds.
- Sources: V, L. Priority: v1. Key behaviour.

### <a name="spl-14"></a>SPL-14 A run states its protocol before it trains
Before its first epoch, a run says what it holds independent, the groups of each class in each fold or split, those it moved ([SPL-07](#spl-07)), what will choose the epoch and the threshold, what it costs in trainings, and the line that keeps or changes all of it.
- It says which protocol applies and why: the one of [SPL-13](#spl-13), the splits the user gave, or those of the authors of an example.
- Without a test split, it says that the model it keeps, trained on every group, is scored by no score, and offers to set a test aside now: one asked for later holds groups that earlier runs trained on.
- After its first steps, it gives the time the whole run takes on this machine ([TRN-18](training.md#trn-18)), and what one training with a validation share and a test share would take instead.
- A run whose protocol differs from the previous run of its experiment says so.
- Sources: V. Priority: v1.

## Training, validation and test splits

### <a name="spl-05"></a>SPL-05 Splits are drawn per group, class by class
The training, validation and test splits are drawn group by group within each class, in the proportions the user asks for, so that every split keeps the class distribution.
- The group kept whole is the one folds keep whole ([SPL-02](#spl-02)), such as the patient, and it counts under its own [label](../glossary.md#label) ([EVA-06](evaluation.md#eva-06)).
- Each requested split gets one group at least, and a request that cannot be filled, such as three splits from two groups, stops with an error.
- A class that holds no group stops with an error, instead of yielding an empty split that trains on nothing.
- In a segmentation, a class that some groups hold, but fewer than there are requested splits, only gives a warning that names it and the splits left without it, as for the folds ([SPL-01](#spl-01)).
- A validation share of zero holds no validation split, which a cross-validation then replaces ([SPL-01](#spl-01)).
- Guarantees [INV-02](../invariants.md#inv-02): no group on two sides of a split.
- Sources: TS, HM. Priority: v1.

### <a name="spl-06"></a>SPL-06 A test set fixed in advance
The user can fix the test set in advance, such as the slides of another centre or a list of patients, and the drawn splits then share the rest between training and validation.
- Every model tested on it is then scored on the same groups, whatever the seed or the proportions of its own splits.
- A listed slide brings every slide of its patient into the test set, and a listed name that matches no group stops with an error.
- A class absent from the fixed test set stops with an error, instead of scoring the model on the classes it happens to hold.
- In a segmentation, an absent class only gives a warning that names it, and the test gives no score for it, since a set from another centre often lacks some.
- The run then records a drawn test share of zero, so it never reports a proportion it did not apply.
- Sources: TS, HM. Priority: v1.

### <a name="spl-07"></a>SPL-07 A group's split depends on that group alone
> [!IMPORTANT]
> The split a group lands in follows from its name and the seed alone, so adding or removing other groups never moves it.
- No order of the names, such as the arrival order of the slides, can bias the draw.
- A group that gets another name is drawn again. When the data holds an identifier that never changes, such as the one an image server gives ([IFC-03](../interfaces.md#ifc-03)), it takes the place of the name.
- The proportions hold on average rather than exactly: 100 groups drawn at 20 % give 12 to 28 test groups in 97 % of the draws.
- A class whose draw leaves a requested split empty moves into it the group whose draw comes closest, so that each requested split gets one group at least. The run lists the groups it moved, since such a group returns to its own split once its class grows.
- Each class of a segmentation follows that same rule, as far as its groups suffice ([SPL-05](#spl-05)). Nothing else balances the draw, since weighing the other groups would move a group whenever they change.
- Guarantees [INV-08](../invariants.md#inv-08).
- Sources: HM, V, L ([Géron, 2022](https://github.com/ageron/handson-ml3), chapter 2). Priority: v1. Key behaviour.

### <a name="spl-08"></a>SPL-08 Splits the user already has
The user can give the splits they already have, such as the official training and test parts of a benchmark, and StoupyNet uses them as they are.
- A group found in two of them stops with an error naming it ([INV-02](../invariants.md#inv-02)), unless the user declares that overlap accepted, as reproducing some public benchmarks needs, a choice the run records.
- Sources: TS, HM. Priority: v1.

### <a name="spl-09"></a>SPL-09 Some groups only train
The user can name groups that train every model of a run, those of the folds included, and that no split nor fold ever scores, such as slides known to hold none of the [objects](../glossary.md#object) sought, or a public dataset that completes a small one.
- They count in no score, and the run lists them apart from the groups of its splits ([EVA-21](evaluation.md#eva-21)).
- One that belongs with a group of another split, such as a slide of a test patient, stops with an error naming both ([INV-02](../invariants.md#inv-02)).
- Every model saw them, so a prediction on one of them is marked as such ([INF-04](inference.md#inf-04)).
- Sources: HM. Priority: v1.

## Cross-validation

### <a name="spl-01"></a>SPL-01 K folds, or one fold per group
A cross-validation divides the training split into K parts, or into one part per group for leave-one-out, and each fold validates on one part after training on all the others.
- K counts groups: 5 folds over 40 patients validate on 8 patients each, however many slides each patient has.
- Asking for fewer than two folds, or for more folds than there are groups, stops with an error that states the limit, which the rarest class of a classification sets when the folds are stratified ([SPL-03](#spl-03)).
- In a segmentation, a class held by fewer groups than there are folds only gives a warning that names it: the folds that hold none have no score for it, and one rare class never prevents scoring the others.
- The folds refer to the [samples](../glossary.md#sample) of the training split without copying them, so a cross-validation holds the dataset in memory once, whatever K.
- In a leave-one-out of a regression, each fold also keeps out of its training the group whose absence brings the training mean closest to the mean of every group without passing it, or none when no group does ([Austin et al., 2025](https://arxiv.org/abs/2406.01652)). On 20 simulated groups, the pooled correlation reads -0.10 for a true 0.15, and 0.04 with this balance.
- In a leave-one-out of a classification, each fold also keeps out of its training one group of every other class, drawn from the seed. Otherwise the model that scores a group learned from one group fewer of its class, and scores that class lower: on 20 simulated groups, 6 of them positive, the pooled area under the ROC curve reads 0.44 for a true 0.60, and 0.58 with this balance ([Parker et al., 2007](https://doi.org/10.1186/1471-2105-8-326)).
- Guarantees [INV-01](../invariants.md#inv-01): every sample validates in exactly one fold.
- Sources: TS, HM, L. Priority: v1.

### <a name="spl-02"></a>SPL-02 Folds keep each group whole
> [!IMPORTANT]
> Folds are drawn over groups, never over samples: all the samples of a group validate in the same fold.
- The user names the group that folds keep whole, such as the patient rather than one of the patient's slides, since a model that trained on one slide of a patient recognises the others.
- That group can be wider than the groups [metrics](../glossary.md#metric) are reported for ([EVA-02](evaluation.md#eva-02)), up to the centre the images come from, and each fold then validates on a centre its model never saw.
- When the user states that each sample is independent ([SPL-10](#spl-10)), each sample is its own group, so leave-one-out then leaves out one sample at a time.
- Guarantees [INV-02](../invariants.md#inv-02): no group on both sides of a fold.
- Sources: TS, HM, V. Priority: v1. Key behaviour.

### <a name="spl-03"></a>SPL-03 Folds are stratified
Every fold keeps the label distribution of the training split, counted in groups, so that each fold can be scored and compared with the others.
- A group counts under its own [label](../glossary.md#label) ([EVA-06](evaluation.md#eva-06)).
- In a classification, each fold holds, for every class, the same number of groups as the other folds to within one.
- In a regression, the groups are ranked by value and each run of K neighbours spreads over the K folds, so every fold covers the whole range ([Sáez and Romero-Béjar, 2022](https://doi.org/10.3390/math10142538)). On 40 simulated groups in 5 folds, the mean R² of the folds reads 0.21 for a true 0.27, and -0.06 with folds drawn at random.
- In a segmentation, the classes that a group's masks hold spread the same way, whatever their area. On 40 simulated groups, no fold lacks the class, against 5.6 % at random.
- The user can stratify on a finer key than the label, such as a grade or a subclass.
- One fold per group draws nothing, so a group that holds every class, such as a centre, needs no label of its own there.
- Stratifying reads the labels only, never the content of the samples, so it stays cheap on millions of [tiles](../glossary.md#tile).
- Sources: TS, HM, L. Priority: v1.

### <a name="spl-04"></a>SPL-04 Folds depend only on the groups, their labels and the seed
The same groups, labels and seed always give the same folds, and another seed gives other folds.
- Two runs that cut the same groups into other samples, such as [views](../glossary.md#view) at another scale, thus train and validate on the same folds, so a search compares its [trials](../glossary.md#trial) on the same data.
- Guarantees [INV-03](../invariants.md#inv-03).
- Sources: TS. Priority: v1.

## Several labels at once

### <a name="spl-11"></a>SPL-11 Splits and folds of a multi-label task
In a multi-label task, splits and folds treat each label as they treat each class of a segmentation.
- A group carries every label that one of its samples carries ([EVA-06](evaluation.md#eva-06)).
- The groups that carry a label spread evenly over the folds, one label at a time from the rarest ([Sechidis et al., 2011](https://doi.org/10.1007/978-3-642-23808-6_10)). On 40 simulated groups, a fold lacks a label in 0.1 % of the cases, against 11 % at random.
- A label held by fewer groups than there are folds or requested splits only gives a warning that names it, and one rare label never prevents scoring the others ([SPL-01](#spl-01), [SPL-05](#spl-05)).
- A label absent from a test set fixed in advance only gives a warning, and the test gives no score for it ([SPL-06](#spl-06)).
- Task: multi-label classification.
- Sources: L. Priority: planned.

## Time

### <a name="spl-12"></a>SPL-12 Splits by date
Samples that follow each other in time are split by date, so a model is scored on what comes after what it trained on.
- Until then, the user gives such splits themselves ([SPL-08](#spl-08)).
- Sources: L. Priority: planned.

