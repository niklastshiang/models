# genre-mood

Releases:

- [`genre-mood-2`](https://github.com/niklastshiang/models/releases/tag/genre-mood-2), 2026-12-10: Discogs-EffNet, the
  MTG-Jamendo mood and theme classifier, and MAEST. It takes the place of `genre-mood-1` for new versions of the app;
  Discogs-EffNet and MAEST are the same files as there.
- [`genre-mood-1`](https://github.com/niklastshiang/models/releases/tag/genre-mood-1), 2026-12-09: Discogs-EffNet, five
  mood classifiers, and MAEST. It stays as it is: a file of a release is never changed or removed.

The files of `genre-mood-1` were downloaded and checked on 2026-12-09, the MTG-Jamendo classifier on 2026-12-10.

The models were made by the [Music Technology Group](https://www.upf.edu/web/mtg) (MTG) of Universitat Pompeu Fabra,
Barcelona, and published with [Essentia](https://essentia.upf.edu/models.html). The model files are copyrighted by
Universitat Pompeu Fabra. For a commercial use the MTG offers them under a proprietary licence on request:
<https://www.upf.edu/web/mtg/contact>.

## Files of `genre-mood-2`

| File | Size (bytes) | SHA-256 | Licence |
|---|---|---|---|
| `discogs-effnet-bsdynamic-1.onnx` | 18,027,718 | `a280825b334797cf677939db8cd5762c0392aedd0ca6415dbc1cd083f045e43c` | CC BY-NC-ND 4.0 |
| `mtg_jamendo_moodtheme-discogs-effnet-1.onnx` | 2,739,322 | `7d6270acaa5f4bba4b115a0d6849aca05ed6bd153dcb6d9da4f6ab9f99ef10ff` | CC BY-NC-ND 4.0 |
| `discogs-maest-30s-pw-73e-ts-quantized.onnx` | 92,155,617 | `c8a403cea617539eeb37f4b72ee152816dc17eabfa6491dbf2ca4abdf81e8fac` | CC BY-NC-SA 4.0 |

## Files of `genre-mood-1`

| File | Size (bytes) | SHA-256 | Licence |
|---|---|---|---|
| `discogs-effnet-bsdynamic-1.onnx` | 18,027,718 | `a280825b334797cf677939db8cd5762c0392aedd0ca6415dbc1cd083f045e43c` | CC BY-NC-ND 4.0 |
| `mood_aggressive-discogs-effnet-1.onnx` | 514,107 | `de36550b5d1660791ad732ed6de6ebfdc3e65dcf50b928b2578ddf103dbfb400` | CC BY-NC-ND 4.0 |
| `mood_happy-discogs-effnet-1.onnx` | 514,097 | `0ca322819ef137b4b87e9866bffe7370a630e6f1165184ec106326cef6f81e06` | CC BY-NC-ND 4.0 |
| `mood_party-discogs-effnet-1.onnx` | 514,097 | `c50ac2106ec2f209dd04ad48756582df0e3f3512235310d1a4a3fcc453745f04` | CC BY-NC-ND 4.0 |
| `mood_relaxed-discogs-effnet-1.onnx` | 514,101 | `8ba6515a1e5943a72b3b475e3a25fc7a2ff04142c3eaa6aa0716fca371efdfff` | CC BY-NC-ND 4.0 |
| `mood_sad-discogs-effnet-1.onnx` | 514,093 | `1a50d11c23181bdfdeabc7d6032a2dad829dfc19c3776d2ee57ef1724cb08805` | CC BY-NC-ND 4.0 |
| `discogs-maest-30s-pw-73e-ts-quantized.onnx` | 92,155,617 | `c8a403cea617539eeb37f4b72ee152816dc17eabfa6491dbf2ca4abdf81e8fac` | CC BY-NC-SA 4.0 |

## Where each file comes from

**Discogs-EffNet and the five mood classifiers**, unchanged, byte for byte, from the MTG's own server:

- `https://essentia.upf.edu/models/feature-extractors/discogs-effnet/discogs-effnet-bsdynamic-1.onnx`
- `https://essentia.upf.edu/models/classification-heads/mood_<name>/mood_<name>-discogs-effnet-1.onnx`, for
  `aggressive`, `happy`, `party`, `relaxed` and `sad`

The descriptions the MTG publishes beside the mood classifiers are here unchanged as `mood_<name>-discogs-effnet-1.json`;
they give, among other things, the order of the two classes in each output. The licence file of that directory is here
unchanged as [`ESSENTIA-LICENSE`](ESSENTIA-LICENSE). Its text names Creative Commons Attribution-NonCommercial-NoDerivatives
4.0 and links to the NonCommercial-ShareAlike legal code; models.html names CC BY-NC-SA 4.0. These files are passed on
unchanged, which both allow, under the stricter of the two: CC BY-NC-ND 4.0.

**The MTG-Jamendo mood and theme classifier**, `mtg_jamendo_moodtheme-discogs-effnet-1.onnx`, unchanged, byte for byte,
from the MTG's own server:

- `https://essentia.upf.edu/models/classification-heads/mtg_jamendo_moodtheme/mtg_jamendo_moodtheme-discogs-effnet-1.onnx`

It takes Discogs-EffNet's embeddings and answers with 56 classes of mood and theme. The description the MTG publishes
beside it is here unchanged as
[`mtg_jamendo_moodtheme-discogs-effnet-1.json`](mtg_jamendo_moodtheme-discogs-effnet-1.json); it gives the classes in
the order of the output. The licence file named above applies to it as to the other files of that server (read again
on 2026-12-10: its text still names CC BY-NC-ND 4.0 and links to the NC-SA legal code, and models.html still names
CC BY-NC-SA 4.0); it is passed on unchanged under the stricter of the two, CC BY-NC-ND 4.0.

**MAEST**, `discogs-maest-30s-pw-73e-ts-quantized.onnx`: an ONNX export of the MTG's
[`mtg-upf/discogs-maest-30s-pw-73e-ts`](https://huggingface.co/mtg-upf/discogs-maest-30s-pw-73e-ts) (CC BY-NC-SA 4.0),
with its weights quantised to 8 bits, made by the Hugging Face user
[Xenova](https://huggingface.co/Xenova) for Transformers.js. Downloaded unchanged from
`https://huggingface.co/Xenova/discogs-maest-30s-pw-73e-ts/resolve/871d594c757456f78484b006da89116d0ed52075/onnx/model_quantized.onnx`
and renamed here; the settings of the quantisation are in
[`discogs-maest-30s-pw-73e-ts-quantize_config.json`](discogs-maest-30s-pw-73e-ts-quantize_config.json), unchanged. As an
adapted work of the MTG's model it is under the licence of the original, CC BY-NC-SA 4.0.

## Citations

Discogs-EffNet:

> Pablo Alonso-Jiménez, Xavier Serra, Dmitry Bogdanov. *Music Representation Learning Based on Editorial Metadata from
> Discogs.* International Society for Music Information Retrieval Conference (ISMIR), 2022.

MAEST:

> Pablo Alonso-Jiménez, Xavier Serra, Dmitry Bogdanov. *Efficient Supervised Training of Audio Transformers for Music
> Representation Learning.* International Society for Music Information Retrieval Conference (ISMIR), 2023.
> [arXiv:2309.16418](https://arxiv.org/abs/2309.16418)

The mood classifiers (by Pablo Alonso; the data set, as their descriptions name it):

> Cyril Laurier, Owen Meyers, Joan Serrà, Martin Blech, Perfecto Herrera. *Music Mood Annotator Design and
> Integration.* Seventh International Workshop on Content-Based Multimedia Indexing (CBMI), IEEE, 2009.

The MTG-Jamendo mood and theme classifier (by Pablo Alonso, on Discogs-EffNet as above; the data set, as models.html
names it):

> Dmitry Bogdanov, Minz Won, Philip Tovstogan, Alastair Porter, Xavier Serra. *The MTG-Jamendo Dataset for Automatic
> Music Tagging.* Machine Learning for Music Discovery Workshop, International Conference on Machine Learning (ICML),
> 2019.

## Licences

- CC BY-NC-ND 4.0: [`../LICENSES/CC-BY-NC-ND-4.0.txt`](../LICENSES/CC-BY-NC-ND-4.0.txt),
  <https://creativecommons.org/licenses/by-nc-nd/4.0/>
- CC BY-NC-SA 4.0: [`../LICENSES/CC-BY-NC-SA-4.0.txt`](../LICENSES/CC-BY-NC-SA-4.0.txt),
  <https://creativecommons.org/licenses/by-nc-sa/4.0/>
