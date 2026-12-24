
# 🔌 Interfaces

[Spec](README.md) / Interfaces

Formats StoupyNet reads and writes, and the external services it talks to, such as a tracking server or a hub of pretrained weights.
IDs: `IFC`.

## Images

### <a name="ifc-01"></a>IFC-01 Tiles named by their position
A large image cut beforehand is read from a folder of [tiles](glossary.md#tile) whose names give their position, such as `<x0>-<y0>-<x1>-<y1>` in pixels of the full image.
- Another naming is read once the user states it ([DAT-01](features/data.md#dat-01)).
- Laying out the [views](glossary.md#view) reads the names alone: it needs no manifest, and opens no image.
- Tiles of any image format, of several sizes or off a regular grid are all read, such as the narrower ones at the edge of a slide.
- A name that gives no position stops with an error naming the file, and so does a tile that cannot be read.
- A tile whose file was cut short cannot be read either, even by a decoder that fills the missing part with grey without an error.
- Sources: TS, HM. Priority: v1.

## Image servers

### <a name="ifc-03"></a>IFC-03 Images are read from an image server
The images that an image server holds, such as [OMERO](https://www.openmicroscopy.org/omero/) or the [Digital Slide Archive](https://digitalslidearchive.github.io/digital_slide_archive/), are read like those of a folder, and only the tiles a [run](glossary.md#run) needs are downloaded.
- Each image keeps the size of its pixels and the magnification that the server gives it, which its tiles alone cannot tell ([DAT-18](features/data.md#dat-18)).
- An image is known by its identifier on the server, never by its name, which people change: once renamed, it keeps its downloaded tiles, its [annotations](glossary.md#annotation) and its split ([SPL-07](features/splitting.md#spl-07)).
- The annotations drawn on the server are read with their class and their author, like those of a file ([IFC-02](#ifc-02)).
- An interrupted download resumes, and a request that the server fails to answer is tried again before the command stops with the name of the image.
- What talks to a kind of server is a package of its own, installed on request ([XC-14](cross-cutting.md#xc-14)).
- Sources: TS, HM. Priority: planned.

### <a name="ifc-04"></a>IFC-04 Results are published where people read the images
The [objects](glossary.md#object) found on an image ([INF-06](features/inference.md#inf-06)) and the zones of its map ([INF-08](features/inference.md#inf-08)) are published on the image server where people read it.
- Nothing is written until the user asks for it: without that, the command goes through everything, then says what it would write and what it would replace.
- A result goes by a name the user gives, and publishing again replaces the earlier result of that name on the image, and nothing else: what a person drew, or was published under another name, stays as it is.
- The earlier result goes only once the new one is complete, so a server that refuses part of it keeps the earlier one, and the command stops with an error.
- An image where the new run finds nothing loses its earlier result too, which would otherwise pass for the new one.
- What is published names the run that found it, and shows as the work of a [model](glossary.md#model), never as that of a person.
- Each outline lands where the model drew it, even on a server that counts the height of an image from its bottom.
- A class the server does not hold stops the command with its name, since a class created by a run has neither the name nor the colour its readers agreed on.
- An image is found by its identifier, or by a name that fits it alone: a result published on the wrong image goes unnoticed, while a missing one shows.
- One command takes back everything published under a name.
- It comes in the package that reads that server ([IFC-03](#ifc-03)).
- Sources: TS, HM. Priority: planned.

## Annotations

### <a name="ifc-02"></a>IFC-02 Annotations in GeoJSON
[Annotations](glossary.md#annotation) are read from GeoJSON files in pixels of the full image, the format [QuPath](https://qupath.readthedocs.io/en/0.6/docs/advanced/exporting_annotations.html) exports.
- An outline drawn in several parts is read whole, and its holes lie outside it ([RFC 7946](https://www.rfc-editor.org/rfc/rfc7946#section-3.1.6)).
- A part smaller than the area the user sets, such as the stray points a brush leaves beside a cell, is left out.
- An object that is no outline, such as a point, stops with an error naming it, unless the user has it skipped.
- Sources: TS, HM, L. Priority: v1.

## Tracking tools

### <a name="ifc-05"></a>IFC-05 Runs open in MLflow
The record of a [run](glossary.md#run) opens in [MLflow](https://mlflow.org/docs/latest/ml/tracking/), from the user's own machine as from a server that a team shares.
- The curves, the figures, the scores and the [model](glossary.md#model) are found there under the name of the run ([TRK-05](features/tracking.md#trk-05)), and its runs are ranked by the score of their [experiment](glossary.md#experiment) ([TRK-04](features/tracking.md#trk-04)).
- Sources: TS, HM. Priority: v1.

### <a name="ifc-06"></a>IFC-06 Runs are recorded in another tracking tool
A team that follows its runs in another tool, such as [Weights & Biases](https://wandb.ai) or [TensorBoard](https://www.tensorflow.org/tensorboard), finds those of StoupyNet there, with nothing else to change.
- The local record stays whole beside it ([TRK-07](features/tracking.md#trk-07)): a hosted service can close, as [Neptune](https://docs.neptune.ai/transition_hub) did in March 2026, deleting the runs it held.
- Sources: TS, L. Priority: planned.

