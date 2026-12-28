# models

Copies of machine-learning model files used by Tiggidy Taggidy, a free,
non-commercial Android app that tags music on the phone. They are kept here so that the app has one stable place to
download them from, pinned and checked by SHA-256, and does not depend on servers that come and go.

**None of these models was made here.** Each file is passed on as it was published by its authors or by the person
who converted it; nothing was trained, fine-tuned, quantised or otherwise changed in this repository. Only file
names were changed where noted. Every file keeps its own licence, and **none of them is cleared here for commercial
use**: most are published under non-commercial licences, and for `htdemucs.onnx` and `htd_16k.onnx` the licence is
not clear, see [`lyrics/README.md`](lyrics/README.md).

The files are release assets, one release per group; this tree holds the descriptions and the licences.

| Group | Release | What for | Licences |
|---|---|---|---|
| [`genre-mood/`](genre-mood/README.md) | [`genre-mood-2`](https://github.com/niklastshiang/models/releases/tag/genre-mood-2) (before it: [`genre-mood-1`](https://github.com/niklastshiang/models/releases/tag/genre-mood-1)) | Music style (genre) and mood from audio | CC BY-NC-ND 4.0, CC BY-NC-SA 4.0 |
| [`lyrics/`](lyrics/README.md) | [`lyrics-2`](https://github.com/niklastshiang/models/releases/tag/lyrics-2) (`htd_16k.onnx`), [`lyrics-1`](https://github.com/niklastshiang/models/releases/tag/lyrics-1) (the other files) | Aligning lyrics to the singing, separating the vocals | CC BY-NC 4.0; for `htdemucs.onnx` and `htd_16k.onnx` (declared MIT by its author) not clear, see its README |

A file is downloaded from
`https://github.com/niklastshiang/models/releases/download/<release>/<file>`. A file in a release is never changed or
removed once published; a new version of a file goes into a new release.

## Licences

The legal texts are in [`LICENSES/`](LICENSES), with one exception: `htd_16k.onnx` is declared MIT on its model page,
which holds no licence text, so none is copied here for it (see [`lyrics/README.md`](lyrics/README.md#htd_16k)). For a
commercial use, ask the authors named in each group's
README; some of them offer other licences on request. The files are provided as they are, without any warranty, as
their licences say.

If you are an author of one of these models and want something changed here, please open an issue.
