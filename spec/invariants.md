
# 🛡️ Invariants

[Spec](README.md) / Invariants

Properties that falsify a result without raising any error once broken, such as a [group](glossary.md#group) present on both sides of a [split](glossary.md#split).
Each invariant is protected by at least one dedicated test ([TESTING.md](../TESTING.md)).
IDs: `INV`.

## Splits and folds

### <a name="inv-01"></a>INV-01 Every sample validates in exactly one fold
The validation parts of a cross-validation partition its training split: each [sample](glossary.md#sample) validates in exactly one [fold](glossary.md#fold).
- It trains in all the others, except in leave-one-out, where a fold also leaves out groups to keep its classes balanced ([SPL-01](features/splitting.md#spl-01)).
- The groups the user names as training only ([SPL-09](features/splitting.md#spl-09)) are no part of that split, and validate in none.
- Broken, some samples are never scored out of fold, or are scored twice, and the pooled [out-of-fold score](glossary.md#out-of-fold-score) misreads the model.
- Kept by [SPL-01](features/splitting.md#spl-01).
- Sources: TS. Priority: v1.

### <a name="inv-02"></a>INV-02 No group on both sides
No group has samples on two sides of a split, nor on both sides of a fold.
- A split has three sides, training, validation and test, and a fold has two, training and validation.
- Broken, the score overrates the model: one that trained on views of a slide recognises the slide's other views.
- Kept by [SPL-02](features/splitting.md#spl-02), [SPL-05](features/splitting.md#spl-05), [SPL-10](features/splitting.md#spl-10) and [INF-04](features/inference.md#inf-04).
- Sources: TS, HM, V. Priority: v1.

### <a name="inv-03"></a>INV-03 Cutting groups differently leaves the folds unchanged
Two runs whose samples cut the same groups differently, such as [views](glossary.md#view) at another scale or with another overlap, get the same folds from the same seed.
- Broken, a search ranks its [trials](glossary.md#trial) on different validation data, and the best trial may only have drawn easier folds.
- Kept by [SPL-04](features/splitting.md#spl-04) and [EVA-06](features/evaluation.md#eva-06).
- Sources: TS. Priority: v1.

### <a name="inv-06"></a>INV-06 Resampling stays on the training side
Undersampling, oversampling and synthetic samples apply to the training side of a split or a fold once it is drawn, and every reported score covers all the samples of its part at their real proportions.
- A cheaper validation during training is allowed when it is drawn once, independently of the training settings, and the reported scores are then computed on the whole part.
- Broken, precision, F1 and calibration describe the resampled data instead of the real one, and synthetic samples made from training samples leak into validation ([Santos et al., 2018](https://doi.org/10.1109/MCI.2018.2866730)).
- Kept by [DAT-07](features/data.md#dat-07), [DAT-09](features/data.md#dat-09) and [DAT-36](features/data.md#dat-36).
- Sources: TS, HM, L. Priority: v1.

### <a name="inv-11"></a>INV-11 Only the images a model learns from vary at random
An [augmentation](glossary.md#augmentation) changes an image only while the model learns from it, and every reported score, training side included, is measured without any random change.
- Broken, the scores describe images nobody will give the model, and change from one evaluation to the next.
- Kept by [DAT-28](features/data.md#dat-28).
- Sources: TS. Priority: v1.

### <a name="inv-07"></a>INV-07 A combination of models is never scored on what its models saw
A model that combines others, such as a cascade or an extractor followed by a classifier, is never scored on a group that one of its models trained or validated on.
- Training counts every use of a group, with or without its labels, such as a self-supervised pretraining, unless the user declares that an unlabeled use does not count, a choice the run records.
- A model that starts from the weights of another one ([TRN-02](features/training.md#trn-02)) counts as combining it.
- One exception: a chain of cross-validated models is scored on a training group when each of its models reads it through the fold that held it out ([INF-04](features/inference.md#inf-04)), at thresholds set on the other folds. On simulated chains of two models over 120 groups, that gives a balanced accuracy of 0.55 where new groups give 0.56, against 0.60 at thresholds set on the same groups and 0.70 with models that saw them.
- Weights trained outside StoupyNet carry no list of the groups they saw, so the check covers the models StoupyNet trained.
- Broken, the combination's score is optimistic, since one of its models already saw the groups it is scored on.
- Kept by [INF-02](features/inference.md#inf-02) and [TRN-02](features/training.md#trn-02).
- Sources: HM, V. Priority: v1.

### <a name="inv-08"></a>INV-08 A group keeps its split as the dataset changes
With the same seed and proportions, adding or removing groups never moves another group from one split to another, except a group moved by the rule that fills an empty split.
- Broken, a test group silently becomes a training or validation group, and a model trained after the change has seen what earlier models were tested on.
- Kept by [SPL-07](features/splitting.md#spl-07).
- Sources: HM, V. Priority: v1.

## Decisions

### <a name="inv-04"></a>INV-04 Nothing a run decides reads the test split
No decision of a [run](glossary.md#run) reads the test split: neither a [decision threshold](glossary.md#decision-threshold), nor the epoch training stops at, nor the model or the hyperparameters it keeps.
- Broken, the test score measures the tuning as much as the model.
- Kept by [EVA-07](features/evaluation.md#eva-07), [TRN-07](features/training.md#trn-07), [TRK-04](features/tracking.md#trk-04) and [SRH-04](features/search.md#srh-04).
- Sources: TS, V. Priority: v1.

### <a name="inv-15"></a>INV-15 A choice is not scored on the samples that made it
No score of a final evaluation is computed on the samples that alone chose the epoch, the [decision threshold](glossary.md#decision-threshold) or the settings it is read at, and one whose samples shared in that choice says so in its name.
- What a validation split scores at the epoch or the threshold it chose alone follows the training and can rank runs ([TRK-04](features/tracking.md#trk-04)), marked as optimistic ([EVA-07](features/evaluation.md#eva-07)), and stays out of the final evaluation.
- In a cross-validation, what a fold is read at comes from all the folds or from the others, never from that fold alone.
- A choice that all the folds made still flatters them. On 40 groups that hold no signal, the better of two opposite epochs is right for 56% of the groups on average, against 50% on new ones: the mean of max(K, 40 - K) / 40 for K right answers drawn at heads or tails.
- Broken, a model that learned nothing seems to work: on groups that hold no signal, folds read each at their own best epoch give an area under the ROC curve of 0.87, and a threshold set on 40 groups gives these groups a balanced accuracy of 0.59, both worth 0.50 on new groups.
- Kept by [EVA-07](features/evaluation.md#eva-07), [EVA-09](features/evaluation.md#eva-09), [TRN-07](features/training.md#trn-07), [SRH-02](features/search.md#srh-02) and [SRH-07](features/search.md#srh-07).
- Sources: TS, L ([Cawley and Talbot, 2010](https://jmlr.org/papers/v11/cawley10a.html)). Priority: v1.

## Scores

### <a name="inv-13"></a>INV-13 An undefined score is never a number
A [metric](glossary.md#metric) that its samples do not define, such as the area under the ROC curve when one class is absent, is reported as undefined with the reason, and enters no average.
- An average over the classes covers those the samples hold, and says which ones it left out.
- Broken, a perfect model scores 0 on a test split that holds positives only, and 0.67 on one that lacks a class out of three, which reads as a failure of the model.
- Kept by [EVA-09](features/evaluation.md#eva-09), [EVA-10](features/evaluation.md#eva-10) and [EVA-19](features/evaluation.md#eva-19).
- Sources: TS. Priority: v1.

### <a name="inv-16"></a>INV-16 Two names never become one
Groups, classes and categories whose names differ stay apart in every score, file and figure, whatever the signs these names hold.
- A tracking tool that refuses a sign, or a file system that ignores the case, gets names that still differ, and a reader sees the ones the user chose.
- Broken, the categories `<5 mm` and `>5 mm` share one score once their first sign is replaced: one of the two is lost, and nothing says which.
- Kept by [EVA-20](features/evaluation.md#eva-20) and [TRK-03](features/tracking.md#trk-03).
- Sources: TS. Priority: v1.

## Groups

### <a name="inv-05"></a>INV-05 A zone counts once in its group
When the samples of a group overlap, every zone of the group carries the same weight in the group's prediction however many samples cover it, so a group's weights add up to the area its samples cover.
- Broken, the zones tiled most densely, often the richest ones, silently outweigh the rest of their group.
- Kept by [EVA-05](features/evaluation.md#eva-05) and [EVA-12](features/evaluation.md#eva-12).
- Sources: TS. Priority: v1.

## Labels

### <a name="inv-10"></a>INV-10 A missing annotation is never read as a negative
A sample whose [annotation](glossary.md#annotation) is missing never counts as negative, neither in training nor in a score, since nobody said that it holds nothing.
- An image someone annotated and found empty is negative, and when the files do not tell the two cases apart, the user does.
- Broken, positive samples train as negatives, and the scores count the right answers of the model as mistakes.
- Kept by [DAT-19](features/data.md#dat-19), [DAT-20](features/data.md#dat-20) and [INF-11](features/inference.md#inf-11).
- Sources: HM, V. Priority: v1.

## Models

### <a name="inv-12"></a>INV-12 Only its training changes a model
Nothing but the training of a part of a [model](glossary.md#model) changes its weights or the statistics it keeps, and a part kept frozen stays exactly as it was loaded.
- Building a model, measuring it, evaluating it, explaining it and saving it leave it as it was.
- Broken, a pretrained network loses what it was chosen for: one black image read in training mode, to measure its output, moves the features a ResNet-50 gives for photographs by a third, and a frozen one drifts at every step of the layers above it, since its normalisation keeps updating ([Keras guide](https://keras.io/guides/transfer_learning/)).
- Kept by [TRN-03](features/training.md#trn-03), [TRN-09](features/training.md#trn-09), [DAT-35](features/data.md#dat-35) and [INT-02](features/interpretation.md#int-02).
- Sources: TS, L. Priority: v1.

### <a name="inv-14"></a>INV-14 A score comes from the weights it names
Every score comes from the trained weights the [run](glossary.md#run) says it scored, complete and finite, and the model a run keeps is the one its scores describe.
- Weights that are missing, that belong to another model or that a training left unfinished stop with an error, and are never replaced by random ones.
- Broken, a mistyped file name scores a network nobody trained, whose results read as those of a poor model, and a model kept at another epoch than the one that was scored predicts otherwise than its scores say.
- Kept by [TRN-07](features/training.md#trn-07), [TRN-08](features/training.md#trn-08), [TRN-16](features/training.md#trn-16), [TRK-02](features/tracking.md#trk-02) and [INF-03](features/inference.md#inf-03).
- Sources: TS, HM. Priority: v1.

## Stored results

### <a name="inv-09"></a>INV-09 A stored result is reused only when nothing it came from changed
A prepared result is read back only when its source data, the code that computes it and every setting that shapes it, such as the size, the interpolation or the backbone, are the ones it was prepared with.
- The folds an interrupted run already trained ([TRN-15](features/training.md#trn-15)) are such a result, and so are the trials a stopped search already scored ([SRH-06](features/search.md#srh-06)).
- Checking it reads no file content, and costs a small fraction of what the store saves.
- A dataset the user declares frozen is checked by its group folders alone ([DAT-12](features/data.md#dat-12)), which misses a file rewritten in place.
- Broken, a run trains on views composited with other settings, or from slides cleaned since, and nothing says so.
- Kept by [DAT-11](features/data.md#dat-11), [TRN-15](features/training.md#trn-15), [EVA-23](features/evaluation.md#eva-23) and [SRH-06](features/search.md#srh-06).
- Sources: TS, HM, V. Priority: v1.

## Code

### <a name="inv-17"></a>INV-17 A run keeps the code it started with
A [run](glossary.md#run) goes through all its epochs and its [folds](glossary.md#fold) with the code it had when it started, even when the user edits that code in the meantime.
- Broken, the processes that load the images of the second fold read the edited file: two folds of one run train on different data without any error, and a file saved half-written stops the run.
- Kept by [TRK-06](features/tracking.md#trk-06).
- Sources: HM. Priority: v1.

## Preparation

### <a name="inv-18"></a>INV-18 A preparation learns from the training side alone
What a preparation learns from the data, such as the value that fills a gap, a scale, the list of the categories, the scale of a target or the bounds of an intensity, is learned on the training side of its fold alone.
- With the splits held fixed, changing a row of the validation side changes nothing of what prepares the training side.
- It holds for the models a run trains for comparison ([TRN-27](features/training.md#trn-27)) and for what a run stores ([DAT-11](features/data.md#dat-11)). The final model learns it again on the whole training split, and carries it ([INF-03](features/inference.md#inf-03)).
- Broken, the validation side already shaped what prepares the training, and the score rises without any error ([scikit-learn](https://scikit-learn.org/stable/common_pitfalls.html), [Kapoor and Narayanan, 2023](https://arxiv.org/abs/2207.07048)).
- Kept by [DAT-52](features/data.md#dat-52), [EVA-28](features/evaluation.md#eva-28), [TRN-27](features/training.md#trn-27) and [TRN-28](features/training.md#trn-28).
- Sources: L. Priority: v1.

## Geometry

### <a name="inv-19"></a>INV-19 A point keeps its physical coordinates
The same point of an image, of its mask and of its prediction keeps its physical coordinates, from the file read to the file written.
- A volume is read in one orientation, whatever the order in which its file counts the axes, which NIfTI and DICOM do not count the same way.
- Broken, a mask flipped left to right keeps a good score on a symmetric organ, and names the wrong side.
- Kept by [DAT-49](features/data.md#dat-49) and [INF-13](features/inference.md#inf-13).
- Sources: L. Priority: v1.

