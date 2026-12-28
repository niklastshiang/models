# lyrics

Releases: [`lyrics-1`](https://github.com/niklastshiang/models/releases/tag/lyrics-1), downloaded and checked on
2026-12-09, and [`lyrics-2`](https://github.com/niklastshiang/models/releases/tag/lyrics-2), which adds
`htd_16k.onnx` and nothing else, checked on 2026-12-28.

## Files

| File | Release | Size (bytes) | SHA-256 | Licence |
|---|---|---|---|---|
| `mms.onnx` | `lyrics-1` | 356,188,094 | `63937a0ba6b7bd1e3145b4b13696491a08855ec8f67b61465a22a8866aaa2421` | CC BY-NC 4.0 |
| `mms_vocab.json` | `lyrics-1` | 179 | `237adeefdbf28ffa58e144642b9393cc6db4bb770839a46611b852e19c43d1fa` | CC BY-NC 4.0 |
| `htdemucs.onnx` | `lyrics-1` | 85,126,406 | `bcb958a7d78ee82a393cc7de7c97e2a48788c0366905a8094ec335101130216e` | **not clear**, see below; non-commercial use only |
| `htd_16k.onnx` | `lyrics-2` | 26,146,702 | `1a91f51a11743ad07ff2bc1ac1326b1d9a55e624e131f796776b224faf335f49` | declared MIT; **not clear**, see below |

## Where they come from

`mms.onnx`, `mms_vocab.json` and `htdemucs.onnx` were downloaded unchanged, byte for byte, from
[`Mes51/potlyrics-align`](https://huggingface.co/Mes51/potlyrics-align) at commit
`c30e0817def29f3689809105a268ead3450a17d9`:
`https://huggingface.co/Mes51/potlyrics-align/resolve/c30e0817def29f3689809105a268ead3450a17d9/<file>`. The conversions
were made by the Hugging Face user [Mes51](https://huggingface.co/Mes51) for PotLyrics, a free, non-commercial lyrics
app; that repository as a whole is published under CC BY-NC 4.0. `htd_16k.onnx` comes from another source, see
[HTD_16k](#htd_16k).

### MMS

The MMS forced-alignment model of Meta AI (`torchaudio.pipelines.MMS_FA`), the network without its final log-softmax,
its MatMul weights quantised to 8 bits per channel (`mms.onnx`), and its 28 labels (`mms_vocab.json`). The MMS
weights are licensed by Meta under CC BY-NC 4.0, and so is the conversion.

> Vineel Pratap, Andros Tjandra, Bowen Shi, et al. *Scaling Speech Technology to 1,000+ Languages.* 2023.
> [arXiv:2305.13516](https://arxiv.org/abs/2305.13516)

### htdemucs

The inner network of Hybrid Transformer Demucs (`htdemucs`) by Meta AI, which separates the vocals from a song; the
STFT and its inverse are done outside. Its MatMul weights were quantised to 8 bits by Mes51.

> Simon Rouard, Francisco Massa, Alexandre Défossez. *Hybrid Transformers for Music Source Separation.* ICASSP 2023.

**The licence of these weights is not clear.** The Demucs code is MIT
([`facebookresearch/demucs`](https://github.com/facebookresearch/demucs), `LICENSE`, here as
[`../LICENSES/MIT-demucs.txt`](../LICENSES/MIT-demucs.txt)). Its author writes in
[`adefossez/demucs`](https://github.com/adefossez/demucs) (README, "License", read on 2026-12-09) that the licence of the
weights is not clear, because some of the MusDB training data were only usable for research, and that he cannot grant a
licence for them. Mes51's page calls the file MIT. This copy is kept so that the app that uses it does not lose it; it
claims no licence for it. **Use it only for non-commercial purposes, and ask Meta before any other use.** If you hold
rights in these weights and want this copy removed, please open an issue.

### HTD_16k

A smaller model that separates the vocals from a song, meant to do the work of `htdemucs.onnx` at much lower cost. It
takes the spectrogram of the mix (up to 16.5 kHz) and gives the spectrogram of the vocals; the STFT and its inverse are
done outside.

`htd_16k.onnx` is the file `model_fp16.onnx` of [`KTibow/HTD_16k`](https://huggingface.co/KTibow/HTD_16k) at commit
`6062ddfd7301c1b2df12084e0d01db7e3bb6cc8d`, byte for byte; only its name was changed:
`https://huggingface.co/KTibow/HTD_16k/resolve/6062ddfd7301c1b2df12084e0d01db7e3bb6cc8d/model_fp16.onnx`. Its author is
the Hugging Face user [KTibow](https://huggingface.co/KTibow), who made it as part of
[Dichroic](https://github.com/KTibow/dichroic).

According to the author (model page and Dichroic's `htd/README.md`, read on 2026-12-28), it is the spectrogram half of
Meta's Hybrid Transformer Demucs, cut down, starting from the weights of the vocals model of `htdemucs_ft`, and then
trained to imitate UVR-MDX-NET Voc_FT.

> Simon Rouard, Francisco Massa, Alexandre Défossez. *Hybrid Transformers for Music Source Separation.* ICASSP 2023.

**The licence of this file is not clear.**

- The model page declares MIT. Neither the page nor its repository holds a licence text. Dichroic's code repository has
  an MIT [`LICENSE`](https://github.com/KTibow/dichroic/blob/4c7d43cbd5895e43a21abb523cf82369aec06166/LICENSE) by
  KTibow, which speaks of software and does not name the model files. No text is copied or written here for the author.
- The models it comes from do not have a clear licence. The author calls the HTDemucs weights MIT, but the author of
  Demucs writes that the licence of its weights is not clear (see [htdemucs](#htdemucs) above). For the weights of
  Voc_FT, this repository knows no clear licence either.
- The pages read do not say under which licences the songs it was trained on were used.

So it may be limited to non-commercial use. **Use it only for non-commercial purposes, and clarify the rights before any
other use.** If you hold rights in these weights and want this copy removed, please open an issue.

## Licences

- `mms.onnx`, `mms_vocab.json`: CC BY-NC 4.0, [`../LICENSES/CC-BY-NC-4.0.txt`](../LICENSES/CC-BY-NC-4.0.txt),
  <https://creativecommons.org/licenses/by-nc/4.0/>
- `htdemucs.onnx`: not clear (above); the code it comes from is MIT.
- `htd_16k.onnx`: declared MIT by its author, without a licence text on the model page; not clear (above).
