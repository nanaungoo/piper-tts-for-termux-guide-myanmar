# 🤖 Automation & Scripting — အလိုအလျောက် လုပ်ဆောင်ခြင်း

---

## 🎯 ဘာကြောင့် Automation လိုအပ်သလဲ?

Command ရှည်ကြီးများကို တစ်ကြိမ်ချင်း type လုပ်ခြင်းထက် script ဖြင့် automate လုပ်ခြင်းက:

- **အချိန် သက်သာ**ခြင်း
- **မှားနိုင်ခြေ နည်းပါး**ခြင်း
- **ထပ်ခါထပ်ခါ အသုံးပြု**နိုင်ခြင်း
- **Batch processing** လုပ်နိုင်ခြင်း

---

## 📝 Script 1: Basic TTS Wrapper

```bash
#!/bin/bash
# tts.sh — Simple TTS wrapper

# Configuration
export LD_LIBRARY_PATH=./install/lib
export ESPEAK_DATA_PATH=./install/espeak-ng-data
export PIPER_VOICE_PATH=~/voices
MODEL="en_US-lessac-medium"

# Input
TEXT="${1:-No text provided}"

# Synthesize and play
echo "$TEXT" |
  ./piper -m "$MODEL" --output-raw - |
  play -q -r 22050 -c 1 -e float -b 32 -t raw -
```

```bash
chmod +x tts.sh
./tts.sh "Hello, this is a test"
```

---

## 📝 Script 2: File-to-Speech

```bash
#!/bin/bash
# file2speech.sh — Text file ကို အသံဖြင့် ဖတ်ခြင်း

export LD_LIBRARY_PATH=./install/lib
export ESPEAK_DATA_PATH=./install/espeak-ng-data
export PIPER_VOICE_PATH=~/voices

FILE="$1"
MODEL="${2:-en_US-lessac-medium}"

if [ ! -f "$FILE" ]; then
    echo "Error: File not found: $FILE"
    exit 1
fi

cat "$FILE" |
  ./piper -m "$MODEL" --output-raw - |
  play -q -r 22050 -c 1 -e float -b 32 -t raw -
```

```bash
./file2speech.sh document.txt
./file2speech.sh article.txt de_DE-thorsten-medium
```

---

## 📝 Script 3: Text-to-WAV File

```bash
#!/bin/bash
# tts2wav.sh — Text ကို WAV file အဖြစ် save ခြင်း

export LD_LIBRARY_PATH=./install/lib
export ESPEAK_DATA_PATH=./install/espeak-ng-data
export PIPER_VOICE_PATH=~/voices

TEXT="$1"
OUTPUT="${2:-output.wav}"
MODEL="${3:-en_US-lessac-medium}"

# RAW output ထုတ်ခြင်း
echo "$TEXT" |
  ./piper -m "$MODEL" --output-raw - > /tmp/tts_raw.tmp

# WAV format သို့ ပြောင်းခြင်း
sox -r 22050 -c 1 -e float -b 32 /tmp/tts_raw.tmp "$OUTPUT"

rm /tmp/tts_raw.tmp
echo "Saved: $OUTPUT"
```

```bash
./tts2wav.sh "Hello World" hello.wav
./tts2wav.sh "你好" ni_hao.wav zh_CN-huayan-medium
```

---

## 📝 Script 4: Batch Processing

```bash
#!/bin/bash
# batch-tts.sh — Text files အများအပြားကို batch convert ခြင်း

export LD_LIBRARY_PATH=./install/lib
export ESPEAK_DATA_PATH=./install/espeak-ng-data
export PIPER_VOICE_PATH=~/voices

INPUT_DIR="${1:-./texts}"
OUTPUT_DIR="${2:-./audio}"
MODEL="${3:-en_US-lessac-medium}"

mkdir -p "$OUTPUT_DIR"

for txt_file in "$INPUT_DIR"/*.txt; do
    filename=$(basename "$txt_file" .txt)
    echo "Processing: $filename"
    
    cat "$txt_file" |
      ./piper -m "$MODEL" --output-raw - |
      sox -r 22050 -c 1 -e float -b 32 - "$OUTPUT_DIR/${filename}.wav"
done

echo "Batch complete: $(ls "$OUTPUT_DIR"/*.wav | wc -l) files"
```

```bash
# ./texts/ directory ထဲတွင် .txt files များ ထားပါ
# ./audio/ directory ထဲတွင် .wav files များ ရရှိမည်
./batch-tts.sh ./texts ./audio
```

---

## 📝 Script 5: Clipboard Reader

