# 🔧 Environment Variables များ — Configuration System

---

## 🎯 Environment Variables ဆိုတာ ဘာလဲ?

**Environment Variables** များသည် program များ run နေစဉ် system-wide configuration values များ သတ်မှတ်ပေးသော key-value pairs ဖြစ်ပါသည်။

Piper TTS တွင် environment variables ၃ ခု အဓိက အသုံးပြုပါသည်။

---

## 📋 Piper TTS Environment Variables

### 1️⃣ ESPEAK_DATA_PATH

| အချက် | ရှင်းလင်းချက် |
|--------|-------------|
| **ရည်ရွယ်ချက်** | eSpeak-ng linguistic data directory ကို သတ်မှတ်ပေးခြင်း |
| **လိုအပ်ပုံ** | Text → Phoneme conversion အတွက် |
| **Optional** | Yes (system-wide install ဖြစ်ပါက မလိုပါ) |

```bash
# Set ခြင်း
export ESPEAK_DATA_PATH=/path/to/espeak-ng-data

# ဥပမာ
export ESPEAK_DATA_PATH=./install/espeak-ng-data
```

**ဘယ်အခါ သတ်မှတ်ရသလဲ?**
- eSpeak-ng ကို system-wide install မလုပ်ထားပါက
- Custom espeak-ng-data directory အသုံးပြုပါက

---

### 2️⃣ PIPER_VOICE_PATH

| အချက် | ရှင်းလင်းချက် |
|--------|-------------|
| **ရည်ရွယ်ချက်** | Voice model files (`.onnx`, `.onnx.json`) directory ကို သတ်မှတ်ပေးခြင်း |
| **လိုအပ်ပုံ** | Model loading အတွက် |
| **Optional** | Yes (current directory တွင် ရှိပါက မလိုပါ) |

```bash
# Set ခြင်း
export PIPER_VOICE_PATH=/path/to/voice/models

# ဥပမာ
export PIPER_VOICE_PATH=~/voices
```

**Directory structure:**
```
~/voices/
├── en_US-lessac-medium.onnx
├── en_US-lessac-medium.onnx.json
├── fa_IR-gyro-medium.onnx
└── fa_IR-gyro-medium.onnx.json
```

---

### 3️⃣ LD_LIBRARY_PATH

| အချက် | ရှင်းလင်းချက် |
|--------|-------------|
| **ရည်ရွယ်ချက်** | Shared library (`.so`) files ရှာဖွေရန် paths သတ်မှတ်ပေးခြင်း |
| **လိုအပ်ပုံ** | Runtime library loading အတွက် |
| **Optional** | No (မဖြစ်မနေ သတ်မှတ်ရပါသည်) |

```bash
# Set ခြင်း
export LD_LIBRARY_PATH=./install/lib

# Multiple paths
export LD_LIBRARY_PATH=/path1/lib:/path2/lib
```

---

## 🔄 Variables သတ်မှတ်နည်းများ

### နည်းလမ်း ၁: Inline (တစ်ကြိမ်တည်း)

```bash
LD_LIBRARY_PATH=./install/lib ./piper -m model -- "text"
```

### နည်းလမ်း ၂: export (Session-wide)

```bash
export LD_LIBRARY_PATH=./install/lib
export ESPEAK_DATA_PATH=./install/espeak-ng-data
export PIPER_VOICE_PATH=./install

# ပြီးမှ piper run ခြင်း
./piper -m model -- "text"
```

### နည်းလမ်း ၃: Shell Profile (Permanent)

```bash
# ~/.bashrc သို့ ထည့်ခြင်း
echo 'export LD_LIBRARY_PATH=./install/lib' >> ~/.bashrc
echo 'export PIPER_VOICE_PATH=~/voices' >> ~/.bashrc
source ~/.bashrc
```

---

## 📊 Environment Variables Summary Table

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `ESPEAK_DATA_PATH` | Optional | Current dir | eSpeak-ng data path |
| `PIPER_VOICE_PATH` | Optional | Current dir | Voice models path |
| `LD_LIBRARY_PATH` | **Required** | System default | Shared library paths |

---

## 🧪 Variables စစ်ဆေးခြင်း

### လက်ရှိ values ကြည့်ခြင်း

```bash
echo $LD_LIBRARY_PATH
echo $ESPEAK_DATA_PATH
echo $PIPER_VOICE_PATH
```

### ရှိသမျှ environment variables အားလုံး ကြည့်ခြင်း

```bash
env | grep -i piper
env | grep -i espeak
env | grep -i ld_lib
```

---

## 💡 Practical Examples

### အပြည့်အစုံ Run Command

```bash
echo "Hello World" |
  LD_LIBRARY_PATH=./install/lib \
  ESPEAK_DATA_PATH=./install/espeak-ng-data \
  PIPER_VOICE_PATH=./install \
  ./piper -m en_US-lessac-medium --output-raw - |
  play -q -r 22050 -c 1 -e float -b 32 -t raw -
```

### Script Version

```bash
#!/bin/bash
# piper-tts.sh

export LD_LIBRARY_PATH=./install/lib
export ESPEAK_DATA_PATH=./install/espeak-ng-data
export PIPER_VOICE_PATH=./install

TEXT="$1"
MODEL="${2:-en_US-lessac-medium}"

echo "$TEXT" |
  ./piper -m "$MODEL" --output-raw - |
  play -q -r 22050 -c 1 -e float -b 32 -t raw -
```

```bash
# အသုံးပြုပုံ
chmod +x piper-tts.sh
./piper-tts.sh "Hello World"
./piper-tts.sh "你好世界" zh_CN-huayan-medium
```

---

## ⚠️ Common Issues

| ပြဿနာ | ဖြေရှင်းချက် |
|--------|-----------|
| `libpiper.so not found` | `LD_LIBRARY_PATH` set ပါ |
| `espeak-ng-data not found` | `ESPEAK_DATA_PATH` set ပါ |
| `model not found` | `PIPER_VOICE_PATH` set ပါ |
| Variables not persisting | `~/.bashrc` တွင် export ပါ |

---

> ⏭️ **နောက်အဆင့်:** [11 — Voice Models](./11-advanced-voice-models.md)
