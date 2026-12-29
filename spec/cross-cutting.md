
# ⚙️ Cross-cutting requirements

[Spec](README.md) / Cross-cutting

Requirements on the framework as a whole: ergonomics, performance, platforms, safety, typing, tests, documentation, dependencies and licenses.
Each one gives a number or a check wherever one exists.
IDs: `XC`.

## Documentation

### <a name="xc-01"></a>XC-01 Key behaviours stand out
Anything that significantly changes what a [run](glossary.md#run) does is documented with a strong visual marker, and listed in a category of its own, apart from ordinary settings.
- A default that decides when training stops is a [key behaviour](glossary.md#key-behaviour); the value of a learning rate is an ordinary setting.
- The documentation shows each key behaviour in a highlighted callout wherever it appears, and gathers them all on one page.
- Checked by requiring a callout and an entry on that page for every item of the spec marked as a key behaviour.
- Sources: V. Priority: v1.

### <a name="xc-10"></a>XC-10 The documentation is checked like the code
Every link, image, name and example of the documentation is checked automatically, so that no page shows code that fails.
- The examples run among the light tests ([XC-02](#xc-02)), on small data.
- A page that no other page leads to is reported.
- Sources: TS, V. Priority: v1.

### <a name="xc-19"></a>XC-19 One page explains every choice that keeps a result fair
One page of the documentation gathers every choice StoupyNet makes to keep a result fair: the bias it avoids, the evidence behind it, what it costs and how to change it.
- Folds that keep a patient whole ([SPL-02](features/splitting.md#spl-02)), a leave-one-out that keeps its classes balanced ([SPL-01](features/splitting.md#spl-01)) and the corrected score of the best trial ([SRH-07](features/search.md#srh-07)) each have their entry there.
- An entry opens on what goes wrong without the choice, with an example in figures, so that someone who is no statistician sees why it matters.
- The summary of a run names the choices it applied, each with a link to its entry.
- Checked by requiring an entry for every [invariant](invariants.md) and for every key behaviour that protects a score.
- Sources: V. Priority: v1.

### <a name="xc-27"></a>XC-27 Every concept has its page, with a diagram
Every term of the [glossary](glossary.md) has one page of the documentation, which opens on a diagram and links to the pages of what it relies on.
- A question has one place to look: no two pages explain the same concept.
- The documentation is written in English alone.
- Checked by requiring a page and a diagram for every term of the glossary, and by the links of [XC-10](#xc-10).
- Sources: V. Priority: v1.

## Ergonomics

### <a name="xc-06"></a>XC-06 Importing StoupyNet changes nothing around it
Importing StoupyNet leaves the user's program and the other libraries as they were: the style of their figures, their warnings, their logs and the environment.
- What a run has to set, such as the style of its own figures, holds for what StoupyNet does and stops with it.
- Checked by comparing these settings before and after the import.
- Sources: TS. Priority: v1.

### <a name="xc-07"></a>XC-07 A wrong setting stops the run at once
Every setting the user gives is checked before any data is read, and one the run cannot use stops it with its name, the value found and the values it takes.
- Its name, its type, its range and, when it is a choice, its value are all checked, and the closest existing name is suggested.
- That holds wherever the setting comes from: a program, an assignment in a notebook, the command line, a file or the record of another run.
- A setting that the run will not read, because of its [task](glossary.md#task), its data or another setting, is reported, so that nobody believes it acted.
- Many programs find such errors only when they need the setting ([Xu et al., 2016](https://www.usenix.org/conference/osdi16/technical-sessions/presentation/xu)), which here can be after hours of training, or never.
- Checked by giving each setting a wrong value, which must be refused.
- Sources: TS, V, L. Priority: v1.

### <a name="xc-08"></a>XC-08 A program has its command line without writing one
A program that trains a [model](glossary.md#model) takes any setting of its run from the command line, and its user writes no parser.
- Each setting has there the name, the default and the check it has in Python ([XC-07](#xc-07)), the defaults of the project included ([XC-09](#xc-09)).
- The help says what each setting does and its default, for the settings that the task and the model read, and for no other.
- One program trains, evaluates, predicts and searches, each named by a word of its command.
- A [dataset](glossary.md#dataset) that StoupyNet recognises by itself ([DAT-01](features/data.md#dat-01)) is trained on from a terminal by one command, with no program at all.
- A command whose run failed ends with a failure status, so that a script or a scheduler that launched it stops too.
- Sources: TS, HM, V. Priority: v1.

### <a name="xc-09"></a>XC-09 A project states its defaults once
The settings that a project always changes, such as its folders, its [experiment](glossary.md#experiment), its recipe or its test set, are stated once and hold in all its programs, notebooks, commands and searches.
- A value given for one run wins over the one of the project, which wins over the one of StoupyNet.
- The folders of the data, of the results and of the stored files all follow from a single one, and each can be set on its own, such as stored files on a faster disk.
- They hold whatever the order of the imports.
- Checked by stating one default for a project, which a program, a command and a search must all read.
- Sources: TS, HM. Priority: v1.

### <a name="xc-20"></a>XC-20 A setting is declared once, with its type
Each setting is declared once, in Python, with its type, its default and what it does, and the command line, its help, the checks and the record of a run all follow from that declaration.
- The user gives the settings in typed structures of Python, such as dataclasses, so an editor completes their names and a type checker refuses a wrong value before the program runs ([XC-11](#xc-11)).
- A part the user adds, such as a loss or a network, declares its own settings the same way, and they reach the command line with nothing more to write ([XC-08](#xc-08)).
- A file gives them too, in the format in which a run records its own ([TRK-06](features/tracking.md#trk-06)): one copies it, changes a line and launches again. A value also given on the command line wins.
- Checked by adding one setting, which must reach each of these places with no other change.
- Sources: TS, V. Priority: v1.

### <a name="xc-11"></a>XC-11 The public names are typed
An editor and a type checker know the type of everything the user calls, with no setting to change.
- Checked by a strict type check of programs that use only the public names, starting with the [use cases](use-cases.md).
- Sources: TS, V. Priority: v1.

### <a name="xc-17"></a>XC-17 A size reads the same way everywhere
A size, a position or a factor that takes one number per axis names its axes, or follows one order that holds in every setting, file and message.
- Image tools give the width first and PyTorch the height first, so a pair given the wrong way round is still valid: it distorts the images, or reads them at another place, without any error.
- Checked by giving every such setting a size that is not square, which must read the same way round in the files and the messages of the run.
- Sources: TS. Priority: v1.

### <a name="xc-18"></a>XC-18 The shortest program runs as a plain script
A program written line after line in one file, without any `if __name__ == "__main__":`, runs the same on Linux, Windows and macOS.
- Without care, Python stops it as soon as several processes load its images, because each of them runs the file again, on Linux too since Python 3.14 ([release notes](https://docs.python.org/3/whatsnew/3.14.html)).
- Checked by running each of the [use cases](use-cases.md) as a plain script on the three systems.
- Sources: HM. Priority: v1.

### <a name="xc-28"></a>XC-28 The shortest program runs in a notebook
A program of the [use cases](use-cases.md) runs cell after cell in a Jupyter notebook as it runs as a script ([XC-18](#xc-18)), on Linux, Windows and macOS.
- Without care, a function the user wrote in a cell does not reach the processes that load the images, which must import what they run ([Python](https://docs.python.org/3/library/multiprocessing.html)).
- The time left ([TRN-18](features/training.md#trn-18)) and the figures of a run show in the notebook.
- Checked by running each use case as a notebook on the three systems.
- Sources: V. Priority: v1.

### <a name="xc-26"></a>XC-26 A figure reads without its colours, and comes with its numbers
Every figure StoupyNet draws stays readable printed in grey or seen by a colour-blind reader, and the numbers it draws are saved beside it.
- Its curves differ by their line or their marker as well as by their colour, and its scales of colour grow lighter as the value grows ([Crameri et al., 2020](https://doi.org/10.1038/s41467-020-19160-7)), as the maps do ([INF-07](features/inference.md#inf-07)).
- With its numbers, a figure is drawn again in the style a journal asks for, without running anything.
- Checked by drawing each figure of the use cases in grey.
- Sources: V, L. Priority: v1.

## Installation

### <a name="xc-14"></a>XC-14 One command installs StoupyNet
One command installs StoupyNet on Linux, Windows and macOS, and nothing has to be added by hand: no system library, no compiler, no screen.
- Every library it uses is declared with the versions it works with, so none is there only because another one brought it.
- A library that one part alone needs, such as the one behind the hyperparameter search, is installed on request with that part. Without it, that part stops with the command that installs it.
- It takes Python 3.15 or later, which can load a library at its first use only ([PEP 810](https://peps.python.org/pep-0810/)), as [XC-12](#xc-12) asks. The notebooks of Google Colab run an earlier version ([versions](https://research.google.com/colaboratory/runtime-version-faq.html)), where it does not install.
- Lightning declares no support for Python 3.15 ([PyPI](https://pypi.org/project/lightning/)), where it trains all the same: version 2.6.6 does with PyTorch 2.16.0 on Python 3.15.3, on Windows and a processor. The tests of StoupyNet are the only ones that cover the two together.
- Checked on the three systems by an installation in an empty environment, followed by the light tests ([XC-02](#xc-02)).
- Sources: TS, HM, V. Priority: v1.

### <a name="xc-30"></a>XC-30 StoupyNet follows the latest versions of its libraries
Each version of StoupyNet is tested with the latest stable versions of PyTorch, Lightning and timm at its release, takes them as the lowest it installs with, and promises nothing on earlier ones.
- It sets no ceiling on them, so a newer one installs, and what it breaks is fixed by a new version of StoupyNet.
- Checked by the light tests ([XC-02](#xc-02)), which install the latest versions of the three.
- Sources: V. Priority: v1.

### <a name="xc-23"></a>XC-23 A run needs no network once its files are there
A run whose weights and data are on the machine starts and ends without any connection, and one command fetches in advance all that a run will need.
- A server that holds the data of patients often has no way out, where a library that looks for a newer file at each start waits or fails.
- The files fetched on one machine are copied to another as they are.
- A run that lacks a file and has no connection stops before any training, with the name of the file and the command that fetches it.
- Checked by the light tests, which have no network ([XC-02](#xc-02)), and by a heavy run launched with the network cut, once its files are fetched.
- Sources: V. Priority: v1.

## Performance

### <a name="xc-12"></a>XC-12 StoupyNet answers in under a second
Importing StoupyNet, asking a command for its help or giving it a wrong setting ([XC-07](#xc-07)) answers in under 1 second.
- Importing PyTorch alone takes 1.5 seconds, and with Lightning 4.3 (measured on a server), so neither is loaded before a run needs it.
- Checked by timing these three in a fresh interpreter.
- Sources: TS, V. Priority: v1.

### <a name="xc-24"></a>XC-24 What surrounds a training costs little, and says how much
A run spends under one tenth of its time outside the training and the scoring of its model: its checks, its record, its figures and its explained samples together.
- Every safeguard, check and record gives in its item the share of a run it costs, as a measure, such as the saving of each epoch ([TRN-15](features/training.md#trn-15)) or the repeatable operations of a graphics card ([TRN-17](features/training.md#trn-17)).
- The summary of a run gives the share it spent there, and what took most of it.
- Checked on the heavy tier, on the run of [UC-01](use-cases.md#uc-01).
- Sources: V. Priority: v1.

## Safety

### <a name="xc-05"></a>XC-05 Reading a file never runs the code it holds
No file StoupyNet reads, such as a checkpoint, a stored result or a downloaded dataset, runs code that someone placed in it.
- A file that holds anything but data stops with an error naming what it holds, and only the user, by naming it, allows a class they trust.
- A list of allowed classes drawn from the file itself protects nothing, and PyTorch asks to allow a class only when it is trusted ([documentation](https://docs.pytorch.org/docs/stable/notes/serialization.html)).
- Checked by reading a file that holds code, which must be refused.
- Sources: TS, L. Priority: v1.

### <a name="xc-13"></a>XC-13 A secret is never shown nor recorded
The keys and passwords the user gives, such as those of an image server ([IFC-03](interfaces.md#ifc-03)) or of a hub of pretrained weights, appear in no message, no error, no record of a run and no file StoupyNet writes.
- A run keeps every setting it read ([TRK-06](features/tracking.md#trk-06)) and everything it printed ([TRK-09](features/tracking.md#trk-09)), often on a server that a whole team reads, so a secret shown once is known to all of them.
- A secret is read from the environment or from a file of its own, never from the command line, which the other users of a machine can read.
- Checked by a run that is given a false key, and by searching for that key in everything it wrote.
- Sources: TS, HM. Priority: v1.

### <a name="xc-21"></a>XC-21 What names a person stays on the machine
What names a person, such as the patient of a DICOM file, an identifier column of a table or a file name, reaches no message, no record of a run and no export, unless the user names it as one to share.
- A group identifier travels with each sample to its prediction ([DAT-03](features/data.md#dat-03)), which a run saves ([EVA-22](features/evaluation.md#eva-22)) and can send to a server a whole team reads ([IFC-05](interfaces.md#ifc-05)): what a run shares holds a key of its own in its place.
- Of a DICOM file, only the fields the user names are read, since removing some attributes does not make a file anonymous ([DICOM PS3.15, annex E](https://dicom.nema.org/medical/dicom/current/output/chtml/part15/chapter_E.html)).
- Checked by a run on data that holds a false name, and by searching for that name in the figures, the paths and the files it shares.
- Sources: L. Priority: v1.

### <a name="xc-22"></a>XC-22 Nothing leaves the machine unasked
StoupyNet sends nothing over the network, neither figures on its use nor data, unless the user names where: a tracking server ([TRK-07](features/tracking.md#trk-07)) or an image server ([IFC-04](interfaces.md#ifc-04)).
- During a run, it also turns off what the libraries beneath send by themselves, such as the figures the Hugging Face libraries collect on their use ([documentation](https://huggingface.co/docs/huggingface_hub/package_reference/environment_variables)).
- A download is the only connection it opens by itself, and it says what it fetches and from where.
- Checked by running the use cases with every connection refused but the ones they name.
- Sources: V, L. Priority: v1.

### <a name="xc-29"></a>XC-29 A download is checked before it is read
A file StoupyNet downloads, such as pretrained weights or an example [dataset](glossary.md#dataset), is checked against the digest that its source or StoupyNet states, and a file that differs is refused.
- A download cut short is never read as it is: it goes on from where it stopped, or starts again.
- Checked by handing over a file changed by one byte, which must be refused.
- Sources: V. Priority: v1.

## Licences

### <a name="xc-25"></a>XC-25 Nothing in StoupyNet carries a licence that MIT cannot hold
Every library StoupyNet requires, and every piece of code it takes from another project, has a licence that lets StoupyNet stay under MIT.
- A library under the GPL binds the programs that use it to a compatible licence ([GNU](https://www.gnu.org/licenses/gpl-faq.html#IfLibraryIsGPL)), so one such dependency would bind every user of StoupyNet.
- A library that one part installs on request ([XC-14](#xc-14)) is checked the same way.
- Code taken from another project names its source and its licence where it stands.
- Pretrained weights and example datasets state theirs apart ([TRN-04](features/training.md#trn-04), [DAT-34](features/data.md#dat-34)), since they are downloaded and never shipped.
- Checked at each release by listing the licence of every installed library against the accepted ones.
- Sources: V. Priority: v1.

## Tests

### <a name="xc-02"></a>XC-02 The light tests stay light
The tests that run on GitHub Actions take under 5 minutes on a GitHub-hosted runner, installation excluded, and need no network, no pretrained weights, no real data and no GPU.
- Faster is better: 5 minutes is a ceiling, never a target.
- How tests are sorted into tiers: [TESTING.md](../TESTING.md#two-tiers).
- Sources: V. Priority: v1.

### <a name="xc-03"></a>XC-03 The heavy tests stay under 30 minutes
The tests that need pretrained weights, real data, the network or a GPU run by hand and rarely, never on GitHub Actions, and take under 30 minutes in total on the maintainer's machine.
- Sources: V. Priority: v1.

### <a name="xc-04"></a>XC-04 Every test names the items it protects
Every test names the spec items it protects, every named item exists, and every invariant and every use case has at least one test, all checked automatically on each run.
- How: [TESTING.md](../TESTING.md#every-test-names-what-it-protects).
- Sources: V. Priority: v1.

## Versions

### <a name="xc-15"></a>XC-15 A later version reads what an earlier one saved
A [model](glossary.md#model) or the record of a [run](glossary.md#run) saved by one version of StoupyNet is read by the later ones, or refused with an error naming the version that wrote it.
- A setting that the file lacks, or holds under a name this version does not know, is never replaced by today's default without a word: the scale of the [views](glossary.md#view), for one, changes what a model reads while its weights still fit.
- From version 1.0 on, a file stays readable at least until the next major version.
- Checked by reading the files that each published version saved.
- Sources: TS, HM. Priority: v1.

### <a name="xc-16"></a>XC-16 A version lists what it changes for its users
Each version lists the changes that stop a program or move its results, whether a name, a setting, a file format or a default, with what to write instead.
- A default that changes gives other scores to a program that never named it, and no error shows it.
- A name that is gone stops with an error that gives the new one ([XC-07](#xc-07)).
- Before version 1.0 anything may change ([Semantic Versioning](https://semver.org/#spec-item-4)). From then on, only a major version stops a program: until it comes, a name that changed still works, and warns with the new one and the version that brought it, as [stouputils](https://github.com/Stoupy51/stouputils) does.
- An old name holds no code of its own, and only leads to the new one.
- Sources: HM. Priority: v1.

