# DualMind AI · Speech models

[English](#english) · [Slovenščina](#slovenščina) · [Release 1.0.0](https://github.com/Nevoris-Technologies/DualMindAI-Models/releases/tag/whisper-v1.0.0) · [Signed catalog](https://github.com/Nevoris-Technologies/DualMindAI-Models/releases/download/whisper-v1.0.0/catalog.json) · [SHA-256](https://github.com/Nevoris-Technologies/DualMindAI-Models/releases/download/whisper-v1.0.0/SHA256SUMS.txt)

## English

This is the official distribution repository for offline speech recognition models used by **DualMind AI** on Android and Wear OS. Nevoris Technologies distributes model data separately so you can choose which downloads to keep on each device.

### Choose a model

| Model | Intended device | Language in the app | Download | Versioned files |
| --- | --- | --- | ---: | --- |
| **Whisper Small SL** | Android phone | Slovenščina | 375.48 MB | [Encoder](https://github.com/Nevoris-Technologies/DualMindAI-Models/releases/download/whisper-v1.0.0/small-sl-encoder.int8.onnx) · [Decoder](https://github.com/Nevoris-Technologies/DualMindAI-Models/releases/download/whisper-v1.0.0/small-sl-decoder.int8.onnx) · [Tokens](https://github.com/Nevoris-Technologies/DualMindAI-Models/releases/download/whisper-v1.0.0/small-sl-tokens.txt) |
| **Whisper Tiny SL** | Wear OS watch | Slovenščina | 103.64 MB | [Encoder](https://github.com/Nevoris-Technologies/DualMindAI-Models/releases/download/whisper-v1.0.0/tiny-sl-encoder.int8.onnx) · [Decoder](https://github.com/Nevoris-Technologies/DualMindAI-Models/releases/download/whisper-v1.0.0/tiny-sl-decoder.int8.onnx) · [Tokens](https://github.com/Nevoris-Technologies/DualMindAI-Models/releases/download/whisper-v1.0.0/tiny-sl-tokens.txt) |
| **Whisper Small** | Android phone | English | 375.49 MB | [Encoder](https://github.com/Nevoris-Technologies/DualMindAI-Models/releases/download/whisper-v1.0.0/small-encoder.int8.onnx) · [Decoder](https://github.com/Nevoris-Technologies/DualMindAI-Models/releases/download/whisper-v1.0.0/small-decoder.int8.onnx) · [Tokens](https://github.com/Nevoris-Technologies/DualMindAI-Models/releases/download/whisper-v1.0.0/small-tokens.txt) |
| **Whisper Tiny** | Wear OS watch | English | 103.64 MB | [Encoder](https://github.com/Nevoris-Technologies/DualMindAI-Models/releases/download/whisper-v1.0.0/tiny-encoder.int8.onnx) · [Decoder](https://github.com/Nevoris-Technologies/DualMindAI-Models/releases/download/whisper-v1.0.0/tiny-decoder.int8.onnx) · [Tokens](https://github.com/Nevoris-Technologies/DualMindAI-Models/releases/download/whisper-v1.0.0/tiny-tokens.txt) |

Choose an SL variant for Slovenian. The English choices use multilingual checkpoints configured for English. The table shows decimal MB for the three required files combined.

### Install with DualMind AI

1. Open **Settings → Voice assistant → Speech models** on your phone.
2. Select **Phone** or **Watch**. Choose the recommended model for your language and tap **Download**. You can limit downloads to Wi-Fi.
3. For Wear OS, keep the paired watch nearby and select **Send to watch** after downloading to the phone.
4. You can pause, resume, verify or remove models from the same screen. Once installed, transcription works offline. AI responses still require connectivity.

Use DualMind AI 2.0.0-rc.1 or a compatible build with the matching catalog, Android API 30 or later and the bundled sherpa-onnx 2.0.4 runtime. Allow additional storage for updates. No app installation packages or executable plugins are distributed here.

## Slovenščina

Uradni repozitorij Nevoris Technologies vsebuje podatke za lokalno prepoznavanje govora v aplikaciji **DualMind AI**. Modele izberete za vsako napravo posebej.

### Izbira in namestitev

Za slovenščino izberite **Whisper Small SL** za telefon (375,48 MB) ali **Whisper Tiny SL** za uro (103,64 MB). Za angleščino sta namenjena **Whisper Small** (375,49 MB) in **Whisper Tiny** (103,64 MB). Povezave do kodirnika, dekodirnika in slovarja so v [zgornji tabeli](#choose-a-model).

1. V telefonu odprite **Nastavitve → Glasovni pomočnik → Govorni modeli**.
2. Izberite **Telefon** ali **Ura**, nato **Prenesi**. Prenos lahko omejite na Wi-Fi.
3. Za Wear OS po prenosu na telefon izberite **Pošlji na uro**. Seznanjena ura naj bo v bližini.
4. Na istem zaslonu lahko prenos prekinete in nadaljujete ter modele preverite ali odstranite. Po namestitvi lokalni prepis deluje brez interneta. Za odgovore AI potrebujete povezavo.

Potrebujete DualMind AI 2.0.0-rc.1 ali združljivo gradnjo z ustreznim katalogom, Android API 30 ali novejši in priloženi izvajalnik sherpa-onnx 2.0.4. Za posodobitve zagotovite dodaten prostor. Repozitorij vsebuje samo modele in pripadajočo dokumentacijo.

## Verification · Preverjanje

[Catalog](https://github.com/Nevoris-Technologies/DualMindAI-Models/releases/download/whisper-v1.0.0/catalog.json) · [Signature](https://github.com/Nevoris-Technologies/DualMindAI-Models/releases/download/whisper-v1.0.0/catalog.sig) · [Public key](https://github.com/Nevoris-Technologies/DualMindAI-Models/releases/download/whisper-v1.0.0/public.txt) · [Checksums](https://github.com/Nevoris-Technologies/DualMindAI-Models/releases/download/whisper-v1.0.0/SHA256SUMS.txt)

The app checks the catalog signature, exact byte counts and SHA-256 digests before activating the model. For manual verification compare the public key fingerprint with a trusted copy from the app. The signature covers the original bytes of `catalog.json`. Both key and signature use Base64. The key is DER SubjectPublicKeyInfo.

Aplikacija pred namestitvijo preveri digitalni podpis kataloga, dolžino datotek in kontrolne vsote SHA-256. Za ročno preverjanje primerjajte prstni odtis ključa z zaupanja vredno kopijo iz aplikacije. Podpis zajema izvirne bajte kataloga. Ključ in podpis sta zapisana v Base64.

- **RSA-3072 · PKCS#1 v1.5 · SHA-256**
- **SPKI SHA-256** `e94d74f964ec5b476f8444c0eccc24d0092ba7e166e2bf87853698e21092e929`

## Sources and licenses · Izvor in licence

| Model | Source / Vir | Distribution notes / Pogoji |
| --- | --- | --- |
| Small SL | [samolego · Whisper Small Slovenian](https://huggingface.co/samolego/whisper-small-slovenian/tree/4f7ea599bf463826ed812289d0132e3385ce9260) | ARTUR 1.0 · Apache 2.0, MIT, CC BY-SA 4.0 |
| Tiny SL | [blko · Whisper Tiny SL ARTUR Full FT](https://huggingface.co/blko/whisper-tiny-sl-artur-full-ft/tree/d05e92a1bcee9edf695b7c30d7242532c6cb8fe3) | ARTUR 1.0 · Apache 2.0, MIT, CC BY-SA 4.0 |
| Small | [OpenAI Whisper](https://github.com/openai/whisper) · [k2-fsa INT8 export](https://github.com/k2-fsa/sherpa-onnx/releases/download/asr-models/sherpa-onnx-whisper-small.tar.bz2) | MIT · Upstream files unchanged / Nespremenjene datoteke iz vira |
| Tiny | [OpenAI Tiny, pinned revision](https://huggingface.co/openai/whisper-tiny/tree/169d4a4341b33bc18d8881c4b69c2e104e1cc0af) | Apache 2.0 and MIT · ONNX conversion and INT8 quantization / Pretvorba v ONNX in kvantizacija INT8 |

### ARTUR 1.0 / CLARIN.SI

The Slovenian models were fine-tuned by samolego and blko using **ARTUR 1.0 / CLARIN.SI** ([audio](https://hdl.handle.net/11356/1776), [transcripts](https://hdl.handle.net/11356/1772), Verdonik et al., 2023). Nevoris Technologies exported the two checkpoints to separate ONNX encoder and decoder graphs and applied INT8 quantization. The original model cards identify Apache 2.0. OpenAI Whisper and the token table retain MIT notices. The dataset and our contributions to the Slovenian adaptations are covered by CC BY-SA 4.0. Keep attribution, mark further changes and share covered adaptations under the same terms. The release includes no recordings or transcripts.

Slovenska modela sta avtorja samolego in blko prilagodila z zbirko **ARTUR 1.0 / CLARIN.SI** ([zvok](https://hdl.handle.net/11356/1776), [prepisi](https://hdl.handle.net/11356/1772), Verdonik in drugi, 2023). Nevoris Technologies je oba modela pretvoril v ločena kodirnika in dekodirnika ONNX ter izvedel kvantizacijo INT8. Izvorni kartici navajata Apache 2.0. Za Whisper in slovar ohranjamo pripis MIT. Za zbirko in naše prispevke k slovenskima predelavama velja CC BY-SA 4.0. Ohranite pripise, označite spremembe in zajete predelave delite pod enakimi pogoji. Izdaja ne vsebuje posnetkov ali prepisov.

[CC BY-SA 4.0 · full text / celotno besedilo](LICENSE-CC-BY-SA-4.0.txt) · [Attribution and changes / Pripisi in spremembe](NOTICE.txt) · [MIT](LICENSE-Whisper.txt) · [Apache 2.0](LICENSE-Apache-2.0.txt)

Upstream names identify the model sources. No affiliation or endorsement is implied. Navedba avtorjev in virov ne pomeni uradnega partnerstva ali njihove podpore.
