
# 📊 Evaluation

[Spec](../README.md) / Features / Evaluation

Scoring predictions with [metrics](../glossary.md#metric), per split and per [group](../glossary.md#group), with thresholds, calibration, plots and reports.
IDs: `EVA`.

## Groups

### <a name="eva-01"></a>EVA-01 Metrics per group
When [samples](../glossary.md#sample) belong to groups, every metric is also computed per group: the predictions of a group's samples combine into one prediction, and the metric scores the groups.
- A slide that yields 900 [tiles](../glossary.md#tile) then weighs as much as one that yields 40, and the score matches the decision a user takes, on a slide or on a patient.
- Group metrics sit beside the sample metrics, named after their [level](../glossary.md#level), such as `patient`.
- A split gets group metrics only when grouping changes something there: it holds several groups, and one of them at least holds several samples. A leave-one-out [fold](../glossary.md#fold), which validates on a single group, gets none, and a final evaluation that gets none says why.
- Sources: TS, HM. Priority: v1.

### <a name="eva-02"></a>EVA-02 Metrics at every level of nested groups
When groups nest, such as the [views](../glossary.md#view) of a slide and the slides of a patient, metrics are computed at every level the user names.
- Each level combines the predictions of the level below it: a patient's prediction combines those of its slides, so each slide counts once whatever its number of views.
- Sources: TS, HM, V. Priority: v1.

### <a name="eva-03"></a>EVA-03 How a group's predictions combine is a choice
The way the predictions of a group's samples combine is picked among several strategies, each stating the evidence it assumes, and the user can add new ones.
- Built in: the mean, for a signal spread over the whole group; the maximum, when one clear sample decides; the noisy-or, when each sample is weak and independent evidence; the share of samples above a threshold, when enough samples must agree.
- A strategy defined for binary tasks only stops with an error on any other task, and an unknown strategy stops with an error listing the known ones.
- Sources: TS. Priority: v1.

### <a name="eva-04"></a>EVA-04 By default, a group's prediction is the mean of its samples'
> [!IMPORTANT]
> Unless the user picks a strategy, a group's prediction is the mean of its samples' predictions, weighted as [EVA-05](#eva-05) states, so one wrong sample moves it by its share of the group at most.
- One noisy tile among the 100 of a negative slide moves the slide's score by 0.01 at most, instead of deciding it.
- A group of a single sample keeps that sample's prediction, so small groups still rank and calibrate.
- The mean holds for every task that has groups, binary or not.
- Sources: TS, HM, V. Priority: v1. Key behaviour.

### <a name="eva-05"></a>EVA-05 Overlapping samples count once per zone
> [!IMPORTANT]
> When the samples of a group overlap, such as views cut from one slide, each zone of the group weighs once in the group's prediction, however many samples cover it.
- Each sample weighs the area it alone covers, plus an equal share of each zone it shares with other samples, so combining the samples gives the result of combining a prediction map of the whole group.
- Positions are compared within a group only, since two slides have unrelated coordinates.
- Samples without a position all weigh the same, and positions that do not match the samples stop with an error.
- Guarantees [INV-05](../invariants.md#inv-05).
- Sources: TS. Priority: v1. Key behaviour.

### <a name="eva-06"></a>EVA-06 A group's label comes from its samples' labels
A group's [label](../glossary.md#label) derives from the labels of its samples: positive when one sample at least is positive in a binary task, the highest grade in an ordinal one, the mean value in a regression.
- In a segmentation, a group carries every class that one of its masks holds.
- Samples of one group that disagree on an unordered class stop with an error naming the group, unless the user gives the rule.
- When the samples are views cut from an item, such as a slide, the label comes from the whole item, before it is cut, so another scale or overlap never changes it.
- Folds stratify groups by this label ([SPL-03](splitting.md#spl-03)).
- Guarantees [INV-03](../invariants.md#inv-03).
- Sources: TS, HM, V. Priority: v1.

## Decision thresholds

### <a name="eva-07"></a>EVA-07 Thresholds are learned on validation, per level
> [!IMPORTANT]
> Metrics that depend on a [decision threshold](../glossary.md#decision-threshold), such as accuracy or sensitivity, are also computed at a threshold learned on the validation split, one for the samples and one per level of groups.
- By default the threshold maximises the Youden index, which weighs sensitivity and specificity equally.
- Without a validation split, the threshold is learned on the [out-of-fold scores](../glossary.md#out-of-fold-score) of the cross-validation.
- The groups that set a threshold flatter the scores read at it, so each fold is read at the threshold that the others set. On 40 simulated groups, that gives a balanced accuracy of 0.71, the one new groups give, against 0.78 at a threshold set on the same groups.
- A validation split sets its threshold alone, so its scores at that threshold are marked as optimistic, beside those of the test split, which are not.
- The user can have it learned on another split, never on the test split ([INV-04](../invariants.md#inv-04)).
- Both readings stay side by side under distinct names, at the plain decision and at the learned threshold, and metrics that sweep every threshold, such as the area under the ROC curve, are computed once.
- When no threshold does better than chance on the validation split, the run says so and gives the plain decision only, instead of a threshold that calls every sample negative.
- The learned thresholds travel with the trained [model](../glossary.md#model) ([INF-01](inference.md#inf-01)).
- Guarantees [INV-04](../invariants.md#inv-04) and [INV-15](../invariants.md#inv-15).
- Task: binary classification.
- Sources: TS, L ([Leeflang et al., 2008](https://doi.org/10.1373/clinchem.2007.096032)). Priority: v1. Key behaviour.

### <a name="eva-08"></a>EVA-08 The objective a threshold maximises is a choice
The user can have the threshold learned with another objective than the Youden index, such as a minimum sensitivity for a screening test.
- Task: binary classification.
- Sources: TS. Priority: planned.

### <a name="eva-09"></a>EVA-09 A measure becomes a grade at ordered thresholds
A group can be graded from a measure taken on it, such as its number of cells per mm², cut at ascending thresholds that the user gives or that the run learns.
- A group reaches a grade as soon as its measure equals the threshold of that grade.
- A learned threshold separates the groups of a grade or above from those below, the way [EVA-07](#eva-07) learns the one of a binary task, and never exceeds the threshold of the next grade.
- A validation split whose groups all lie on one side of a threshold stops the learning with an error naming the grade.
- The groups that set the thresholds are graded at those the others set, as in [EVA-07](#eva-07). On 100 simulated slides, that gives a balanced accuracy of 0.70, the one new slides give, against 0.75 at thresholds set on the same slides.
- A group whose measure is undefined, such as the density of a slide that holds no tissue, gets no grade, and the run names it ([INV-13](../invariants.md#inv-13)).
- The scores at the given and at the learned thresholds stay side by side, next to the area under the ROC curve of the measure for each grade, which no threshold moves.
- A figure ranks the groups by true grade and shows their measure against the thresholds, so each misgraded group appears by name.
- Guarantees [INV-13](../invariants.md#inv-13) and [INV-15](../invariants.md#inv-15).
- Task: ordinal classification.
- Sources: TS, HM. Priority: v1.

### <a name="eva-23"></a>EVA-23 A slide is graded from the objects found on it
From a model that outlines [objects](../glossary.md#object) ([TRN-23](training.md#trn-23)), each slide is graded by the number of them per mm² of its tissue ([DAT-18](data.md#dat-18)), at ordered thresholds ([EVA-09](#eva-09)).
- Each slide is read by the model that did not see it ([INF-04](inference.md#inf-04)), and one that every model saw, such as a slide all the folds trained on, is marked.
- The objects found are kept, so grading again at other thresholds, or at another lowest confidence, reads no image. A setting that changes which objects are found, such as the smallest one kept, finds them again ([INV-09](../invariants.md#inv-09)).
- The table of the slides gives the density of the annotated objects beside the one found, measured on the tissue of the regions annotated exhaustively only ([DAT-20](data.md#dat-20)).
- Guarantees [INV-09](../invariants.md#inv-09).
- Task: ordinal classification. Modality: histology.
- Sources: TS, HM. Priority: v1.

### <a name="eva-25"></a>EVA-25 A slide can be graded on its densest area
The measure that grades a slide can be the density of its densest area, of a size in mm² the user gives, instead of the density of the whole tissue.
- Pathologists count this way for some grades, such as mitoses in a tumour, and their counts depend on the area they pick ([Bertram et al., 2020](https://doi.org/10.1177/0300985819890686)), which the run finds the same way on every slide.
- A figure shows that area on the slide.
- Task: ordinal classification. Modality: histology.
- Sources: HM, L. Priority: planned.

### <a name="eva-30"></a>EVA-30 Announced probabilities are corrected
The user can ask that the probabilities of a model be corrected until they match what happens ([EVA-17](#eva-17)), and the model then carries that correction as it carries its thresholds ([INF-01](inference.md#inf-01)).
- It is learned on the validation side or out of fold, never on the test split ([INV-04](../invariants.md#inv-04)), and the samples that taught it are marked in the scores it changes ([INV-15](../invariants.md#inv-15)).
- Dividing the outputs of a network by one learned number is often enough, and leaves the class it decides unchanged ([Guo et al., 2017](https://arxiv.org/abs/1706.04599)).
- The figure of [EVA-17](#eva-17) shows the probabilities before and after.
- Sources: L. Priority: planned.

## Metrics

### <a name="eva-10"></a>EVA-10 Each task comes with its metrics
A run scores its predictions with the metrics of its [task](../glossary.md#task), without the user naming any.
- Binary classification: the areas under the ROC and the precision-recall curves, the Matthews correlation, the accuracy and the Brier score, then the sensitivity, the specificity, the precision and the F1 of the positive class.
- Multiclass classification: the same first five over all classes, the F1 weighted by the size of the classes, then the sensitivity, the precision and the F1 of each class.
- Each metric documents what it measures, its range, whether higher is better and how it averages the classes. It follows the usual convention: the Brier score of a binary task goes from 0 to 1 ([scikit-learn](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.brier_score_loss.html)).
- Regression: [EVA-28](#eva-28). Segmentation: [EVA-29](#eva-29). Outlined objects: [EVA-12](#eva-12). Ordered classes: [EVA-11](#eva-11).
- A label given to a whole group ([TRN-20](training.md#trn-20)): the metrics of its classification, read at the level of the group alone, since its elements carry no label.
- Guarantees [INV-13](../invariants.md#inv-13).
- Sources: TS, HM, L. Priority: v1.

### <a name="eva-11"></a>EVA-11 Ordered classes are scored by how far an error goes
When the classes are ordered, such as grades, a run also gives a score for which an error of two grades costs more than an error of one.
- That score, the quadratic kappa, comes with the balanced accuracy, which weighs every grade equally, since a high kappa can hide many errors of one grade.
- A grade absent from the split stays out of the balanced accuracy.
- Task: ordinal classification.
- Sources: TS, HM. Priority: v1.

### <a name="eva-12"></a>EVA-12 Found objects are scored on finding them and on drawing them
A model that outlines objects one by one, such as cells, gets separate scores for the objects it finds and for the outlines it draws.
- Finding: the precision, the sensitivity and the F1 of the objects, a predicted object finding an annotated one when their centres lie within a given distance, each object being paired once.
- Without a distance, two outlines pair when they overlap by more than half, which pairs none twice as long as the outlines of one side do not overlap. Points have no such rule, so the run asks for the distance.
- The pairing keeps as many pairs as the distance allows, then the closest ones: taking the nearest first can leave one pair where two exist.
- The F1 of the objects found ranks the runs.
- Drawing: the overlap of the pixels, and the mean overlap of the paired objects.
- The scores that mix both, the panoptic quality and the aggregated Jaccard index, serve to compare with publications, and [Foucart et al., 2023](https://doi.org/10.1038/s41598-023-35605-7) advise against ranking models of cell nuclei on the first.
- The counts of all images add up before any ratio, so an image that holds no object weighs by its false detections only.
- The distance is given in micrometres, or in pixels of the full-size image when it does not state its resolution, so another scale of the [views](../glossary.md#view) leaves it as it is ([DAT-13](data.md#dat-13)).
- A table gives the objects found, missed and invented in each group, and in the whole split.
- The objects of a split are found as on a whole image ([INF-05](inference.md#inf-05)), so one that the edge of a view cuts counts whole, and once.
- The run draws the views where the model invented the most objects, missed the most and did best, each object outlined as found, missed or invented.
- Guarantees [INV-05](../invariants.md#inv-05): an object that several views show counts once.
- Task: instance segmentation.
- Sources: TS, HM, L. Priority: v1.

### <a name="eva-24"></a>EVA-24 Objects confirmed from a model's own predictions are scored apart
When annotations come from a reviewer who judged the predictions of a model, the sensitivity is also given on the objects drawn by hand alone, the only ones no model influenced.
- A reviewer who judges predictions only sees what the model proposed, so the objects it misses stay out of the annotations, and the sensitivity on the others reads too high, a bias known since [Begg and Greenes, 1983](https://pubmed.ncbi.nlm.nih.gov/6871349/).
- The annotations say which objects a review confirmed and which one was drawn by hand.
- The precision also comes on the judged predictions alone, since a prediction nobody judged counts as invented, right or wrong.
- Task: instance segmentation.
- Sources: HM, L. Priority: planned.

### <a name="eva-13"></a>EVA-13 The user adds a metric or a figure of their own
A metric or a figure the user writes gets what the built-in ones get: every split, every level of groups, the uncertainty and the learned threshold.
- It states whether it depends on the decision threshold, whether higher is better and which tasks it suits, and nothing is guessed from its name.
- The user picks the metrics and the figures of a run by name, and a name that is unknown or does not suit the task stops the run before any training, with the list of those that do.
- Sources: TS. Priority: v1.

### <a name="eva-14"></a>EVA-14 Predictions are scored without a run
Predictions and labels, with their groups if they have any, are enough to get every metric, figure and interval of a final evaluation in one call.
- They come from a notebook, from another library, or from the table a run saved ([EVA-22](#eva-22)).
- Predictions do not tell where they come from, so their scores are named of unknown origin until the user says which split they are, and whether the model saw these groups ([TRK-03](tracking.md#trk-03)).
- A metric read at a [decision threshold](../glossary.md#decision-threshold) takes the one the user gives, and a threshold learned on the scored predictions themselves is named as such ([INV-15](../invariants.md#inv-15)).
- Predicted classes given without a score, such as the grades that several models settle in turn, get the metrics and the figures that need none.
- No model, no training and no tracking server takes part.
- Sources: TS, V. Priority: v1.

## Uncertainty

### <a name="eva-15"></a>EVA-15 A score comes with its uncertainty
> [!IMPORTANT]
> Every score of a final evaluation comes with a 95% interval, which tells how far it could move had other groups been collected, or with the reason it has none.
- The interval comes from drawing whole groups again, of the highest level known, such as patients, since the samples of one group resemble each other. On 50 simulated slides of 100 views, an interval that draws views holds the true score 22% of the time, and one that draws slides 91%.
- Each metric states the method of its interval and where that method holds. Drawing groups again cannot bound a perfect score, since five right answers out of five give 100% at every draw: an exact binomial bound does, and leaves a true accuracy of 48% possible.
- A draw can leave a metric without a value, such as an area under the ROC curve without any positive, which 36% of the draws give with one positive among 40 groups. The run gives the share of such draws, and no interval when they are too many for it to mean anything.
- On out-of-fold scores, the draws give no interval of the final model, since folds that share training groups do not err independently ([Bates et al., 2021](https://arxiv.org/abs/2104.00673)). What they give goes by one name, defined once on the page of [XC-19](../cross-cutting.md#xc-19): the spread of the out-of-fold predictions when the groups are drawn again. Beside it, the run says that the final model has no interval.
- That spread can cover nothing: with two groups in two folds, each predicted by the value of the other, every draw gives the same error, while a new group is off by 0.5 on average.
- A simulation test measures, with the networks a run takes by default, how often that spread holds the score of the final model on new groups.
- Two models are compared on the same draws of the same groups, so the interval of their difference tells whether the gap exceeds chance, with the same limits on few groups.
- The interval covers neither the randomness of the training nor a change of centre, and its documentation says so.
- Cost: a thousand draws of the area under the ROC curve take 0.04 s on 500 slides and 10 s on 200,000 views, on one processor core.
- Sources: HM, L ([Christodoulou et al., 2024](https://arxiv.org/abs/2409.17763), where one paper out of 221 gives such an interval). Priority: v1. Key behaviour.

### <a name="eva-26"></a>EVA-26 A curve says whether more groups would help
The user can train one recipe on growing shares of the training groups, and read its score against their number, which says whether collecting more groups would raise it.
- Beyond the groups at hand, the curve goes on as an estimate that shows its uncertainty ([Figueroa et al., 2012](https://doi.org/10.1186/1472-6947-12-8)).
- It costs as many trainings as it has points.
- Sources: HM, L. Priority: planned.

## Figures and tables

### <a name="eva-16"></a>EVA-16 Each split gets its curves and its confusion matrix
A final evaluation of a classifier draws the ROC curve, the precision-recall curve and the confusion matrix of each split, for the samples and for each level of groups.
- The ROC curve marks the learned threshold with its value, and each curve gives its area.
- A multiclass task draws one curve per class, named after it, and a class keeps its colour on every figure of the run.
- Each cell of the matrix gives its count and its share of the true class, so a rare class reads as well as a frequent one.
- The matrix is drawn at the plain decision and at the learned threshold.
- Task: classification.
- Sources: TS. Priority: v1.

### <a name="eva-17"></a>EVA-17 Announced probabilities are compared with what happens
A figure compares the probabilities a binary classifier announces with the share of positives among the samples that got them, so a reader knows whether 0.9 means nine positives out of ten.
- The samples are cut into bins of equal count, so each point of the curve rests on as many of them, and a histogram shows where the predictions fall.
- The mean gap, when given as one number, comes with the gap a perfectly calibrated model shows on as many samples: with 15 bins and 50 samples, that one alone averages 0.18.
- The Brier score, which needs no bins, is the number that follows calibration from one run to another.
- Task: binary classification.
- Sources: TS, L ([Roelofs et al., 2022](https://arxiv.org/abs/2012.08668)). Priority: v1.

### <a name="eva-18"></a>EVA-18 Acting on the model is compared with acting on everyone
A figure gives, for each decision threshold, the net benefit of acting on the positives of the model, next to acting on every case and on none.
- The threshold says how many needless interventions one accepts for a useful one, and the model serves where its curve passes above the two others.
- The user gives the range of thresholds that makes sense for their use, the only one where the curve is read ([Vickers et al., 2019](https://doi.org/10.1186/s41512-019-0064-7)), and the figure says when none was given.
- No number sums the curve up, since its area mixes in thresholds nobody would use.
- Task: binary classification.
- Sources: TS, L. Priority: v1.

### <a name="eva-19"></a>EVA-19 The curves of all folds share one figure
After a cross-validation, each curve is drawn once for all folds: every fold, their mean with its spread, and the curve of all the out-of-fold scores together.
- A fold that does not define the curve, such as one that validates on a single class, stays out of the mean, and the legend says how many folds the mean covers.
- The curve of all the out-of-fold scores is drawn even when no fold defines one, as in leave-one-out.
- A gap between that curve and the mean shows folds whose scores do not share one scale, which a threshold learned for all of them assumes ([EVA-07](#eva-07)).
- Guarantees [INV-13](../invariants.md#inv-13).
- Task: binary classification.
- Sources: TS. Priority: v1.

### <a name="eva-20"></a>EVA-20 Errors are broken down by a category finer than the class
The user can say which finer category each sample belongs to, such as its scanner, its centre or the grade merged into its class, and the run gives the errors of each category.
- A class that scores well as a whole can hold one source that gathers all its errors.
- Each category gets its number of samples and its error rate, then its false positive and false negative rates when it holds both classes.
- A table crosses the categories with the predicted classes, per split, at the plain decision and at the learned threshold, and once for all folds together, since a single fold rarely holds enough of each category.
- A category absent from a split is left out instead of showing no error, and one the user did not list still appears.
- The categories follow the order the user gives, so grades read from the least severe to the most.
- Guarantees [INV-16](../invariants.md#inv-16).
- Task: classification.
- Sources: TS, HM. Priority: v1.

### <a name="eva-21"></a>EVA-21 A run says what its splits held
Each run saves a table of the samples and the groups that each split held, per class and per finer category, with the totals.
- A score reads against what it was computed on, and a split that lost a class or a source shows at a glance.
- Every split of the run is in the table, including one evaluated after the others.
- Sources: TS. Priority: v1.

### <a name="eva-22"></a>EVA-22 Every prediction is saved beside the scores
Each evaluation saves one row per sample, and one per group at each level, with its name, its group, its label and what the model predicted.
- The user finds the cases behind a score, and computes a new score on them without the model ([EVA-14](#eva-14)).
- Sources: TS. Priority: v1.

## Other tasks

### <a name="eva-27"></a>EVA-27 A score stands beside the one of a rule without a model
Beside each score of a classification or of a regression stands the score of a rule that reads no input: the frequency of each class, or the mean of the target, on the training side.
- On the voice measures of 42 people ([Parkinsons Telemonitoring](https://archive.ics.uci.edu/dataset/189/parkinsons+telemonitoring)), cut by person, no model beats that mean: its R² reads -0.03, against -0.14 to -0.37 for a linear model, boosted trees and a network. Cut by row, the network reads 0.42 (one seed).
- It is a point of comparison and no floor: a model can score below it.
- Sources: L. Priority: v1.

### <a name="eva-28"></a>EVA-28 A regression is scored in the unit of its target
A regression gives the root of its mean squared error, its mean absolute error, its mean signed error and its R², all in the unit of the target.
- The target is scaled on the training side for the training ([INV-18](../invariants.md#inv-18)), and the epoch kept, the rank of a run and every score are read once back in its unit: of two models, one can win in the unit and the other on the scaled target.
- The loss and the score that ranks go together: a squared error trains for the mean, so the root of the mean squared error ranks.
- The errors of all the folds are gathered before the root: two folds of the same size that read 0 and 4 give 2.83, not 2.
- A target that takes one value in a split leaves R² without a value ([INV-13](../invariants.md#inv-13)), and no error in percent is given, which a target of zero leaves undefined.
- When a group holds several values to predict, the errors are averaged inside each group, then over the groups.
- Two figures show the predicted values against the observed ones, and the residuals against the predicted ones.
- Guarantees [INV-18](../invariants.md#inv-18).
- Task: regression.
- Sources: L. Priority: v1.

### <a name="eva-29"></a>EVA-29 A segmentation is scored class by class, case by case
A segmentation gives the Dice of each class on each image or volume that holds it, averaged inside each group and then over the groups, which ranks the runs.
- A case that does not hold the class has no Dice: these cases are counted apart, with how often and how much the model drew there. With one case that holds the class among a hundred, a model that draws nothing would read 0.99 if they counted.
- The Dice of all the pixels together stands beside it, and says how the large structures weigh.
- A distance between the contours, the 95th percentile of the Hausdorff distance, comes with the final evaluation when the spacing is known. It never ranks, and the cases where a structure is missing, which have no distance, are counted beside it.
- A measure of overlap beside a measure of the contours is the pairing that [Metrics Reloaded](https://doi.org/10.1038/s41592-023-02151-z) recommends.
- Task: segmentation.
- Sources: L. Priority: v1.

