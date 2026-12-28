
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

