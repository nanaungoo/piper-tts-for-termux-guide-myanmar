# 🌐 ONNX Runtime Setup — Neural Network Inference Engine

---

## 🎯 ONNX Runtime ဆိုတာ ဘာလဲ?

**ONNX Runtime** သည် Microsoft မှ ဖန်တီးသော **neural network inference engine** ဖြစ်ပါသည်။ ONNX (Open Neural Network Exchange) format ဖြင့် trained model များကို run ပေးပါသည်။

### Piper တွင် ဘာကြောင့် လိုအပ်သလဲ?

```
Voice Model (.onnx) → [ONNX Runtime] → Audio Data
```

Piper ၏ voice models များသည် ONNX format တွင် ရှိသောကြောင့် ONNX Runtime မပါဘဲ model ကို run မရပါ။

---

## 🔍 Step 1: ONNX Runtime Version စစ်ဆေးခြင်း

### ဘယ် version လိုအပ်သလဲ?

libpiper.so က ဘယ် ONNX Runtime symbols တွေ လိုအပ်သလဲ စစ်ဆေးပါ:

```bash
readelf -Ws ./install/lib/libpiper.so | grep OrtGetApiBase
```

Output:
```
   123: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND OrtGetApiBase
```

`OrtGetApiBase` symbol ပါပါက ONNX Runtime version 1.14+ လိုအပ်ပါသည်။

### Dependency အပြည့်အစုံ ကြည့်ခြင်း

```bash
readelf -d ./install/lib/libpiper.so | grep onnx
```

Output:
```
 0x0000000000000001 (NEEDED) Shared library: [libonnxruntime.so]
```

> **မှတ်ချက်:** Version 1.22.0 ကို လက်ရှိတွင် အသုံးပြုပါသည်။

---

## 📥 Step 2: ONNX Runtime Download ခြင်း

### Maven Repository မှ Download

**URL:** `https://repo1.maven.org/maven2/com/microsoft/onnxruntime/onnxruntime-android/`

```bash
# Download directory ဖန်တီးခြင်း
mkdir -p ~/onnx-download && cd ~/onnx-download

# ONNX Runtime 1.22.0 download ခြင်း
wget https://repo1.maven.org/maven2/com/microsoft/onnxruntime/onnxruntime-android/1.22.0/onnxruntime-android-1.22.0.aar
```

> `.aar` (Android Archive) သည် Android library package format ဖြစ်ပါသည်။ ZIP format နှင့် ဆင်တူပါသည်။

---

## 📦 Step 3: AAR File Extract ခြင်း

```bash
unzip onnxruntime-android-1.22.0.aar -d onnx-extracted
```

Extracted directory structure:

```
onnx-extracted/
├── AndroidManifest.xml
├── classes.jar
├── jni/
│   ├── arm64-v8a/
│   │   └── libonnxruntime.so    ← ဒီ file လိုအပ်ပါသည်
│   ├── armeabi-v7a/
│   │   └── libonnxruntime.so
│   ├── x86/
│   │   └── libonnxruntime.so
│   └── x86_64/
│       └── libonnxruntime.so
└── R.txt
```

---

## 📥 Step 4: libonnxruntime.so Extract ခြင်း

Android device အများစုသည် **arm64-v8a** architecture ဖြစ်သောကြောင့်:

```bash
cp onnx-extracted/jni/arm64-v8a/libonnxruntime.so ./install/lib/
```

---

## 🧹 Step 5: မလိုအပ်သော Files ရှင်းလင်းခြင်း

```bash
cd ~/piper-tts/piper1-gpl/libpiper

# install/lib/ ထဲတွင် ရှိသော files များ စစ်ဆေးခြင်း
ls -la ./install/lib/
```

လိုအပ်သော files များသာ ထားရှိပါ:

```
install/lib/
├── libpiper.so
└── libonnxruntime.so
```

---

## 🔧 Architecture Selection

| Architecture | Device Type | Library Path |
|-------------|-------------|-------------|
| **arm64-v8a** | Modern Android phones (64-bit) | `jni/arm64-v8a/` |
| **armeabi-v7a** | Older Android phones (32-bit) | `jni/armeabi-v7a/` |
| **x86_64** | Android emulators (PC) | `jni/x86_64/` |
| **x86** | Old emulators | `jni/x86/` |

### Device Architecture စစ်ဆေးခြင်း

```bash
uname -m
# aarch64 → arm64-v8a
# armv7l  → armeabi-v7a
# x86_64  → x86_64
```

---

## 📊 ONNX Runtime Version Compatibility

| ONNX Runtime | Piper Compatibility | Notes |
|-------------|-------------------|-------|
| 1.14.x | ✅ | Older models |
| 1.15.1 | ✅ | Stable |
| 1.16.x | ✅ | Good performance |
| 1.22.0 | ✅ | Latest recommended |

---

## ✅ အတည်ပြုခြင်း

```bash
ls -la ./install/lib/
# libpiper.so နှင့် libonnxruntime.so နှစ်ခုလုံး ရှိနေပါက success
```

---

> ⏭️ **နောက်အဆင့်:** [08 — Patch ELF](./08-intermediate-patch-elf.md)
