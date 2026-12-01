# How well does speech-to-text understand regional Vietnamese?

ElevenLabs advertises about 3.5% word error rate on Vietnamese. That number comes from FLEURS, people reading Wikipedia sentences in a standard accent. Nobody has published how the big models do on **Central**, **Southern** or **Northern** regional speech.

This repo measures it.

## Results

Run 1, 1 Dec 2026.

| Model | North | Central | South | All |
|---|---|---|---|---|
| ElevenLabs Scribe (scribe_v1) | 6.4 | **10.8** | 8.7 | 8.6 |
| Whisper large-v3 | *pending* | | | |
| PhoWhisper-large | *pending* | | | |

Word error rate (%), lower is better. 150 clips per region, 2.41 audio hours in total (North 0.80 h, Central 0.77 h, South 0.84 h). Whisper and PhoWhisper are pending because the free Colab GPU hit its quota mid-run.

- ElevenLabs advertises ~3.5% on Vietnamese (FLEURS, read speech). On real regional speech it's 6.4% in the North and **10.8% in Central, about 3× the advertised number**.
- Worst provinces: Hà Tĩnh 14.2%, Lâm Đồng 12.7%, Đà Nẵng 12.6%, Bạc Liêu 12.3%. Best: Sơn La 4.7%, Hà Nội 5.3%. Hà Tĩnh is ~2.7× Hà Nội. (10–29 clips per province, so these are indicative; see `results/wer_by_province_elevenlabs.csv`.)
- Not a number-formatting artefact: dropping the 49 clips where the model wrote digits (e.g. "2015" for "hai ngàn không trăm mười lăm") gives North 5.8 / Central 10.1 / South 7.9.
- ViMD is provincial TV, which is the easy case. Interviewees speak slowly and carefully, often do several takes to get their pronunciation right, and use clean mics. Everyday speech, phone calls, older people and strong rural accents will be harder, so these numbers are a floor. Real-world error will be higher.

For reference, the ViMD paper (EMNLP 2024) reported, for small models: PhoWhisper-base 15.0 / 24.2 / 17.9 and Whisper-base 26.4 / 39.9 / 29.5 (North / Central / South).

## How it works

- **Data:** test split of [ViMD](https://huggingface.co/datasets/nguyendv02/ViMD_Dataset) (Nguyen et al., EMNLP 2024), 63 provinces, real local speakers from provincial TV. A random sample, balanced by region.
- **Text:** lowercased, punctuation removed, Unicode NFC, then WER with `jiwer`.
- **Run it:** open `regional_asr_benchmark.ipynb` in Google Colab with a T4 GPU.

## Licence note

ViMD is CC BY-NC-ND 4.0. This repo only evaluates models on it and publishes scores and transcripts of model output. It does not redistribute ViMD audio or train on it.

## What's next

ViMD only splits North / Central / South and comes from TV. Next: a CC-BY test set with miền Tây, the northern mountains, Northern coastal provinces, older speakers and phone audio, so anyone, including companies, can test against it.

Built by Nguyễn Trung Hiếu, founder of Nón Lá.
