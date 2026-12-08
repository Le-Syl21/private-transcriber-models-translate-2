# Private Transcriber models: translation (ru, uk, ar, zh)

Fallback copy of the translation models used by
[Private Transcriber](https://github.com/Le-Syl21/private-transcriber), served
by GitHub Pages for networks that block Hugging Face. The app tries Hugging
Face first and only comes here when it is out of reach.

Copie de secours des modèles de traduction de
[Private Transcriber](https://github.com/Le-Syl21/private-transcriber), servie
par GitHub Pages pour les réseaux qui bloquent Hugging Face.

Whisper turns speech in any language into English; these opus-mt models carry
English on to another language. Each holds its 8-bit encoder and decoder.

| Model | Licence |
|---|---|
| [opus-mt-en-ru](https://huggingface.co/Helsinki-NLP/opus-mt-en-ru) | Apache 2.0 |
| [opus-mt-en-uk](https://huggingface.co/Helsinki-NLP/opus-mt-en-uk) | Apache 2.0 |
| [opus-mt-en-ar](https://huggingface.co/Helsinki-NLP/opus-mt-en-ar) | Apache 2.0 |
| [opus-mt-en-zh](https://huggingface.co/Helsinki-NLP/opus-mt-en-zh) | Apache 2.0 |

The models are spread over several repositories because a GitHub Pages site
is limited to about 1 GB; see the
[Private Transcriber README](https://github.com/Le-Syl21/private-transcriber#english).
Files over 90 MB would be split into `.partNN` pieces listed in
`manifest.json`. `fetch.sh` rebuilds the copy from Hugging Face.

## Licence

Translation models by [Helsinki-NLP](https://huggingface.co/Helsinki-NLP)
(Jörg Tiedemann and the OPUS-MT team, trained with Marian NMT on OPUS data),
converted to ONNX by Joshua Lochner ([Xenova](https://huggingface.co/Xenova)),
copied here unchanged under their original licences.
