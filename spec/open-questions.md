
# ❓ Open questions

[Spec](README.md) / Open questions

Questions the spec cannot settle alone, each with what it blocks.
An answered question leaves this file, and its answer goes into the items it concerns.
IDs: `Q`.

## To settle in the vision interview

### <a name="q-01"></a>Q-01 Which modalities and tasks come first?
Which data modalities and task families are `v1`, which are `planned` and which are `out`.
- Blocks: the priority of most items, the [use cases](use-cases.md), the formats read first ([DAT-01](features/data.md#dat-01)), the example datasets that follow the first ones ([DAT-34](features/data.md#dat-34)), and the default metrics of every task other than classification ([EVA-10](features/evaluation.md#eva-10)).

### <a name="q-02"></a>Q-02 How many lines may each use case take?
The budget of user code of each canonical use case.
- Blocks: the [use cases](use-cases.md), and the ergonomics requirements of [cross-cutting.md](cross-cutting.md).

## To settle by a measure

### <a name="q-14"></a>Q-14 Does a run on a graphics card give the same digits twice by default?
The same digits at each launch, with slower operations ([PyTorch](https://docs.pytorch.org/docs/stable/notes/randomness.html)), or the fastest ones, two launches then differing slightly.
The cost of the first is still to be measured on a graphics card.
- Blocks: [TRN-17](features/training.md#trn-17).

## To settle in the survey

### <a name="q-04"></a>Q-04 What does stratifying mean beyond classification?
Folds keep the class distribution of the training split ([SPL-03](features/splitting.md#spl-03)), which leaves open what they keep for a regression, a multi-label task or a segmentation.
- Blocks: [SPL-03](features/splitting.md#spl-03) for every task other than classification.

