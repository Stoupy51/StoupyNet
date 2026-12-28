
# ❓ Open questions

[Spec](README.md) / Open questions

Questions the spec cannot settle alone, each with what it blocks.
An answered question leaves this file, and its answer goes into the items it concerns.
IDs: `Q`.

## To settle in the vision interview

### <a name="q-16"></a>Q-16 In which order does the first version come out?
Which items of priority `v1` a first release holds, and which ones follow before version 1.0.
- Settled: every item of priority `v1` stays `v1`, without going through them one by one.
- Left: the items of the first release, and the order of the others.
- Blocks: nothing in the spec. The architecture needs it before its first code.

## To settle by a measure

### <a name="q-15"></a>Q-15 Which default classifies a volume?
The slices of a volume read together as a group by a frozen backbone of two dimensions, or a network of three dimensions, when a run names neither.
- The only published comparison favours three dimensions: on the six sets of volumes of MedMNIST, "2.5D models have poorer performance compared with 3D and ACS models" ([Yang et al., 2023](https://arxiv.org/abs/2110.14795)). Its models of slices train on cubes of 28 voxels, without a pretrained backbone nor the joining of [TRN-20](features/training.md#trn-20), so it does not settle the question.
- To measure: both on the published splits of these sets, on the same groups, for the same training time.
- Blocks: [TRN-29](features/training.md#trn-29).

