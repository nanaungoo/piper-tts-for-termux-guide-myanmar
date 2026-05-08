# ⚡ Quick Start — Deb Package ဖြင့် အမြန်သုံးခြင်း

---

## 🎯 အမြန်နည်း (Quick Install)

Piper TTS ကို build မလုပ်ချင်ပါက pre-built **deb package** ဖြင့် အမြန် install လုပ်နိုင်ပါသည်။

---

## 📥 Step 1: espeak-ng Install ခြင်း

```bash
apt update && apt install espeak-ng
```

espeak-ng သည် phoneme conversion engine ဖြစ်ပြီး Piper TTS အတွက် မဖြစ်မနေ လိုအပ်ပါသည်။

---

## 📥 Step 2: Deb Package Download ခြင်း

Repository ၏ [Releases page](https://github.com/gyroing/piper-tts-for-termux) မှ deb package ကို download ရယူပါ။

```bash
# wget သို့မဟုတ် curl ဖြင့် download ခြင်း
# (Release URL ကို သင့် version အတိုင်း ပြောင်းပါ)
wget https://github.com/gyroing/piper-tts-for-termux/releases/download/v1.0/piper-tts-cli-1.0.deb
```

---

## 📥 Step 3: Deb Package Install ခြင်း

```bash
apt install -f ./piper-tts-cli-1.0.deb
```

> `-f` flag သည် missing dependencies များကို automatic install လုပ်ပေးပါသည်။

---

## ✅ Step 4: Install စစ်ဆေးခြင်း

```bash
piper --help
```

Output:

```
Usage:
  piper [OPTIONS] [-- TEXT]
  echo "TEXT" | piper [OPTIONS]

Description:
  piper-tts-cli is a lightweight text-to-speech (TTS) command-line interface
  for Termux using Piper and eSpeak-ng.

Options:
  -m, --model MODEL_NAME    ONNX voice model name (without .onnx extension). Required.
  -f, --file OUTPUT_FILE    Write audio to RAW file. Default: 'output.raw'
  --output-raw -            Write audio to stdout (for piping to players)
  -- TEXT                   Input text (or read from stdin)

Environment Variables:
  ESPEAK_DATA_PATH          eSpeak-ng data directory (optional)
  PIPER_VOICE_PATH          Voice models directory (optional)
```

---

## 🎤 Step 5: ပထမဆုံး TTS စမ်းသပ်ခြင်း

### Voice Model Download ခြင်း

Hugging Face မှ voice model download ရယူပါ:

```bash
mkdir -p ~/voices
cd ~/voices

# English model (ဥပမာ)
wget https://huggingface.co/rhasspy/piper-voices/resolve/main/en/en_US/lessac/medium/en_US-lessac-medium.onnx
wget https://huggingface.co/rhasspy/piper-voices/resolve/main/en/en_US/lessac/medium/en_US-lessac-medium.onnx.json
```

### Text-to-Speech Run ခြင်း

```bash
echo "Hello, welcome to Piper TTS!" |
  PIPER_VOICE_PATH=~/voices \
  piper -m en_US-lessac-medium --output-raw - |
  play -q -r 22050 -c 1 -e float -b 32 -t raw -
```

---

## 🎯 Command ရှင်းလင်းချက်

```
echo "Hello..." | PIPER_VOICE_PATH=~/voices piper -m en_US-lessac-medium --output-raw - | play -q -r 22050 -c 1 -e float -b 32 -t raw -
│                    │                              │                │                │
│                    │                              │                │                └─ sox ဖြင့် audio play
│                    │                              │                └─ stdout သို့ output
│                    │                              └─ model name
│                    └─ model path
└─ input text (pipe)
```

---

## 💡 အသုံးဝင်သော ဥပမာများ

### Clipboard မှ text ဖတ်ခြင်း
```bash
echo "$(termux-clipboard-get)" |
  PIPER_VOICE_PATH=~/voices \
  piper -m en_US-lessac-medium --output-raw - |
  play -q -r 22050 -c 1 -e float -b 32 -t raw -
```

### File သို့ save ခြင်း
```bash
piper -m en_US-lessac-medium -f output.raw -- "Hello world"
```

### Stdin မှ ဖတ်ခြင်း
```bash
echo "Hello world" | piper -m en_US-lessac-medium -f
```

---

## 🔧 Common Issues

| ပြဿနာ | ဖြေရှင်းချက် |
|--------|-----------|
| `command not found: piper` | Package install ပြန်လုပ်ပါ |
| `espeak-ng-data not found` | `apt install espeak-ng` run ပါ |
| `model not found` | `PIPER_VOICE_PATH` set ဖြစ်မဖြစ် စစ်ပါ |
| No audio output | `sox` install ဖြစ်မဖြစ် စစ်ပါ |

---

> ⏭️ **နောက်အဆင့်:** [05 — Repository Clone](./05-intermediate-clone-repo.md) (Build from source အတွက်)
