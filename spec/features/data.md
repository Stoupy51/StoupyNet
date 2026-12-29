
# 🗂️ Data

[Spec](../README.md) / Features / Data

Reading [datasets](../glossary.md#dataset) of any format and structure, cutting large images, labelling them from annotations, describing their [samples](../glossary.md#sample), transforming and augmenting them, and caching what is costly to read.
IDs: `DAT`.

## Recognising a dataset

### <a name="dat-01"></a>DAT-01 Any format, any structure
StoupyNet recognises the file format and the structure of a dataset it is pointed at, and loads it with no further code.
- Structure matters as much as format: a folder of images can hold one subfolder per class, pairs of images and masks, or the [tiles](../glossary.md#tile) of one slide.
- The aim is every common way of storing data, images or not, and each one is an item with its own priority: images in folders ([DAT-43](#dat-43)), tiles named by their position ([IFC-01](../interfaces.md#ifc-01)), tables ([DAT-44](#dat-44)), whole slides ([DAT-46](#dat-46)), arrays in a file ([DAT-47](#dat-47)), DICOM images ([DAT-48](#dat-48)) and volumes ([DAT-49](#dat-49)), then text, sound and signals ([DAT-45](#dat-45)) and Zarr stores ([DAT-50](#dat-50)).
- A format that needs a library of its own gives the command that installs it ([XC-14](../cross-cutting.md#xc-14)).
- Folders that follow a naming of their own, such as `slide_*` for groups, are read once the user states that naming, with no renaming.
- Sources: TS, V. Priority: v1.

### <a name="dat-02"></a>DAT-02 An ambiguous dataset stops with its possible readings
When a dataset could be read in several ways, loading stops with an error that names each of them, and the user picks one explicitly.
- Applies the "Never guess" principle of [VISION.md](../../VISION.md#never-guess).
- Sources: V. Priority: v1.

### <a name="dat-40"></a>DAT-40 Labels are read where they are
The [label](../glossary.md#label) of each [group](../glossary.md#group) is read from its folder, from its name, from the folder of its [annotation](../glossary.md#annotation) or from a table, and the data stays where it is, with nothing to move, link or rename.
- The user says where in one line, such as the columns of a table that hold the groups and their labels, the form public tools such as [CLAM](https://github.com/mahmoodlab/CLAM) read.
- A label written in a name is found wherever it stands, since people do not all put their separators in the same places.
- A group without a label is left out and named ([DAT-26](#dat-26)), and so is a line of the table that matches no group.
- A group that two sources label differently stops the run with both labels.
- Sources: HM, L. Priority: v1.

### <a name="dat-41"></a>DAT-41 A class gathers several labels
The user says which labels of the data each class of the [task](../glossary.md#task) gathers, such as two grades under one class, and which ones it leaves out, without touching the data.
- One dataset thus answers several questions, such as its highest grade against all the others, or three classes made of five grades.
- The label a group came with stays its finer category: the errors are broken down by it ([EVA-20](evaluation.md#eva-20)), balancing can weigh it ([DAT-07](#dat-07)), and every split and fold gets its share of each ([SPL-03](splitting.md#spl-03), [SPL-05](splitting.md#spl-05)).
- A label that no class gathers stops the run with its name, until the user leaves it out.
- Task: classification.
- Sources: HM. Priority: v1.

### <a name="dat-43"></a>DAT-43 Images in folders
A folder of JPEG, PNG or TIFF images is read as a dataset, each image being a [sample](../glossary.md#sample).
- Sources: TS, HM. Priority: v1.

### <a name="dat-44"></a>DAT-44 A table
A table, such as a CSV file, is read as a dataset whose rows are samples, once the user names the column to predict.
- A column that could hold classes, grades or a value to predict stops the run until the user names the [task](../glossary.md#task) ([DAT-02](#dat-02)).
- Sources: V. Priority: v1.

### <a name="dat-51"></a>DAT-51 Each column of a table plays a part
The user names the column to predict and those that hold a group or an identifier, and none of them reaches the [model](../glossary.md#model).
- Another target left among the inputs gives the answer away, which no rule can see: on the voice measures of 42 people ([Parkinsons Telemonitoring](https://archive.ics.uci.edu/dataset/189/parkinsons+telemonitoring)), cut by person, the R² of a linear model goes from -0.14 to 0.84 when the total score stays beside the motor score to predict (one seed).
- The summary of the run lists the columns the model reads with the kind it took each for, and the end of the run gives what each one weighs in the score, where a column that carries the target shows.
- The kind of a column comes from the file when it states one. A kind the run had to settle itself, such as whole numbers that take few values, is shown in the summary and never stops the run.
- Sources: V, L. Priority: v1.

### <a name="dat-52"></a>DAT-52 Gaps and categories never seen
A missing value, and a category that the training side never held, are read without an error: each stays apart from an observed value, and the run counts them.
- What fills a gap is learned on the training side alone ([INV-18](../invariants.md#inv-18)), beside a mark that says the value was missing, since the absence itself can tell something ([Le Morvan et al., 2021](https://arxiv.org/abs/2106.00311)).
- A category never seen adds nothing to what the model reads, instead of a weight that no sample trained.
- Guarantees [INV-18](../invariants.md#inv-18).
- Sources: L. Priority: v1.

### <a name="dat-45"></a>DAT-45 Text, sound and signals
Texts, recordings and signals are read as datasets.
- Sources: V. Priority: planned.

### <a name="dat-46"></a>DAT-46 Whole slides
A whole slide, such as an SVS or an NDPI file, is read without being cut beforehand: its [views](../glossary.md#view) are built from the levels the file stores ([DAT-13](#dat-13)).
- Tiles named by their position ([IFC-01](../interfaces.md#ifc-01)) are the naming of one pipeline, so without this item the cases that read slides serve only those who cut theirs that way.
- The library that reads them is installed on request ([XC-14](../cross-cutting.md#xc-14)).
- Modality: histology.
- Sources: V, L. Priority: v1.

### <a name="dat-47"></a>DAT-47 Arrays in a file
A file that holds arrays, such as HDF5 or NPZ, is read as a dataset once the user names the array of the samples and the array of the [labels](../glossary.md#label).
- An example dataset distributed this way, such as MedMNIST, is read like any other ([DAT-34](#dat-34)).
- NPZ needs no library of its own. HDF5 is read through one that has no build for Python 3.15 ([h5py](https://pypi.org/project/h5py/#files)), so it waits on that build ([XC-14](../cross-cutting.md#xc-14)).
- Sources: V. Priority: v1.

### <a name="dat-48"></a>DAT-48 DICOM images
A DICOM file is read as an image, and what it names, such as its patient and its study, is read as [metadata](../glossary.md#metadata).
- The user can name the patient it gives as the group to keep whole ([SPL-10](splitting.md#spl-10)).
- A series read as one volume is a sample of three dimensions ([DAT-49](#dat-49)).
- Sources: V. Priority: v1.

### <a name="dat-49"></a>DAT-49 Volumes
A volume, such as a NIfTI file or a DICOM series, is read as a sample of three dimensions.
- A model classifies a volume ([TRN-29](training.md#trn-29)) or segments it ([TRN-28](training.md#trn-28)).
- It is read in one orientation and keeps its spacing, each axis named ([INV-19](../invariants.md#inv-19), [XC-17](../cross-cutting.md#xc-17)). One that states no spacing stops whatever is measured in millimetres.
- The slices of a DICOM series are ordered by their position, never by the names of their files, and a folder that holds several series stops with their list.
- It can hold several channels that share one grid. Aligning two files is not done for the user.
- Guarantees [INV-19](../invariants.md#inv-19).
- Sources: V. Priority: v1.

### <a name="dat-53"></a>DAT-53 A volume is read in blocks
A volume too large for the graphics card is read in blocks, which are [views](../glossary.md#view) in three dimensions ([DAT-13](#dat-13), [DAT-14](#dat-14)), at a spacing in millimetres that the user gives.
- One command shows the spacings of the volumes, so the user picks one knowingly.
- The spacing is a setting and not a value learned on each fold, so one store serves every fold ([DAT-11](#dat-11)): 500 scans of 157 MB each take 79 GB once, and 471 GB with one store per fold and one for the final model.
- A dataset that does not fit in memory is written once, uncompressed and at that spacing, and its blocks are read from there.
- A single volume larger than the memory of the machine stops with an error that says so ([DAT-50](#dat-50)).
- Sources: L. Priority: v1.

### <a name="dat-50"></a>DAT-50 Zarr stores
A Zarr store that holds a large image is read like a whole slide ([DAT-46](#dat-46)).
- Sources: V. Priority: planned.

## Example datasets

### <a name="dat-34"></a>DAT-34 Example datasets load by name
A few small public datasets load by their name and download themselves on first use, so a first [run](../glossary.md#run) needs none of the user's data.
- Some are medical, such as the voice measures of 42 people with Parkinson's disease ([UCI](https://archive.ics.uci.edu/dataset/189/parkinsons+telemonitoring), CC BY 4.0, 5,875 rows) or nuclei under a microscope ([BBBC039](https://bbbc.broadinstitute.org/BBBC039), CC0, 81 MB), and some are there for fun, such as [dogs, fried chicken and muffins](https://huggingface.co/datasets/lewtun/dog_food) that look alike (285 MB) or the [penguins of Palmer station](https://allisonhorst.github.io/palmerpenguins/) (CC0, 344 rows).
- There is one per task and per modality at most, and one download serves several tasks when it can: the nuclei give objects to outline, a segmentation, a count to regress and a label for a whole image.
- One whose files hold no key of what is independent, such as the sets of MedMNIST, is read with the splits of its authors, and gives neither folds nor an interval per group.
- StoupyNet hosts none of them: each one comes from its own source, and names it with its licence and the publication to cite. One that states no licence says so before it downloads, so that the user decides.
- It comes with the splits its authors published, when they did ([SPL-08](splitting.md#spl-08)).
- It states what is independent in it when its files hold the key, so a first run has nothing to say about it ([SPL-10](splitting.md#spl-10)).
- An interrupted download starts again, and a file that differs from the published one is refused.
- It is read like any other dataset ([DAT-01](#dat-01)), so the first example also shows how to read one's own data.
- The heavy tests train on one of each kind ([XC-03](../cross-cutting.md#xc-03)).
- Sources: TS, V. Priority: v1.

## Samples

### <a name="dat-03"></a>DAT-03 Metadata travels with each sample to its prediction
The [metadata](../glossary.md#metadata) of a sample, such as its name, its [group](../glossary.md#group) and its position, travels with it to its prediction and never reaches the [model](../glossary.md#model).
- Every prediction can thus be traced back to its sample and combined per group.
- Sources: TS. Priority: v1.

### <a name="dat-04"></a>DAT-04 A sample's label and metadata are read without its content
A dataset gives the [label](../glossary.md#label) and the metadata of a sample without reading its content, so stratifying, checking folds or picking samples to explain never decodes the images.
- A dataset the user wrote that cannot do so falls back to reading its samples, and a check too costly that way is skipped with a notice.
- Sources: TS. Priority: v1.

### <a name="dat-05"></a>DAT-05 A dataset from another library works as it is
A dataset from another library that yields pairs of an input and a label, such as an image folder of torchvision, works with StoupyNet without being rewritten.
- Without groups or positions, group metrics and overlap weighting are skipped, and everything else works, once the user has said what is independent in it ([SPL-10](splitting.md#spl-10)).
- A dataset that yields anything else stops before the training, with an error that shows what it yields beside what StoupyNet reads.
- Sources: TS. Priority: v1.

### <a name="dat-06"></a>DAT-06 A bag lists its elements in reading order
The [elements](../glossary.md#element) of a [bag](../glossary.md#bag) always come in the same order, top to bottom then left to right by their positions, since some models read that order as neighbourhood.
- Ordering by file name cannot do it: `1000-0` sorts before `800-0` as text.
- Elements without positions keep the order of their dataset.
- Task: multiple instance learning.
- Sources: TS. Priority: v1.

### <a name="dat-10"></a>DAT-10 Training draws part of each bag, evaluation reads it whole
Each read of a bag in training draws a fixed number of its elements, while evaluation and prediction read all of them, since a group's score must cover the group.
- The draw gives every bag the same shape, so bags batch together, and it shows the model another part of the group at each epoch.
- A bag smaller than that number is drawn with repetition, so a small group is sampled rather than dropped.
- The drawn elements keep their reading order ([DAT-06](#dat-06)).
- Whole bags differ in size, so they are read one at a time, and a larger batch asked for them falls back to one with a notice.
- Task: multiple instance learning.
- Sources: TS. Priority: v1.

## Large images

### <a name="dat-13"></a>DAT-13 Views at a chosen scale
The user chooses how much of a large image each [view](../glossary.md#view) shows, and StoupyNet assembles or cuts the tiles on disk to match, without writing new ones.
- A pretrained [backbone](../glossary.md#backbone) reads best at the resolution it was trained at, so comparing several scales must not require cutting the images again.
- The scale is set per axis, and the setting names each axis, so a wide view is never taken for a tall one.
- It is given in micrometres per pixel read, the unit that pretrained pathology models state and that keeps its meaning from one scanner to another, or in tiles when the image does not state its resolution. A view can therefore start or end inside a tile.
- Building a view reads only the tiles it crosses, at a resolution close to the one the model reads, so a view of 16 tiles shrunk to 384 pixels costs far less than 16 full tiles.
- Sources: TS, HM. Priority: v1.

### <a name="dat-14"></a>DAT-14 Views can overlap
Neighbouring views can overlap by a share of their size, set per axis, so that a structure cut by the edge of one view is whole in another.
- An overlap of one half on both axes gives about four times as many samples, which cost four times as much to read.
- However many views cover it, a zone counts once in its group ([EVA-05](evaluation.md#eva-05)).
- Sources: TS, HM. Priority: v1.

### <a name="dat-15"></a>DAT-15 A view is kept when its tiles cover enough of it
A view that reaches past the tiles of its group, such as at the edge of the tissue, is kept when they cover at least the share of it the user sets, half by default.
- Keeping full views only would lose the border of every image, and all of an image smaller than one view.
- A zone covered by two tiles counts once in that share.
- Sources: TS. Priority: v1.

### <a name="dat-16"></a>DAT-16 A zone without tiles is known by its position
Whatever reads a view or a whole image knows which zones no tile covers from the positions of the tiles, never from the colour of the pixels.
- An ink mark is part of the image however dark it is, and a zone without tiles holds nothing whatever colour fills it.
- A measure taken over an image, such as [DAT-18](#dat-18), leaves these zones out.
- The model sees there the colour of the background: white, unless the user sets another, such as black for a radiograph. On a slide, black would read as the densest tissue. The corners that a rotation or a zoom out brings into a training image take the same colour ([DAT-28](#dat-28)).
- Sources: TS, HM. Priority: v1.

### <a name="dat-39"></a>DAT-39 The empty parts of a large image are left out
The parts of a large image that show nothing, such as the bare glass of a slide, are found on a small picture of it, and are not read at full size.
- When in doubt a part is kept: a view of glass costs a little time, while a lost piece of tissue leaves the training and the scores without a trace.
- The smallest piece kept has a size on the specimen, never in pixels of the small picture, so one slide gives the same parts whatever the size of that picture.
- Pale tissue such as fat, and a core stained very dark, count as tissue, and an ink mark on the glass does not.
- The user looks at what is kept and what is left out, image by image, before anything is read, and an image where nothing is found is named ([DAT-26](#dat-26)).
- The user can give the parts to read instead, such as those found by a dedicated tool. A method without any training comes close to a network trained for it: a mean overlap of 0.83 against 0.87 on 3322 slides ([Ceachi et al., 2025](https://doi.org/10.3390/cancers17172918)).
- Modality: histology.
- Sources: HM, L. Priority: v1.

### <a name="dat-17"></a>DAT-17 An overview of a large image
A picture of a whole large image, small enough to be read at once, is rebuilt from its tiles, and a position in one is found in the other.
- The maps drawn over a whole image ([INF-07](inference.md#inf-07)) and the alignment of two images of one specimen ([DAT-37](#dat-37)) start from it.
- It is stored, and rebuilt when a tile is added, changed or removed ([INV-09](../invariants.md#inv-09)), since a position read on an outdated overview falls elsewhere on the image.
- Sources: TS, HM. Priority: v1.

### <a name="dat-18"></a>DAT-18 The tissue area of a slide
The area of a slide that holds tissue is measured in mm², so that a count of [objects](../glossary.md#object) becomes a density.
- It needs the physical size of a pixel, read from the metadata of the image or given by the user, and stops with an error without it.
- It is measured from the tiles, since the JPEG compression of a stored overview spreads the colour of the tissue over the glass around it, which adds 10 to 16 % to the area.
- Modality: histology.
- Sources: TS, HM. Priority: v1.

## Annotations

### <a name="dat-19"></a>DAT-19 A view takes its label from the annotated zones
> [!IMPORTANT]
> Each place of an annotated image belongs to one view, the one whose centre is nearest among those that show it, and a view is positive when an [annotated](../glossary.md#annotation) zone touches the part that belongs to it.
- That part is the whole view when the views do not overlap, and its central half on each axis when they overlap by one half ([DAT-14](#dat-14)), the rule of [Liu et al., 2017](https://arxiv.org/abs/1703.02442). No zone is lost, and between overlapping views, touching the edge of one is not enough.
- On simulated slides whose views overlap by one half, the positive views stand for 2.8 times the area of the lesions when the least contact counts, and for 1.7 times with this rule. Reading the central half alone when nothing overlaps would lose one lesion in four.
- The user can also ask for a minimum share of the view or of the zone.
- When zones of several classes touch that part, the class that covers most of it wins, or the highest one when the classes are ordered, such as grades.
- The user can give every view of a group the same label whatever its annotations, such as negative for the slides of a class that holds no lesion by definition.
- An image without annotation stops with an error naming it, until the user says whether such images are left out or hold nothing ([INV-10](../invariants.md#inv-10)).
- Guarantees [INV-10](../invariants.md#inv-10).
- Task: classification.
- Sources: TS, HM, L. Priority: v1. Key behaviour.

### <a name="dat-20"></a>DAT-20 Only the regions annotated exhaustively are read
When some regions of an image only were annotated exhaustively, the user marks them, and a view is read only when the part of it the model is scored on lies inside one.
- Outside these regions, an object without annotation is unknown, and reading it as background teaches the model that real objects are background ([INV-10](../invariants.md#inv-10)).
- An annotated image that marks no region counts as annotated throughout, unless its annotations come from a review of predictions ([INF-11](inference.md#inf-11)), which says nothing of the rest of the image.
- The regions of one image are groups nested in it ([EVA-02](evaluation.md#eva-02)), and folds keep the image or its patient whole ([SPL-02](splitting.md#spl-02)).
- Guarantees [INV-10](../invariants.md#inv-10).
- Task: segmentation.
- Sources: TS, HM. Priority: v1.

### <a name="dat-21"></a>DAT-21 Outlines become the target of a segmentation
Annotated outlines give each view its target for a segmentation, drawn at the resolution the model predicts.
- An object keeps the same identity in every view that shows part of it, so that its pieces count as one object.
- A view that crosses no outline has an empty target.
- Where two outlines overlap, the later one takes the pixels they share.
- Task: segmentation.
- Sources: TS, HM. Priority: v1.

### <a name="dat-22"></a>DAT-22 Each class of annotation plays a part
When annotations carry a class, the user says what each class stands for: a class to learn, a region annotated exhaustively, an uncertain zone, or a prediction a reviewer rejected.
- A rejected prediction is background that a model already got wrong, so balancing can draw it first ([DAT-23](#dat-23)).
- A class nobody gave a part stops with an error naming it.
- An uncertain zone counts neither in the loss nor in the metrics, whether it covers some pixels of a segmentation or decides the label of a view, since nobody said what it holds.
- Sources: HM. Priority: v1.

## Two images of one specimen

### <a name="dat-37"></a>DAT-37 Two images of one specimen share one frame
Two images of the same specimen, such as one section stained twice, two sections of one block or two scans of a slide, are aligned, so a position, an outline or a [view](../glossary.md#view) of one is found in the other.
- One of them may be turned by any angle, moved, scaled, or laid upside down, which mirrors it.
- The alignment says how far from its place a point may land. That distance decides what can be carried across: a cell when both images show the same section, only a zone otherwise.
- On two sections of one block, the best published method puts nine points out of ten within 60 µm of their place ([Weitz et al., 2024](https://doi.org/10.1016/j.media.2024.103257)), which is several cells away.
- Two images that do not match stop with an error, since any two images give some alignment, and a wrong one looks like a right one.
- An alignment computed by a dedicated tool, such as [VALIS](https://doi.org/10.1038/s41467-023-40218-9), is read as it is, and goes through the same checks.
- The pairs are found by a rule on the names of the [groups](../glossary.md#group), and a name that fits two images stops ([DAT-02](#dat-02)).
- The user can look at the two images one over the other before anything is carried across ([DAT-27](#dat-27)).
- Modality: pathology.
- Sources: TS, HM, L. Priority: planned.

### <a name="dat-38"></a>DAT-38 A marker in one image labels the other
What a marker shows in one image, such as a stain that reveals one kind of cell, becomes the [annotations](../glossary.md#annotation) of the image aligned with it ([DAT-37](#dat-37)), and a model then learns from that second image alone.
- The labels cost a second staining instead of days of outlining, and follow the marker instead of the eye of one reader ([Zurek et al., 2024](https://doi.org/10.1016/j.cmpb.2024.108423)).
- The objects are outlined on the image to label ([INF-05](inference.md#inf-05)). Each takes its class from the marker, measured apart from the other stains of its image, inside the object or just around it.
- An outline drawn by hand on one image is carried to the other the same way.
- An object that the alignment cannot place surely gets no label, and counts as not annotated ([INV-10](../invariants.md#inv-10)).
- When a part of the image is also annotated by hand, the labels are scored against it ([EVA-12](evaluation.md#eva-12)) before any model learns from them.
- Modality: pathology.
- Sources: HM, L. Priority: planned.

## Balancing

### <a name="dat-07"></a>DAT-07 Classes are balanced by undersampling
The training side can be balanced by drawing a share of each class, or of each finer subclass, equal by default or weighted by the user, a class too small for its share leaving the rest to the others.
- A class that falls under a minimum share of its target stops the run with an error giving the share of every class, instead of training on a skewed set.
- Inside a cross-validation, each fold balances its own training side.
- Guarantees [INV-06](../invariants.md#inv-06): it applies to the training side only.
- Sources: TS, HM. Priority: v1.

### <a name="dat-09"></a>DAT-09 Each epoch can draw a fresh share of the training side
Each epoch can keep some training samples every time and draw the others afresh from their pools, such as new negatives for a segmentation, the draws repeating from one run to the next with the same seed.
- Inside a cross-validation, each fold draws from its own training side.
- Guarantees [INV-06](../invariants.md#inv-06): it applies to the training side only.
- Sources: TS, HM. Priority: v1.

### <a name="dat-23"></a>DAT-23 Which samples a balanced class keeps
When balancing keeps only part of a class ([DAT-07](#dat-07)), the user picks how its samples are chosen: at random, spread over each image, or the closest to the positives of the same image.
- Neighbouring views look alike, so spreading them out keeps more variety for the same number.
- The closest to the positives are the hard ones, such as the healthy tissue around a lesion, and training on hard negatives lowers the false positives ([Wang et al., 2016](https://arxiv.org/abs/1606.05718)).
- Several ways can share a class, such as half close to the positives and half at random.
- A choice by position stops with an error when the samples have none.
- Sources: TS, HM. Priority: v1.

### <a name="dat-36"></a>DAT-36 Rare kinds of groups can be repeated
The user can give a kind of [group](../glossary.md#group), such as the slides of one grade, a share of each epoch, its samples being repeated as many times as that share needs.
- Undersampling ([DAT-07](#dat-07)) would reach the same balance by dropping most of the common ones, while repeating the rare ones keeps every sample.
- Each time it is drawn, a repeated sample gets another variation ([DAT-28](#dat-28)), and the last incomplete round draws samples afresh at each epoch ([DAT-09](#dat-09)).
- The negatives that go with the repeated samples follow the same share, so a kind keeps its own balance of classes.
- Guarantees [INV-06](../invariants.md#inv-06): it applies to the training side only.
- Sources: HM. Priority: v1.

## Transforms

### <a name="dat-24"></a>DAT-24 Images are resized the same way everywhere
The user picks how images are resized to the size the model reads, and training, evaluation, prediction and previews all resize them that way.
- By default each pixel read is the average of those it replaces, which keeps the texture of the image, while keeping one pixel out of several draws patterns the image does not hold ([Parmar et al., 2022](https://arxiv.org/abs/2104.11222)). On a synthetic texture, the average is wrong by 3 grey levels at most and the single pixel by 7 to 14, for 1 ms more per view.
- A resized mask holds the classes and the objects of the original only, never a mix of two.
- Sources: TS, L. Priority: v1.

### <a name="dat-32"></a>DAT-32 A fixed preparation applies to every image
The user gives a fixed preparation of the images, such as a stain normalisation, one stain taken apart from the others or the intensity window of a CT scan, and training, evaluation, prediction and previews all apply it.
- It travels with the trained model, so a prediction from saved weights prepares its images the same way.
- A stored image counts it among the settings it was prepared with ([INV-09](../invariants.md#inv-09)).
- StoupyNet ships no stain normalisation of its own: [Tellez et al., 2019](https://arxiv.org/abs/1902.06543) rank first a model trained without any, and [Wölflein et al., 2023](https://arxiv.org/abs/2311.11772) find no loss without it for the classification of whole slides.
- Sources: HM, L. Priority: v1.

## Augmentation

### <a name="dat-28"></a>DAT-28 Training images are varied at random
The user turns on an [augmentation](../glossary.md#augmentation) by naming its changes, each with a strength: symmetries, rotation, zoom, elastic deformation, brightness, contrast, and stain on a histological slide.
- Every image draws its own changes each time it is read, and the same seed draws the same ones.
- Validation, test and prediction images are read as they are ([INV-11](../invariants.md#inv-11)).
- Each change documents what its strength stands for, and an unknown name or a strength without meaning stops the run before training.
- A strength of zero turns a change off, so a run can undo what its project turns on.
- Each change also documents when it can contradict the label, such as a zoom that pushes the annotated object out of the image, or a flip that turns a 6 into a 9 ([Shorten and Khoshgoftaar, 2019](https://doi.org/10.1186/s40537-019-0197-0)).
- A change of colour leaves the zones without data as they are ([DAT-16](#dat-16)).
- Images stored in advance ([DAT-11](#dat-11)) are stored without augmentation, so changing it prepares nothing again.
- A model that reads features extracted once cannot vary the images behind them, and says so ([TRN-20](training.md#trn-20)).
- Nothing is on by default, since a change can contradict the label. The summary of the run then names the published settings to consider, each with the images it suits ([DAT-30](#dat-30)).
- Guarantees [INV-11](../invariants.md#inv-11).
- Sources: TS, HM, L. Priority: v1.

### <a name="dat-29"></a>DAT-29 The target moves with its image
A change that moves the pixels of an image moves its mask and its objects by the same draw, and every object keeps its identity.
- What is computed from the objects, such as the direction to the centre of each one, is computed after the move, since flipping an image flips these directions.
- A moved mask holds the classes and the objects of the original only, never a mix of two.
- Task: segmentation.
- Sources: TS. Priority: v1.

### <a name="dat-30"></a>DAT-30 A published augmentation goes by its name
An augmentation that a publication recommends is turned on by one name, such as the light H&E setting of [Tellez et al., 2019](https://arxiv.org/abs/1902.06543), and cites its source.
- It changes the images as much as the code of its authors does, and a test compares the two, since the same strength means different changes under different formulas.
- A setting tuned since carries a name of its own, never that of the publication.
- Modality: histology, for the settings of H&E slides.
- Sources: TS, HM, L. Priority: v1.

### <a name="dat-31"></a>DAT-31 The user adds a change of their own
A change the user writes, or takes from another library, is turned on by its name and strength like the built-in ones.
- Every image still gets its own draw, even when the library draws once for a whole batch.
- A change that moves pixels moves the target too ([DAT-29](#dat-29)), and one that cannot stops the run when the samples have a target.
- Sources: TS. Priority: v1.

### <a name="dat-33"></a>DAT-33 The colours of two sources are compared
The user compares the colours of the images of two sources, such as two centres or two scanners, and reads their gap against the spread between the groups of one source.
- That spread also says how strong a change of colour must be to cover it.
- Zones without data and the bare glass of a slide are left out, since their share changes from one source to another when no colour does.
- The test images are read only when the user asks for them, since a strength chosen from them is tuned on the test set ([INV-04](../invariants.md#inv-04)).
- Sources: HM. Priority: planned.

## Streams

### <a name="dat-08"></a>DAT-08 A dataset of unknown length
A dataset read as a stream, whose length is unknown and whose samples cannot be reached by position, such as one streamed from the network, trains and evaluates like any other.
- Splits drawn from the names of the groups alone ([SPL-07](splitting.md#spl-07)) work on a stream as they are.
- Folds, stratification and balancing need every group in advance, which a stream only learns as it reads.
- Sources: TS, V. Priority: planned.

## Caching

### <a name="dat-11"></a>DAT-11 What is costly to read is prepared once
What is costly to read, such as views composited from tiles or features from a frozen backbone, is prepared once and stored, so a run whose store is complete decodes no image.
- Work shared by the folds of a cross-validation, or by several runs, is prepared once, and an interrupted preparation resumes where it stopped.
- A result whose writing was cut short counts as missing, and is prepared again.
- Guarantees [INV-09](../invariants.md#inv-09).
- Sources: TS, HM. Priority: v1.

### <a name="dat-35"></a>DAT-35 Features extracted once are those of the model
The features stored for a frozen backbone ([DAT-11](#dat-11)) are the ones it gives inside the model for the same images, up to the rounding of the precision they are computed in.
- The images are resized, prepared and normalised as in training ([DAT-24](#dat-24), [DAT-32](#dat-32), [TRN-03](training.md#trn-03)), and the backbone stays as it was loaded ([INV-12](../invariants.md#inv-12)).
- Where half precision is faster it is used, and the precision counts among the settings of the store ([INV-09](../invariants.md#inv-09)).
- They hold no label, so one extraction serves every task and every labelling of the same images.
- How many images the backbone reads at once is a setting of its own, since the batch size of the training counts groups.
- Guarantees [INV-12](../invariants.md#inv-12).
- Sources: TS, HM. Priority: v1.

### <a name="dat-12"></a>DAT-12 A dataset declared frozen is checked by its folders alone
The user can declare a dataset frozen, and checking its stored results then looks at the folders of its groups instead of their files, a choice the run records.
- On slow storage, such as a network share, the check then costs one lookup per group instead of one per file.
- A file added, removed or renamed is still detected, and a file rewritten in place is not.
- Sources: V. Priority: v1.

## Loading speed

### <a name="dat-55"></a>DAT-55 Loading keeps up with the model
A run loads its samples fast enough that the graphics card does not wait for them, with nothing for the user to set.
- The run gives the share of its time the card spent waiting for samples ([TRN-14](training.md#trn-14)), and above one tenth it says what would lower it.
- How many processes load follows what the model takes and what one process gives, never the number of processors alone. On a Ryzen 5 3600 under Windows, where importing the libraries takes 7 seconds, the first batch comes after 12 seconds with 2 loading processes, 43 with 6 and 76 with 12. Two of them already give 1,013 images a second, from JPEG files of 320 pixels resized to 224, when a ConvNeXt-Tiny takes about 250 to train on an RTX 3060 and 840 to predict.
- On the same machine, a ConvNeXt-Tiny fed by 2 loading processes trains as fast as from the memory of the card, 262 to 299 images a second against 245 to 278 over two rounds, and fed by none it reaches 63 to 74% of that.
- The loading processes start once, and serve every epoch and every fold of the run.
- A rehearsal ([TRN-06](training.md#trn-06)) starts none, and neither does a dataset that already sits in memory, nor a run that their start would lengthen more than they save.
- Pixels cross to the card as the whole numbers their file holds, and are scaled there: from 2 to 12 processes, that gives 1.6 to 2.4 times as many images a second as scaling them before.
- Memory locked for faster copies to the card stays off: it gives 3 to 4% more images a second, and filled the memory of a machine on large datasets.
- What only predicts has a batch size of its own, since it keeps no gradient.
- Features stored for a frozen backbone ([DAT-35](#dat-35)) stay in memory within a budget the user sets, read by no loading process, and the folds of a run share them.
- Checked on the heavy tier by training a ConvNeXt-Tiny from files, which must reach nine tenths of the images a second it reaches from the memory of the card.
- Sources: TS, HM. Priority: v1.

### <a name="dat-56"></a>DAT-56 Images are decoded on the graphics card
Images in a format the graphics card decodes, such as JPEG, are decoded there whenever a run that trains on the card starts no loading process ([DAT-55](#dat-55)), and in any run that asks for it.
- A run on a processor alone, such as a rehearsal ([TRN-06](training.md#trn-06)), decodes them in its own process.
- On an RTX 3060, it gives 1,076 images a second from its first batch on, against 351 for one core of a Ryzen 5 3600, and against the 12 seconds two loading processes take to start.
- It takes little from the model: a ConvNeXt-Tiny fed this way trains on 240 to 252 images a second, 91 to 98% of what it reaches from the memory of the card, where one core without any loading process gives 63 to 74%.
- Two loading processes still feed a long training faster, which is why they stay the default there.
- It serves some formats only.
- Sources: V, L. Priority: v1.

## Checks before training

### <a name="dat-25"></a>DAT-25 Two groups of the same name stop the run
Two folders that carry the same group name, such as one name under two classes, stop with an error giving both places, until the user says whether they are one group or two.
- Read as two, a patient found in two classes ends on both sides of a split ([INV-02](../invariants.md#inv-02)); read as one, two unrelated slides share their score and their stored results.
- Applies the "Never guess" principle of [VISION.md](../../VISION.md#never-guess).
- Sources: V. Priority: v1.

### <a name="dat-26"></a>DAT-26 A group that yields no sample is reported
A group that yields no sample, such as a slide whose tiles are missing or cover too little of every view, is named in a notice with the reason, and in the record of the run.
- A group the user leaves out, such as a slide whose diagnosis is uncertain, is listed the same way.
- Without that notice it is missing from the scores unseen, and two runs meant for the same slides are scored on different ones.
- Sources: HM, V. Priority: v1.

### <a name="dat-42"></a>DAT-42 The same image under two names is reported
Two samples or two groups that hold the same image under different names, such as a slide downloaded twice, are named before any training.
- One may train the model that the other then tests: 3.3% of the test images of CIFAR-10 and 10% of those of CIFAR-100 have a duplicate among the training images ([Barz and Denzler, 2020](https://doi.org/10.3390/jimaging6060041)).
- Exact copies are found by default, and images that only look alike on request.
- Sources: HM, L. Priority: planned.

### <a name="dat-54"></a>DAT-54 A source that tells the label is reported
When a category the user declared, such as the centre or the scanner of each sample ([EVA-20](evaluation.md#eva-20)), tells the label by itself, the run says so before any training.
- A model can then learn the source instead of the subject. On chest radiographs of two hospitals where pneumonia marked 34.2% and 1.2% of the images, sorting by hospital alone reached an area under the ROC curve of 0.861 ([Zech et al., 2018](https://doi.org/10.1371/journal.pmed.1002683)).
- The source shows in the image itself: the centre that sent a slide of TCGA is recognised from it, the usual corrections of colour applied ([Howard et al., 2021](https://doi.org/10.1038/s41467-021-24698-1)).
- For each category, the run gives the score of a rule that reads the category alone, beside the one of the rule that reads nothing ([EVA-27](evaluation.md#eva-27)).
- A category whose every value holds a single class is named first, since nothing then tells the subject from the source.
- It reads the labels and the metadata alone ([DAT-04](#dat-04)), so it decodes no image.
- The message gives the two ways on: folds that keep each source whole ([SPL-02](splitting.md#spl-02)), and the errors read source by source ([EVA-20](evaluation.md#eva-20)).
- Sources: L. Priority: v1.

### <a name="dat-27"></a>DAT-27 Samples can be looked at before training
Before training, the user can get a sheet of samples exactly as the model will read them, each with its label, its position and the annotated zones it crosses.
- A wrong scale, a swapped label or a shifted annotation shows there in seconds, before hours of training.
- The sheet shows as many samples of each class.
- A sample that cannot be read takes its place on the sheet with its error, instead of going missing.
- With an augmentation on, a few training images are also shown through each change alone, then through several draws of all of them, their target moved with them ([DAT-28](#dat-28)).
- A run that trains with an augmentation keeps that sheet with its results.
- Sources: TS. Priority: v1.

