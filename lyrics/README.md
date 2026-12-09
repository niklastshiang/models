# lyrics

Release: [`lyrics-1`](https://github.com/niklastshiang/models/releases/tag/lyrics-1). All files were downloaded and
checked on 2026-12-09.

## Files

| File | Size (bytes) | SHA-256 | Licence |
|---|---|---|---|
| `mms.onnx` | 356,188,094 | `63937a0ba6b7bd1e3145b4b13696491a08855ec8f67b61465a22a8866aaa2421` | CC BY-NC 4.0 |
| `mms_vocab.json` | 179 | `237adeefdbf28ffa58e144642b9393cc6db4bb770839a46611b852e19c43d1fa` | CC BY-NC 4.0 |
| `htdemucs.onnx` | 85,126,406 | `bcb958a7d78ee82a393cc7de7c97e2a48788c0366905a8094ec335101130216e` | **not clear**, see below; non-commercial use only |

## Where they come from

All three were downloaded unchanged, byte for byte, from
[`Mes51/potlyrics-align`](https://huggingface.co/Mes51/potlyrics-align) at commit
`c30e0817def29f3689809105a268ead3450a17d9`:
`https://huggingface.co/Mes51/potlyrics-align/resolve/c30e0817def29f3689809105a268ead3450a17d9/<file>`. The conversions
were made by the Hugging Face user [Mes51](https://huggingface.co/Mes51) for PotLyrics, a free, non-commercial lyrics
app; that repository as a whole is published under CC BY-NC 4.0.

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

## Licences

- `mms.onnx`, `mms_vocab.json`: CC BY-NC 4.0, [`../LICENSES/CC-BY-NC-4.0.txt`](../LICENSES/CC-BY-NC-4.0.txt),
  <https://creativecommons.org/licenses/by-nc/4.0/>
- `htdemucs.onnx`: not clear (above); the code it comes from is MIT.
