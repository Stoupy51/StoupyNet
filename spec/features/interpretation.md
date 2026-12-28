
# 🔍 Interpretation

[Spec](../README.md) / Features / Interpretation

Explaining predictions: saliency and attention maps, what each part of a [group](../glossary.md#group) brings to its answer, and the choice of which [samples](../glossary.md#sample) to show.
The map of what a model predicts over a whole image is [INF-07](inference.md#inf-07).
IDs: `INT`.

## One sample

### <a name="int-02"></a>INT-02 A map shows what in an image made its score
For any sample, a map drawn over the image shows how much each part of it pushed the score of a class up or down.
- It explains the class the model decides at its [decision threshold](../glossary.md#decision-threshold), or any other class on demand.
- Written beside it are the class it explains, its score, the [label](../glossary.md#label), and the full names of the sample and of its [group](../glossary.md#group).
- It works for every network, one the user wrote included ([TRN-19](training.md#trn-19)), since hiding a part and reading the score again needs nothing of what is inside ([Petsiuk et al., 2018](https://arxiv.org/abs/1806.07421)). That costs about fifty predictions per image.
- These predictions are read in full batches and without gradients, so a page of forty samples costs less than training once on two thousand images. A network that allows a faster way uses it, once its maps pass the check of [INT-03](#int-03).
- A map that is the same for every class, such as the attention of a transformer ([Chefer et al., 2021](https://arxiv.org/abs/2012.09838)), says where the model looked and not why. It is drawn on demand and says so.
- Its scale stands for the score: an image where nothing supports the class gives a flat map, and never a hot spot stretched out of almost nothing.
- Its colours follow [INF-07](inference.md#inf-07), and the [annotations](../glossary.md#annotation) of the group can be drawn on it.
- The map of a sample does not depend on the ones explained with it, and takes the memory of one sample at a time.
- The user brings another method in a few lines, and the checks ([INT-03](#int-03)) and the pages ([INT-04](#int-04)) apply to it.
- Guarantees [INV-12](../invariants.md#inv-12).
- Task: classification.
- Sources: TS, L. Priority: v1.

### <a name="int-03"></a>INT-03 A map is checked before it is believed
Beside each map stands the score the model gives once the zone the map ranks first is hidden, and once a zone of the same size taken at random is.
- A map whose zone counts no more than a random one says that it explains nothing.
- On simulated images whose deciding zone is known, a usual method passed this check on one small transformer out of four, and drew hot spots on the other three all the same.
- When the group is annotated, the run also gives the share of its maps that point first inside an annotated zone, beside the share that chance would give ([Petsiuk et al., 2018](https://arxiv.org/abs/1806.07421)).
- The documentation says what a map cannot prove: on chest radiographs, the best of seven methods still finds a disease less well than a radiologist ([Saporta et al., 2022](https://doi.org/10.1038/s42256-022-00536-x)).
- Cost: two more predictions per map.
- Task: classification.
- Sources: L. Priority: v1.

## A whole run

### <a name="int-04"></a>INT-04 A run shows the samples that teach most
A run ends with one page of explained samples per class: its surest right answers, its surest errors, and those closest to the [decision threshold](../glossary.md#decision-threshold).
- Errors are where a model shows that it reads something else than the subject, such as a mark left by one source of the images ([Lapuschkin et al., 2019](https://doi.org/10.1038/s41467-019-08987-4)).
- The samples of a page come from several groups, and their number stays bounded, whatever the size of the split.
- When samples have a finer category ([EVA-20](evaluation.md#eva-20)), each category gets its share of the page.
- After a cross-validation, each sample is explained by the model that predicted it without having seen it ([INF-04](inference.md#inf-04)).
- A model that reads whole groups shows groups chosen the same way, each with its map ([INT-01](#int-01)), and one that outlines [objects](../glossary.md#object) shows its views ([EVA-12](evaluation.md#eva-12)).
- The samples of the test split have a page of their own, made with the others and one click away. It opens on the reminder that a model changed after reading it is tuned on the test ([INV-04](../invariants.md#inv-04)).
- Sources: TS, HM, L. Priority: v1.

### <a name="int-05"></a>INT-05 A map of the features of all the samples
All the samples of a run are drawn as points on a plane from the features the model gives them, coloured by class or by source.
- Out of the scope, since bringing hundreds of features down to two distorts the distances between the samples ([Chari and Pachter, 2023](https://doi.org/10.1371/journal.pcbi.1011288)), so a cluster or a gap on that plane can come from the drawing.
- What such a map is looked at for comes with a number: a source that tells the label ([DAT-54](data.md#dat-54)) and the errors of each source ([EVA-20](evaluation.md#eva-20)).
- Sources: L. Priority: out.

## Groups read whole

### <a name="int-01"></a>INT-01 The map of a group's answer says which class each part supports
A [model](../glossary.md#model) that gives one answer for a whole group ([TRN-20](training.md#trn-20)) shows, over the image, how much each [element](../glossary.md#element) of the group pushed the answer towards each class, or away from it.
- These contributions add up to the score of the group, so they explain all of it.
- A weight of attention alone says where the model looked, and not which class it supports there ([Javed et al., 2022](https://proceedings.neurips.cc/paper_files/paper/2022/hash/82764461a05e933cc2fd9d312e107d12-Abstract-Conference.html)): in a small simulation, 4 of the 10 images a model weighed most pushed towards the other class.
- The plain average ([TRN-22](training.md#trn-22)) weighs every element alike, and has such a map too.
- An aggregation that cannot be split this way says so, and shows its attention instead.
- The user can also ask for the attention, drawn with its real spread: a group whose elements weigh almost the same shows no hot spot.
- The map is drawn, and its zones are written, as [INF-07](inference.md#inf-07) and [INF-08](inference.md#inf-08) say.
- The elements that push most towards each class are shown beside the map. They stand alone when a group has no common image, such as the photographs of one patient.
- Task: classification of whole groups.
- Sources: TS, L. Priority: v1.

