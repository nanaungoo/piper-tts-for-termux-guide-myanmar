# 🎤 Voice Models များ — အသံမော်ဒယ်များ အသုံးပြုခြင်း

---

## 🎯 Voice Models ဆိုတာ ဘာလဲ?

**Voice Model** သည် specific language/accent/style အတွက် trained neural network model ဖြစ်ပါသည်။ Piper တွင် model တစ်ခုတွင် files ၂ ခု ပါဝင်ပါသည်:

```
model_name.onnx          ← Neural network model (audio synthesis)
model_name.onnx.json     ← Model configuration (metadata)
```

---

## 📥 Voice Models Download ခြင်း

### Hugging Face မှ Download

Piper voice models များကို [Hugging Face](https://huggingface.co/rhasspy/piper-voices) တွင် ရှာဖွေနိုင်ပါသည်။

```bash
# Download directory ဖန်တီးခြင်း
mkdir -p ~/voices && cd ~/voices

# English (US) - Lessac Medium
wget https://huggingface.co/rhasspy/piper-voices/resolve/main/en/en_US/lessac/medium/en_US-lessac-medium.onnx
wget https://huggingface.co/rhasspy/piper-voices/resolve/main/en/en_US/lessac/medium/en_US-lessac-medium.onnx.json
```

---

## 🌍 ရရှိနိုင်သော Languages များ

| Language | Model | Quality |
|----------|-------|---------|
| English (US) | en_US-lessac-medium | ⭐⭐⭐ |
| English (GB) | en_GB-alba-medium | ⭐⭐⭐ |
| German | de_DE-thorsten-medium | ⭐⭐⭐ |
| French | fr_FR-siwis-medium | ⭐⭐⭐ |
| Spanish | es_ES-sharvard-medium | ⭐⭐⭐ |
| Chinese | zh_CN-huayan-medium | ⭐⭐⭐ |
| Japanese | jp_JP-kokoro-medium | ⭐⭐ |
| Korean | ko_KR-jangmi-medium | ⭐⭐ |
| Myanmar | (community models) | ⭐⭐ |
| Persian | fa_IR-gyro-medium | ⭐⭐⭐ |

---

## 📊 Model Quality Levels

| Quality | File Size | Speed | Use Case |
|---------|-----------|-------|----------|
| **x-low** | ~15 MB | Fastest | Low-end devices |
| **low** | ~25 MB | Fast | Quick preview |
| **medium** | ~50 MB | Balanced | General use |
| **high** | ~100 MB | Slower | Best quality |

### Model Name Format

```
{language}_{country}-{speaker}-{quality}.onnx

ဥပမာ:
en_US-lessac-medium.onnx
│    │     │      │
│    │     │      └─ Quality level
│    │     └─ Speaker name
│    └─ Country code
└─ Language code
```

---

## 🎯 Model ရွေးချယ်နည်း

### Speed vs Quality

```bash
# မြန်မြန် run ချင်ပါက (x-low)
./piper -m en_US-lessac-x_low -- "text"

# Quality ကောင်းကောင်း လိုချင်ပါက (high)
./piper -m en_US-lessac-high -- "text"

# ဟန်ချက်ညီညီ (medium - recommended)
./piper -m en_US-lessac-medium -- "text"
```

---

## 📂 Model Files စီမံခြင်း

### Directory Structure

```
~/voices/
├── en_US-lessac-medium.onnx
├── en_US-lessac-medium.onnx.json
├── de_DE-thorsten-medium.onnx
├── de_DE-thorsten-medium.onnx.json
├── fa_IR-gyro-medium.onnx
└── fa_IR-gyro-medium.onnx.json
```

### Model List ကြည့်ခြင်း

```bash
ls ~/voices/*.onnx | sed 's/.onnx$//' | xargs -I {} basename {}
```

---

## 🔄 Multiple Languages အသုံးပြုခြင်း

### Language Switch Script

```bash
#!/bin/bash
# multi-lang-tts.sh

export LD_LIBRARY_PATH=./install/lib
export ESPEAK_DATA_PATH=./install/espeak-ng-data
export PIPER_VOICE_PATH=~/voices

LANG="$1"
TEXT="$2"

case "$LANG" in
  en) MODEL="en_US-lessac-medium" ;;
  de) MODEL="de_DE-thorsten-medium" ;;
  fr) MODEL="fr_FR-siwis-medium" ;;
  fa) MODEL="fa_IR-gyro-medium" ;;
  *)  echo "Unknown language: $LANG"; exit 1 ;;
esac

echo "$TEXT" |
  ./piper -m "$MODEL" --output-raw - |
  play -q -r 22050 -c 1 -e float -b 32 -t raw -
```

```bash
# အသုံးပြုပုံ
./multi-lang-tts.sh en "Hello World"
./multi-lang-tts.sh de "Hallo Welt"
./multi-lang-tts.sh fa "سلام دنیا"
```

---

## 📥 Model Download Script

```bash
#!/bin/bash
# download-model.sh

BASE_URL="https://huggingface.co/rhasspy/piper-voices/resolve/main"
VOICE_DIR=~/voices

mkdir -p "$VOICE_DIR"

download_model() {
    local lang="$1"
    local country="$2"
    local speaker="$3"
    local quality="$4"
    
    local name="${lang}_${country}-${speaker}-${quality}"
    local path="${lang}/${lang}_${country}/${speaker}/${quality}"
    
    echo "Downloading ${name}..."
    wget -q -P "$VOICE_DIR" "${BASE_URL}/${path}/${name}.onnx"
    wget -q -P "$VOICE_DIR" "${BASE_URL}/${path}/${name}.onnx.json"
    echo "Done: ${name}"
}

# အသုံးပြုပုံ
download_model "en" "US" "lessac" "medium"
download_model "de" "DE" "thorsten" "medium"
```

---

## 📊 Model Information ကြည့်ခြင်း

```bash
# Model JSON config ကြည့်ခြင်း
cat ~/voices/en_US-lessac-medium.onnx.json | python3 -m json.tool
```

Output:
```json
{
    "audio": {
        "sample_rate": 22050
    },
    "espeak": {
        "voice": "en-us"
    },
    "inference": {
        "noise_scale": 0.667,
        "length_scale": 1.0,
        "noise_w": 0.8
    }
}
```

---

## 🎛️ Inference Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `noise_scale` | 0.667 | Voice variation (0.0-1.0) |
| `length_scale` | 1.0 | Speech speed (lower=faster) |
| `noise_w` | 0.8 | Phoneme timing variation |

---

> ⏭️ **နောက်အဆင့်:** [12 — Automation](./12-advanced-automation.md)
