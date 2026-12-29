
# 🧩 Extension scenarios

[Spec](README.md) / Extensions

Kinds of addition StoupyNet must welcome, each with the most it may cost: files touched, edits to the core, lines of code.
Each scenario names a decision likely to change, so the architecture draws a boundary around it ([Parnas, 1972](https://doi.org/10.1145/361598.361623)).
IDs: `EXT`.

## Format

```markdown
### <a name="ext-01"></a>EXT-01 Short title
What is added, and what anyone gets from it.
- Cost: files touched, edits to the core, lines beside the addition itself.
- Likely to change: the decision the architecture hides behind a boundary.
- Checked by: the additions kept among the tests, which prove the cost.
- Sources: V. Priority: v1.
```

The core is all the code of StoupyNet that the addition does not bring.
The lines of the addition itself, such as the computation a paper describes, are not counted.
What StoupyNet ships is added the same way: no scenario relies on a door that its own parts do not use.

## Data

### <a name="ext-02"></a>EXT-02 A format of data
A reader for a format StoupyNet does not know says which files it recognises, and gives their [samples](glossary.md#sample), their [labels](glossary.md#label) and their [metadata](glossary.md#metadata).
- Cost: one new file, no edit to the core.
- It takes part in recognising a dataset like the readers StoupyNet ships: a folder it could read with another one stops with both names ([DAT-02](features/data.md#dat-02)).
- It gives a label and metadata without reading the content of a sample ([DAT-04](features/data.md#dat-04)), or says that it cannot.
- Likely to change: how a dataset is stored.
- Checked by: a reader kept among the tests, for a format made up for them.
- Sources: V. Priority: v1.

### <a name="ext-10"></a>EXT-10 An example dataset
An example dataset is one entry that gives its source, its licence, the publication to cite, what is independent in it and the [tasks](glossary.md#task) it serves ([DAT-34](features/data.md#dat-34)).
- Cost: one new file, no edit to the core, and nothing that StoupyNet hosts.
- Likely to change: which examples are worth showing.
- Checked by: an entry kept among the tests, which points to files of the tests themselves.
- Sources: V. Priority: v1.

### <a name="ext-12"></a>EXT-12 A modality
Samples of another nature, such as a text or a signal, take a reader ([EXT-02](#ext-02)), a network that reads them ([EXT-03](#ext-03)) and their changes at random ([EXT-04](#ext-04)).
- Cost: the sum of these scenarios and nothing more, as [UC-27](use-cases.md#uc-27) asks of the use cases.
- The splits, the [folds](glossary.md#fold), the scores per [group](glossary.md#group), the record and the search hold for it with nothing to write, since none of them reads the content of a sample.
- Likely to change: what a sample is made of.
- Checked by: a signal of one dimension kept among the tests, trained through the protocol of a run that sets nothing ([SPL-13](features/splitting.md#spl-13)).
- Sources: V. Priority: v1.

## Models

### <a name="ext-03"></a>EXT-03 A backbone or a network
A [backbone](glossary.md#backbone) or a whole network is one function that builds it and states what it reads ([TRN-05](features/training.md#trn-05), [TRN-19](features/training.md#trn-19)).
- Cost: one new file, no edit to the core.
- It goes through the tests of the ones StoupyNet ships, without its author writing any ([TESTING.md](../TESTING.md#kinds-of-tests)).
- Likely to change: the architecture of a network.
- Checked by: a network of two layers kept among the tests.
- Sources: TS, V. Priority: v1.

### <a name="ext-05"></a>EXT-05 A way of joining a group
A way of turning the elements of a group into one answer is one piece of code, picked by its name like the ones StoupyNet ships ([TRN-21](features/training.md#trn-21)).
- Cost: one new file, no edit to the core.
- It says whether it gives a weight to each element, and its maps then come with nothing to write ([INT-01](features/interpretation.md#int-01)).
- Likely to change: how a group is read whole.
- Checked by: the plain average, written as an addition among the tests and compared with the one StoupyNet ships.
- Sources: TS, V. Priority: v1.

### <a name="ext-11"></a>EXT-11 A task
A task is one piece of code that says what a target is, how the output of a [model](glossary.md#model) becomes a prediction, which loss and which [metrics](glossary.md#metric) come with it ([EVA-10](features/evaluation.md#eva-10)), how the splits are balanced on it ([SPL-03](features/splitting.md#spl-03)), how the predictions of a group combine ([EVA-03](features/evaluation.md#eva-03)) and what its rule without a model is ([EVA-27](features/evaluation.md#eva-27)).
- Cost: one new file, no edit to the core.
- What a task does not say stops a run that needs it, with its name, and is never borrowed from another task.
- A setting that this task alone reads shows for it and for no other ([XC-08](cross-cutting.md#xc-08)).
- Classification, regression and segmentation are written this way, so the tasks that wait, such as the time to an event ([TRN-30](features/training.md#trn-30)), find the door already open.
- Likely to change: what a model predicts.
- Checked by: a task kept among the tests, which counts the objects of an image, run through every [use case](use-cases.md) that names no task.
- Sources: V. Priority: v1.

## Parts of a run

### <a name="ext-04"></a>EXT-04 A loss, a metric, a figure or a change of the images
Each is one function the user gives to a run ([TRN-10](features/training.md#trn-10), [EVA-13](features/evaluation.md#eva-13), [DAT-31](features/data.md#dat-31)).
- Cost: one function, no edit to the core, 1 line that gives it to a run and 1 more for what a metric states, as [UC-13](use-cases.md#uc-13) counts them.
- Likely to change: what a run optimises, measures and draws.
- Checked by: one of each kept among the tests.
- Sources: TS, V. Priority: v1.

### <a name="ext-06"></a>EXT-06 A way of explaining a prediction
A way of drawing what made a score is one piece of code, which says the networks it suits ([INT-02](features/interpretation.md#int-02)).
- Cost: one new file, no edit to the core.
- Its maps go through the check of [INT-03](features/interpretation.md#int-03) before a run shows them, with no test for its author to write.
- Likely to change: how a prediction is explained.
- Checked by: a way kept among the tests that draws at random, which the check must refuse.
- Sources: V, L. Priority: v1.

### <a name="ext-08"></a>EXT-08 A way of searching
A way of choosing the next [trials](glossary.md#trial) of a search, and of stopping the weak ones, is one piece of code ([SRH-03](features/search.md#srh-03), [SRH-05](features/search.md#srh-05)).
- Cost: one new file, no edit to the core.
- It says whether its trials are listed in advance, on which the score to expect depends ([SRH-07](features/search.md#srh-07)).
- Likely to change: how a search spends its trainings.
- Checked by: a search kept among the tests that tries the values in the order given.
- Sources: V, L. Priority: v1.

## Around a run

### <a name="ext-07"></a>EXT-07 A tracking tool
Another tool that follows runs receives what StoupyNet records ([IFC-06](interfaces.md#ifc-06)).
- Cost: one new file, no edit to the core.
- The local record stays whole, and neither a slow tool nor one that stops answering holds a training back ([TRK-07](features/tracking.md#trk-07), [TRK-08](features/tracking.md#trk-08)).
- Its keys follow [XC-13](cross-cutting.md#xc-13), and nothing reaches it that names a person ([XC-21](cross-cutting.md#xc-21)).
- Likely to change: where a team reads its runs.
- Checked by: a tool kept among the tests that writes what it receives to a file, and one that never answers.
- Sources: TS, L. Priority: v1.

### <a name="ext-09"></a>EXT-09 A file for another tool
What a model finds, such as its objects or the zones of a map, is written in the format of another tool by one piece of code ([INF-06](features/inference.md#inf-06), [INF-08](features/inference.md#inf-08)).
- Cost: one new file, no edit to the core.
- It receives outlines in the coordinates of the full image or of the volume ([INV-19](invariants.md#inv-19)), so no format has to know how the image was cut.
- Likely to change: which tools the results are read in.
- Checked by: a format kept among the tests that writes one line per outline.
- Sources: HM, V. Priority: v1.

## Methods

### <a name="ext-01"></a>EXT-01 The method of a paper
The author of a method writes it once, as one piece of code in one file, and anyone then applies it by its name to their own [dataset](glossary.md#dataset) and [task](glossary.md#task).
- Cost: one new file, no edit to the core, and 3 lines at most beside the method itself, which give its name, its paper and what it suits.
- Applying it takes 1 line of user code, or its name on the command line ([XC-08](cross-cutting.md#xc-08)).
- One piece holds every part of a [run](glossary.md#run) the method changes, since a paper seldom changes one alone. Mixup blends the images of a batch and their [labels](glossary.md#label), so the loss has to read blended labels ([Zhang et al., 2018](https://arxiv.org/abs/1710.09412)), and sharpness-aware minimisation computes the gradients twice in each step ([Foret et al., 2021](https://arxiv.org/abs/2010.01412)).
- Its name turns all these parts on together, so nobody runs half of a method.
- It declares its settings as StoupyNet declares its own ([XC-20](cross-cutting.md#xc-20)), so they reach the command line and the record of a run.
- It names its paper, which the summary and the record of every run that applies it cite.
- It states the tasks and the data it suits, and a run it does not suit stops before any training, with the reason.
- What a run guarantees holds for it with nothing for its author to check: the [groups](glossary.md#group) kept whole ([INV-02](invariants.md#inv-02)) and the test [split](glossary.md#split) that no choice reads ([INV-04](invariants.md#inv-04)).
- It goes through the same tests as the built-in parts, without its author writing any ([TESTING.md](../TESTING.md#kinds-of-tests)).
- The same file joins StoupyNet as it is, with its page of the documentation.
- Likely to change: which parts of a run a method changes together.
- Checked by: mixup and sharpness-aware minimisation kept among the tests, one file each, and applied by their name to images and to a table.
- Sources: V, L. Priority: v1.

