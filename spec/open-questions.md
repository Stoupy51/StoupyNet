
# ❓ Open questions

[Spec](README.md) / Open questions

Questions the spec cannot settle alone, each with what it blocks.
An answered question leaves this file, and its answer goes into the items it concerns.
IDs: `Q`.

## To settle in the vision interview

### <a name="q-01"></a>Q-01 Which modalities and tasks come first?
Which data modalities and task families are `v1`, which are `planned` and which are `out`.
- Settled: `v1` covers at least everything HistoMicIA and TilerSwift can do.
- Left: spreading that over the priority of each item, and what is `planned` or `out` beyond it.
- Blocks: the priority of most items, the [use cases](use-cases.md), the formats read first ([DAT-01](features/data.md#dat-01)), the example datasets that follow the first ones ([DAT-34](features/data.md#dat-34)), and the default metrics of every task other than classification ([EVA-10](features/evaluation.md#eva-10)).

### <a name="q-02"></a>Q-02 How many lines may each use case take?
The budget of user code of each canonical use case.
- Settled: the fewest lines possible, rather than one number for all.
- Left: the number of each use case, found by writing its shortest readable program.
- Blocks: the [use cases](use-cases.md), and the ergonomics requirements of [cross-cutting.md](cross-cutting.md).

