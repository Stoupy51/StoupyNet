
# ❓ Open questions

[Spec](README.md) / Open questions

Questions the spec cannot settle alone, each with what it blocks.
An answered question leaves this file, and its answer goes into the items it concerns.
IDs: `Q`.

## To settle in the vision interview

### <a name="q-01"></a>Q-01 Which modalities and tasks come first?
Which data modalities and task families are `v1`, which are `planned` and which are `out`.
- Settled: `v1` covers everything HistoMicIA and TilerSwift can do, and beyond them the classification of the rows of a table ([UC-11](use-cases.md#uc-11)) and the regression.
- Settled: text, sound, signals, multi-label tasks and the detection of boxes are `planned`.
- Settled: the formats read first are images in folders, tiles, tables, whole slides, arrays in a file, DICOM images and volumes ([DAT-01](features/data.md#dat-01)), and a volume is classified or segmented ([DAT-49](features/data.md#dat-49)).
- Left: spreading that over the priority of each item, and writing the items that tables, the regression and volumes need.
- Blocks: the priority of most items, the example datasets that follow the first ones ([DAT-34](features/data.md#dat-34)), and the default metrics of every task other than classification ([EVA-10](features/evaluation.md#eva-10)).