```bash
#!/bin/bash
# clipboard-tts.sh — Clipboard ရှိ text ကို ဖတ်ခြင်း

export LD_LIBRARY_PATH=./install/lib
export ESPEAK_DATA_PATH=./install/espeak-ng-data
export PIPER_VOICE_PATH=~/voices

MODEL="${1:-en_US-lessac-medium}"

# Termux clipboard မှ text ရယူခြင်း
TEXT=$(termux-clipboard-get)

if [ -z "$TEXT" ]; then
    echo "Clipboard is empty"
    exit 1
fi

echo "$TEXT" |
  ./piper -m "$MODEL" --output-raw - |
  play -q -r 22050 -c 1 -e float -b 32 -t raw -
```

---

## 📝 Script 6: TTS with Speed Control

```bash
#!/bin/bash
# tts-speed.sh — Speed control ဖြင့် TTS

export LD_LIBRARY_PATH=./install/lib
export ESPEAK_DATA_PATH=./install/espeak-ng-data
export PIPER_VOICE_PATH=~/voices

TEXT="$1"
SPEED="${2:-1.0}"  # 0.5=slow, 1.0=normal, 2.0=fast
MODEL="${3:-en_US-lessac-medium}"

echo "$TEXT" |
  ./piper -m "$MODEL" --output-raw - |
  sox -r 22050 -c 1 -e float -b 32 - -t raw - tempo "$SPEED" |
  play -q -r 22050 -c 1 -e float -b 32 -t raw -
```

```bash
./tts-speed.sh "Hello World" 0.8   # နှေးနှေး
./tts-speed.sh "Hello World" 1.0   # ပုံမှန်
./tts-speed.sh "Hello World" 1.5   # မြန်မြန်
```

---

## 📝 Script 7: Interactive TTS REPL

```bash
#!/bin/bash
# tts-repl.sh — Interactive text-to-speech

export LD_LIBRARY_PATH=./install/lib
export ESPEAK_DATA_PATH=./install/espeak-ng-data
export PIPER_VOICE_PATH=~/voices

MODEL="${1:-en_US-lessac-medium}"

echo "🎤 Piper TTS REPL (type 'quit' to exit)"
echo "Model: $MODEL"
echo "---"

while true; do
    read -p "> " text
    
    if [ "$text" = "quit" ] || [ "$text" = "exit" ]; then
        echo "Goodbye!"
        break
    fi
    
    if [ -n "$text" ]; then
        echo "$text" |
          ./piper -m "$MODEL" --output-raw - |
          play -q -r 22050 -c 1 -e float -b 32 -t raw -
    fi
done
```

---

## 📝 Script 8: Complete Build Script

```bash
#!/bin/bash
# build-piper.sh — Piper TTS full build script

set -e  # Error ဖြစ်ပါက ရပ်ခြင်း

echo "📦 Installing prerequisites..."
pkg update -y && pkg install -y git cmake build-essential termux-api sox patchelf

echo "📁 Cloning repository..."
mkdir -p ~/piper-tts && cd ~/piper-tts
git clone https://github.com/OHF-Voice/piper1-gpl.git
cd piper1-gpl/libpiper

echo "⚙️ Building libpiper.so..."
cmake -Bbuild -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=$PWD/install
cmake --build build
cmake --install build
mv ./install/libpiper.so ./install/lib/

echo "🔍 Checking ONNX Runtime requirement..."
readelf -Ws ./install/lib/libpiper.so | grep OrtGetApiBase

echo "📥 Downloading ONNX Runtime..."
cd ~/piper-tts
wget -q https://repo1.maven.org/maven2/com/microsoft/onnxruntime/onnxruntime-android/1.22.0/onnxruntime-android-1.22.0.aar
unzip -o onnxruntime-android-1.22.0.aar -d onnx-extracted
cp onnx-extracted/jni/arm64-v8a/libonnxruntime.so ./piper1-gpl/libpiper/install/lib/

echo "🩹 Patching libpiper.so..."
cd piper1-gpl/libpiper
patchelf --replace-needed libonnxruntime.so.1 libonnxruntime.so install/lib/libpiper.so 2>/dev/null || true

echo "👷 Compiling CLI..."
g++ piper.cpp -I./install/include -L./install/lib -lpiper -o piper

echo "✅ Build complete!"
echo "Run: cd ~/piper-tts/piper1-gpl/libpiper && ./piper --help"
```

---

## 💡 Tips

- `set -e` — Error ဖြစ်ပါက script ကို ရပ်ပါ
- `set -x` — Debug mode (command တစ်ခုချင်းစီ ပြပါ)
- `"$variable"` — Quote ထားခြင်းဖြင့် space ပါသော values များကို handle လုပ်ပါ

---

> ⏭️ **နောက်အဆင့်:** [13 — Troubleshooting](./13-advanced-troubleshooting.md)
