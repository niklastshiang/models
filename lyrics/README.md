# lyrics

Release: [`lyrics-1`](https://github.com/niklastshiang/models/releases/tag/lyrics-1). All files were downloaded and
checked on 2026-12-09.

## Files

| File | Size (bytes) | SHA-256 | Licence |
|---|---|---|---|
| `mms.onnx` | 356,188,094 | `63937a0ba6b7bd1e3145b4b13696491a08855ec8f67b61465a22a8866aaa2421` | CC BY-NC 4.0 |
| `mms_vocab.json` | 179 | `237adeefdbf28ffa58e144642b9393cc6db4bb770839a46611b852e19c43d1fa` | CC BY-NC 4.0 |

## Where they come from

The MMS forced-alignment model of Meta AI (`torchaudio.pipelines.MMS_FA`), the network without its final log-softmax,
its MatMul weights quantised to 8 bits per channel, and its 28 labels. The conversion was made by the Hugging Face user
[Mes51](https://huggingface.co/Mes51) for PotLyrics. Downloaded unchanged, byte for byte, from
[`Mes51/potlyrics-align`](https://huggingface.co/Mes51/potlyrics-align) at commit
`c30e0817def29f3689809105a268ead3450a17d9`:
`https://huggingface.co/Mes51/potlyrics-align/resolve/c30e0817def29f3689809105a268ead3450a17d9/<file>`.

The MMS weights are licensed by Meta under CC BY-NC 4.0, and so is the conversion.

## Citation

> Vineel Pratap, Andros Tjandra, Bowen Shi, et al. *Scaling Speech Technology to 1,000+ Languages.* 2023.
> [arXiv:2305.13516](https://arxiv.org/abs/2305.13516)

## Licence

CC BY-NC 4.0: [`../LICENSES/CC-BY-NC-4.0.txt`](../LICENSES/CC-BY-NC-4.0.txt),
<https://creativecommons.org/licenses/by-nc/4.0/>
