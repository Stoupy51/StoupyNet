
# 🏋️ Training

[Spec](../README.md) / Features / Training

Fitting a [model](../glossary.md#model): backbones, objectives, optimisers, schedules, numerical precision, which parts train when, checkpoints and resuming.
IDs: `TRN`.

## Backbones

### <a name="trn-01"></a>TRN-01 A backbone goes by one name
The user picks the [backbone](../glossary.md#backbone) of a model by one name, the same in the code, on the command line, in the record of a [run](../glossary.md#run) and in the list a search goes through.
- It names a model published by timm or on the Hugging Face Hub, a checkpoint file, or one of the user's runs.
- An unknown name stops with an error that gives the closest known ones, and every name StoupyNet offers loads.
- The names can be searched, each with its size, its licence ([TRN-04](#trn-04)) and what it reads ([TRN-03](#trn-03)).
- Random weights can be asked for instead of the published ones, to train the same architecture from scratch; asking for them with a checkpoint or a run, which stand for trained weights, stops with an error.
- A short name can stand for several published weights, so the run records the exact ones it got, which another version of the library may change.
- A run that names none takes ConvNeXt-Tiny, which [Goldblum et al., 2023](https://arxiv.org/abs/2310.19909) rank first under 30 million parameters and whose licence allows every use, and its summary says so. The first run of an [experiment](../glossary.md#experiment) that takes it also asks whether others were tried, and gives the command that compares several ([SRH-03](search.md#srh-03)).
- Sources: TS, HM. Priority: v1.

### <a name="trn-02"></a>TRN-02 A trained backbone starts another model
The backbone of a model the user trained starts another one, named by its run or its checkpoint file ([TRN-01](#trn-01)).
- Its architecture is read from the record of the run that trained it, even when that run started from another one, and is never guessed from the weights.
- The published weights it replaces are not downloaded.
- A checkpoint that records no architecture, or holds no backbone, stops with an error saying which.
- The groups it saw count as seen by the new model ([INV-07](../invariants.md#inv-07)).
- Guarantees [INV-07](../invariants.md#inv-07).
- Sources: TS. Priority: v1.

### <a name="trn-03"></a>TRN-03 A backbone states what it reads
A backbone states the size, the channels and the normalisation of the images it was trained on, and StoupyNet prepares the images to match with nothing for the user to give.
- The width of what it outputs is measured, since some models announce another one than they give, and measuring it leaves the model as it was ([INV-12](../invariants.md#inv-12)).
- A size it cannot read stops with an error that gives the sizes it can.
- Images that hold another number of channels, such as one stain alone or several markers, can still start from its weights, and the run says how its first layer was adapted.
- A backbone trained on slides also states their resolution, and a run whose [views](../glossary.md#view) have another one says so ([DAT-13](data.md#dat-13)).
- A model the user built states none of this, so the run stops until the user does, instead of taking the normalisation of ImageNet for granted.
- Guarantees [INV-12](../invariants.md#inv-12).
- Sources: TS, HM, V. Priority: v1.

### <a name="trn-04"></a>TRN-04 Pretrained weights state their licence
Pretrained weights state their licence and what it allows, where the user picks them and in the record of every run that starts from them.
- A licence can reach further than the weights: that of [UNI](https://huggingface.co/MahmoodLab/UNI) forbids the commercial use of a model trained on its outputs.
- A model trained from them thus states that licence too, however many runs stand between the two ([TRN-02](#trn-02)).
- Weights given only after an agreement stop with an error that gives the steps to get them.
- Sources: TS, V. Priority: v1.

### <a name="trn-05"></a>TRN-05 The user adds a backbone of their own
A model the user wrote, or takes from another library, becomes a backbone with a name, used everywhere the built-in ones are ([TRN-01](#trn-01)).
- It takes one function, which builds the model and states what it reads ([TRN-03](#trn-03)).
- It goes through the same tests as the built-in ones, without the user writing any ([TESTING.md](../../TESTING.md#kinds-of-tests)).
- A model already built is accepted as it is, and the run then says that its record alone cannot build it again.
- Sources: TS, V. Priority: v1.

### <a name="trn-34"></a>TRN-34 A backbone learns first from images without labels
The user trains a backbone on their own images without any label, and it then starts a model like any other ([TRN-02](#trn-02)).
- On pathology images, a backbone trained this way on images of the field scores above one trained on ImageNet, with few labels too ([Kang et al., 2023](https://arxiv.org/abs/2212.04690)).
- The groups it read count as seen by every model it starts ([INV-07](../invariants.md#inv-07)), so a test group among them is named.
- Sources: L. Priority: planned.

## Networks

### <a name="trn-19"></a>TRN-19 The user trains a network of their own
A network the user wrote in PyTorch trains with all that a built-in one gets: the folds, the metrics, the figures, the record and the command line.
- The network alone is enough when it gives one output per class. Another one comes with a function that turns its output into predictions.
- The user replaces its loss, its training step or its whole loop, one without the others.
- An output that does not match the [task](../glossary.md#task) stops with an error that gives the shape expected and the one found, before any training.
- Sources: TS, HM, V. Priority: v1.

### <a name="trn-37"></a>TRN-37 What a run builds is handed over to the libraries underneath
The user takes what StoupyNet builds for a run, such as its model, its data and its recipe, as the objects PyTorch and Lightning know, and trains with them directly.
- Nothing has to be converted or wrapped on the way.
- From there on, what a run guarantees is the user's to keep, which [UC-14](../use-cases.md#uc-14) lists.
- Sources: V. Priority: v1.

### <a name="trn-23"></a>TRN-23 A model outlines each object of a kind
From the outlines of the [objects](../glossary.md#object) of one kind ([DAT-21](data.md#dat-21)), such as every mitosis on a slide, a model learns to outline each of them, starting from a published network ([TRN-01](#trn-01)).
- When the user names none, it starts from [HoVer-Net](https://arxiv.org/abs/1812.06499), with weights whose licence allows every use ([CoNSeP](https://tia-toolbox.readthedocs.io/en/stable/pretrained.html), Apache 2.0). The other published ones can be named, each with its licence ([TRN-04](#trn-04)).
- A network trained on several kinds of cells is reduced to one of them, so it starts from what it already calls that kind.
- How the outputs become objects belongs to the network, so one that works another way, such as [Cellpose](https://doi.org/10.1038/s41592-020-01018-x), is added with nothing else to change ([TRN-19](#trn-19)).
- When a network predicts only the centre of what it reads, each view answers for that centre alone, and an overlap too small for the centres to cover the image stops with an error that gives the smallest one that does ([DAT-14](data.md#dat-14)).
- The epochs of the training are scored on the pixels, which costs little, and the objects are counted when a split is evaluated ([EVA-12](evaluation.md#eva-12)). The folds agree on their number of epochs as for any other task ([TRN-07](#trn-07)).
- Task: instance segmentation.
- Sources: TS, HM. Priority: v1.

### <a name="trn-24"></a>TRN-24 One model outlines several kinds of objects
A model outlines objects of several kinds at once and says the kind of each, such as tumour cells and immune cells.
- An object whose kind nobody gave teaches the model that something is there, and nothing about its kind.
- Task: instance segmentation.
- Sources: HM. Priority: planned.

## Learning from whole groups

### <a name="trn-20"></a>TRN-20 A label given to a whole group trains a model
When only a [group](../glossary.md#group) has a [label](../glossary.md#label), such as a slide diagnosed as a whole, a model reads all the images of the group together and learns from that label.
- Giving each image the label of its group instead would teach the model that images which show nothing of the diagnosis show it.
- A frozen [backbone](../glossary.md#backbone) turns each image into features once ([DAT-35](data.md#dat-35)), and only the small network that joins them into one answer trains.
- A backbone too large to train on a few dozen groups still serves, and a change of rate, of network or of folds costs only the training of that small network.
- An [augmentation](../glossary.md#augmentation) cannot change features computed once, so a run asked for one says so before it trains.
- Task: multiple instance learning.
- Sources: TS, HM. Priority: v1.

### <a name="trn-21"></a>TRN-21 How the images of a group become one answer is chosen by name
The user picks by name how the images of a group are joined into one answer: their plain average, their maximum, or a weight the model learns for each image, with or without a gate that can silence one.
- The user adds one of their own as they add a backbone ([TRN-05](#trn-05)), and an unknown name stops with an error that lists the known ones.
- Learned weights suit an answer that a few images carry, such as a small tumour on a large slide ([Ilse et al., 2018](https://arxiv.org/abs/1802.04712)), and the plain average suits evidence spread over the whole group.
- No transformer that relates the images to one another is built in: averaged over 8 groups of public tasks, it comes 2.7 points behind learned weights ([Shao et al., 2025](https://arxiv.org/abs/2506.09022)).
- Every one reads a group of any size, since an evaluation reads all its images ([DAT-10](data.md#dat-10)), and only one that takes their order for a neighbourhood depends on that order ([DAT-06](data.md#dat-06)).
- Task: multiple instance learning.
- Sources: TS, HM, L. Priority: v1.

### <a name="trn-22"></a>TRN-22 Learned weights are compared with the plain average
A model that learns a weight for each image reports, beside its score, the score of the plain average of the same images, trained on the same folds.
- It costs little, since the features are already stored ([DAT-35](data.md#dat-35)) and the average trains in seconds.
- Over the features of one pathology model, averaged over 8 groups of public tasks, the plain average comes half a point behind learned weights and two points ahead of a transformer ([Shao et al., 2025](https://arxiv.org/abs/2506.09022)).
- When both score alike, the weights add nothing to the answer, and the simpler model is the safer choice.
- Task: multiple instance learning.
- Sources: L. Priority: v1.

## Which epoch is kept

### <a name="trn-07"></a>TRN-07 The folds agree on one number of epochs
> [!IMPORTANT]
> Without a validation split, every [fold](../glossary.md#fold) trains for the whole budget of epochs, one number of epochs is read from all their validation losses together, and the final model trains for that number on the whole training split.
- Each fold is scored, kept and used at that same epoch, never at its own best one, which the samples that score it would have chosen. On 40 simulated groups that hold no signal, leave-one-out gives an area under the ROC curve of 0.87 when each fold keeps its own best epoch, and 0.51 when all share one.
- The mean of the folds decides, or their median at the user's choice, which one odd fold moves less.
- When several epochs score about the same, the run takes the middle one rather than the lowest point of a noisy curve.
- The learning rate of the final model follows the schedule of the whole budget, as in the folds, so an epoch means the same in both.
- The final model reads more samples than a fold, so its epochs hold more steps. No rule says which of the two numbers to keep ([Goodfellow et al., 2016](https://www.deeplearningbook.org/contents/regularization.html), section 7.8), and the run keeps the number of epochs.
- A figure shows the loss of each fold along the epochs, their mean and the epoch chosen.
- The run says when the folds disagree on where to stop, and when they stop at the last epoch of the budget, which a longer one may improve.
- The user can set the number of epochs instead, and every fold and the final model then train for all of it.
- Guarantees [INV-04](../invariants.md#inv-04), [INV-14](../invariants.md#inv-14) and [INV-15](../invariants.md#inv-15).
- Sources: TS, HM. Priority: v1. Key behaviour.

### <a name="trn-08"></a>TRN-08 With a validation split, the best epoch is kept
> [!IMPORTANT]
> With a validation split, the model a run keeps is the one of the epoch whose validation loss is the lowest, rather than the last one.
- An epoch of the warm-up ([TRN-10](#trn-10)) is never kept, so a warm-up as long as the training, which leaves no epoch to keep, stops with an error before any training.
- Folds asked for besides a validation split only report their scores, and the run says so, since that split takes samples away from every fit.
- Without a validation split nor folds, the last epoch is kept, and the run says that no score chose it.
- The record gives the epoch kept and what chose it: the validation split, the folds, the user or the end of the budget.
- Guarantees [INV-14](../invariants.md#inv-14).
- Sources: TS. Priority: v1. Key behaviour.

## What trains, and how

### <a name="trn-09"></a>TRN-09 The user says when the pretrained part trains
The pretrained part of a [model](../glossary.md#model) trains from the first epoch, from a later one, or never, as the user says.
- Starting later lets the new part learn alone first, since a new part still random distorts the pretrained features: on data from other sources than the training ones, this order does 10% better on average than training everything at once ([Kumar et al., 2022](https://arxiv.org/abs/2202.10054)).
- A part that never trains stays exactly as it was loaded, and the features it gives are computed once ([DAT-35](data.md#dat-35)).
- Over a part that never trains, the new one holds two layers instead of one, which the summary of the run says. On a frozen ResNet-50 and two sets of medical images, two layers score as well as one or slightly better, from 50 to 1,000 training images.
- The summary also gives the number of weights that train and of those that stay frozen.
- Guarantees [INV-12](../invariants.md#inv-12).
- Sources: TS, HM, L. Priority: v1.

### <a name="trn-10"></a>TRN-10 A recipe comes whole, and each part of it can be replaced
A run that names no recipe trains with a complete one, and the user replaces any part of it: the loss, the optimiser, the learning rate with its warm-up and its descent, the weight decay, the size of a batch.
- An optimiser or a loss goes by its name in timm or PyTorch, or is a function of the user's.
- An unknown name, or a value that cannot work, stops with an error before any training.
- The default recipe follows the way the model trains: the whole pretrained network, a new part alone over a frozen one, or a network that starts from random weights. A rate that suits the first starves the second: over a frozen ResNet-50 and 200 images of skin lesions, 25 epochs at 0.00001 answer the most frequent class every time, and at 0.0001 the area under the ROC curve goes from 0.68 to 0.78.
- When the images of a group are joined into one answer ([TRN-20](#trn-20)), the rate also follows the width of the network that joins them: on 40 simulated groups, a narrow one learned best at a rate ten times that of a wide one.
- The summary and the record of the run give the whole recipe, the parts nobody chose included.
- Sources: TS, HM. Priority: v1.

### <a name="trn-11"></a>TRN-11 The layers nearest the input can train more slowly
The user can have each layer of a pretrained [backbone](../glossary.md#backbone) train more slowly than the one above it by a factor they choose, since the first layers hold the most general features.
- The new part keeps the full rate.
- It works for every backbone StoupyNet offers. One whose layers have no known order trains at a single rate, and the run says so.
- The summary gives the lowest and the highest rate, since a small factor freezes the first layers of a deep backbone: 0.1 per layer divides the rate of the first of twelve by a hundred billion.
- Sources: TS, HM, L ([Howard and Ruder, 2018](https://arxiv.org/abs/1801.06146)). Priority: v1.

### <a name="trn-12"></a>TRN-12 A batch can exceed what the memory holds
The user can ask for a batch larger than the memory holds, and the run adds up the gradients of smaller ones before each step.
- A [bag](../glossary.md#bag) read whole fills a batch alone, so this is the only way to learn from several at once.
- The run records the size of the batch behind each step.
- A layer that normalises over the batch still sees the smaller ones, and the summary says so when the model holds one that trains.
- Sources: TS. Priority: v1.

### <a name="trn-13"></a>TRN-13 A training is followed while it goes on
The loss and the metrics of the training and validation splits are recorded at every epoch, and the user reads their curves while the run goes on.
- A loss that adds several terms, such as the one of a segmentation, is recorded term by term, beside their sum.
- The loss of a split is the one the model trains with, averaged over all its samples, whatever the size of its batches.
- The curve of the training split is read on the images the model learns from, varied at random ([DAT-28](data.md#dat-28)), so it can stay below the one of the validation split. The final score of that split is read without any variation ([INV-11](../invariants.md#inv-11)).
- The user can space these readings out, to go faster.
- Sources: TS. Priority: v1.

### <a name="trn-14"></a>TRN-14 A run uses the hardware it finds
A run takes the graphics card when the machine has one and the processor otherwise, with the numerical precision that suits it, without the user naming either.
- A device the user names and the machine lacks stops with an error listing those it has.
- A run that asks for several graphics cards stops with an error ([TRN-25](#trn-25)).
- A run that lacks memory on the card says how much of it other programs hold, since the card of a shared machine is seldom empty.
- A machine whose graphics card the installed PyTorch cannot use, as after a plain installation on Windows, says so with the command that fixes it, instead of training slowly without a word.
- Reduced precision comes by default on a card that supports it, since it cuts the memory a network takes by nearly half ([Micikevicius et al., 2018](https://arxiv.org/abs/1710.03740)), and the user can refuse it.
- The network can be compiled first, which pays off on a long training, and never changes what is learned beyond rounding.
- The run records the device and the precision it used, then the load and the memory of the device along the way, which show when it waits for the data.
- Sources: TS, HM, L. Priority: v1.

### <a name="trn-25"></a>TRN-25 A run spreads over several graphics cards
A run trains and evaluates on several graphics cards, and every sample still counts once in each score.
- Spread without care, an evaluation reads some samples twice to fill its last batches ([Lightning](https://lightning.ai/docs/pytorch/stable/common/evaluation_intermediate.html)), which moves the scores and their intervals without any error.
- Sources: L. Priority: planned.

### <a name="trn-36"></a>TRN-36 A run uses a graphics card of Apple or AMD
A run takes the graphics card of an Apple computer, or one of AMD, as it takes one of NVIDIA ([TRN-14](#trn-14)).
- Until then, a machine without a card of NVIDIA trains on its processor, and the run says so.
- Sources: V. Priority: planned.

### <a name="trn-35"></a>TRN-35 A run is sent to a computing cluster
StoupyNet sends a run to the scheduler of a computing cluster and follows it there.
- Out of the scope, since a scheduler launches a run as it is: a run is a plain program or a command ([XC-18](../cross-cutting.md#xc-18), [XC-08](../cross-cutting.md#xc-08)), runs launched together stay apart ([TRK-05](tracking.md#trk-05)), and one the scheduler stopped goes on when it is launched again ([TRN-15](#trn-15)).
- Sources: L. Priority: out.

## Interruptions and failures

### <a name="trn-15"></a>TRN-15 An interrupted run continues where it stopped
> [!IMPORTANT]
> A run launched again after an interruption continues from the last epoch it saved, and gives the model it would have given without any interruption.
- Every epoch is saved, for less than 1 % of the time of the training: it only waits for a copy in memory, 0.04 second for the default backbone and 0.4 for a ViT-Large (measured on a server), and goes on while the disk is written. Epochs too short for that are saved less often.
- Only the last one is kept on the disk, where it takes three times the size of the model.
- The folds already trained are kept, and so are their scores.
- Other settings make another run, which starts from its first epoch. Those that cannot change the result, such as the number of loading processes, do not count.
- Data or code that changed since stops with an error naming what did, instead of mixing two models in one result ([INV-09](../invariants.md#inv-09)), and the user puts it back or starts another run.
- A step that runs out of memory interrupts the run the same way, so a new attempt keeps the epochs already trained and the learning rate where it was.
- A finished run is never continued: launching it again starts another one.
- A run still going is never continued by a second one, which says so and starts apart.
- Guarantees [INV-09](../invariants.md#inv-09).
- Sources: TS, HM. Priority: v1. Key behaviour.

### <a name="trn-16"></a>TRN-16 A training that diverges stops at once
A loss or a weight that stops being a finite number ends the training at that epoch, with an error that names the epoch and the usual causes.
- The model is neither kept nor scored.
- In a cross-validation, the folds already trained are kept, and the error names the one that diverged.
- Guarantees [INV-14](../invariants.md#inv-14).
- Sources: TS. Priority: v1.

### <a name="trn-17"></a>TRN-17 The same seed gives the same run
On one machine, two runs with the same settings and the same seed train the same model and give the same scores.
- A run always has a seed, recorded with it. It is the same one every time the user gives none, so the same command gives the same result.
- The seed of the training is separate from the one of the splits and the folds ([SPL-04](splitting.md#spl-04)), so the same data can be trained on again with another seed, which tells how much of a score is luck.
- Another machine or another version of the libraries can give other digits ([PyTorch](https://docs.pytorch.org/docs/stable/notes/randomness.html)), and the record says which ones the run had ([TRK-06](tracking.md#trk-06)).
- On a graphics card too, by default, for 8 to 9 % more training time, measured on ConvNeXt-Tiny and HoVer-Net with an RTX 3060. The user can turn this off.
- An operation that has no repeatable version there runs all the same, and a warning names it, since two runs may then differ.
- No search for the fastest convolutions runs by default: on ConvNeXt-Tiny, it gave other digits at each launch and saved no time.
- Sources: TS, HM, L. Priority: v1.

### <a name="trn-18"></a>TRN-18 A run says how long it will take
While a run goes on, one bar gives the time left for the whole of it, folds, final model and evaluation included, beside the latest losses.
- Outside a terminal, such as in a log file, it becomes a line from time to time.
- Sources: TS. Priority: v1.

### <a name="trn-33"></a>TRN-33 A run fits in a time the user gives
The user gives a run the time it may take, and the run trains as well as it can within it.
- It says before training what it shortens, such as the number of epochs, and drops neither a fold nor a check of its protocol to fit ([SPL-14](splitting.md#spl-14)).
- The same command then trains another model on a faster machine, which the record says ([TRK-06](tracking.md#trk-06)).
- AutoGluon trains its models within such a limit ([documentation](https://auto.gluon.ai/stable/api/autogluon.tabular.TabularPredictor.fit.html)).
- Sources: L. Priority: planned.

## Rehearsal

### <a name="trn-06"></a>TRN-06 A whole run is rehearsed in seconds
Before a long run, the user rehearses all of it in seconds, from reading the data to the last report, on a few samples and with a model small enough for a CPU.
- It goes through the same steps and settings as the run itself, so a wrong label or a report that fails shows before hours of training.
- It keeps enough groups of each class for the folds of the run, so the protocol it rehearses is the one the run follows ([SPL-13](splitting.md#spl-13)).
- It downloads nothing.
- Its scores mean nothing, so it is marked as a rehearsal, and no comparison or search reads it.
- [Lightning](https://lightning.ai/docs/pytorch/stable/debug/debugging_basic.html) runs a few batches of each stage the same way, but records and saves nothing, so what fails there goes unseen.
- Sources: TS, L. Priority: v1.

## Tables

### <a name="trn-26"></a>TRN-26 A table trains a published network
A run on a table that names no network trains a perceptron with the published settings of RealMLP, the preparation of its columns included ([Holzmüller et al., 2024](https://arxiv.org/abs/2407.04491)).
- The network is written in StoupyNet, since the package of its authors does not load with the latest PyTorch (pytabkit 1.8.0 with PyTorch 2.16.0), and a heavy test compares the two on one table, as for a published augmentation ([DAT-30](data.md#dat-30)).
- Its settings were tuned on tables of 1,000 to 500,000 rows, and the summary says when a table is smaller.
- A network whose weights forbid some uses, such as TabPFN, goes by its name with its licence ([TRN-04](#trn-04)), never by default.
- Modality: table.
- Sources: L. Priority: v1.

### <a name="trn-27"></a>TRN-27 Simple models train beside the network of a table
Beside each score on a table stand the scores of a linear model and of boosted trees, trained on the same folds.
- They answer the reader who asks whether a network is needed at all: trees stay strong on tables ([TabArena](https://arxiv.org/abs/2506.16791)), and a linear model matches learned ones on many clinical tables ([Christodoulou et al., 2019](https://doi.org/10.1016/j.jclinepi.2019.02.004)).
- Both come from scikit-learn, installed with the tables on request, and take about a second for the first and two for the second where the network takes minutes.
- Their own stopping rule, which draws rows without the groups, is turned off ([INV-18](../invariants.md#inv-18)).
- The run keeps their scores and their predictions, never the models: a model that is not a network is scored through its predictions ([EVA-14](evaluation.md#eva-14)).
- Guarantees [INV-18](../invariants.md#inv-18).
- Modality: table.
- Sources: L. Priority: v1.

## Volumes

### <a name="trn-28"></a>TRN-28 A volume is segmented by a network of StoupyNet's own
A run that segments volumes and names no network trains a residual U-Net from random weights, under a name of its own that cites nnU-Net and lists where it departs from it ([Isensee et al., 2021](https://doi.org/10.1038/s41592-020-01008-z), [2024](https://arxiv.org/abs/2404.09556)).
- It is written in StoupyNet, since the usual library of such networks does not load with the latest PyTorch (MONAI 1.6.2 with PyTorch 2.16.0).
- What it sets from the data is learned on the training side alone ([INV-18](../invariants.md#inv-18)), and nothing follows from the machine, so one call trains the same network on two computers.
- No augmentation is on by default ([DAT-28](data.md#dat-28)): the summary names the setting drawn from nnU-Net, which one word turns on, without its mirror, since a flip can swap left and right under a label that tells them apart.
- Its use case states how long it trains, and no score of nnU-Net is promised: the reference trains 1,000 epochs of 250 steps for each fold. The predictions of nnU-Net are scored with the protocol of StoupyNet ([EVA-14](evaluation.md#eva-14)).
- Guarantees [INV-18](../invariants.md#inv-18).
- Task: segmentation.
- Sources: L. Priority: v1.

### <a name="trn-29"></a>TRN-29 A volume is classified
A run that classifies volumes and names no network reads the slices of each volume together as a group ([TRN-20](#trn-20)), through a frozen pretrained backbone, and joins them by their mean. A network of three dimensions is one name away.
- Measured on the six sets of volumes of [MedMNIST](https://arxiv.org/abs/2110.14795) at 64 voxels a side, with their published splits, three seeds and an RTX 3060: the slices reach a mean area under the ROC curve of 0.858, in 2 minutes and under 0.7 GB of graphics memory. A ResNet-18 of three dimensions reaches 0.885 from random weights and 0.883 from weights learned on videos, in about ten times as long and 4.5 GB.
- The network of three dimensions leads on five sets, by 1.5 to 7 points, and the summary of a run says so with the name that turns it on. On the sixth, the weights learned on videos read 0.66 against 0.76 for the slices.
- Under the protocol of a run that sets nothing ([SPL-13](splitting.md#spl-13)), the features of the slices are extracted once for the five folds and the final model ([DAT-35](data.md#dat-35)), while a network of three dimensions trains six times.
- The mean rather than a weight learned for each slice, which reads 0.859 on the same sets and is one name away ([TRN-21](#trn-21)).
- A slice that shows nothing is left out, as the empty parts of a large image are ([DAT-39](data.md#dat-39)): it gives the same features in every volume, and a learned weight then settles on it, which brought the area under the ROC curve of one set to 0.5.
- Read as a group, the slices say which ones made the answer ([INT-01](interpretation.md#int-01)), but lose their order.
- Task: classification.
- Sources: L. Priority: v1.

## Tasks that wait

### <a name="trn-30"></a>TRN-30 The time to an event
A model predicts the time left before an event, from data where some subjects left before it happened.
- Until then, the documentation of the regression says that such a time is not a value to regress.
- Sources: V. Priority: planned.

### <a name="trn-31"></a>TRN-31 Several targets at once
A model predicts several targets of one sample at once.
- Sources: V. Priority: planned.

### <a name="trn-32"></a>TRN-32 Objects found as boxes
A model finds the objects of an image as boxes, each with its kind.
- A model that outlines objects ([TRN-23](#trn-23)) already gives the box of each.
- Sources: V. Priority: planned.

