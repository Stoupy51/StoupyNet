
# 🔮 Inference

[Spec](../README.md) / Features / Inference

Using a trained [run](../glossary.md#run) on new data: predictions, their aggregation per [group](../glossary.md#group), and exports.
IDs: `INF`.

## Operating point

### <a name="inf-01"></a>INF-01 A trained model carries its decision thresholds
A trained [model](../glossary.md#model) keeps the [decision thresholds](../glossary.md#decision-threshold) its run learned ([EVA-07](evaluation.md#eva-07)), so whoever loads it predicts at the same operating point.
- Its accuracy, sensitivity and specificity hold only at that operating point.
- Sources: TS. Priority: v1.

### <a name="inf-10"></a>INF-10 The threshold is learned again for another source
The user gives a few labelled groups of another source, such as the slides of a new centre, and the model learns its decision threshold again on them, for that source alone.
- These groups then count in no score of that source ([INV-15](../invariants.md#inv-15)).
- The two thresholds stand side by side with the errors each one makes, since a wide gap points to images unlike those of the training ([DAT-33](data.md#dat-33)).
- Sources: HM. Priority: planned.

### <a name="inf-16"></a>INF-16 A model can leave a sample undecided
The user can ask that a model give no answer where it cannot tell, and every score then comes with the share of the samples left undecided.
- A score read on the decided samples alone rises as more of them are set aside, so it is never given without that share.
- What sets a sample aside is learned as a decision threshold is ([EVA-07](evaluation.md#eva-07)), never on the test split ([INV-04](../invariants.md#inv-04)).
- A set of classes that holds the right one at a rate the user chooses is one way to do it ([Angelopoulos and Bates, 2021](https://arxiv.org/abs/2107.07511)). That rate holds on average for new groups drawn like those it was learned on, and for no other source.
- Sources: L. Priority: planned.

## Loading a trained model

### <a name="inf-03"></a>INF-03 A trained model comes back ready to predict
Named by its run or its file, a trained model comes back with everything its predictions depend on, and predicts on new data without the user repeating any setting.
- It holds its classes in their order, the way its [samples](../glossary.md#sample) are cut and prepared, how the predictions of a group combine, and its decision thresholds ([INF-01](#inf-01)).
- On the samples of its run, it gives the predictions the run saved ([EVA-22](evaluation.md#eva-22)).
- A setting that changes what the model reads, such as the scale of the [views](../glossary.md#view), and that the user gives with another value than the training had, stops with an error naming both, unless the user says the change is meant.
- A file that is missing, or that holds another model, stops with one line that says what does not fit, instead of the list of every weight.
- Without a name, the best run of an experiment is taken ([TRK-04](tracking.md#trk-04)), and the user reads which one.
- Reading the file never runs code ([XC-05](../cross-cutting.md#xc-05)).
- Guarantees [INV-14](../invariants.md#inv-14).
- Sources: TS, HM. Priority: v1.

### <a name="inf-04"></a>INF-04 A group is predicted by a model that did not see it
> [!IMPORTANT]
> Predicting on a group that took part in a cross-validated training uses the model of the [fold](../glossary.md#fold) that held it out, and any other group uses the final model.
- What it gives for a training slide, such as a map, a count or a grade, then shows the errors to expect on a new one.
- A new slide of a patient whose other slides trained is read by the model that held out this patient, since the final model already knows them ([SPL-02](splitting.md#spl-02)).
- The result says which model read each group.
- When the run did not keep the models of its folds ([TRK-02](tracking.md#trk-02)), the request stops and says so, instead of taking the final model, which saw the group.
- The user can ask for the final model on every group, and the groups it saw are then marked ([INF-02](#inf-02)).
- Guarantees [INV-02](../invariants.md#inv-02).
- Sources: TS, HM. Priority: v1. Key behaviour.

### <a name="inf-09"></a>INF-09 New groups are predicted into a table
A trained model reads new groups that have no label, and writes one row for each: its score for every class, the class it gets at the learned threshold ([INF-01](#inf-01)) and the model that read it ([INF-04](#inf-04)).
- The user names their folders, or the folder that holds them all.
- No metric is computed, and nothing asks for a label.
- A new group that bears the name of one already predicted is predicted anew, since a stored prediction follows what it came from and never a name ([INV-09](../invariants.md#inv-09)).
- Sources: TS, HM. Priority: v1.

## Other machines, other programs

### <a name="inf-14"></a>INF-14 A trained run moves to another machine
One command gathers a trained run into a single file, and another machine predicts from it as the first one does ([INF-03](#inf-03)).
- It carries the model, everything its predictions depend on and the record of its run ([TRK-06](tracking.md#trk-06)), so nothing is given again.
- Nothing that names a person leaves with it unless the user says so ([XC-21](../cross-cutting.md#xc-21)). It still tells whether it saw a group shown to it ([INF-02](#inf-02)), and nobody reads from it the names of the groups it saw.
- It says which weights it started from and what their licence allows ([TRN-04](training.md#trn-04)), since that licence follows the model.
- Reading it never runs code ([XC-05](../cross-cutting.md#xc-05)). A model whose network the user wrote ([TRN-19](training.md#trn-19)) thus needs that code on the other machine, and stops with the name of what is missing.
- A later version of StoupyNet reads it ([XC-15](../cross-cutting.md#xc-15)).
- Sources: V. Priority: v1.

### <a name="inf-15"></a>INF-15 A trained model is exported for a program without Python
A trained model is written in a format that programs without Python read, such as ONNX, with what it reads and its decision thresholds beside it.
- The export is compared with the model on samples of its run, and a gap beyond rounding stops it.
- What surrounds the network stays to be done by the program that reads it, and the export lists it: how the samples are cut and prepared, and how the predictions of a group combine ([INF-03](#inf-03)).
- Sources: L. Priority: planned.

## Maps of a whole image

### <a name="inf-07"></a>INF-07 What a model predicts is mapped over a whole image
A trained model reads a whole image, or all the tiles of a group, and draws over it the score it gives at each place.
- A place that several [views](../glossary.md#view) cover gets the average of their scores, blended so that no edge of a view shows.
- A place that no tile covers gets no score and no colour. It is known by its position and never by its colour ([DAT-16](data.md#dat-16)), so a grey image is mapped like a stained one.
- Each class has its map, and a binary task has that of its positive class.
- The map carries its scale and the [decision threshold](../glossary.md#decision-threshold) on it, and one colour stands for one score on every map of a run.
- Its colours grow lighter as the score grows, so they read without error in grey or by a colour-blind reader ([Crameri et al., 2020](https://doi.org/10.1038/s41467-020-19160-7)).
- The image stays readable under the map: the lower the score, the more of it shows.
- Beside the smoothed map stands the unsmoothed one, since smoothing looks surer than the predictions are.
- It is drawn over the tiles, or over an overview of the image that the user gives and that is placed by its position. The [annotations](../glossary.md#annotation) of the group can be drawn on it.
- Each group is read by a model that did not see it ([INF-04](#inf-04)), and the maps of two runs never overwrite each other.
- The memory it takes stays bounded, whatever the size of the image.
- The views overlap by one half by default, so each place gets four predictions: on simulated lesions, the best Dice is 0.87, against 0.74 without overlap and 0.90 with three quarters of a view, which cost sixteen predictions per place.
- Sources: TS, HM, L. Priority: v1.

### <a name="inf-08"></a>INF-08 The zones of a map are written for other tools
The zones where a map passes the levels the user chooses, or the decision threshold of the model, are written as outlines in the full-size coordinates of the image, in the format of [INF-06](#inf-06).
- Each zone says its level and its class, and whether a model or an annotation drew it, so a viewer shows each kind apart.
- Two zones never overlap: one has a hole where a higher level begins.
- A zone smaller than the area the user sets is left out, and the outlines are simplified, so that the file opens at once in a viewer.
- Sources: TS, HM. Priority: v1.

## Objects on a whole image

### <a name="inf-05"></a>INF-05 The objects of a whole image are found without seams
A model that outlines [objects](../glossary.md#object) ([TRN-23](training.md#trn-23)) reads an image of any size and gives the objects it would find if it read it all at once: one that lies across two pieces is outlined whole, and given once.
- The image is read piece by piece, each with enough of its surroundings for the objects at its edge, so the memory stays bounded whatever its size.
- How the image is cut changes none of the objects found.
- An area that no [tile](../glossary.md#tile) covers holds no object, and is not read.
- A published network can read an image without any training, to outline the kinds of objects it already knows, such as every nucleus. One whose libraries cannot be installed beside StoupyNet runs in an environment of its own, and its objects are read like the others.
- The sizes the user gives, such as that of the smallest object kept, are in micrometres, or in pixels of the full-size image when it does not state its resolution ([DAT-13](data.md#dat-13)). They are never in pixels of what the network reads, so another scale leaves them as they are.
- Task: instance segmentation.
- Sources: TS, HM. Priority: v1.

### <a name="inf-06"></a>INF-06 The objects found are written for other tools
The objects found on an image are written as outlines, in its full-size coordinates and each with the confidence of the model, in the GeoJSON that [QuPath](https://qupath.readthedocs.io) opens and that StoupyNet reads as [annotations](../glossary.md#annotation) ([IFC-02](../interfaces.md#ifc-02)).
- Every outline written is valid: one that crosses itself is repaired, since a viewer refuses it without saying why.
- The user sets the lowest confidence of an object written, and another value costs no new prediction.
- Each object keeps its identifier, so the verdict of a reviewer on it comes back to it ([DAT-22](data.md#dat-22)).
- The user can leave out the objects that an annotation already judges, so that a second review only shows new ones.
- A group the dataset does not hold is named, and the others are written all the same.
- Task: instance segmentation.
- Sources: TS, HM. Priority: v1.

### <a name="inf-11"></a>INF-11 An expert judges an object with one key
One command opens a review page in a browser, which shows the objects found one at a time: a key gives the verdict of the expert on the one shown, and brings the next.
- The next object shows within 0.1 second, the delay under which a page seems to answer at once ([Nielsen, 1993](https://www.nngroup.com/articles/response-times-3-important-limits/)), so the expert sets the pace and never waits.
- Each object is outlined in the middle of its surroundings, at full size, and the next one is the nearest still to judge, so the eye has nothing to look for.
- The verdicts are the classes the user gave a part ([DAT-22](data.md#dat-22)), and another key goes back to correct the last one.
- A verdict is saved as soon as it is given, with the name of its expert, and a review closed at any moment resumes where it stopped.
- An object that an annotation already judges is not shown again.
- A verdict judges the object shown and nothing around it: after a review, a zone that no expert examined stays unknown, never background ([INV-10](../invariants.md#inv-10)).
- The verdicts are written as annotations that StoupyNet and QuPath read ([IFC-02](../interfaces.md#ifc-02)), so the next training learns from them as they are.
- The page answers on the user's own machine alone, to one expert at a time, and takes no connection from another machine.
- Checked by timing the change of object on an image that holds thousands of them.
- Guarantees [INV-10](../invariants.md#inv-10).
- Task: instance segmentation.
- Sources: HM, V. Priority: v1.

### <a name="inf-12"></a>INF-12 Several experts review from their own machines
The user opens the review page ([INF-11](#inf-11)) to other machines, and several experts review at once.
- No object is shown to two of them unless the user asks for it, to measure how well they agree.
- The experts install nothing, and each has a password ([XC-13](../cross-cutting.md#xc-13)), since such images are often those of patients.
- A page that answers to a network is a way in to those images: a flaw in the server of MLflow let anyone read the files of its machine ([CVE-2023-1177](https://nvd.nist.gov/vuln/detail/CVE-2023-1177)).
- Task: instance segmentation.
- Sources: HM, V. Priority: planned.

## Whole volumes

### <a name="inf-13"></a>INF-13 A whole volume is predicted and written back
A trained model reads a whole volume block by block ([DAT-53](data.md#dat-53)) and writes what it predicts as a file on the grid of the one it read ([INV-19](../invariants.md#inv-19)).
- Every voxel gets a positive weight and counts once, and a prediction that is constant on each block stays constant over the volume, corners included. Nothing is promised on what a single pass over the whole volume would give.
- The blocks overlap by one half by default, as views do ([INF-07](#inf-07)), which costs eight predictions per place in three dimensions, against 2.4 at one quarter.
- The memory it takes stays bounded, whatever the size of the volume.
- A segmentation is written as a NIfTI mask, which 3D Slicer and ITK-SNAP open.
- Guarantees [INV-19](../invariants.md#inv-19).
- Sources: L. Priority: v1.

## Provenance

### <a name="inf-02"></a>INF-02 A trained model knows the groups it saw
A trained model keeps the list of the [groups](../glossary.md#group) it trained and validated on, so that whoever uses it knows which predictions fall on data it saw.
- A prediction on a group the model saw says so.
- A combination of models checks that list before being scored ([INV-07](../invariants.md#inv-07)).
- Guarantees [INV-07](../invariants.md#inv-07).
- Sources: HM, V. Priority: v1.

### <a name="inf-17"></a>INF-17 New data unlike the training data is named
When a trained model predicts on new groups, it says when they differ from those it trained on, since its scores were measured on data like these alone.
- A model that detects pneumonia read an area under the ROC curve of 0.931 on new images of the hospitals it trained on, and of 0.815 on those of another one ([Zech et al., 2018](https://doi.org/10.1371/journal.pmed.1002683)).
- It compares what needs no label: the resolution ([DAT-13](data.md#dat-13)), the colours ([DAT-33](data.md#dat-33)) and the features the model gives.
- It names the gap and decides nothing: the predictions are written all the same.
- With a few labels of the new source, the threshold is learned again ([INF-10](#inf-10)).
- Sources: L. Priority: planned.

## What to annotate next

### <a name="inf-18"></a>INF-18 A run says which groups to annotate next
From groups without labels, a trained model ranks those whose annotation it expects to learn most from.
- Groups a model chose are no sample of the new data: they never make a test set, and their scores stand apart ([EVA-24](evaluation.md#eva-24)).
- The ranking is compared with a draw at random on the user's own data: under equal settings, the published ways of choosing gain inconsistently over such a draw, and little or nothing under strong regularisation ([Munjal et al., 2022](https://arxiv.org/abs/2002.09564)).
- Sources: L. Priority: planned.

