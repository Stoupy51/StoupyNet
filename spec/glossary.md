
# 📖 Glossary

[Spec](README.md) / Glossary

The vocabulary of the spec, one meaning per term.
A term defined here keeps that meaning everywhere: in the spec, in the documentation, and later in the code.

## Map

```mermaid
flowchart LR
	Experiment -- holds --> Run
	Run -- trains --> Model
	Run -- reads --> Dataset
	Run -- records --> Metric
	Dataset -- holds --> Group
	Group -- holds --> Sample
	Sample -- carries --> Label
	Annotation -- gives --> Label
	Split -- divides --> Dataset
	Fold -- divides --> Split
	View -- is built from --> Tile
	View -. is a .-> Sample
	Bag -. is a .-> Sample
	Bag -- holds --> Element
	Annotation -- outlines --> Object
```

## Terms

### Annotation
A zone someone marked on an image, as an outline that can carry a class, such as a lesion or one cell.

### Augmentation
Random changes applied to the images a [model](#model) learns from, such as flips or changes of colour.
It adds no [sample](#sample): each epoch reads the same images, each in a new version.

### Backbone
The pretrained part of a [model](#model) that turns an input into features, under the part specific to the [task](#task).

### Bag
A set of [elements](#element) that share one [label](#label) and are read together, as in multiple instance learning.
A bag is a kind of [sample](#sample).

### Dataset
The [samples](#sample) available to a [run](#run), with their labels and [metadata](#metadata).

### Decision threshold
The score above which a prediction counts as positive, turning a probability into a decision.

### Element
One item of a [bag](#bag), such as one image of a slide.
The word "instance" stays in the name of two tasks, multiple instance learning and instance segmentation, and names nothing else.

### Experiment
A set of [runs](#run) compared together.

### Final evaluation
The scoring a [run](#run) does once its training has ended, on every [split](#split) it has and on the out-of-fold predictions of a cross-validation, apart from the scores it reads at each epoch.

### Final model
The [model](#model) a cross-validated [run](#run) trains on its whole training [split](#split) once its [folds](#fold) are done, and the one it keeps.

### Fold
One of the K training and validation divisions of the training [split](#split) in a cross-validation.

### Group
The [samples](#sample) that must stay together, such as those of one patient or one slide.
A [split](#split) never separates them, and a group-level [metric](#metric) scores them as one.
Groups can nest, such as the slides of one patient, and each kind of group is a [level](#level).

### Key behaviour
A behaviour that significantly changes what a [run](#run) does, flagged wherever it is documented ([XC-01](cross-cutting.md#xc-01)).

### Label
What a [sample](#sample) should be predicted as: a class, a value, a mask, or several of them.

### Level
One kind of [group](#group) in a nesting, such as the slide or the patient.

### Metadata
What travels with a [sample](#sample) without being fed to the [model](#model), such as its name, its [group](#group) or its position.

### Metric
A number that scores predictions against [labels](#label), over a set of [samples](#sample) or per [group](#group).

### Model
What maps a [sample](#sample) to a prediction for a [task](#task).

### Object
One thing outlined on an image, such as one nucleus, by a [model](#model) or in an [annotation](#annotation).

### Out-of-fold score
The score a [sample](#sample) receives from the [fold](#fold) model that did not train on it.

### Recipe
What a [model](#model) trains with: its loss, its optimiser, its learning rate with its warm-up and its descent, its weight decay and the size of its batches.

### Run
One execution with a given configuration, and everything it records: [metrics](#metric), plots, checkpoints.

### Sample
One item a [model](#model) reads at a time, such as an image, a [view](#view) or a [bag](#bag), with its [label](#label) and its [metadata](#metadata).

### Split
The division of a [dataset](#dataset) into training, validation and test parts.

### Task
What a [model](#model) predicts from a [sample](#sample), such as a class, a value or a segmentation.

### Tile
A fixed-size crop of a large image, as stored on disk.

### Trial
One configuration tried by a hyperparameter search.

### View
What a [model](#model) sees of a large image: [tiles](#tile) assembled or cut to a chosen scale.

