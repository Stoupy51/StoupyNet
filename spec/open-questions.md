
# ❓ Open questions

[Spec](README.md) / Open questions

Questions the spec cannot settle alone, each with what it blocks.
An answered question leaves this file, and its answer goes into the items it concerns.
IDs: `Q`.

## To settle by a measure

### <a name="q-17"></a>Q-17 Does decoding on the graphics card feed a training faster?
Images decoded on the card need no loading process, but take from the card time that the model would use.
- To measure: a ConvNeXt-Tiny trained from JPEG files decoded on the card, from the same files read by loading processes, and from the memory of the card, on a card nothing else uses.
- Blocks: the default of [DAT-56](features/data.md#dat-56), and the check of [DAT-55](features/data.md#dat-55).

