# 📖 Piper TTS Overview — Piper TTS ဆိုတာ ဘာလဲ?

---

## 🎯 Piper TTS ဆိုတာ ဘာလဲ?

**Piper** သည် **Text-to-Speech (TTS)** engine တစ်ခုဖြစ်ပြီး စာသားကို အသံသို့ ပြောင်းပေးသော software ဖြစ်ပါသည်။

### အဓိက အင်္ဂါရပ်များ

| အင်္ဂါရပ် | ရှင်းလင်းချက် |
|---------|-------------|
| **Local Execution** | Internet ချိတ်ဆက်စရာ မလိုအပ်ပါ။ ဖုန်းပေါ်တွင် directly run ပါသည်။ |
| **Neural TTS** | ONNX Runtime အသုံးပြုသော deep learning model ဖြစ်ပါသည်။ |
| **Lightweight** | Resource အသုံးပြုမှု နည်းပါးပြီး mobile device များတွင် run နိုင်ပါသည်။ |
| **Multi-language** | ဘာသာစကား အမျိုးမျိုးအတွက် voice models များ ရရှိနိုင်ပါသည်။ |
| **Open Source** | Free နှင့် Open Source License ဖြစ်ပါသည်။ |

---

## 🏗️ Architecture — Piper ၏ လုပ်ဆောင်ပုံ

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│   Input Text    │────▶│  Piper Engine    │────▶│  Audio Output   │
│  (စာသား)        │     │  (libpiper.so)   │     │  (RAW/ WAV)     │
└─────────────────┘     └──────────────────┘     └─────────────────┘
                              │
                              ▼
                    ┌──────────────────┐
                    │  Voice Model     │
                    │  (.onnx + .json) │
                    └──────────────────┘
                              │
                              ▼
                    ┌──────────────────┐
                    │  ONNX Runtime    │
                    │  (libonnxruntime)│
                    └──────────────────┘
```

### အဓိက Components များ

1. **libpiper.so** — Piper TTS engine library
2. **ONNX Runtime** — Neural network inference engine
3. **Voice Model** (`.onnx` + `.onnx.json`) — ဘာသာစကားအလိုက် trained model
4. **espeak-ng-data** — Phoneme conversion အတွက် linguistic data
5. **piper CLI** — Command-line interface

---

## 📊 TTS Pipeline

```
Text → eSpeak (Phonemize) → ONNX Model (Synthesize) → Raw Audio → Speaker
```

1. **Text Input** — စာသားထည့်သွင်းခြင်း
2. **Phonemize** — eSpeak-ng ဖြင့် phonemes သို့ ပြောင်းခြင်း
3. **Synthesize** — ONNX model ဖြင့် audio waveform ထုတ်ခြင်း
4. **Playback** — sox ဖြင့် audio play ခြင်း

---

## 🔍 ဘာကြောင့် Piper TTS ကို Termux တွင် သုံးသလဲ?

| အကြောင်းရင်း | ရှင်းလင်းချက် |
|-------------|-------------|
| **Privacy** | Data အားလုံး local တွင်သာ ရှိပြီး server သို့ ပို့စရာ မလိုပါ |
| **Offline** | Internet မလိုအပ်ပါ |
| **Speed** | Device ပေါ်တွင် directly run သောကြောင့် latency နည်းပါးပါသည် |
| **Free** | API fees မရှိပါ |
| **Customizable** | မိမိကြိုက်နှစ်သက်သော voice model ကို ရွေးချယ်နိုင်ပါသည် |

---

> ⏭️ **နောက်အဆင့်:** [02 — Termux Setup](./02-beginner-termux-setup.md)
